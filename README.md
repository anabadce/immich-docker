# Immich + CloudFront + Nginx
Example implementation of an Immich server running at home

Exposed to the Internet via CloudFront and Nginx: [anabadce/cdn-gateway](https://github.com/anabadce/cdn-gateway/)

Based on the [official Immich docker-compose](https://github.com/immich-app/immich/blob/main/docker/docker-compose.yml), adjusted to use CloudFront + Nginx as the public-facing gateway.

```
Users  ➡️  CloudFront  ➡️  Nginx  ➡️  Immich
```

Example flow:
- Users browse `https://photos.example.com` → resolves to CloudFront
- CloudFront forwards traffic to your home server at `https://home.example.com`

## Usage

### 1. Deploy and configure the Gateway
Follow instructions here: [anabadce/cdn-gateway](https://github.com/anabadce/cdn-gateway/)

### 2. Create and configure `.env`
Copy `.env-template` to `.env`. You must set at minimum:
- `TZ` — your timezone
- `DB_PASSWORD` — a secure database password

### 3. Start the stack
```bash
docker compose up -d --build
```

You can now access Immich locally:
- Via Nginx: `https://localhost`
- Direct: `http://localhost:2283`

## Notes

**cdn-gateway**
- Free within limits — see [CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/)
- Injects headers with client info (e.g. country) used for access control
- AWS WAF is recommended for additional security but could costs extra
- Handles HTTP (port 80) and HTTPS (port 443)
- Rejects any traffic not originating from your CloudFront distribution
- Can restrict access by country (recommended)

**Immich (this repo)**
- Runs inside the Docker private network on HTTP port 2283

**Cloudflare** is a free alternative to CloudFront, but it breaks file uploads larger than 100 MB — not ideal for a photo library.

## Manual update
```bash
docker compose pull
docker compose down
docker compose up -d --build
```
## TODO
- Automate Immich update process
  - PostgreSQL and Redis image versions are currently pinned
