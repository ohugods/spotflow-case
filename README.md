<div align="center">

<img src="./assets/cover.svg" width="100%" alt="SpotFlow — SaaS live in production" />

**Case study · SpotFlow** · [spotflow.site](https://spotflow.site) · built at [Dalmasio](https://dalmasio.dev) by [Hugo Dalmasio](https://github.com/ohugods)

<sub>The product’s source code is private. This repository documents the problem, the architecture and the engineering decisions.</sub>

</div>

---

## The problem

Shopee affiliates make money by sharing good offers in WhatsApp groups and channels. Doing it by hand means hours a day: searching for products in each niche, generating affiliate links, writing the post, posting at the right time in every group, and never knowing which post actually brought clicks.

## What SpotFlow does

SpotFlow turns that routine into a pipeline that runs by itself:

1. **Discovery routines.** Each group has recurring searches by niche (home, beauty, tech…) on a schedule, and every offer remembers which routine found it.
2. **Approval.** Offers land in a queue. The affiliate approves them, or turns on auto-approval per group.
3. **Publishing.** Each destination (a WhatsApp group or channel, Telegram as a second channel) has its own mode: publish immediately, on a smart schedule, or manually.
4. **Tracking.** Every published link is wrapped in a short trackable link, so clicks are counted back to the offer, the group and the routine that found it.

## Architecture

```mermaid
flowchart LR
  subgraph App["Web app"]
    UI[Dashboard<br/>routines · queue · groups]
  end
  subgraph API["API (Node + Prisma)"]
    R[Routines & schedules]
    Q[Approval queue]
    P[Publisher]
    T["Link tracker /r/slug"]
    B[Billing<br/>Stripe · Mercado Pago]
  end
  subgraph Workers
    W1[Discovery worker]
    W2[Scheduled publish cron]
    W3[Messaging worker]
  end
  DB[(PostgreSQL)]
  MCP[Read-only MCP server]
  Agent[AI agents]

  UI --> R & Q & B
  R --> W1 --> DB
  Q --> P
  P -- immediate --> W3
  P -- scheduled --> W2 --> W3
  W3 --> WA[WhatsApp groups & channels]
  W3 --> TG[Telegram]
  WA -. click .-> T --> DB
  DB --> MCP --> Agent
```

## Engineering decisions

| Decision | Why |
|:---|:---|
| **Per-destination publish modes** (immediate, smart, manual) and per-group auto-approval | Every affiliate runs groups differently. Modelling the destination as the unit of automation kept the rules simple. |
| **Immediate publishing runs inline, scheduled drafts drain through a cron** | No external scheduler for the common case, and a single place that owns retries for the scheduled one. |
| **Every link goes through a trackable redirect** | Attribution back to offer, group and routine is what tells the affiliate what to keep doing. |
| **Read-only MCP server over operational data** | Lets AI agents (Claude) answer questions about routines, offers and performance without write access and without exposing customer data. |
| **Billing with Stripe and Mercado Pago, 2FA, contract and e2e tests** | It charges real customers, so it’s treated as production software from day one. |

## Stack

`TypeScript` · `Node.js` · `Prisma` · `PostgreSQL` · `React` · scheduled workers · `Stripe` · `Mercado Pago` · `Model Context Protocol` · contract & e2e tests

## Status

Live in production at **[spotflow.site](https://spotflow.site)**. Dalmasio’s first SaaS.

---

<details>
<summary><strong>Em português</strong></summary>

<br />

**O problema:** afiliado da Shopee passa horas por dia procurando oferta, gerando link, escrevendo post e postando em cada grupo de WhatsApp, sem saber qual post trouxe clique.

**O que o SpotFlow faz:** rotinas de busca por nicho em horário marcado, fila de aprovação (ou aprovação automática por grupo), publicação imediata, agendada ou manual em grupos e canais de WhatsApp (e Telegram), e link rastreável em cada oferta para saber o que deu clique.

**Destaques técnicos:** Node + Prisma + PostgreSQL, workers agendados, cobrança com Stripe e Mercado Pago, 2FA, testes de contrato e e2e, e um servidor MCP somente leitura para agentes de IA consultarem os dados da operação sem acesso de escrita.

No ar em [spotflow.site](https://spotflow.site). Primeiro SaaS da Dalmasio.

</details>
