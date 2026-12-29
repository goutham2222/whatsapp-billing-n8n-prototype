# Architecture & V1 Prototype Notes

## 1. High-Level Flow

```mermaid
flowchart LR
    WA["Merchant WhatsApp"] --> EVO["Evolution API (Baileys)"]
    EVO -->|MESSAGES_UPSERT| WH["n8n Webhook"]
    WH --> IM["Identify Merchant"]
    IM --> SW{"Message Type"}
    SW -->|Text| PA["Check Pending Actions"]
    SW -->|Image| IMG["Download Media + Upload to bills/ + Gemini 2.5 Flash"]
    SW -->|Audio| AUD["Download Media + Gemini 2.5 Pro"]
    PA -->|New Customer Reply| CNC["Create Customer + Bill"]
    PA -->|Y/N Reply| FEC["Finalize Bill or Cancel"]
    PA -->|New Manual Bill| TXT["Gemini 2.5 Flash"]
    IMG & AUD & TXT --> LU["Lookup Customer (Phone -> Name)"]
    LU -->|Found| PARK_E["Park (awaiting_bill_confirmation) + Ask Y/N"]
    LU -->|Not Found| PARK_N["Park (awaiting_customer_name) + Ask Name & Phone"]
    CNC & FEC --> PDF["Generate HTML -> Convert to PDF -> Upload invoices/ -> Signed URL"]
    PDF --> SEND["Send PDF to Customer + Confirmation to Merchant"]
```

---

## 2. Required Supabase Schema & Storage Buckets

No live Supabase project is provisioned in this archived repo. To recreate the backend in a fresh Supabase project, run the following SQL in the **Supabase SQL Editor**:

```sql
-- 1. Customers table
create table if not exists public.customers (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  phone text not null unique,
  preferred_language text default 'English',
  created_at timestamptz not null default now()
);

-- 2. Bills table
create table if not exists public.bills (
  id uuid primary key default gen_random_uuid(),
  bill_no bigserial unique,
  customer_id uuid not null references public.customers(id) on delete cascade,
  total_amount numeric(12, 2) not null,
  items jsonb not null default '[]'::jsonb,
  payment_status text not null check (payment_status in ('paid', 'pending')),
  created_at timestamptz not null default now()
);

-- 3. Human-in-the-loop waiting room
create table if not exists public.pending_actions (
  id uuid primary key default gen_random_uuid(),
  whatsapp_message_id text not null unique,
  owner_phone text not null,
  status text not null check (status in ('awaiting_customer_name', 'awaiting_bill_confirmation')),
  bill_data jsonb not null,
  created_at timestamptz not null default now()
);

create index if not exists idx_pending_actions_owner_phone
  on public.pending_actions (owner_phone);
```

### Storage Buckets
Create two **private** buckets in Supabase Storage:
1. `bills` — stores raw receipt/bill photos uploaded by `Upload to Supabase Storage` (`yyyy-MM/dd_HH-mm_<msgId>.jpg`).
2. `invoices` — stores generated PDFs (`Invoice_<bill_no>.pdf`), served to customers via 24-hour signed URLs (`expiresIn: 86400`).

---

## 3. Known Bugs in the V1 Workflow JSON (Preserved for Reference)

These concrete defects exist in the archived `workflows/whatsapp-billing-agent.json` export and motivated the move to a typed TypeScript/Fastify backend:

1. **Filename Mismatch (`Generate Invoice HTML` vs `Convert to PDF`):**
   - `Generate Invoice HTML` returns `internalFileName` and `displayFileName`, but `Convert to PDF` reads `$node["Generate Invoice HTML"].json.fileName` (which is `undefined`).
2. **Hardcoded Domain vs Dynamic `server_url`:**
   - Media download nodes use `={{ $json.body.server_url }}/...`, whereas `Merchant Confirmation` and `Send Invoice PDF (To Customer)` hardcode `https://whatsapp.example.com/...` (originally `whatsapp.gouthamkolaparthi.com`).
3. **Disconnected `If1` False Branch:**
   - When `Parse Merchant Reply` fails to extract a customer name, `If1` has no false-branch handler, leaving the merchant without an error/retry prompt and leaving the row stuck in `pending_actions`.
4. **Fragile `Parse Gemini JSON` Regex & Token Truncation:**
   - `rawText.match(/\{[\s\S]*\}|\[[\s\S]*\]/)` is greedy and breaks if Gemini emits multiple JSON blocks or truncates at `maxOutputTokens: 2048`.
5. **Inconsistent `bill_data` Parsing & HTTP Method in Secondary Branches:**
   - `Finalize Bill Record` reads `$node["Check for Pending Action"].json.bill_data.payment_status` without `JSON.parse(...)` (unlike `total_amount` and `items`).
   - `WhatsApp Cancel Confirmation` omits `method: "POST"` (defaulting to `GET`) and also reads `bill_data.customer_name` without `JSON.parse(...)`.
