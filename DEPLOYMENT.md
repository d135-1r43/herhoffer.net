# Deployment

herhoffer.net runs as a service in Coolify. Coolify's Traefik proxy handles the domain, HTTPS and
the certificate. The service definition is kept in the private repo `d135-1r43/vms`.

## How a change goes live

1. Push to `master`. The workflow `.github/workflows/docker-build.yml` runs when the page, the
   assets, the Dockerfile, `nginx.conf` or the workflow itself changed.
2. It builds the image for amd64 and arm64 and pushes `ghcr.io/d135-1r43/herhoffer.net:latest`.
3. It calls Coolify, which pulls the new image and restarts the site.

A green run means Coolify accepted the deployment. Whether it finished is shown in Coolify.

The workflow can also be started by hand under **Actions**.

## Secrets

Set in the GitHub repo under **Settings > Secrets and variables > Actions**:

- `COOLIFY_WEBHOOK_URL`: deploy address of the service
- `COOLIFY_TOKEN`: Coolify API token with only the `deploy` permission

## Test the image locally

```bash
docker build -t herhoffer.net .
docker run --rm -p 8030:80 herhoffer.net
```

Then open http://localhost:8030.
