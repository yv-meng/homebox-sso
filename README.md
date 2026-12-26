# HomeBox Inventory Hub (homebox-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for HomeBox.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/status` probes the configured upstream HomeBox
  `/api/v1/status` endpoint (default `http://127.0.0.1:7745`).
- **Webhook bridge**: `POST /v2/proxy/homebox-sso/api/webhook` normalizes HomeBox event payloads
  (`type`/`action` or `event` strings; `item`/`location`/`label`/`maintenance`/`user`/`data` blocks):
  - items: `item-created`/`item-updated` (low), `item-deleted`/`item-event` (medium), `item-error` (high)
  - locations / labels: `location-created`/`location-updated`/`label-created`/`label-updated` (low),
    `location-deleted`/`label-deleted` (medium)
  - maintenance: `maintenance-created`/`maintenance-updated`/`maintenance-completed` (low), `maintenance-deleted` (medium), `maintenance-error` (high)
  - attachments / users / groups / auth: `attachment-created`, `user-*`, `group-*`, `login-failed` (high), `login-success` (low)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=homebox-sso --name="HomeBox Inventory Hub" \
  --adapter=homebox --upstream=http://127.0.0.1:7745 \
  --repo=https://github.com/yv-meng/homebox-sso --version=1.0.0
python3 test_deb_local.py homebox-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/homebox-sso.sock` | TOS platform proxy |
| `/usr/local/homebox-sso/data`, `logs` | config + audit logs |
| system user/group `homebox-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
