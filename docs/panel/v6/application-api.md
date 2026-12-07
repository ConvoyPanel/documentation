# Application API

Billing systems and scripts manage Convoy through its Application API. Anything an administrator can do in the panel,
an application token can do too.

## Reading the Reference

Every panel serves its own API reference, generated from its code, so it always matches the version you run:

| API             | For                                               | Reference on your panel |
|-----------------|---------------------------------------------------|-------------------------|
| Application API | Billing systems, provisioning, automation         | `/api/docs`             |
| Client API      | One user's own servers, such as a customer's CLI  | `/api/docs/client`      |

Any signed-in account can read them. To publish them without signing in, set `API_DOCS_PUBLIC=true` in
`/opt/convoy/.env` and run `convoy up`.

## Creating a Token

Create application tokens under **Admin → API tokens**. To create one without a browser, for example from a provisioning
script:

```bash
convoy artisan tokens:create --name=billing --plain
```

`--plain` prints only the token. Add `--ability servers:write` to limit it to some resources, `--allow 203.0.113.0/24`
to limit where it can be used from, and `--expires "+90 days"` to make it expire.

Send the token as a bearer token:

```bash
curl https://panel.example.com/api/application/servers \
  -H "Authorization: Bearer $CONVOY_TOKEN" \
  -H "Accept: application/json"
```

## Limits and Retries

- Each token can make 240 requests a minute. A token limited to IP addresses has no limit.
- Send an `Idempotency-Key` header with a write, such as your order ID. If the response gets lost and you send the same
  request again, the panel returns the first response instead of doing the work twice.
- Errors look like `{ "message": "…", "code": "…" }`, and `code` doesn't change between releases.

## Hearing About Changes

Instead of polling, have the panel POST events to your system with a webhook. Add one under **Admin → Webhooks**. A
webhook can follow anything the audit log records, plus finished and failed installs, migrations, and backups. Each
delivery is signed with the webhook's secret.
