# Azure Student VM & Supabase Setup Guide

> [!IMPORTANT]
> This repo is an archived v1 prototype. No cloud resources are provisioned automatically. Follow these notes only if you want to spin up a temporary demo environment.

## 1. Provision an Azure Student VM (CLI Notes)

Use `Standard_B2als_v2` (AMD, 2 vCPU / 4 GB RAM — often cheaper than `Standard_B2s`; check Azure for Students regional availability/pricing in your portal), `Standard_B2s`, or `Standard_B1ms` (1 vCPU, 2 GB RAM) with Ubuntu 24.04 LTS. Stop/deallocate the VM when idle to preserve credits, and keep **Ollama profiles disabled** on small VMs.

```bash
# Variables
RG_NAME="whatsapp-billing-rg"
LOCATION="centralindia"
VM_NAME="whatsapp-billing-v1-vm"
MY_IP="<YOUR_PUBLIC_IP>/32"

# 1. Resource Group
az group create --name "$RG_NAME" --location "$LOCATION"

# 2. Create VM (SSH key auth)
az vm create \
  --resource-group "$RG_NAME" \
  --name "$VM_NAME" \
  --image Ubuntu2404 \
  --size Standard_B2s \
  --admin-username azureuser \
  --generate-ssh-keys \
  --public-ip-sku Standard

# 3. Lock down NSG: allow SSH only from your IP; do NOT open 5678, 8085, 6333, or 11434
NSG_NAME="${VM_NAME}NSG"
az network nsg rule update \
  --resource-group "$RG_NAME" \
  --nsg-name "$NSG_NAME" \
  --name default-allow-ssh \
  --source-address-prefixes "$MY_IP"
```

Install Docker & Docker Compose plugin on the VM:
```bash
sudo apt-get update && sudo apt-get install -y docker.io docker-compose-v2
sudo usermod -aG docker azureuser
```

---

## 2. Ingress Options (No Hardcoded Tunnel Required)

Because `infra/docker-compose.yml` binds all ports to `127.0.0.1`, choose one of the following:

### Option A: SSH-Tunneled Local Demo (Zero DNS / Zero Public Ports)
From your laptop, forward n8n (`5678`) and Evolution API (`8085`):
```bash
ssh -N -L 5678:127.0.0.1:5678 -L 8085:127.0.0.1:8085 azureuser@<VM_PUBLIC_IP>
```
Set in `infra/.env`:
```env
WEBHOOK_URL=http://localhost:5678/
N8N_PROTOCOL=http
SERVER_URL=http://localhost:8085
```
*(Note: Evolution API webhooks to n8n still work inside the Docker network if you point the webhook to `http://n8n:5678/webhook/whatsapp-billing-ingestion`.)*

### Option B: DNS + Reverse Proxy (Caddy / Nginx with TLS)
1. Open ports `80` and `443` in the Azure NSG.
2. Point `n8n.yourdomain.com` and `whatsapp.yourdomain.com` (example: `n8n.gouthamkolaparthi.com`, `whatsapp.gouthamkolaparthi.com`) to the VM's public IP.
3. Reverse-proxy `n8n.*` -> `127.0.0.1:5678` and `whatsapp.*` -> `127.0.0.1:8085` with automatic Let's Encrypt TLS.
4. Set `WEBHOOK_URL=https://n8n.yourdomain.com/`, `N8N_PROTOCOL=https`, and `SERVER_URL=https://whatsapp.yourdomain.com` in `infra/.env`.

### Option C: Optional Cloudflare Tunnel (`cloudflared`)
If you prefer not to open ports `80`/`443` on the NSG, run `cloudflared` on the VM pointing to `http://127.0.0.1:5678` and `http://127.0.0.1:8085`, and set `WEBHOOK_URL` / `SERVER_URL` to your tunnel hostnames.

---

## 3. Supabase & n8n Backup/Import Notes
1. Create a new Supabase project.
2. Run the SQL DDL from [`architecture.md`](architecture.md) in the SQL Editor to create `customers`, `bills`, and `pending_actions`.
3. Create two **private** Storage buckets: `bills` and `invoices`.
4. Before importing or upgrading workflows on a live instance, back up both `N8N_ENCRYPTION_KEY` (from `infra/.env`) and a PostgreSQL dump (`pg_dump`)—without the exact encryption key, stored credentials in Postgres cannot be decrypted on restore.
5. In `http://localhost:5678`, import `workflows/whatsapp-billing-agent.json` and re-bind credentials inside the n8n UI (in **n8n 2.0+**, workflows import unpublished by default and use `publish:workflow` rather than the legacy `active` toggle):
   - **Supabase API** (Project URL + `service_role` key)
   - **Supabase Storage Auth / Bearer Auth** (`apikey` header + `Authorization: Bearer <service_role_key>`)
   - **Evolution API Key** (`apikey` header matching `EVOLUTION_API_KEY` in `infra/.env`)
   - **Google Gemini API** (`GEMINI_API_KEY`)
   - **HTML/CSS to PDF** (`HTMLCSSTOPDF_API_KEY`)
