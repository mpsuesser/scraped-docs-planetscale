---
url: https://planetscale.com/docs/api/webhooks
title: "Webhooks"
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

# Webhooks

Available for Vitess and Postgres.

## Webhooks in PlanetScale

With a webhook in PlanetScale, you can trigger an HTTP POST callback to a configured URL when a specific event occurs within your PlanetScale organization. The callback payload will contain useful data related to the event. With this data, webhooks can be used to build custom integrations, notifications, and automate other workflows.

Webhooks in PlanetScale for Vitess are not like MySQL triggers and cannot be triggered on database table events like `INSERT`, `UPDATE`, or `DELETE`. Instead, think of events for your database cluster's life cycle such as:

| Webhook event | Trigger |
| :- | :- |
| Branch ready | The branch is created and ready to connect. |
| Deploy request opened | The deploy request has been opened. |
| Deploy request queued | The deploy request has been added to the deploy queue. |
| Deploy request closed | The deploy request has been closed. |
| Keyspace storage | A keyspace has reached a storage threshold (60%, 75%, 85%, 90%, 95%). |

For more information about the events you can trigger a webhook with in PlanetScale, including example payloads, and supported database engines, see the [webhook event reference documentation](https://planetscale.com/docs/api/webhook-events.md).

`branch.schema_recommendation` fires when PlanetScale creates a new schema recommendation. Vitess, Neki, and Postgres databases support this event. With an [Authorization header](#authenticating-webhook-deliveries), a delivery can start a Cursor or Devin agent, such as a Cursor Automation, a background agent, or a Devin session. See the [schema recommendation event](https://planetscale.com/docs/api/webhook-events.md#branch-schema-recommendation).

## Common webhook use cases

There are various scenarios where webhooks can be useful, some of them include:

* Creating notifications in Slack, Microsoft Teams, GitHub, and other tools
* Integrating with CI/CD processes for the automation of schema changes
* Updating external issue trackers like Jira
* Starting a Cursor or Devin agent when a new schema recommendation is created

## Managing webhooks

You can manage webhooks in PlanetScale using three different methods:

* **Dashboard** — Create and manage webhooks through the web interface (instructions below)
* **CLI** — Use the [`pscale webhook`](../cli/webhook.md) command to manage webhooks from your terminal
* **API** — Use the [webhook API endpoints](https://planetscale.com/docs/api/reference/list_webhooks.md) for managing webhooks in your applications

## Setting up a webhook using the dashboard

You must be a [database administrator](https://planetscale.com/docs/security/access-control.md#database-administrator) to create a webhook for a database.

**Step 1**

From the PlanetScale organization dashboard, select your database

**Step 2**

Click on **Settings** from the menu on the left

**Step 3**

Navigate to the **Webhooks** page from the sub-menu on the left under **Settings**

**Step 4**

Click **"Add webhook"**.

**Step 5**

Add an unique URL for the webhook to send events to. The URL must:

* Use HTTPS. You can use sites like [https://webhook.site](https://webhook.site/) or tools like [ngrok](https://ngrok.com/docs/getting-started/) to create a HTTPS URL to test webhooks locally.
* Be reachable from the internet, no local hosts.
* Be able to handle incoming HTTP callbacks.

**Step 6**

Optional: Add an **Authorization header** if the receiving service requires authentication. Enter the complete value, including the authentication scheme. For example, `Bearer <token>`. PlanetScale sends this value unchanged. This supports webhook triggered Cursor and Devin automations.

**Step 7**

Select the events you want to trigger the webhook. See the [webhook events reference](https://planetscale.com/docs/api/webhook-events.md) for more information on the events and example response bodies.

**Step 8**

Click **"Save webhook"**.

**Step 9**

Select the **...** ellipsis and click **"Test webhook"** to send a test event to the webhook. You should receive a POST request with the event type `webhook.test`.

**Step 10**

On the **"Webhooks"** page, you can see the status of the last sent webhook under each webhook you set up.

## Handling deliveries

There are a few things to remember when receiving a webhook from PlanetScale:

* You must receive events with an HTTPS server.
* Your server must [quickly respond](#responding-to-webhooks-quickly) with a `2xx` successful status code to indicate that the webhook was received successfully.
* PlanetScale will not follow any redirects from the server.
* PlanetScale's webhooks will originate from one of the following IP addresses:
  ```
  3.209.149.66
  3.215.97.46
  34.193.111.15
  ```
* We recommend [validating all webhook signatures](#validating-a-webhook-signature) to ensure the webhook came from PlanetScale, not from a third party, and was not tampered with.

### Responding to webhooks quickly

To protect your service from being overloaded by webhook deliveries, we recommend responding to the webhook request immediately and handling the processing of the webhook asynchronously. PlanetScale will wait a maximum of 2 seconds for a response from your server before marking the webhook as failed.

### Limits

* Each database can have up to **5 webhooks**. If you need more webhooks per database, please [contact us](https://planetscale.com/contact).
* You can only send one webhook test **every 20 seconds**.
* Webhooks that repeatedly fail will be disabled.

### Authenticating webhook deliveries

If the receiving service requires authentication, configure an Authorization header when you create or update the webhook. Enter the complete value, including the authentication scheme—for example, `Bearer <token>`. PlanetScale sends this value unchanged:

```http theme={null}
Authorization: Bearer <token>
```

The Authorization header value is write-only. API responses and the dashboard edit form indicate whether a header is configured without revealing its value. When editing a webhook in the dashboard, leave the configured header unchanged to preserve it, choose **Replace** to enter a new value, or choose **Remove** to clear it when you save. In the CLI, omit `--authorization-header` to preserve the configured value, or use `pscale webhook update <DATABASE_NAME> <WEBHOOK_ID> --clear-authorization-header` to clear it.

The Authorization header authenticates PlanetScale to the receiving service. It does not replace the `X-PlanetScale-Signature` header, which lets your own endpoint verify the payload's origin and integrity.

### Validating a webhook signature

To ensure that your server only processes webhook deliveries sent by PlanetScale, we recommend validating the webhook signature before processing the delivery further.

All webhooks from PlanetScale will have an `X-PlanetScale-Signature` header. This header is a SHA-256 HMAC hex digest of the request body, using your webhook secret as the key. You can use this header to verify that the webhook payload was sent by PlanetScale.

To do this, you need to:

1. Retrieve your webhook secret from PlanetScale. Go to your database's settings page > **"Webhooks"** page. Click the **...** ellipsis next to the webhook you want to validate and click **"Show secret"**.
2. Copy and securely store your webhook secret on your server. Never hard code the secret into your application or check it into source control. Follow the best practices for your deployment provider and framework for storing secrets.
3. Validate incoming webhook payloads against the secret to verify that the payload was sent by PlanetScale. You should calculate a hash using the JSON payload and the webhook secret. Then, compare the calculated hash to the `X-PlanetScale-Signature` header. If the two hashes match, the webhook payload is valid.

### Example webhook signature validation

The following are examples of validating a webhook signature that uses a SHA-256 HMAC hex digest of the request body.

#### JavaScript

```javascript theme={null}
const crypto = require('crypto')

const WEBHOOK_SECRET = process.env.WEBHOOK_SECRET

const verify_signature = (req) => {
  const signature = crypto.createHmac('sha256', WEBHOOK_SECRET).update(JSON.stringify(req.body)).digest('hex')
  const trusted = Buffer.from(signature, 'ascii')
  const header = req.headers.get('x-planetscale-signature')

  if (header === undefined) {
    return false
  }

  const untrusted = Buffer.from(header)
  return crypto.timingSafeEqual(trusted, untrusted)
}
```

You can then call `verifySignature` in any JavaScript environment when you receive a webhook.

> [!WARNING]
>
> You must create the digest using the *exact* body string sent in the POST request.
> If you are using [Express](https://expressjs.com/), you need to ensure that you grab the raw body string.
> You'll want to use `bodyParser.raw` instead of `express.json` for getting the POST request body:
>
> ```javascript theme={null}
> const app = express()
> app.use(bodyParser.raw({ inflate: true, type: 'application/json' }))
> ```

Then you can access the body with `req.body` as shown above.

#### TypeScript

```typescript theme={null}
import crypto from 'crypto'

const WEBHOOK_SECRET: string = process.env.WEBHOOK_SECRET

const verify_signature = (req: Request): boolean => {
  const signature = crypto.createHmac('sha256', WEBHOOK_SECRET).update(JSON.stringify(req.body)).digest('hex')
  const trusted = Buffer.from(signature, 'ascii')
  const header = req.headers.get('x-planetscale-signature')

  if (header === undefined) {
    return false
  }

  const untrusted = Buffer.from(header)
  return crypto.timingSafeEqual(trusted, untrusted)
}
```

You can then call `verify_signature` when you receive a webhook.

```typescript theme={null}
const handleWebhook = (req: Request, res: Response) => {
  if (!verify_signature(req)) {
    res.status(401).send('Unauthorized')
    return
  }
  // The rest of your logic here
}
```

#### Python

This example shows how to validate the webhook in a Flask app.

```python expandable theme={null}
from flask import Flask, request
from hashlib import sha256
import hmac

app = Flask(__name__)

# Use the PLANETSCALE_WEBHOOK_SECRET environment variable to set the secret token
SECRET_TOKEN = os.environ.get('PLANETSCALE_WEBHOOK_SECRET', 'default_secret_token')

@app.route('/webhook', methods=['POST'])
def webhook():
    payload_body = request.data
    signature_header = request.headers.get('x-planetscale-signature')

    try:
        verify_signature(payload_body, SECRET_TOKEN, signature_header)
        # The signature is valid, you can process the payload here
        return "Signature is valid."
    except Exception as e:
        # Handle the verification failure here
        return str(e), 403

def verify_signature(payload_body, secret_token, signature_header):
    if not signature_header:
        raise Exception("x-planetscale-signature header is missing!")

    hash_object = hmac.new(secret_token.encode('utf-8'), msg=payload_body, digestmod=sha256)
    expected_signature = hash_object.hexdigest()

    if not hmac.compare_digest(expected_signature, signature_header):
        raise Exception("Request signatures didn't match!")

if __name__ == '__main__':
    app.run(debug=True)
```

#### Ruby on Rails

```ruby theme={null}
SECRET = Rails.application.credentials.planetscale.fetch(:webhook_secret)

# Private method in your controller
def verify_signature
  body = request.body.read
  signature = request.headers["X-PlanetScale-Signature"]

  calculated_signature = OpenSSL::HMAC.hexdigest(OpenSSL::Digest.new("sha256"), SECRET, body)

  unless ActiveSupport::SecurityUtils.secure_compare(signature, calculated_signature)
    render(json: { message: "Unauthorized" }, status: :unauthorized)
  end
end
```

You can then call `verify_signature` on each request to validate the webhook.

```ruby theme={null}
before_action :verify_signature, only: [:create]
```

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
