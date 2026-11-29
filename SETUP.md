# Homelab setup guide

This stack runs n8n, PostgreSQL, Ollama, MinIO-compatible object storage, AdGuard Home and Nginx Proxy Manager (NPM). All web apps are routed through NPM with Let's Encrypt HTTPS.

## Current state on this VM

Already completed:

- Docker Compose stack is running: `n8n`, `postgres`, `ollama`, `minio`, `adguardhome`, `nginx-proxy-manager`.
- DuckDNS updater is installed at `/home/azureuser/duckdns/duck.sh` and runs every 5 minutes via cron.
- NPM admin account created for `ajojoseeee@gmail.com`.
- One Let's Encrypt certificate covers all four public hostnames.
- Four NPM proxy hosts created with SSL forced.
- AdGuard Home initial setup completed.
- Ollama model `llama3.2:latest` downloaded.
- MinIO/Silo bucket `n8n-files` created with `random_anime_story.txt` uploaded.
- n8n owner account created for `ajojoseeee@gmail.com`.
- Ollama, S3 and Gmail credential placeholders created in n8n.
- All three workflows imported into n8n (inactive by default).
- `My workflow` and `My workflow 2` were run manually and both finished successfully.

Remaining external action:

- Azure NSG currently allows inbound `80`, `443` and `81` (verified). Inbound TCP `3000` is still blocked, so the raw AdGuard admin URL on the VM IP times out. Use the HTTPS proxy URL for now, or add an NSG rule for TCP `3000` if you want the direct admin page reachable.

Local password files (outside the repo, mode `600`):

| Service | File |
| --- | --- |
| NPM admin | `/home/azureuser/.npm-admin-password` |
| n8n owner | `/home/azureuser/.n8n-owner-password` |
| AdGuard admin | `/home/azureuser/.adguard-admin-password` |

Keep these files. They are not in Git.

### Public URLs

Replace `<duckdns-domain>` with your DuckDNS domain. On this VM it is the value of `N8N_HOST` minus the `n8n.` prefix.

| Service | URL |
| --- | --- |
| n8n | `https://n8n.<duckdns-domain>` |
| MinIO console | `https://minio.<duckdns-domain>` |
| MinIO S3 API | `https://s3.<duckdns-domain>` |
| AdGuard Home | `https://adguard.<duckdns-domain>` |
| NPM admin | `http://<vm-public-ip>:81` |

Azure NSG must allow inbound TCP `80`, `443`, `81` and `3000`. Port `80` is also needed for Let's Encrypt renewal.

## Fresh VM setup

### 1. Install Docker

```bash
sudo apt update
sudo apt install -y ca-certificates curl git jq openssl
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker "$USER"
newgrp docker
```

Verify:

```bash
docker --version
docker compose version
```

### 2. Clone the repo and create `.env`

```bash
cd ~
git clone https://github.com/AjoJosee/Homelab.git
cd Homelab
cp .env.example .env
chmod 600 .env
```

Edit `.env` and set:

- `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`
- `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`
- `N8N_HOST=n8n.<duckdns-domain>`
- `TZ`
- `N8N_ENCRYPTION_KEY`

Generate the n8n encryption key once and keep it safe:

```bash
openssl rand -hex 32
```

Losing `N8N_ENCRYPTION_KEY` makes saved n8n credentials unreadable.

### 3. Create data directories and Docker network

```bash
cd ~/Homelab
mkdir -p data/n8n data/postgres data/ollama data/minio \
         data/adguard/work data/adguard/conf data/npm data/letsencrypt
chmod -R 775 data
chgrp -R docker data
docker network create proxy 2>/dev/null || true
```

### 4. DuckDNS updater

Create `/home/azureuser/duckdns/duck.sh`:

```bash
mkdir -p ~/duckdns
cat > ~/duckdns/duck.sh <<'EOF'
#!/usr/bin/env bash
echo url="https://www.duckdns.org/update?domains=<base-domain>&token=<token>&ip=" | \
  curl -k -o ~/duckdns/duck.log -K -
EOF
chmod 700 ~/duckdns/duck.sh
~/duckdns/duck.sh
cat ~/duckdns/duck.log
```

Install the cron job:

```bash
(crontab -l 2>/dev/null; echo "*/5 * * * * /home/azureuser/duckdns/duck.sh >/dev/null 2>&1") | crontab -
```

`OK` in `duck.log` means the DNS update worked.

### 5. Start the stack

```bash
cd ~/Homelab
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
```

Note: the official `minio/minio:latest` image was removed upstream. This repo uses `pgsty/silo:latest`, a drop-in MinIO-compatible fork with the same API, data format and `MINIO_*` environment variables.

### 6. Prepare Ollama and MinIO

```bash
docker exec ollama ollama pull llama3.2
```

Create the bucket and sample file used by `workflows/workflow2.json`:

```bash
cd ~/Homelab
set -a && . ./.env && set +a
docker exec -e "MC_HOST_local=http://${MINIO_ROOT_USER}:${MINIO_ROOT_PASSWORD}@127.0.0.1:9000" \
  minio mcli mb local/n8n-files
printf 'A tiny anime story: Haru found a cat on the train and named it Mochi. They spent the afternoon sharing a bun and watching the rain blur the city lights.\n' \
  | docker exec -i minio sh -c 'cat > /tmp/random_anime_story.txt'
docker exec -e "MC_HOST_local=http://${MINIO_ROOT_USER}:${MINIO_ROOT_PASSWORD}@127.0.0.1:9000" \
  minio mcli cp /tmp/random_anime_story.txt local/n8n-files/random_anime_story.txt
```

### 7. Nginx Proxy Manager

Open `http://<vm-public-ip>:81`.

On first run, create the admin account using `ajojoseeee@gmail.com` and a strong password. Store the password outside the repo, for example:

```bash
openssl rand -base64 24 | tr -d '/+=' > ~/.npm-admin-password
chmod 600 ~/.npm-admin-password
```

Add one Let's Encrypt certificate covering all hostnames:

- `n8n.<duckdns-domain>`
- `minio.<duckdns-domain>`
- `s3.<duckdns-domain>`
- `adguard.<duckdns-domain>`

Use HTTP challenge, agree to the terms, and supply `ajojoseeee@gmail.com` for expiry notices.

Then add these proxy hosts:

| Domain | Forward host | Port | Websockets |
| --- | --- | ---: | --- |
| `n8n.<duckdns-domain>` | `n8n` | 5678 | on |
| `minio.<duckdns-domain>` | `minio` | 9001 | off |
| `s3.<duckdns-domain>` | `minio` | 9000 | off |
| `adguard.<duckdns-domain>` | `adguardhome` | 3000 | on |

For each: scheme `http`, SSL tab → the certificate above, `Force SSL` on, HTTP/2 on.

### 8. AdGuard Home

Open `https://adguard.<duckdns-domain>` and complete the setup wizard:

- admin user: `admin`
- password: generate and store it, e.g. `~/.adguard-admin-password`
- web interface: all interfaces, port `3000`
- DNS: all interfaces, port `53` inside the container

If you want client devices to use AdGuard as their DNS server, publish UDP/TCP `53` in `compose.yml` and point devices at the VM IP. That is not required for the web dashboard.

### 9. n8n

Open `https://n8n.<duckdns-domain>` and create the owner account:

- email: `ajojoseeee@gmail.com`
- first name: `Ajo`
- last name: `Jose`
- password: generate and store it, e.g. `~/.n8n-owner-password`

Then create these credentials:

**Ollama**
- Base URL: `http://ollama:11434`
- API key: blank

**S3**
- Endpoint: `http://minio:9000`
- Region: `us-east-1`
- Access Key ID: `MINIO_ROOT_USER` from `.env`
- Secret Access Key: `MINIO_ROOT_PASSWORD` from `.env`
- Force Path Style: on

**Gmail OAuth2**
- Callback URL to paste in Google Cloud: `https://n8n.<duckdns-domain>/rest/oauth2-credential/callback`
- Client ID and secret come from your own Google Cloud OAuth client.
- Enable the Gmail API and add the callback URL to the OAuth client's authorized redirect URIs.
- Add your Gmail address as a test user if the consent screen is in testing mode.
- Click **Connect** in n8n and finish Google's consent flow.

Import the workflows from `workflows/` in the n8n UI, then select the matching credentials on each node. Keep them inactive until Gmail OAuth is connected.

## Verification

```bash
cd ~/Homelab
docker compose ps
docker compose logs --tail=100

docker exec n8n wget -qO- http://127.0.0.1:5678/healthz
docker exec minio sh -c 'curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:9000/minio/health/live'
docker exec ollama ollama list
```

Expected: all containers up, n8n `{"status":"ok"}`, MinIO `200`, Ollama lists `llama3.2:latest`.

Public HTTPS check:

```bash
for host in n8n minio s3 adguard; do
  curl -sS -o /dev/null -w "$host %{http_code} TLS=%{ssl_verify_result}\n" \
    "https://$host.<duckdns-domain>/"
done
```

`TLS=0` means the certificate verified successfully. `s3` returning `403` is normal for anonymous S3 API access.

## Day-to-day commands

```bash
cd ~/Homelab
docker compose up -d          # start / apply changes
docker compose down           # stop, keep data
docker compose restart n8n    # restart one service
docker compose logs -f n8n    # follow logs
docker compose pull           # update images, then up -d
```

Back up the repo's `.env`, the `data/` directory and the three local password files. Those contain all state and secrets.
