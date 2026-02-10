# 🚀 n8n Self-Hosted on Render.com

Self-host [n8n](https://n8n.io/) workflow automation on [Render.com](https://render.com/) using their Infrastructure-as-Code Blueprint system.

## 📋 What This Sets Up

| Resource | Type | Cost (approx.) |
|----------|------|-----------------|
| **n8n** | Web Service (Docker image) | $7/mo (Starter) or $25/mo (Standard) |
| **PostgreSQL** | Render Managed Postgres | $7/mo (Basic 256MB) |
| **Persistent Disk** | 1 GB SSD | $0.25/mo |
| | **Total** | **~$14.25/mo minimum** |

> 💡 Render has a free PostgreSQL tier, but it expires after 90 days. The Basic plan ($7/mo) is recommended for production.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│                  Render.com                      │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │         n8n Web Service                   │   │
│  │    (docker.n8n.io/n8nio/n8n:latest)      │   │
│  │                                           │   │
│  │  Port: 10000 (Render default)            │   │
│  │  Disk: /home/node/.n8n (1 GB)            │   │
│  │  ─ Encryption keys                       │   │
│  │  ─ Instance config                       │   │
│  └───────────────┬──────────────────────────┘   │
│                  │ Private Network               │
│  ┌───────────────▼──────────────────────────┐   │
│  │       PostgreSQL Database                 │   │
│  │    (Render Managed, v16)                  │   │
│  │                                           │   │
│  │  ─ Workflows                             │   │
│  │  ─ Credentials (encrypted)               │   │
│  │  ─ Execution history                     │   │
│  │  ─ User accounts                         │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
└─────────────────────────────────────────────────┘
```

---

## 🚀 Deployment Guide (Step-by-Step)

### Prerequisites

- A [Render.com account](https://dashboard.render.com/register) (free to create)
- A [GitHub](https://github.com/) or [GitLab](https://gitlab.com/) account
- A terminal with `openssl` or `git` installed

### Step 1: Generate Your Encryption Key

**⚠️ This is critical!** The encryption key protects all your stored credentials in n8n. If you lose it, you lose access to all saved credentials.

```bash
# Run this in your terminal and SAVE the output somewhere safe
openssl rand -hex 32
```

**Save this key securely** (password manager, secure notes, etc.). You'll need it during setup.

### Step 2: Push This Repo to GitHub/GitLab

```bash
# Navigate to this project
cd /path/to/this/project

# Initialize git (if not already)
git init

# Add all files
git add .

# Commit
git commit -m "Initial n8n Render deployment"

# Add your remote (replace with your repo URL)
git remote add origin https://github.com/YOUR_USERNAME/n8n-render.git

# Push
git push -u origin main
```

### Step 3: Create a Render Blueprint

1. Go to [**Render Dashboard → Blueprints**](https://dashboard.render.com/blueprints)
2. Click **"New Blueprint Instance"**
3. Connect your GitHub/GitLab account if you haven't already
4. Select the repository you just pushed
5. Render will auto-detect the `render.yaml` file

### Step 4: Fill In the Prompted Values

Render will prompt you for values marked with `sync: false`:

| Variable | What to Enter |
|----------|---------------|
| `N8N_ENCRYPTION_KEY` | The key you generated in Step 1 |
| `N8N_HOST` | Leave blank for now (you'll update after first deploy) |
| `WEBHOOK_URL` | Leave blank for now (you'll update after first deploy) |

### Step 5: Deploy

Click **"Apply"** — Render will:
1. Create the PostgreSQL database
2. Pull the n8n Docker image
3. Create the persistent disk
4. Start the n8n web service
5. Wire everything together

**This takes 3-5 minutes.**

### Step 6: Update Your Host URL

After deployment completes:

1. Go to your n8n service in the Render Dashboard
2. Copy the URL (e.g., `https://n8n-xxxx.onrender.com`)
3. Go to **Environment** tab
4. Update these variables:
   - `N8N_HOST` → `n8n-xxxx.onrender.com` (without https://)
   - `WEBHOOK_URL` → `https://n8n-xxxx.onrender.com`
5. Click **"Save Changes"** — this triggers a redeploy

### Step 7: Set Up Your n8n Account

1. Visit your n8n URL: `https://n8n-xxxx.onrender.com`
2. Create your owner account (first user becomes admin)
3. Start building workflows! 🎉

---

## ⚙️ Configuration

### Changing the Timezone

Edit `render.yaml` and update both timezone variables:

```yaml
- key: GENERIC_TIMEZONE
  value: America/New_York  # Your timezone

- key: TZ
  value: America/New_York  # Must match GENERIC_TIMEZONE
```

Find your timezone: [List of tz database time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)

### Upgrading the Plan

For production workloads, upgrade from `starter` to `standard` in `render.yaml`:

```yaml
plan: standard  # $25/mo - 2 GB RAM, 1 CPU
```

Or upgrade directly from the Render Dashboard.

### Custom Domain

1. Go to your n8n service in the Render Dashboard
2. Click **Settings** → **Custom Domains**
3. Add your domain and configure DNS as instructed
4. Update `N8N_HOST` and `WEBHOOK_URL` to use your custom domain

---

## 🔄 Updating n8n

The `render.yaml` uses `n8n:latest`. To update:

1. Go to your n8n service in the Render Dashboard
2. Click **Manual Deploy** → **Deploy latest reference**

Or pin to a specific version for stability:
```yaml
image:
  url: docker.n8n.io/n8nio/n8n:1.70.0  # Pin to specific version
```

---

## 🧪 Local Development

Test your setup locally before deploying:

```bash
# Start n8n + PostgreSQL locally
docker compose up -d

# Access n8n at http://localhost:5678

# View logs
docker compose logs -f n8n

# Stop
docker compose down

# Stop and remove all data
docker compose down -v
```

---

## 🔧 Troubleshooting

### n8n won't start / crashes on boot

- **Check logs**: Render Dashboard → your n8n service → **Logs**
- **Port mismatch**: Ensure `N8N_PORT=10000` (Render's default expected port for web services). If your service uses a different port, update accordingly.
- **Memory issues**: The `starter` plan has 512 MB. Large workflows may need `standard` (2 GB).

### "Bad encryption key" error

This means the encryption key changed. Your stored credentials are encrypted with the original key.
- Restore the original `N8N_ENCRYPTION_KEY` value
- The encryption key is also stored on the persistent disk at `/home/node/.n8n`

### Database connection errors

- Ensure the database and web service are in the **same region**
- Check the database is running in the Render Dashboard
- Render wires internal connection details automatically via the Blueprint

### Webhooks not working

- Ensure `WEBHOOK_URL` is set to your full URL including `https://`
- Ensure `N8N_HOST` is set (without the protocol)
- Check that your Render service is not sleeping (free tier services spin down)

### Service sleeping / cold starts

- Free and Starter plans may have cold start delays
- For production, use `standard` plan or higher
- Render's paid plans keep services running 24/7

---

## 📁 File Structure

```
.
├── render.yaml          # Render Blueprint - defines all infrastructure
├── docker-compose.yml   # Local development setup
├── .env.example         # Environment variables reference
├── .gitignore           # Git ignore rules
└── README.md            # This file
```

---

## 🔒 Security Notes

1. **Never commit secrets** to your repository
2. **Back up your encryption key** — losing it means losing access to all stored credentials
3. The persistent disk stores encryption keys at `/home/node/.n8n`
4. All Render disks are encrypted at rest
5. Render provides free TLS/SSL certificates for all web services
6. Database connections use Render's private network (not exposed to internet)

---

## 💰 Cost Breakdown

| Plan | Web Service | PostgreSQL | Disk | Total |
|------|-------------|------------|------|-------|
| **Minimum** | Starter ($7) | Basic 256MB ($7) | 1GB ($0.25) | **~$14/mo** |
| **Recommended** | Standard ($25) | Basic 256MB ($7) | 1GB ($0.25) | **~$32/mo** |
| **Production** | Pro ($85) | Pro ($50+) | 5GB ($1.25) | **~$136/mo** |

> Render also has a free tier for the web service and database, but both have limitations (auto-sleep, 90-day DB expiry).

---

## 📚 Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Self-Hosting Guide](https://docs.n8n.io/hosting/)
- [n8n Environment Variables](https://docs.n8n.io/hosting/configuration/environment-variables/)
- [Render Blueprint Reference](https://docs.render.com/blueprint-spec)
- [Render PostgreSQL Docs](https://docs.render.com/postgresql)
- [Render Persistent Disks](https://docs.render.com/disks)

---

## 📝 License

This deployment configuration is provided as-is. n8n is licensed under the [Sustainable Use License](https://docs.n8n.io/sustainable-use-license/).
