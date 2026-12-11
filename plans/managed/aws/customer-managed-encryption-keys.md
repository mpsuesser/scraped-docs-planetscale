---
url: https://planetscale.com/docs/plans/managed/aws/customer-managed-encryption-keys
title: "Customer Managed Encryption Keys"
description: ""
access_date: 2026-12-11T01:22:11.073Z
current_date: 2026-12-11T01:22:11.073Z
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

# Customer-managed encryption keys

> Encrypt a PlanetScale Postgres database's disks and backups with an AWS KMS key that you own.

This page covers Postgres.

> [!NOTE]
>
> Customer-managed encryption keys are in beta and available for PlanetScale Postgres databases in PlanetScale Managed on AWS. Contact your PlanetScale Solutions Engineer to enable them for your organization.

## Overview

By default, PlanetScale encrypts database disks and backups with keys that we manage. With a customer-managed key, a database's disks and backups are encrypted with an AWS KMS key in your own AWS account instead.

PlanetScale uses the key through two automated roles and doesn't need administrative access to it.

You set the key when you create a database. You can't change or remove it yourself afterwards.

## What the key encrypts

* The disks of the primary and its replicas
* The disks used while a backup is taken
* Backups and write-ahead log (WAL) files, which are encrypted before they're uploaded to S3
* Every branch of the database, including branches restored from a backup

The key doesn't encrypt:

* **Node boot volumes.** These hold Postgres and PgBouncer logs, which can include the SQL text of failing statements.
* **Backup metadata files and schema snapshots.** These are stored next to your backups and covered only by the bucket's default S3 encryption. Metadata files describe each backup, such as its size and WAL position. Schema snapshots contain your table and column definitions.
* **Local NVMe drives on [Metal](https://planetscale.com/docs/metal.md).** AWS encrypts these in hardware with a key that's destroyed when the instance is terminated. Backups of Metal databases still use your key.

## Create the key

Create the key in the AWS account that your PlanetScale Managed deployment runs in, or in another AWS account of yours. For another account, send its account ID to your Solutions Engineer first, so we can allow our roles to use keys in it. The key must be:

* A symmetric encryption key (`SYMMETRIC_DEFAULT`) with AWS-generated key material
* A multi-region key, with the primary key in your database's region

We recommend turning on automatic rotation on the primary key.

## Add PlanetScale to the key policy

Replace your key's policy with the one below before you create a database with the key. Make the change as one of the admin roles the policy names, or AWS rejects it. Your Solutions Engineer sends you `<backups-tag>` and `<ebs-driver-role>`. Fill in the rest:

* `<your-admin-role>`: the role that manages the key
* `<key-account-id>`: the account that holds the key
* `<deployment-account-id>`: the account your PlanetScale Managed deployment runs in. If the key is in that account, both IDs are the same.
* `<region>`: your database's AWS region, such as `eu-west-1`

The policy leaves out AWS's default statement that grants the account root `kms:*`. That statement lets any role in the account with KMS permissions use and manage the key, including PlanetScale's roles when the key is in your deployment account. If the admin roles you name are deleted, no one can manage the key.

```json theme={null}
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "KeyAdministrators",
      "Effect": "Allow",
      "Principal": { "AWS": ["arn:aws:iam::<key-account-id>:role/<your-admin-role>"] },
      "Action": [
        "kms:Create*", "kms:Describe*", "kms:Enable*", "kms:List*", "kms:Put*", "kms:Update*",
        "kms:Revoke*", "kms:Disable*", "kms:Get*", "kms:Delete*", "kms:TagResource", "kms:UntagResource",
        "kms:ReplicateKey", "kms:RotateKeyOnDemand", "kms:ScheduleKeyDeletion", "kms:CancelKeyDeletion"
      ],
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
      "Principal": { "AWS": "arn:aws:iam::<deployment-account-id>:role/<ebs-driver-role>" },
      "Action": ["kms:Encrypt", "kms:Decrypt", "kms:ReEncrypt*", "kms:GenerateDataKey*", "kms:DescribeKey"],
      "Resource": "*",
      "Condition": {
        "StringEquals": { "kms:ViaService": "ec2.<region>.amazonaws.com" }
      }
    },
    {
      "Sid": "PlanetScaleDiskGrants",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::<deployment-account-id>:role/<ebs-driver-role>" },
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

* **`KeyAdministrators`** lets your admin roles manage the key without using it.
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

### Deleting the key

Every backup and disk encrypted with the key becomes permanently unreadable once the deletion waiting period ends.

### Switching to a different key

Contact your Solutions Engineer. We replace every instance onto disks encrypted with the new key. Keep the old key enabled, with our backup role allowed, for as long as you want older backups to stay restorable.

## Troubleshooting

### New disks don't come up

The disk statements are missing or wrong. CloudTrail in your deployment account shows `AccessDenied` on `GenerateDataKeyWithoutPlaintext` from our storage driver role. Disks recover on their own a few minutes after you fix the policy.

### Backups or WAL archiving fail

The backup statement is missing or wrong. CloudTrail in your deployment account shows `AccessDenied` on `Encrypt` from our backup role.

### A disk fails to attach with `CustomerKeyHasBeenRevoked`

The key is disabled.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
