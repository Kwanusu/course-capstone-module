---
title: Domain, DNS, NGINX and HTTPS
---

# Domain, DNS, NGINX and HTTPS

This is the lesson where your project goes live. You'll point a domain name at your server, configure NGINX for production, get a free HTTPS certificate from Let's Encrypt, and run the stack on the server.

```
                    DNS: example.com ──▶ <server IP>
                                │
Browser ── https://example.com ─┴▶ NGINX (443) ──┬─▶ React files        /
                                                 └─▶ Django (backend)   /api/  /admin/  /static/
```

## 1. How a browser finds your server

| Piece | What it does |
|---|---|
| **Domain name** | A name you rent (yearly) from a registrar, such as `example.com` |
| **DNS** | The system that turns the name into an IP address |
| **A record** | A DNS entry that says "this name points to this IPv4 address" |
| **TTL** | How long (seconds) others may cache the answer, so changes take time to spread |
| **TLS certificate** | Proof that the server really is `example.com`, and the key to encrypt traffic. This is the "S" in HTTPS |
| **Let's Encrypt** | A free certificate authority. Certificates last 90 days and renew automatically |

## 2. Domain and DNS

1. **Register a domain** with a registrar of your choice (a budget you agreed before week 1).
2. **Use Cloudflare for DNS.** Create a free account, add your domain ("Onboard a domain", free plan), and Cloudflare shows you two **nameservers**.
3. **At the registrar, switch the domain's nameservers** to those two. Many registrars need you to choose "custom DNS" and to confirm with a save or tick button, which people often forget. Activation takes from minutes to a few hours, and Cloudflare emails you.
4. **Add two A records** in Cloudflare's DNS page:

| Type | Name | Content | Proxy |
|---|---|---|---|
| A | `@` | `<YOUR_SERVER_IP>` | **DNS only** (grey cloud) |
| A | `www` | `<YOUR_SERVER_IP>` | **DNS only** (grey cloud) |

**Keep the proxy off (grey cloud) for now.** Let's Encrypt must reach your own server directly on port 80 to prove you own the domain. With Cloudflare's proxy on, it intercepts that, and you can get confusing redirect loops. You can turn it on once certificates work (section 9).

Check that it worked, from your laptop:

```bash
dig +short example.com          # should print your server's IP
dig +short www.example.com      # the same
```

(On Windows without `dig`: `nslookup example.com`.) If it shows the wrong IP or nothing, wait and check again, and check you saved the nameserver change at the registrar. **Don't continue until DNS is right**, because the certificate step needs it.

## 3. The production NGINX config

This replaces the dev config from lesson 3. It listens on 443 with TLS, serves your React build, and forwards the rest to Django.

```nginx
# frontend/nginx/prod.conf
upstream backend {
    server backend:8000;
}

# Do NOT add a `listen 80` server here. The nginx-certbot image already provides the
# HTTP to HTTPS redirect and the path Let's Encrypt needs. A second port-80 block
# of your own would shadow those and break certificate issuance.
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;

    server_name example.com www.example.com;

    # "myproject" below is read by the image as the certificate's name. Keep all
    # three paths using the same name. The domains come from server_name above.
    ssl_certificate         /etc/letsencrypt/live/myproject/fullchain.pem;
    ssl_certificate_key     /etc/letsencrypt/live/myproject/privkey.pem;
    ssl_trusted_certificate /etc/letsencrypt/live/myproject/chain.pem;
    ssl_dhparam             /etc/letsencrypt/dhparams/dhparam.pem;

    root /usr/share/nginx/html;
    index index.html;
    client_max_body_size 10M;          # match your upload limit

    gzip on;
    gzip_types text/css application/javascript application/json image/svg+xml;

    proxy_set_header Host              $http_host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_connect_timeout 10s;
    proxy_read_timeout    60s;

    location /api/    { proxy_pass http://backend; }
    location /admin/  { proxy_pass http://backend; }
    location /static/ { proxy_pass http://backend; }

    # Hashed build files: cache for a year
    location /assets/ {
        try_files $uri =404;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    # index.html must never be cached for long, or users keep an old app
    location = /index.html {
        add_header Cache-Control "no-cache";
    }

    # The React app, with the SPA fallback
    location / {
        try_files $uri /index.html;
    }
}
```

Replace `example.com` with your domain. It differs from the dev version in four ways: it speaks HTTPS, there is no `/media/` route (files come from object storage), `index.html` is not cached (so a new deploy reaches users immediately), and text responses are compressed.

**Why the certificate "just happens".** The `web-prod` image you built in lesson 2 (`jonasal/nginx-certbot`) reads the domains from `server_name` and the name from the certificate path, asks Let's Encrypt for a certificate on first start, and renews it automatically. You need to give it a contact email, and it keeps the certificates in the `letsencrypt` volume so they survive restarts. This is an open-source image, and its options can change, so keep its documentation on Docker Hub open as you go.

## 4. Settings for running behind NGINX

Django sees every request coming from NGINX over HTTP. Tell it to trust what NGINX says about the original request:

```python
# settings.py
ALLOWED_HOSTS = os.environ.get("DJANGO_ALLOWED_HOSTS", "").split(",")
CSRF_TRUSTED_ORIGINS = [
    o for o in os.environ.get("DJANGO_CSRF_TRUSTED_ORIGINS", "").split(",") if o
]

if not DEBUG:
    # NGINX terminates HTTPS. Believe its X-Forwarded-Proto header.
    SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
    SESSION_COOKIE_SECURE = True
    CSRF_COOKIE_SECURE = True
    # Do NOT set SECURE_SSL_REDIRECT. NGINX already redirects, and doing it
    # twice causes redirect loops (and breaks the container's own health check).
```

Without `SECURE_PROXY_SSL_HEADER`, Django thinks requests are plain HTTP, and your **admin login fails with a CSRF error** even though the site loads fine. That's a classic production-only bug.

## 5. The production `.env`

Create it **on the server**, by hand, never in git. This is where "separate settings for development and production" lives:

```bash
cd ~/app
nano .env
chmod 600 .env
```

```bash
# --- Selects the production stack: plain `docker compose` now means "production"
COMPOSE_FILE=compose.yaml:compose.prod.yaml

# --- Django
DJANGO_SECRET_KEY=<a long random string>
DJANGO_DEBUG=0
DJANGO_ALLOWED_HOSTS=example.com,www.example.com,localhost
DJANGO_CSRF_TRUSTED_ORIGINS=https://example.com,https://www.example.com

# --- Database (the container)
POSTGRES_DB=app
POSTGRES_USER=app
POSTGRES_PASSWORD=<a long random password>

# --- HTTPS certificates
CERTBOT_EMAIL=you@example.com
CERTBOT_STAGING=1

# --- Files
FILE_STORAGE=s3
S3_BUCKET=myproject-prod-files
S3_REGION=auto
S3_ENDPOINT_URL=
S3_ACCESS_KEY_ID=<from lesson 4>
S3_SECRET_ACCESS_KEY=<from lesson 4>

# --- Backups (lesson 4)
BACKUP_BUCKET=myproject-backups
BACKUP_ACCESS_KEY_ID=<separate credentials>
BACKUP_SECRET_ACCESS_KEY=<separate credentials>

# --- Email
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
# plus your SMTP host, port, user and password settings
```

Generate secrets rather than inventing them: `python3 -c "import secrets; print(secrets.token_urlsafe(50))"`.

Notes:

- **`COMPOSE_FILE`** is what keeps the dev override file from loading on the server. Without it, plain `docker compose` would use `compose.override.yaml` and publish the dev ports. (On Linux the separator is `:`.)
- **`localhost` in `ALLOWED_HOSTS`** is for the container's own health check (lesson 3).
- **`CERTBOT_STAGING=1`** is deliberate, as the next section explains.
- Your email provider's settings depend on which one you use. Without real SMTP, your notification task will fail in production, and you'll see that in the worker's logs.

## 6. First deploy, with *staging* certificates

Let's Encrypt **rate-limits** real certificates. If your DNS or config is wrong and you keep retrying, you can be blocked for days. So you first request a **staging** certificate, which is an untrusted test one with generous limits, and only switch to a real one when everything works.

```bash
cd ~/app
docker compose up -d --build
docker compose ps
docker compose logs -f web         # watch the certificate request. Ctrl+C when it settles
```

In the `web` logs you should see the certificate being requested and nginx starting. Then test, ignoring the certificate warning, since staging certificates aren't trusted:

```bash
curl -kI https://example.com/                  # 200, serving index.html
curl -k  https://example.com/api/health/       # {"status":"ok",...}
curl -kI https://example.com/tickets/1         # 200, NOT 404 (SPA fallback)
curl -I  http://example.com/                   # 301 redirect to https
```

If that all works, switch to a real certificate. The staging certificate is stored in the `letsencrypt` volume and may be reused, so remove it so the image requests a fresh, real one:

```bash
# edit .env: CERTBOT_STAGING=0
docker compose down
docker volume ls | grep letsencrypt            # find the exact name (it starts with your folder name)
docker volume rm <that_volume_name>            # removes ONLY the certificates
docker compose up -d
docker compose logs -f web
```

The volume name depends on your folder name, so list it first and remove exactly that one. Do **not** use `down -v`, because that would also delete your database.

Now `curl -I https://example.com/` should succeed **without** `-k`.

### Create your admin user

```bash
docker compose exec backend python manage.py createsuperuser
```

## 7. Verify like a user and like an attacker

From your laptop:

```bash
curl -I http://example.com/                    # 301 to https
curl -I https://example.com/                   # 200, valid certificate
curl https://example.com/api/health/           # ok
curl -I https://example.com/tickets/1          # 200: SPA fallback works
nc -zv <SERVER_IP> 5432                        # refused: database not exposed
nc -zv <SERVER_IP> 6379                        # refused: Redis not exposed
nc -zv <SERVER_IP> 8000                        # refused: Gunicorn not exposed
```

In a browser:

- [ ] `https://example.com` shows a padlock, with a valid certificate
- [ ] Register, log in, and use **each of two roles**, with the whole workflow
- [ ] **Refresh on a deep link.** It still works
- [ ] `https://example.com/admin/` loads **with CSS** and you can log in
- [ ] Upload a file. Check that it **appears in your bucket** (lesson 4)
- [ ] Trigger your Celery task and read it in `docker compose logs worker`
- [ ] `http://www.example.com` also redirects, and works over HTTPS

## 8. Updating the deployed site

Until week 3 automates this, you deploy by hand:

```bash
cd ~/app
git pull
docker compose up -d --build
docker compose ps                # everything healthy?
docker compose logs --tail=50 backend
```

Only the containers whose images changed are recreated. This is also exactly the sequence your CI/CD pipeline will run for you.

## 9. Optional: turn on Cloudflare's proxy

Once HTTPS works directly, you can switch the two A records to **Proxied** (orange cloud). Cloudflare then sits in front, hides your server's IP, caches static files and absorbs some attacks.

**Set Cloudflare's SSL/TLS mode to *Full (strict)* first.**

| Mode | Cloudflare to your server | Verdict |
|---|---|---|
| Flexible | **Not encrypted** | Never. The padlock lies, and it causes redirect loops |
| Full | Encrypted, certificate not checked | Weak |
| **Full (strict)** | Encrypted **and** certificate validated | Use this. It works because you have a real Let's Encrypt certificate |

If something breaks after enabling the proxy, switch back to grey cloud, which takes effect in moments. Note it in your decision record if you use it, since it changes what your logs show as the client IP.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Certificate request fails | DNS not pointing at the server yet, port 80 blocked at either firewall, or the Cloudflare proxy is on |
| `ERR_TOO_MANY_REDIRECTS` | Cloudflare on *Flexible*, or `SECURE_SSL_REDIRECT` set in Django |
| Admin login gives a CSRF error | `SECURE_PROXY_SSL_HEADER` or `CSRF_TRUSTED_ORIGINS` missing, or NGINX not passing `X-Forwarded-Proto` |
| `400 Bad Request` on every page | The domain isn't in `ALLOWED_HOSTS`, or NGINX isn't passing `Host` |
| `502 Bad Gateway` | The backend is down or unhealthy. `docker compose logs backend` |
| React page loads but API calls fail | `/api/` isn't proxied, or the backend is unhealthy |
| Deep links give 404 | Missing `try_files $uri /index.html` in the `/` location |
| Real certificate never arrives, the staging one persists | The old certificate is still in the volume. Remove the `letsencrypt` volume (section 6) |
| Backend marked unhealthy | `localhost` missing from `ALLOWED_HOSTS` (the health check gets a 400), or a real outage |
| Uploads fail with `413` | `client_max_body_size` in NGINX is smaller than the file |
| Uploads fail with `AccessDenied` | The bucket policy or keys. See lesson 4 |
| The site works over `https` but `http` doesn't redirect | Port 80 is blocked in a firewall, or you added your own `listen 80` block |
| Changes to `.env` ignored | `docker compose up -d` to recreate containers. `restart` alone doesn't re-read it |

## Apply to your project

- [ ] Domain registered, DNS on Cloudflare with two A records (grey cloud), and `dig` returns your IP
- [ ] `frontend/nginx/prod.conf` written for your domain
- [ ] Django settings for running behind NGINX (`SECURE_PROXY_SSL_HEADER`, CSRF origins, secure cookies)
- [ ] The production `.env` created **on the server** and never committed, with `COMPOSE_FILE` set
- [ ] Deployed with staging certificates, tested, then switched to real ones
- [ ] Every check in section 7 passes, including the closed ports
- [ ] Admin user created. You've tried both roles on the live site

## Key Takeaways

- **DNS points the name at the IP.** Keep the Cloudflare proxy off until the certificate works.
- **Use staging certificates first.** Let's Encrypt rate limits punish repeated mistakes.
- **NGINX serves the React build,** proxies `/api/` and `/admin/`, and falls back to `index.html` for client-side routes.
- **Django must trust `X-Forwarded-Proto`.** Otherwise the admin and secure cookies break.
- **Never redirect to HTTPS in both NGINX and Django.** It loops.
- **Production secrets live in a `.env` created on the server,** and `COMPOSE_FILE` selects the production stack.
- **Test from outside:** the site, the redirect, and the ports that must be closed.

Next, the Milestone 2 challenge: your project live, and everything proven.
