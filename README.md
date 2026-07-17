# OCI Limit Notifier

Small Go CLI that proactively checks selected OCI service limits, sends an OCI Email Delivery notification when thresholds are exceeded, writes an audit log, and refreshes a clean local dashboard.

## Distribution Package

Do not distribute a local `config.yaml` that contains real OCIDs, regions, sender addresses, or recipient addresses. Package `config.example.yaml` as the starter config and let each user fill in their own values.

Build and package for Ubuntu/Linux AMD64:


Users install from the package:

```bash
tar -xzf oci-limit-checker-linux-amd64.tar.gz
cd oci-limit-checker-linux-amd64
vi config.yaml
sudo bash scripts/install-ubuntu.sh
```

The installer deploys to:

- `/opt/oci-limit-checker/bin/oci-limit-checker`
- `/opt/oci-limit-checker/config/config.yaml`
- `/opt/oci-limit-checker/dashboard/`
- `/opt/oci-limit-checker/scripts/oci-limit-checker-watchdog.sh`
- `/etc/cron.d/oci-limit-checker`
- `/var/log/oci-limit-checker/`
- `/var/lib/oci-limit-checker/`

During install, the deployed config is adjusted so audit logs go to `/var/log/oci-limit-checker`, request tracking and email state go to `/var/lib/oci-limit-checker`, and dashboard JSON goes to `/opt/oci-limit-checker/dashboard`.

The cron job runs the watchdog every 5 minutes. If the binary is not running, the watchdog waits 60 minutes, checks again, and starts the monitor in background mode. A lock file prevents overlapping watchdog runs while it is waiting.


## Configure config.yaml

Update the compartment OCID, regions, verified sender, sender compartment, recipients, and service limits:


For OCI Email Delivery with instance principal auth, keep these settings in `config.yaml`:

```yaml
email:
  enabled: true
  send_daily_status: false
  region: "your-email-region"
  sender_compartment_ocid: "ocid1.compartment.oc1..your_sender_compartment"
  from: "approved-sender@example.com"
```

`email.from` must be an approved sender in OCI Email Delivery. `OCI_EMAIL_REGION`, `OCI_EMAIL_COMPARTMENT_ID`, and `OCI_EMAIL_FROM` are still supported as optional environment overrides, but they are not required when the values are in `config.yaml`.

Each `limits` entry uses the OCI Limits service name and limit name. The CLI calls `GetResourceAvailability`, which returns current used and available capacity when OCI supports that metric for the limit.

Add frequently used services to the `limits` list, for example Compute OCPU limits, VCN count, Block Volume storage, or Database storage. Each entry can have its own `threshold_percent`, `business_owner`, and `next_action`.

Use `regions` to check the same threshold list across multiple OCI regions:

```yaml
regions:
  - "your-primary-region"
  - "ap-tokyo-1"
```

Reports, email, audit entries, request tracking, and the dashboard display each threshold by region.

If a limit is availability-domain scoped, the tool uses the OCI Identity SDK to list availability domains and retries the limit check across all ADs automatically. You only need `availability_domain` in a limit entry when you want to force one specific AD.

## Run

Instance principal auth is the default. From a distribution package, users can run:

```bash
./oci-limit-checker -dry-run
./oci-limit-checker
```

## Proactive Monitoring

Run once from a distribution package:

```bash
./oci-limit-checker
```

Or keep the binary running with its own loop:

```bash
./oci-limit-checker -watch
```


The default interval comes from `interval` in `config.yaml`, for example:

```yaml
interval: "30m"
```

Override it at runtime:

```bash
go run ./cmd/oci-limit-checker -config config.yaml -auth instance-principal -watch -interval 10m
```

Run the monitor in the background:

```bash
./oci-limit-checker -background
```

Stop it with:

```bash
kill "$(cat oci-limit-checker.pid)"
```


Watch logs:

```bash
sudo tail -f /var/log/oci-limit-checker/watchdog.log
sudo tail -f /var/log/oci-limit-checker/oci-limit-checker.log
```

Overwrite the installed config during a redeploy:

```bash
sudo ./scripts/install-ubuntu.sh --force-config
```

Every check compares usage to the configured threshold. By default, email is sent only when one or more limits exceed threshold.

Email notifications are sent when at least one service is `ACTION REQUIRED`. The email uses the same plain-text report line format as console output, includes breached services with their configured next action, and includes OK services for context. Plain-text email cannot reliably render red/green status colors without HTML.

To send one daily status email even when no service is `ACTION REQUIRED`, enable:

```yaml
email:
  enabled: true
  send_daily_status: true
```

The same `email_frequency` throttle still applies, so `send_daily_status: true` with `email_frequency: "24h"` sends at most once per day.

Email send frequency is controlled in `config.yaml`:

```yaml
email_frequency: "24h"
email_state_path: "email-state.json"
```

The last sent timestamp, frequency, and next allowed send time are stored in `email-state.json` using SGT (`+08:00`) timestamps. Delete that file only if you intentionally want to allow another email before the configured frequency window expires.

Console output colors `ACTION REQUIRED` in red and `OK` in green when writing to a terminal. Use `-color always` to force colors or `-color never` to disable them.

## Audit Log

The CLI appends JSONL audit events to `audit/limit-checker.jsonl` by default:

- one `limit_checked` event per service limit
- one `run_completed` event per run
- one `email_failed` event if notification submission fails

Use this file for operations review, troubleshooting, or forwarding into your central log platform.

## Dashboard

The minimal UI is in `dashboard/`.

It reads generated files from the same folder:

- `dashboard/data.json`: latest limit status and request tracker snapshot
- `dashboard/audit.json`: recent audit events copied from the JSONL audit log

Serve it from the same binary:

```bash
go run ./cmd/oci-limit-checker -serve
```

Then open `http://localhost:8080`.

The dashboard shows:

- current OCI limit usage synced from the latest check
- threshold status for each configured service
- locally raised limit increase request records
- latest usage status for each request
- recent audit events, including limit checks, run completion, and email failures

When a threshold is exceeded, the CLI creates or updates a local request record in `requests.json` with status `needs_limit_increase_request` or `limit_still_above_threshold`. This tracks the operational request workflow locally while OCI remains the source for current usage and capacity.

## IAM

The principal running the CLI needs permission to read limits in the tenancy or target compartment, and permission to submit email through OCI Email Delivery. The sender must be approved in Email Delivery.

## Limit Increase Next Action

The email tells the recipient to open the OCI Console, go to **Governance & Administration > Limits, Quotas and Usage**, select the affected service and limit, then use **Request service limit increase** with the current usage, requested value, region, and business justification.
