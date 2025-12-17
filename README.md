# Kixie → Rise CRM Webhook Deployment

**Your subdomain:** `kixie-webhook.abvcorpsystem.com`

---

## Why Docker?

✅ All dependencies included (Python, packages, etc.)  
✅ No SSH, supervisor, or virtual environments needed  
✅ Just 3 commands to deploy  

---

## Quick Deployment (3 Steps)

### Step 1: Upload Files

Upload the entire project folder to your VPS:
```
/home/kixie-webhook.abvcorpsystem.com/webhook/
```

Use CyberPanel File Manager or SFTP.

---

### Step 2: Install Docker (if not installed)

SSH into your server and run:

```bash
curl -fsSL https://get.docker.com | sh
```

---

### Step 3: Build & Run

```bash
cd /home/kixie-webhook.abvcorpsystem.com/webhook

# Build
docker build -t kixie-webhook .

# Run
docker run -d -p 8000:8000 --name kixie-webhook --restart always --env-file .env kixie-webhook
```

**Done!** ✅

---

## Configure Subdomain Proxy

In CyberPanel, point your subdomain to `localhost:8000`:

1. **Websites** → **List Websites** → Click `kixie-webhook.abvcorpsystem.com`
2. **vHost Conf** → Add:

```
extprocessor kixie {
  type                    proxy
  address                 127.0.0.1:8000
  maxConns                100
  initTimeout             60
  retryTimeout            0
  respBuffer              0
}

context / {
  type                    proxy
  handler                 kixie
  addDefaultCharset       off
}
```

3. **Save** → **Restart LiteSpeed**

---

## Update Kixie Webhook

**New URL:**
```
https://kixie-webhook.abvcorpsystem.com/webhook/kixie/call
```

---

## Useful Commands

| Action | Command |
|--------|---------|
| Check status | `docker ps` |
| View logs | `docker logs kixie-webhook` |
| Restart | `docker restart kixie-webhook` |
| Stop | `docker stop kixie-webhook` |

---

## .env File

Make sure your `.env` file contains:

```
RISE_API_TOKEN=your_token_here
RISE_BASE_URL=https://abvcorpsystem.com
DEFAULT_OWNER_EMAIL=eder09062016@gmail.com
DEFAULT_LEAD_STATUS_ID=1
MISSED_CALL_STATUS_ID=1
DEFAULT_LEAD_SOURCE_ID=1
DEFAULT_OWNER_ID=1
```

---

**That's it!** 🎉
