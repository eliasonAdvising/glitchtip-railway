# GlitchTip on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/template/TEMPLATE_ID?referralCode=eliasonAdvising)

One-click deployment of [GlitchTip](https://glitchtip.com) — the open-source error tracking platform (Sentry-compatible) — on [Railway](https://railway.com).

## Services

| Service | Image | Purpose |
|---------|-------|---------|
| **Postgres** | `postgres:16` | Primary database |
| **Valkey** | `bitnami/valkey:latest` | Redis-compatible cache & broker |
| **GlitchTip** | `glitchtip/glitchtip:latest` | Web UI & API (port 8000) |
| **Worker** | `glitchtip/glitchtip:latest` | Celery task worker with beat scheduler |

## Quick Start

1. Click **Deploy on Railway** above
2. Wait for all four services to become healthy (~2-3 minutes)
3. Open the GlitchTip public URL
4. Register your first account (this becomes the admin)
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

## Environment Variables

### GlitchTip (Web)

| Variable | Default | Description |
|----------|---------|-------------|
| `SECRET_KEY` | Auto-generated | Django secret key |
| `DATABASE_URL` | Auto-wired | PostgreSQL connection string |
| `VALKEY_URL` | Auto-wired | Valkey/Redis connection string |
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
