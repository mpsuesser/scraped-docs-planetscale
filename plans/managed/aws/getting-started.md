---
url: https://planetscale.com/docs/plans/managed/aws/getting-started
title: "Getting Started"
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

# Set up PlanetScale Managed in AWS

> The following guide will walk you through setting up a PlanetScale Managed cluster in your Amazon Web Services (AWS) organization.

## Overview

If you have any questions while working through this documentation, contact your PlanetScale Solutions Engineer for assistance.

> [!NOTE]
>
> This guide is only intended for PlanetScale Managed customers currently working with the PlanetScale team. You cannot set PlanetScale Managed up on your own without PlanetScale enabling it for your organization. If you are interested in [PlanetScale Managed](https://planetscale.com/docs/plans/managed.md), please [contact us](https://planetscale.com/contact).

## Step 1: Account requirements

A new AWS Organizations member account must be set up following this documentation to successfully bootstrap a new PlanetScale Managed cluster. An existing AWS organization is required to proceed with this guide.

### Dedicated AWS Organizations member account

PlanetScale Managed requires the use of a standalone AWS Organizations member account in Amazon Web Services. This account should not have any existing resources running within it.

The [creating a member account in your organization document](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_create.html#orgs_manage_accounts_create-new) covers how to create a new member account in an existing AWS organization. The document also includes the required permissions to create a member account in your AWS organization.

### Modification of accounts

Once the member account is handed over to PlanetScale via granting IAM permissions, it should not be modified. Issues caused by modifications of the member account or its resources void the PlanetScale Managed SLA. [Contact support](https://planetscale.com/contact?initial=support) to discuss configuration changes or customization.

### Service control policies (SCPs)

PlanetScale manages the infrastructure in the PlanetScale Managed member account with Terraform, running as the `TerraformRunner` role. During initial provisioning, the `PlanetscaleBootstrap` role from [Step 2](#step-2-bootstrap-with-cloudformation) creates `TerraformRunner` and the other IAM roles PlanetScale uses. If your AWS Organizations service control policies (SCPs) apply to this member account, you must exempt both roles from every `Deny` statement so PlanetScale can provision, operate, and maintain your deployment. Guardrails that only protect your organization, such as denying `organizations:LeaveOrganization` or protecting your own audit and security roles, can stay as they are. Add the following condition to the `Deny` statements you exempt:

```json theme={null}
"Condition": {
  "ArnNotLike": {
    "aws:PrincipalArn": [
      "arn:aws:iam::<planetscale-managed-account-id>:role/PlanetscaleBootstrap",
      "arn:aws:iam::<planetscale-managed-account-id>:role/TerraformRunner"
    ]
  }
}
```

SCPs inherited from the organization root and parent organizational units (OUs) also apply, so exempt the roles in those too. Exempt the roles from whole `Deny` statements, not from individual actions or services. New PlanetScale features can use AWS services your deployment does not use yet, and a narrower exemption blocks them.

### Recommendations

During the initial provisioning process, PlanetScale applies the following recommendations to the AWS Organizations member account and we recommend that a customer not change these once the member account has been created:

* **Encryption by default:** PlanetScale enables EBS encryption by default using the AWS-managed keys in the relevant regions in the member account. If you want to change this behavior, please consult PlanetScale before the initial deployment process.
* **AWS CloudTrail + AWS Config:** Enable AWS CloudTrail for management events and resource tracking using AWS Config.

### PCI Compliance

Customers of PlanetScale Managed should ensure the following additional configurations are applied and maintained to ensure that the customer environment remains PCI-compliant for the storage and protection of cardholder data:

#### Local Authentication Parameters

PlanetScale does not set specific authentication parameters for accessing the customer database during initial provisioning. To maintain compliance with PCI requirements 8.2 and 8.3, it is the customer's responsibility to set the following authentication parameters in line with the respective requirements set by the PCI Data Security Standards:

* Account lockout
* Account lockout duration
* Password minimum length
* Password complexity
* Password expiration
* Password history

#### Log Level Configuration

The PlanetScale-controlled AWS Organizations member account will be pre-configured by PlanetScale with [AWS CloudTrail](https://aws.amazon.com/cloudtrail/) enabled and configured to emit logging events from the customer application. As PlanetScale does not retain access to these logs after the account is configured, to maintain compliance with PCI requirement 10.2.1.1 (audit logs capture all individual user access to cardholder data), it is the customer's responsibility to ensure this logging remains enabled and to regularly review and verify the following events:

* All administrative action
* Accessing cardholder data
* Accessing audit trails
* Invalid access attempts
* Successful access attempts
* Elevation of privileges
* Creation/deletion/changing an account with admin privileges
* Start/stop/pausing of audit logs

As a best practice, it is recommended that these logs be captured and continuously analyzed by a Security Information & Event Management (SIEM) platform.

## Step 2: Bootstrap with CloudFormation

We've created a CloudFormation template to complete the setup of required permissions in your AWS Organizations member account.

Save the following as `planetscale-bootstrap.json`:

```json expandable theme={null}
{
  "Resources": {
    "GrantPlanetscaleBootstrapAccess": {
      "Type": "AWS::IAM::Role",
      "Properties": {
        "RoleName": "PlanetscaleBootstrap",
        "ManagedPolicyArns": ["arn:aws:iam::aws:policy/AdministratorAccess"],
        "AssumeRolePolicyDocument": {
          "Statement": [
            {
              "Effect": "Allow",
              "Principal": {
                "AWS": [
                  "arn:aws:iam::313573332105:role/aws-reserved/sso.amazonaws.com/AWSReservedSSO_Ops_feec88bc3aad314d"
                ]
              },
              "Action": ["sts:AssumeRole"]
            }
          ]
        }
      }
    }
  }
}
```

Before you apply the template, make sure your SCPs exempt `PlanetscaleBootstrap` and `TerraformRunner` in this member account as described in [Service control policies (SCPs)](#service-control-policies-scps).

Next, apply the CloudFormation template as a new stack:

```bash theme={null}
aws cloudformation create-stack --stack-name planetscale-bootstrap \
  --template-body file://planetscale-bootstrap.json \
  --capabilities CAPABILITY_NAMED_IAM
```

Let your Solutions Engineer know once the new stack reaches the `CREATE_COMPLETE` state in AWS. This is a temporary stack used only for initial provisioning and you will clean it up later.

## Step 3: Requesting an initial quota increase

By default, AWS may provision new member accounts with EC2 On-Demand quotas that may be too small for:

* PlanetScale's initial provisioning process
* The databases you may want to provision on your PlanetScale Managed cluster

Although the PlanetScale Support and Operations teams will have the ability to request quota increases on your behalf after you give us access to the AWS Organizations member account, we recommend that you review the following quotas and request increases as necessary, as requesting quota increases later will delay the process:

* [Running On-Demand Standard (A, C, D, H, I, M, R, T, Z) instances](https://console.aws.amazon.com/servicequotas/home/services/ec2/quotas/L-1216C47A) — Since PlanetScale Managed typically runs small instances by default, it is generally best to set this high enough to avoid any later issues. At least **300** is sufficient for most customers.
* [Storage for General Purpose SSD (gp3) volumes, in TB](https://console.aws.amazon.com/servicequotas/home/services/ebs/quotas/L-7A658B76) — Note that we typically will keep 3 copies of all data (primary plus 2 replicas), so you have to consider that here. We will also create volumes at backup time, which could be a temporary 4th copy for quota purposes. **50** TB should be sufficient for most customers.
* [Storage modifications for General Purpose SSD (gp3) volumes, in TB](https://console.aws.amazon.com/servicequotas/home/services/ebs/quotas/L-59C8FC87) — Ensure this is large enough, if possible, to cover your largest database so that storage volume performance modifications can be made (if necessary), without replacing volumes. Again, **50** TB or more should be sufficient in most cases.

You can read more about how to request a quota increase in the [AWS requesting a quota increase documentation](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html).

> [!NOTE]
>
> If you have AWS Enterprise Support, you can contact your account manager to expedite quota requests; otherwise, quota requests above your current limit can take at least one business day. There is also a limit on how often you can make quota requests. A quota request can only be made once every 6 hours.

## Step 4: Initiating the provisioning process

Once the CloudFormation stack has returned as `CREATE_COMPLETE`, notify your Solutions Engineer, providing them the following information:

* The name of the organization that you have created on `app.planetscale.com`.
* The AWS Account ID of the member account, which can be found by using one of the choices in the [AWS account ID and alias documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/console_account-alias.html).
* A confirmation of the region(s) that you have chosen for the deployment to reside in. The canonical list of regions can be found in the [AWS Regions and Zones documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html#concepts-available-regions).

Once your Solutions Engineer receives this information, they will forward it to the team responsible for provisioning your deployment. Provisioning the deployment takes PlanetScale, on average, one business day.

Once the deployment has been provisioned, your Solutions Engineer will contact you to confirm that your team can start creating databases.

Finally, delete the temporary CloudFormation stack now that it's no longer needed. During provisioning, PlanetScale creates other, permanent, IAM resources to manage your deployment.

```bash theme={null}
aws cloudformation delete-stack --stack-name planetscale-bootstrap
```

Once the stack is deleted, remove the `PlanetscaleBootstrap` exemption from your SCPs. Keep the `TerraformRunner` exemption.

> [!NOTE]
>
> Private database connectivity is available through [AWS PrivateLink](https://planetscale.com/docs/plans/managed/aws/privatelink.md) or [AWS VPC peering](https://planetscale.com/docs/plans/managed/aws/vpc-peering.md). Contact your Solutions Engineer to choose an option before provisioning.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
