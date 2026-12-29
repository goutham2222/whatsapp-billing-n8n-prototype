# WhatsApp Billing & CRM Agent — v1 n8n Prototype (Archived)

> [!NOTE]
> **Archived v1 Prototype:** This repository preserves the early n8n + Evolution API + Supabase workflow prototype for a multilingual Indian SMB WhatsApp billing & CRM assistant. Active production development lives in a separate **TypeScript / Fastify** codebase; this repo exists to document the initial architecture, infrastructure, and lessons learned.

## What It Does
A merchant sends informal billing records over WhatsApp in **English, Hindi, or Telugu** (including Romanized text, handwritten/printed bill photos, or voice notes):
1. **Evolution API** receives the WhatsApp message (`MESSAGES_UPSERT`) and forwards it to the **n8n** webhook.
2. **Gemini 2.5 Flash / Pro** extracts structured line items, quantities, prices, customer phone/name, and debt/udhaar status (`paid` vs `pending`).
3. **Supabase (Postgres)** looks up the customer by phone or name, parks pending confirmations in `pending_actions`, and waits for human-in-the-loop (`Y`/`N` or `Name Phone`) confirmation.
4. **HTML-to-PDF** renders an invoice, uploads it to **Supabase Storage**, generates a 24h signed URL, and sends the PDF to the customer + confirmation to the merchant via WhatsApp.

## Repository Layout
- [`workflows/whatsapp-billing-agent.json`](file:///Users/goutham/Documents/Projects/Tech/whatsapp-billing-n8n-prototype/workflows/whatsapp-billing-agent.json) — Sanitized v1 n8n workflow export (secrets, JWTs, credential IDs, and `pinData` stripped).
- [`infra/docker-compose.yml`](file:///Users/goutham/Documents/Projects/Tech/whatsapp-billing-n8n-prototype/infra/docker-compose.yml) — Localhost-bound Docker Compose stack (`n8n`, `evolution_api`, `postgres`, `redis`, `qdrant`, optional `ollama` profiles).
- [`infra/.env.example`](file:///Users/goutham/Documents/Projects/Tech/whatsapp-billing-n8n-prototype/infra/.env.example) — Environment variable template (`WEBHOOK_URL`, `SERVER_URL`, DB/API keys).
- [`docs/architecture.md`](file:///Users/goutham/Documents/Projects/Tech/whatsapp-billing-n8n-prototype/docs/architecture.md) — System flow, required Supabase SQL schema & buckets, and documented v1 workflow bugs.
- [`docs/azure-vm-setup.md`](file:///Users/goutham/Documents/Projects/Tech/whatsapp-billing-n8n-prototype/docs/azure-vm-setup.md) — Step-by-step Azure Student VM (`az vm create` + NSG), ingress options (SSH tunnel, reverse proxy, optional `cloudflared`), and Supabase setup notes.
- [`.github/workflows/validate-and-scan.yml`](file:///Users/goutham/Documents/Projects/Tech/whatsapp-billing-n8n-prototype/.github/workflows/validate-and-scan.yml) — CI validation for JSON, Compose, and secret scanning.
- [`.github/workflows/deploy-azure-vm.yml`](file:///Users/goutham/Documents/Projects/Tech/whatsapp-billing-n8n-prototype/.github/workflows/deploy-azure-vm.yml) — Manual (`workflow_dispatch`) deployment to an Azure VM.

## Quick Local Scaffolding
```bash
cp infra/.env.example infra/.env
# Edit infra/.env with your local or tunneled values
docker compose -f infra/docker-compose.yml up -d
```
Then open `http://localhost:5678` (or tunnel via SSH if running on a remote VM) and import `workflows/whatsapp-billing-agent.json`.
