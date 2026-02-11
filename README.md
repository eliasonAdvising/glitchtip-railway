# GlitchTip on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/template/TEMPLATE_ID?referralCode=eliasonAdvising)

One-click deployment of [GlitchTip](https://glitchtip.com) — the open-source error tracking platform (Sentry-compatible) — on [Railway](https://railway.com).

## Services

| Service | Type | Purpose |
|---------|------|---------|
| **PostgreSQL** | Railway native database | Primary database (auto-managed) |
| **Redis** | Railway native database | Cache & Celery broker (auto-managed) |
| **GlitchTip** | Docker image (`glitchtip/glitchtip:latest`) | Web UI & API (port 8000) |
| **Worker** | Docker image (`glitchtip/glitchtip:latest`) | Celery task worker with beat scheduler |

## Quick Start

1. Click **Deploy on Railway** above
2. Wait for all four services to become healthy (see [First Deploy](#first-deploy) for timing expectations)
3. Open the GlitchTip public URL
4. Navigate to `/register` and create your first account (this becomes the admin)
5. Create an organization and project, then grab your DSN

## Post-Deploy Configuration

### Email

The template defaults to `consolemail://` (logs emails to stdout). For production, set `EMAIL_URL` on the **GlitchTip** service:

```
# SMTP example
EMAIL_URL=smtp+tls://user:password@smtp.example.com:587

# Mailgun
EMAIL_URL=smtp://postmaster@mg.example.com:password@smtp.mailgun.org:587
```

Update `DEFAULT_FROM_EMAIL` to match your sending domain.

### User Registration

Registration is open by default. To lock it down after creating your account:

- Set `ENABLE_USER_REGISTRATION=false` on the **GlitchTip** service

### Event Retention

Default retention is **90 days**. Adjust via `GLITCHTIP_MAX_EVENT_LIFE_DAYS` on the **GlitchTip** service.

> **Tip:** Lower values (e.g. `30`) significantly speed up the first deploy since GlitchTip creates one database partition per day of retention. See [First Deploy](#first-deploy).

## Environment Variables

### GlitchTip (Web)

| Variable | Default | Description |
|----------|---------|-------------|
| `SECRET_KEY` | Auto-generated | Django secret key |
| `DATABASE_URL` | Auto-wired | PostgreSQL connection string |
| `REDIS_URL` | Auto-wired | Redis connection string |
| `GLITCHTIP_DOMAIN` | Auto-wired | Public URL for the web service |
| `DEFAULT_FROM_EMAIL` | `glitchtip@example.com` | Sender address for notifications |
| `EMAIL_URL` | `consolemail://` | Email backend DSN |
| `PORT` | `8000` | HTTP listen port |
| `ENABLE_USER_REGISTRATION` | `true` | Allow new signups |
| `ENABLE_ORGANIZATION_CREATION` | `true` | Allow new orgs |
| `GLITCHTIP_MAX_EVENT_LIFE_DAYS` | `90` | Event retention period |

### Worker

| Variable | Default | Description |
|----------|---------|-------------|
| `CELERY_WORKER_AUTOSCALE` | `1,3` | Min,max concurrent workers |
| `CELERY_WORKER_MAX_TASKS_PER_CHILD` | `10000` | Tasks before worker recycle |

All other worker variables are referenced from the GlitchTip web service.

## First Deploy

The initial deployment takes longer than subsequent ones due to database setup:

1. **PostgreSQL & Redis** start immediately (Railway native services, ~30 seconds)
2. **GlitchTip pre-deploy** runs Django migrations and creates partitioned tables. GlitchTip uses daily table partitions for events, and creates one partition per day of retention. With the default `GLITCHTIP_MAX_EVENT_LIFE_DAYS=90`, this means ~270+ `CREATE TABLE` operations across multiple event tables
3. **Expected first-deploy time:** 15-30 minutes depending on the Postgres instance size. Subsequent deploys take ~1-2 minutes since partitions already exist

**How to monitor progress:**
- The GlitchTip deploy logs will show migration steps, then partition maintenance messages
- Railway network flow logs will show active Postgres traffic even when log output pauses — this confirms the migration is still running, not stuck
- The deploy status will show `DEPLOYING` until migrations complete and the healthcheck passes

**To speed up the first deploy**, set `GLITCHTIP_MAX_EVENT_LIFE_DAYS=30` before deploying. You can increase it later — GlitchTip creates new partitions lazily as needed.

## Troubleshooting

### "Registration is currently unavailable"
This means GlitchTip can't connect to the database. Check that the PostgreSQL service is running and healthy. A common cause is the Postgres service being in a crash loop (see below).

### `PoolTimeout: couldn't get a connection after 30.00 sec`
GlitchTip's database connection pool can't reach Postgres. Verify:
- The Postgres service is deployed and running (not in a restart loop)
- `DATABASE_URL` on the GlitchTip service points to the correct internal hostname

### PostgreSQL version mismatch
If you see `database files are incompatible with server` in Postgres logs, the data volume was initialized by a different PostgreSQL major version. Since Railway's native Postgres manages its own image version, this can happen if you delete and re-add the service while keeping the old volume. Fix: delete the volume from Postgres service settings and redeploy to reinitialize.

### Deploy stuck on partition maintenance
If the pre-deploy command runs for 15+ minutes with no new log output but Railway network flows show active Postgres traffic, the migration is still working. This is normal for the first deploy with high retention values. See [First Deploy](#first-deploy).

## Sending Errors to GlitchTip

Install the Sentry SDK for your language and point it at your GlitchTip DSN:

```python
import sentry_sdk

sentry_sdk.init(
    dsn="https://your-key@your-glitchtip-url.railway.app/1",
)

# Test it
sentry_sdk.capture_message("Hello from GlitchTip!")
```

GlitchTip is fully compatible with Sentry SDKs — use the [Sentry SDK docs](https://docs.sentry.io/platforms/) for your platform.

## Links

- [GlitchTip Documentation](https://glitchtip.com/documentation)
- [GlitchTip GitHub](https://gitlab.com/glitchtip/glitchtip-backend)
- [Railway Documentation](https://docs.railway.com)

## License

[MIT](LICENSE)
