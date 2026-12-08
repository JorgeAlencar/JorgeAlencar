<p align="center">
  <img src="assets/banner.svg" alt="Jorge Alencar — Founder and Technology Builder" width="100%">
</p>

## I build the software my own businesses run on.

I'm an operator first and a developer second. Since 2019 I've co-run **DPS Química**, a B2B distributor of cosmetic raw materials in São Paulo with 100+ active business clients, where I own operations, logistics, finance, purchasing and technology.

Every system below started as a real problem inside that company. When off-the-shelf tools didn't fit, I built my own. Today I package what works into products under **Automatizou**, my AI and automation company.

**What that means in practice:** I don't start from the tech. I start from the purchase order, the invoice, the compliance form or the customer conversation, and build backwards.

---

## Selected work

### 🛒 Automatizou Compras · AI procurement platform
**Live:** [compras.automatizou.com.br](https://compras.automatizou.com.br)

Purchasing teams lose hours chasing quotes over WhatsApp and email, comparing prices in spreadsheets and catching invoice errors too late.

- Centralizes supplier quotations and compares them side by side
- Turns the winning quote into a purchase order
- Flags invoice divergences (price, quantity, product, delivery date) against what was ordered
- Built for two users: the buyer who runs the process and the director who approves it

`Laravel` · `PHP` · `Docker` · `LLMs`

---

### 🧪 Pasta Preta · Regulatory dossier automation (ANVISA)
Before a cosmetic product can be sold in Brazil, a chemist builds a notification dossier: formulation sheet (INCI names, suppliers, percentages), fragrance allergen calculations, label content and precautions. It's done by hand and takes **4–5 hours per product variant**.

- Generates a complete Grade 1 cosmetic dossier in **~40 minutes**
- Calculates fragrance allergen percentages from each raw material
- Built on ANVISA resolutions (RDCs); the responsible chemist reviews and approves
- Validated with contract manufacturers and consultants who produce dossiers at volume

`AI` · `Document processing` · `Regulatory rules engine`

---

### 💬 Maria · WhatsApp AI sales agent (SDR)
An AI sales development rep that qualifies B2B leads on WhatsApp and follows up without human input.

- Filters leads by company registration (CNPJ) and industry code (CNAE) using deterministic rules, not just the LLM
- Keeps conversation state per contact in Redis
- Automatic follow-up engine within a 24-hour window
- Modular multi-profile architecture: one core, multiple agents (sales, salon, executive assistant)
- Hardened over **29+ production iterations**

`n8n` · `WhatsApp API (uazapi)` · `Redis` · `Google Gemini`

---

### 📦 Chemical Industry· Internal operating system
The internal tools that run a real distribution business day to day:

- **Pricing engine** for **2,835 SKUs**, using Brazil's "Lucro Presumido" tax model (ICMS, PIS, COFINS, IRPJ, CSLL)
- **Purchasing and inventory** management
- **Label generation** for fractionated products
- **B2B e-commerce** storefront
- **AI technical assistant** that answers customer questions about raw materials

`Laravel` · `Docker` · `n8n` · `LLMs`

> Most source code is private because these systems run live businesses with real customer and supplier data. Happy to walk through architecture and demos on a call.

---

## Stack I use in production

| Area | Tools |
|---|---|
| **Backend** | Laravel · PHP · SQL · Redis · REST APIs · Webhooks |
| **AI engineering** | Claude Code · Hermes Agent · Claude · Google Gemini · OpenAI · RAG |
| **Automation** | n8n · WhatsApp (uazapi) · Chatwoot |
| **Infra** | Docker · Linux · Hetzner VPS · Cloudflare · Git |

---

## How I work

<p align="center">
  <img src="assets/engineering-workflow.svg" alt="Understand, Architect, Build, Validate, Scale" width="90%">
</p>

1. **Understand the operation:** sit with the person doing the work.
2. **Ship the smallest useful version:** usually in days, not months.
3. **Put it in production:** real users, real data.
4. **Iterate from feedback:** Maria went through 29+ versions before it was right.

---

## Background

- **B.Sc. in Software Engineering**
- **Higher Technology Degree in DevOps**, in progress (expected 2027)
- 7+ years running operations, procurement, logistics and finance in a B2B company
- Currently studying: backend engineering in Python, infrastructure as code, CI/CD and multi-agent systems

---

## Let's talk

Open to **international opportunities, product partnerships and B2B automation projects**, especially in procurement, compliance and operations.

📍 São Paulo, Brazil · 🌍 Remote-ready

<p align="center"><sub>JORGE ALENCAR · AUTOMATIZOU</sub></p>
