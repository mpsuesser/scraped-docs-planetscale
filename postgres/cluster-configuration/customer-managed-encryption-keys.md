---
url: https://planetscale.com/docs/postgres/cluster-configuration/customer-managed-encryption-keys
title: "Customer Managed Encryption Keys"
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

# Customer-managed encryption keys

> Encrypt a PlanetScale Postgres database with an AWS KMS key that you own.

This page covers Postgres.

> [!NOTE]
>
> Customer-managed encryption keys are in beta and available for PlanetScale Postgres databases on AWS. [Contact support](https://planetscale.com/contact?initial=support) to enable them for your organization.

## Overview

By default, PlanetScale encrypts databases with keys that we manage. With a customer-managed key, a database is encrypted with an AWS KMS key in your own AWS account instead.

PlanetScale uses the key through automated roles for backups and storage, and doesn't need administrative access to it.

You set the key when you create a database. You can't change or remove it yourself afterwards.

## What the key encrypts

* **Backups and write-ahead log (WAL) files.** These are encrypted with your key before they're uploaded to S3. This applies to every database, including [Metal](https://planetscale.com/docs/metal.md).
* **EBS disks.** The disks of the primary and its replicas, and the disk used while a backup is taken.

Both apply to every branch of the database, including branches restored from a backup.

The key doesn't encrypt:

* **Local NVMe drives on Metal.** These are encrypted by hardware-bound, ephemeral keys that are generated at first boot and destroyed when the instance is terminated, giving them a strictly shorter lifetime than KMS-encrypted keys used by EBS volumes and S3 objects.
* **Backup metadata files and schema snapshots.** These are stored next to your backups and covered only by the bucket's default S3 encryption. Metadata files describe each backup, such as its size and WAL position. Schema snapshots contain your table and column definitions.
* **Node boot volumes.** These hold Postgres and PgBouncer logs, which can include the SQL text of failing statements.

## Create the key

Create the key in an AWS account that you own, separate from the account your database runs in. Tell us the key account's ID when you ask us to enable customer-managed keys. The key must be:

* A symmetric encryption key (`SYMMETRIC_DEFAULT`) with AWS-generated key material
* A multi-region key, with the primary key in your database's region

We recommend turning on automatic rotation on the primary key.

## Add PlanetScale to the key policy

Add the three `PlanetScale` statements below to your key's policy before you create a database with the key.

The policy uses three values from PlanetScale:

* `<deployment-account-id>`: the AWS account your database runs in
* `<backups-tag>`: the value of the `hz-backups` tag on our backup role
* `<ebs-driver-role>`: the roles our storage driver uses in your region. Some regions have more than one. List each one in both disk statements.

On PlanetScale Managed and single-tenant deployments, PlanetScale support sends you these values. For every other database, use:

* `<deployment-account-id>`: `867309876077`
* `<backups-tag>`: `prod`
* `<ebs-driver-role>`: every role listed for your region

| Region | Storage driver roles |
| - | - |
| `us-east-1` | `prod-aws-useast1-2-ebs-csi-controller-sa` `prod-aws-useast1-3-ebs-csi-controller-sa` `prod-aws-useast1-4-ebs-csi-controller-sa` `prod-aws-useast1-5-ebs-csi-controller-sa` `prod-aws-useast1-6-ebs-csi-controller-sa` |
| `us-east-2` | `prod-aws-useast2-1-ebs-csi-controller-sa` `prod-aws-useast2-2-ebs-csi-controller-sa` |
| `us-west-2` | `prod-aws-uswest2-2-ebs-csi-controller-sa` `prod-aws-uswest2-3-ebs-csi-controller-sa` |
| `ap-northeast-1` | `prod-aws-apnortheast1-2-ebs-csi-controller-sa` |
| `ap-south-1` | `prod-aws-apsouth1-2-ebs-csi-controller-sa` |
| `ap-southeast-1` | `prod-aws-apsoutheast1-2-ebs-csi-controller-sa` |
| `ap-southeast-2` | `prod-aws-apsoutheast2-1-ebs-csi-controller-sa` |
| `ca-central-1` | `prod-aws-cacentral1-1-ebs-csi-controller-sa` |
| `eu-central-1` | `prod-aws-eucentral1-1-ebs-csi-controller-sa` `prod-aws-eucentral1-2-ebs-csi-controller-sa` |
| `eu-west-1` | `prod-aws-euwest1-2-ebs-csi-controller-sa` `prod-aws-euwest1-3-ebs-csi-controller-sa` |
| `eu-west-2` | `prod-aws-euwest2-1-ebs-csi-controller-sa` |
| `sa-east-1` | `prod-aws-saeast1-1-ebs-csi-controller-sa` |

Fill in the rest:

* `<key-account-id>`: your AWS account that holds the key. It is never the account your database runs in.
* `<region>`: your database's AWS region, such as `eu-west-1`

The first statement is AWS's default. It lets your own account manage the key through IAM. It gives PlanetScale nothing, because the key is in a different account from your database. Keep it, or use your own statement for administering the key.

```json theme={null}
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::<key-account-id>:root" },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "PlanetScaleBackups",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::<deployment-account-id>:root" },
      "Action": ["kms:Encrypt", "kms:Decrypt", "kms:ReEncrypt*", "kms:GenerateDataKey*"],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalTag/hz-backups": "<backups-tag>",
          "kms:EncryptionContext:database_id": "${aws:PrincipalTag/database_id}"
        }
      }
    },
    {
      "Sid": "PlanetScaleDisks",
      "Effect": "Allow",
      "Principal": { "AWS": ["arn:aws:iam::<deployment-account-id>:role/<ebs-driver-role>"] },
      "Action": ["kms:Encrypt", "kms:Decrypt", "kms:ReEncrypt*", "kms:GenerateDataKey*", "kms:DescribeKey"],
      "Resource": "*",
      "Condition": {
        "StringEquals": { "kms:ViaService": "ec2.<region>.amazonaws.com" }
      }
    },
    {
      "Sid": "PlanetScaleDiskGrants",
      "Effect": "Allow",
      "Principal": { "AWS": ["arn:aws:iam::<deployment-account-id>:role/<ebs-driver-role>"] },
      "Action": ["kms:CreateGrant", "kms:ListGrants", "kms:RevokeGrant"],
      "Resource": "*",
      "Condition": {
        "StringEquals": { "kms:ViaService": "ec2.<region>.amazonaws.com" },
        "Bool": { "kms:GrantIsForAWSResource": "true" }
      }
    }
  ]
}
```

* **`PlanetScaleBackups`** lets our backup role encrypt and decrypt backups and WAL files. Every request carries the database's ID as its encryption context, and the condition only allows requests for the database that the role is acting for.
* **`PlanetScaleDisks`** and **`PlanetScaleDiskGrants`** let our storage driver create encrypted disks and grant EC2 access to the key when a disk attaches. The conditions only allow this through EC2, and only for grants to AWS resources.

## Create a database with the key

> [tab] Dashboard
>
> **Step 1**
>
> Log in to your [PlanetScale dashboard](https://app.planetscale.com) and click **New database**
>
> **Step 2**
>
> Choose Postgres, an AWS region, and a cluster size
>
> **Step 3**
>
> Click **Show advanced options**
>
> **Step 4**
>
> Enter the ARN of the primary key in **Encryption key**
>
> **Step 5**
>
> Click **Create Postgres database**

> [tab] API
>
> Pass the ARN of the primary key as `encryption_key_id` when you [create a database](https://planetscale.com/docs/api/reference/create_database.md). `region` takes a region slug from [list regions](https://planetscale.com/docs/api/reference/list_regions_for_organization.md), not an AWS region code:
>
> ```bash theme={null}
> curl --request POST \
>   --url https://api.planetscale.com/v1/organizations/<organization>/databases \
>   --header 'Authorization: <SERVICE_TOKEN_ID>:<SERVICE_TOKEN>' \
>   --header 'Content-Type: application/json' \
>   --data '{
>     "name": "<database>",
>     "kind": "postgresql",
>     "region": "<planetscale-region>",
>     "cluster_size": "<cluster-size>",
>     "encryption_key_id": "arn:aws:kms:<region>:<key-account-id>:key/mrk-<key-id>"
>   }'
> ```

The key's ARN is shown on the database's **Settings** page and returned as `encryption_key_id` by the API.

## Manage the key

### Rotation

Automatic and on-demand rotation keep the same key ARN and add new key material. Older material stays available, so existing backups still restore and disks need no changes.

### Disabling the key

Backups, restores and WAL archiving stop. WAL builds up on the primary's disk until you re-enable the key. Running disks keep working, but a disk can't attach again, for example when an instance moves. Disks and WAL archiving recover on their own a few minutes after you re-enable the key, and backups run again on their next schedule.

### Revoking access

Revoking PlanetScale's access to use your KMS key doesn't stop a running database. To complete the revocation, you must sleep the database. **The order of operations here is important: if you revoke access first, writes your database accepts between changing your key policy and sleeping your database can't be archived to S3. The database won't sleep unless you force it, and a forced sleep loses those writes.**

1. [Sleep the database](https://planetscale.com/docs/plans/database-sleeping#sleep-a-postgres-database). We archive its recent writes with your key, then shut down every branch.
2. Revoke access: disable the key, or remove the `PlanetScale` statements from its policy.

A sleeping database comes back from its backups and archived writes, which can't be read without your key. To bring it back, restore access to the key and wake the database.

### Deleting the key

Every backup and disk encrypted with the key becomes permanently unreadable once the deletion waiting period ends.

### Switching to a different key

[Contact support](https://planetscale.com/contact?initial=support). We replace every instance onto disks encrypted with the new key. Keep the old key enabled, with our backup role allowed, for as long as you want older backups to stay restorable.

## Troubleshooting

AWS logs a denied KMS request in the account that made it, not the account that owns the key, so these errors don't appear in your key account's CloudTrail. [Contact support](https://planetscale.com/contact?initial=support) and we'll check them.

### New disks don't come up

The disk statements are missing or wrong. Disks recover on their own a few minutes after you fix the policy.

### Backups or WAL archiving fail

The backup statement is missing or wrong.

### A disk fails to attach with `CustomerKeyHasBeenRevoked`

The key is disabled.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
