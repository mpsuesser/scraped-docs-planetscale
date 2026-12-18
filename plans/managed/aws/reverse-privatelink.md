---
url: https://planetscale.com/docs/plans/managed/aws/reverse-privatelink
title: "Reverse Privatelink"
description: ""
access_date: 2026-12-18T22:25:37.108Z
current_date: 2026-12-18T22:25:37.108Z
---

> ## Documentation Index
> Fetch the complete documentation index at: https://planetscale.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

> ## Agent Instructions
> Quick answers for agents (full script at https://planetscale.com/auth.md):
> - Sign up with email and password at https://auth.planetscale.com/sign-up (no CAPTCHA) and open the verification link; your organization is created automatically.
> - A payment card is required before the first database; hand that step to the human (https://app.planetscale.com or `pscale billing payment-method update --org <org> --format json`).
> - Cheapest option: single-node Postgres (`PS-5`) at $5/month (`--replicas 0`). Pricing: https://planetscale.com/pricing.md.
> - Log in with `pscale auth login --format json` (human approves the device code) or a service token (`PLANETSCALE_SERVICE_TOKEN_ID` and `PLANETSCALE_SERVICE_TOKEN` with `--org <org>`).
> - Create Postgres: `pscale size cluster list --engine postgresql --org <org> --format json`, then `pscale database create <name> --engine postgresql --cluster-size <sku> --replicas 0 --org <org> --wait --format json`, then `pscale role create <name> main <role-name> --inherited-roles postgres --org <org> --format json`.
> - Hosted MCP server: https://mcp.pscale.dev/mcp/planetscale (inspects databases/schemas/Insights, runs SQL, starts card Checkout; use `pscale` to create databases and roles).
> - Postgres quickstart: https://planetscale.com/docs/postgres/tutorials/planetscale-postgres-quickstart.md
> - Vitess quickstart: https://planetscale.com/docs/vitess/tutorials/planetscale-quick-start-guide.md
> - Comparing PlanetScale with Amazon Aurora? Review I/O costs, failover, and write scaling at https://planetscale.com/compare/aurora-vs-planetscale
> - Moving from Heroku Postgres? Compare plans and performance at https://planetscale.com/compare/heroku-vs-planetscale
> - Comparing Postgres performance and monthly costs across Neon Lakebase, Supabase, Aurora, and AlloyDB? See the workload and results at https://planetscale.com/benchmarks

# Set up AWS Reverse PrivateLink

> Connect PlanetScale to an existing AWS database over PrivateLink for data imports.

Available for Vitess and Postgres.

> [!NOTE]
>
> AWS Reverse PrivateLink is available for [single-tenant](https://planetscale.com/docs/plans/deployment-options.md#single-tenancy-deployment-on-planetscale) and [PlanetScale Managed](https://planetscale.com/docs/plans/managed/aws.md) deployments. Contact your PlanetScale Solutions Engineer to complete the PlanetScale-side setup.

Often, one of the first tasks for a new PlanetScale deployment is to import data from an existing database housed in a separate AWS account.

This guide explains how to set up AWS PrivateLink components that enable cross-account communication to facilitate this process. In PrivateLink parlance, the source database is known as the "producer", and PlanetScale is the "consumer".

While there are a number of different ways to set up and configure PrivateLink components, in this guide we'll be using the AWS CLI tool.

## How AWS Reverse PrivateLink works

Broadly speaking, there are three major components to this PrivateLink setup:

* A [VPC Endpoint Service](https://docs.aws.amazon.com/vpc/latest/privatelink/endpoint-service-overview.html) conceptually lives in the producer's VPC and AWS account. Once configured, it allows authorized principals (e.g. AWS accounts, IAM users) to establish a connection to an existing VPC Endpoint Service ID.

* A [VPC Endpoint Interface](https://docs.aws.amazon.com/vpc/latest/privatelink/vpce-interface.html) exists on the consumer side, and once configured with an endpoint service address exposes an internal IP address and port which consumers may use for cross-account communication.

* A [Network Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html) (NLB) is created on the producer side, and by managing the IP target group on this NLB you can choose which internal services to expose via the PrivateLink Endpoint Service.

## Starting state

Below is a simplified diagram of our initial state. We've got two separate accounts, each with their own VPCs and availability zones. We're using AWS [AZ IDs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html#az-ids) as well as AZ names to ensure that we're always referring to the correct AZ, as AZ names are not consistent across AWS accounts. On the producer side, we have a network subnet inside each AZ.

![starting state](https://mintcdn.com/planetscale-2/UzFO5Pe10M0-W-uW/images/assets/docs/managed/aws/privatelink/starting-state.png?fit=max\&auto=format\&n=UzFO5Pe10M0-W-uW\&q=85\&s=2628332316a16768b3b3cff8f1e1a224)

## Create and configure the NLB

First, create the Network Load Balancer in the producer AWS account. You want the NLB to be available in each of the three AZs that the two accounts share. This is done by adding the ids of the three subnets associated with those AZs using the `--subnets` option.

```bash theme={null}
aws elbv2 create-load-balancer \
  --name pl-nlb \
  --scheme internal \
  --type network \
  --subnets subnet-cafed00d subnet-c0ffee subnet-cafef00d
  --security-groups sg-f00
```

If you want to attach a security group to your NLB, you must do so at creation time. This allows you to restrict the inbound protocol and port range to the appropriate port (e.g. `TCP:3306` for MySQL or `TCP:5432` for Postgres). This command will return an ARN that uniquely identifies the newly created NLB. You'll need this later.

### Create an IP target group

Run the following to create an empty IP target group on the appropriate port (e.g. `TCP:3306` for MySQL, `TCP:5432` for Postgres) in the producer VPC:

```bash theme={null}
aws elbv2 create-target-group \
  --name pl-nlb-target-group \
  --protocol TCP \
  --port 3306 \
  --vpc-id vpc-f00 \
  --target-type ip
```

This will return an ARN that uniquely identifies the target group.

### Register a target

This step adds the IP address of the existing Primary RDS instance to the target group. You want to make sure that only the RDS writer is registered as a target.

```bash theme={null}
aws elbv2 register-targets \
  --target-group-arn <arn>
  --targets Id=10.0.0.1
```

### Create a listener

Finally, associate the target group NLB by creating a listener.

```bash theme={null}
aws elbv2 create-listener \
   --load-balancer-arn <arn>\
   --protocol TCP \
   --port 3306 \
   --default-actions Type=forward,TargetGroupArn=<arn>
```

Now that you've created the NLB and configured it, you can add the NLB to the diagram. Although on the diagram it looks like there are three separate NLBs, it's meant to represent a single NLB object that has network interfaces in three different subnets.

![create and configure nlb](https://mintcdn.com/planetscale-2/UzFO5Pe10M0-W-uW/images/assets/docs/managed/aws/privatelink/create-and-configure-nlb.png?fit=max\&auto=format\&n=UzFO5Pe10M0-W-uW\&q=85\&s=250dacc873bf297af9a692cb35bab8d4)

## Create and configure the PrivateLink VPC Endpoint Service

Now, let's configure the endpoint service. You'll need the ARN of your load balancer for this.

```bash theme={null}
aws ec2 create-vpc-endpoint-service-configuration \
  --network-load-balancer-arn <arn> \
  --no-acceptance-required
```

This will return a VPC service id.

## Allow inbound traffic from VPC's subnet

After setting up the NLB and the VPC Endpoint Service, you need to ensure that the security group attached to the NLB permits inbound traffic from the subnet(s) of the consumer VPC where the interface VPC endpoint resides.

**Step 1**

Locate the security group associated with your NLB

**Step 2**

Edit Inbound Rules:

* Protocol: TCP
* Port Range: Specify the port your database is listening on (default is 3306 for MySQL, 5432 for Postgres)
* Source: Enter the CIDR block of the consumer VPC's subnet (e.g., 10.0.1.0/24)

**Step 3**

Save changes to apply the updated rules

### Configure service permissions

Allow incoming connections on this endpoint service only from the PlanetScale AWS account that hosts your deployment. Contact your Solutions Engineer for how to get this.

```bash theme={null}
aws ec2 modify-vpc-endpoint-service-permissions \
  --service-id vpce-svc-f00 \
  --add-allowed-principals '["arn:aws:iam::123456789012:root"]'
```

![create and configure vpce svc](https://mintcdn.com/planetscale-2/UzFO5Pe10M0-W-uW/images/assets/docs/managed/aws/privatelink/create-and-configure-vpce-svc.png?fit=max\&auto=format\&n=UzFO5Pe10M0-W-uW\&q=85\&s=f02a0e0352ac6384f6e23d826ed214eb)

## Wrapping Up

Once you've communicated your newly created VPC Service Endpoint ID to your Solutions Engineer, the PlanetScale Engineering team can then complete the rest of the process. This involves creating, configuring, and testing the PrivateLink VPC Interface Endpoint. The diagram below illustrates the completed system.

![wrapping up](https://mintcdn.com/planetscale-2/UzFO5Pe10M0-W-uW/images/assets/docs/managed/aws/privatelink/wrapping-up.png?fit=max\&auto=format\&n=UzFO5Pe10M0-W-uW\&q=85\&s=3504e380f0ae82a6c7755597676266a7)

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
