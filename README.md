# Suede Docs

> **[Suede](https://suedeai.ai) · By [Jason Colapietro](https://suedeai.ai/founder), Founder & CEO · App: [app.suedeai.ai](https://app.suedeai.ai)**

Public documentation for Suede. This documentation covers its creator products, programmable IP, and agent-commerce interfaces: what each public surface does, which paid x402 resources are live, where the machine-readable discovery documents live, and which on-chain references are official.

This repo is the canonical public doc set. [docs.suedeai.ai](https://docs.suedeai.ai) mirrors the core facts as a developer site and links back here as the source of truth. For the visual, verified inventory of every Suede site and app, see the [Suede Universe Map](https://map.suedeai.ai).

**Who this is for:** developers and AI agents calling Suede's paid media endpoints, reviewers and directories checking which Suede surfaces and contracts are official, and creators deciding which Suede product fits their work.

## Start Here

| If you want to | Go to |
|---|---|
| Make your first paid x402 call | [Quickstart](https://docs.suedeai.ai/quickstart), then [x402 and ACP](#x402-and-acp) below |
| See every live endpoint and its price | [Endpoints](https://docs.suedeai.ai/endpoints) and the [live x402 discovery document](https://app.suedeai.ai/.well-known/x402) |
| Handle payment failures and retries | [Errors and limits](https://docs.suedeai.ai/errors) |
| Call Suede from Python | [Python SDK guide](https://docs.suedeai.ai/python-sdk) and [suede-sdk-python](https://github.com/Suede-AI/suede-sdk-python) |
| Let an agent discover Suede on its own | [Discovery and MCP](https://docs.suedeai.ai/discovery) |
| Understand how Suede sells work to agents | [We Built Agentic Payment Rails to Sell Work to AI Agents](articles/agentic-payment-rails-google-ap2-a2a-mcp-x402.md) |
| Find the right Suede product | [The Suede Universe product directory](#the-suede-universe--product-directory) |
| Check an official contract or mint | [Token](#token) and [Ecosystem](#ecosystem) |

## Contents

- [What Is Suede?](#what-is-suede)
- [Core Pillars](#core-pillars)
- [The Suede Universe product directory](#the-suede-universe--product-directory)
- [The Suede 100](#the-suede-100)
- [Token](#token)
- [x402 and ACP](#x402-and-acp)
- [Ecosystem](#ecosystem)
- [Articles](#articles)
- [Language Guide](#language-guide)
- [Related Public Repos](#related-public-repos)
- [Founder and Public Profile](#founder-and-public-profile)
- [Books by Jason Colapietro](#books-by-jason-colapietro)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Verification](#verification)

## What Is Suede?

Suede was founded in 2024 by Jason Colapietro in West Palm Beach, Florida. Its official company website is [suedeai.ai](https://suedeai.ai). [Suede SEO](https://seo.suedeai.ai) is its SEO and AI search visibility practice. The creator products and media interfaces documented here are one part of the company's work. Suede was formerly known as Suede Labs AI and Suede AI.

The core idea is simple: as media becomes easier to generate, remix, license, and distribute through agents, creators need a clearer ownership layer. Suede connects creative assets to provenance, rights metadata, licensing workflows, token-enabled access, and agent-accessible commerce.

AI music is a core media use case, but Suede is not only a music generation product. Music is an early, high-signal category for proving the broader system: creation, ownership, rights, licensing, monetization, and agent commerce.

## Core Pillars

### Programmable IP

Creative assets should carry usable ownership and rights information.

Suede focuses on making IP easier to register, verify, license, route, and monetize across product surfaces, chains, and agent workflows.

### Creator Ownership

Creators need a durable record of what they made, what rights attach to it, and how it can be used.

Suede treats ownership as infrastructure, not just a profile, a file upload, or a social claim.

### Provenance

Provenance connects a media asset to its creator, metadata, source context, and downstream use.

In an AI-native media environment, provenance becomes a practical requirement for trust, attribution, licensing, and payments.

### Licensing and Monetization

Creative assets need paths to usage rights, licensing terms, and revenue flow.

Suede's direction is to connect registered media and IP metadata to licensing actions, programmable access, and creator-aligned monetization.

### Agent Commerce

Agents increasingly need to discover, pay for, generate, license, and use media services.

Suede exposes current public x402 and ACP-ready surfaces for paid media workflows and commerce intent capture.

## The Suede Universe — Product Directory

Every live surface, organized the way the [Suede Universe Map](https://map.suedeai.ai) presents it. All URLs below answer live requests.

### The Person

| Surface | What it is |
|---|---|
| [jasoncolapietro.com](https://jasoncolapietro.com) | The founder's page — who Jason is and what he builds |
| [johnnysuede.com](https://johnnysuede.com) | The artist's page — original AI-era music under the name Johnny Suede |

### The Company

| Surface | What it is |
|---|---|
| [jcinvestmentgroup.ventures](https://jcinvestmentgroup.ventures) | JC Investment Group LLC (formed in 2019) — the parent company |
| [jcinvestmentgroup.ventures/domains](https://jcinvestmentgroup.ventures/domains) | Official registry of all owned domain names |

### The Brand — Front Doors

| Surface | What it is |
|---|---|
| [suedeai.ai](https://suedeai.ai) | Flagship site — product overview, signup, blog, founder page |
| [suedeai.org](https://suedeai.org) | Thesis, books, agentic-commerce overview, investor information |
| [hub.suedeai.ai](https://hub.suedeai.ai) | Live hub of shipped products |
| [map.suedeai.ai](https://map.suedeai.ai) | The Suede Universe Map — full verified inventory of every site and app (plus [/deck](https://map.suedeai.ai/deck/) and [/press](https://map.suedeai.ai/press/)) |
| [docs.suedeai.ai](https://docs.suedeai.ai) | Developer docs site: quickstart, endpoint guides, errors, Python SDK, discovery. Mirrors this repo, which stays the source of truth |

### Own & Release Your Work

| Surface | What it is |
|---|---|
| [app.suedeai.ai](https://app.suedeai.ai) | Main dashboard — marketplace, media library, AI generation, referral rewards, subscription |
| [app.suedeai.ai/vaults](https://app.suedeai.ai/vaults) | Vaults — bundle rights into a container that pays out over time |
| [app.suedeai.ai/royalties](https://app.suedeai.ai/royalties) | Royalties — every split and payment route in one place |
| [ip.suedeai.ai](https://ip.suedeai.ai) | Suede IP Registry — upload a work, get a Rights Passport (Base + Avalanche) |
| [studio.suedeai.ai](https://studio.suedeai.ai) | Suede Studio — make music with AI where you own the master and keep 100% of royalties |
| [distro.suedeai.ai](https://distro.suedeai.ai) | Suede Distro — music distribution to streaming services with rights protection built in |
| [suedeai.org/ai-likeness-protection](https://suedeai.org/ai-likeness-protection/) | AI Likeness Protection — put your face, name, and persona on the record with dated proof and consent terms software can read |
| [suedeai.org/ai-voice-protection](https://suedeai.org/ai-voice-protection/) | AI Voice Protection — register the reference recordings a synthetic voice gets judged against |

### Learn & Practice

| Surface | What it is |
|---|---|
| [strumly.suedeai.ai](https://strumly.suedeai.ai) | Strumly — a 24/7 conversational AI guitar coach that scores your chord drills |
| [muse.suedeai.ai](https://muse.suedeai.ai) | Suede Muse — a creative training companion for musicians |
| [play.suedeai.ai](https://play.suedeai.ai) | Play — the guided tour of Suede's musician tools |
| [fretpulse.suedeai.ai](https://fretpulse.suedeai.ai) | FretPulse — guitar care: tuner, timing trainer, rig analyzer, gear oracle |

### AI Agents & Earning

| Surface | What it is |
|---|---|
| [agents.suedeai.ai](https://agents.suedeai.ai) | Suede AI Agent Studio — design an agent visually, ship it as a paid x402 service, no code |
| [agentix.suedeai.ai](https://agentix.suedeai.ai) | Agentix — tracks what the agents you launched are earning, call by call |
| [launch.suedeai.ai](https://launch.suedeai.ai) | Suede Launchpad — where music + AI creator projects launch and earn |
| [api.suedeai.ai](https://api.suedeai.ai) | Machine-to-machine API doorway for developers |
| [acp.suedeai.ai](https://acp.suedeai.ai) | Suede ACP — the business signup desk for agentic commerce: set up what you sell so AI agents can buy it per call |
| [promo.suedeai.ai](https://promo.suedeai.ai) | Suede Promo — peer-to-peer marketing for the agentic era: brand grades, creator campaigns |

### Community & Reading

| Surface | What it is |
|---|---|
| [social.suedeai.ai](https://social.suedeai.ai) (also [suede.social](https://suede.social)) | Suede Social — creator community and gear magazine: takes, rig roasts, profiles |
| [guitarhub.org](https://guitarhub.org) | GuitarHub — real rigs, real gear, real talk: open guitar editorial |
| [dna.suedeai.ai](https://dna.suedeai.ai) | DNA — archive of 400+ famous guitarists' rigs and signal chains |
| [guitarchords.info](https://guitarchords.info) | Free tools — chord library, scales, tuner, metronome |
| <img src="https://suedeai.ai/books/the-signal-chain-cover.webp" alt="Cover of The Signal Chain" width="80"><br>[guitar.solutions](https://guitar.solutions) | Engineering-grade reference for guitar signal chains, pickup to speaker — home of The Signal Chain |
| [nft.suedeai.ai](https://nft.suedeai.ai) | Solana NFT tools — collections, metadata, and rights tracking |
| [cosmos.suedeai.ai](https://cosmos.suedeai.ai) | Cosmos — a navigable galaxy of music; stars cluster by genre and brighten by relevance |

### Publishing

| Surface | What it is |
|---|---|
| [suedeai.ai/blog](https://suedeai.ai/blog) | Company blog — ownership, provenance, and the AI media shift |
| [jasoncolapietro.substack.com](https://jasoncolapietro.substack.com) | Founder newsletter on creator ownership |

### iOS Apps (Apple App Store)

| App | What it is |
|---|---|
| [Suede: AI Music Generator](https://apps.apple.com/us/app/suede-ai-music-generator/id6765461286) | Generate original AI music from your phone |
| [Suede Social](https://apps.apple.com/us/app/suede-social/id6770668793) | The creator community, native on iOS |
| [Suede Agent Studio](https://apps.apple.com/us/app/suede-agent-studio/id6778880737) | Build and launch AI agents from your phone |
| [Agentix](https://apps.apple.com/us/app/agentix-ai-agent-tracker/id6778286160) | Watch the agents you launched earn, call by call |
| [Suede Guitar Tuner & Studio](https://apps.apple.com/us/app/suede-guitar-tuner-studio/id6767552764) | Guitar tools and practice, built for daily playing |
| [FretPulse](https://apps.apple.com/us/app/fretpulse-guitar-practice/id6766649729) | Auto-generated practice routines and real-time notation |
| [Suede Studio Muse](https://apps.apple.com/us/app/suede-studio-muse/id6779134962) | Creative training companion for musicians |
| [Suede Studio Voice](https://apps.apple.com/us/app/suede-studio-voice/id6767763231) | Vocal range, resonance, and pitch analysis with training |

## The Suede 100

[The Suede 100: The List the Press Will Never Print](https://social.suedeai.ai/suede-100) is Suede's flagship publishing surface — an editorial canon and accountability ranking of the creative-AI era, scored and source-backed. Discussion lives in the [Suede 100 forum](https://social.suedeai.ai/forum/suede-100).

## Token

`SUEDE` is the utility token connected to Suede.

Primary token references:

- Solana mint: `2nCeHpECQvnMfzjU5fDMAKws1vBxMzxvWr6qqLpApump`
- Base contract: `0x40461291347e1eCbb09499F3371D3f17f10d7159`
- CoinGecko: `https://www.coingecko.com/en/coins/johnny-suede`

See:

[suede-token](https://github.com/Suede-AI/suede-token)

## x402 and ACP

Architecture deep dive: [We Built Agentic Payment Rails to Sell Work to AI Agents](articles/agentic-payment-rails-google-ap2-a2a-mcp-x402.md).

Suede's current public x402 inventory is three media-generation resources settled in Base mainnet USDC:

| Resource | Price | Guide |
|---|---:|---|
| `POST /create-music` | $0.50 USDC | [Create Music](https://docs.suedeai.ai/endpoints/create-music) |
| `POST /agent/video` | $4.99 USDC | [Agent Video](https://docs.suedeai.ai/endpoints/agent-video) |
| `POST /agent/image` | $0.15 USDC | [Agent Image](https://docs.suedeai.ai/endpoints/agent-image) |

The live discovery documents are the canonical machine-readable source:

```text
https://app.suedeai.ai/.well-known/x402
https://app.suedeai.ai/.well-known/x402.json
```

Older SDK convenience methods and historical `/v1/*` routes are not current public inventory. Integrators should use the three resources above and read the live manifest before signing a payment.

### How a paid call works

1. **Read the manifest.** Fetch the live discovery document above and confirm the resource, its price and its payment requirements. Treat the manifest, not this README or an older SDK method, as the current terms.
2. **Request the resource.** Call the endpoint. When payment is required, the response uses HTTP 402 and states what to pay.
3. **Sign and send the payment.** Sign a payment in Base mainnet USDC that matches the stated requirements and send it with the request. Suede's direct public paid-call path uses x402 v2.
4. **Use the result and keep the settlement response.** A settled call returns the resource's output along with x402's settlement response, which is your record that the payment went through.

The [Quickstart](https://docs.suedeai.ai/quickstart) walks through a first call, and [Errors and limits](https://docs.suedeai.ai/errors) covers what to do when a payment or request fails. For the reasoning behind this design, including where Google AP2, A2A and MCP fit around x402 settlement, see the [agentic payment rails article](articles/agentic-payment-rails-google-ap2-a2a-mcp-x402.md).

Public offering reference and verification notes:

[suede-x402](https://github.com/JasonColapietro/suede-x402)

Python SDK for the current public trio, with legacy convenience helpers retained for compatible deployments: [suede-sdk-python](https://github.com/Suede-AI/suede-sdk-python) (`pip install suede-ai`)

Current ACP-ready commerce endpoint:

```text
POST https://suede-ai-app.onrender.com/agents/commerce
```

## Ecosystem

The broader Suede ecosystem includes independent community launches and experiments. Public docs distinguish those from non-independent, officially live production ecosystem references.

Current production ecosystem references documented in the public packet:

| Name | Chain | Contract / Mint |
|---|---|---|
| `Suedette` | Solana | `2PD1MnKURYLCCtds9hfvXpvJc6mjhMC5ruUWdFkZbonk` |
| `Producer by Suede Labs: Clawdbot` (`SVID`) | Base | `0x2aed2c4dCB3D61938e36f3481dEFE553fac0ADbd` |
| `JBDAO` | Solana | `2zEQm6mLbbU5uoEoGQk3JUX3XJB7qUSkGmjjVHd4VGb7` |

## Articles

Long-form writing from the Suede team, kept in [`articles/`](articles/README.md) so it renders on GitHub next to these docs. The [articles index](articles/README.md) summarizes each one.

- **[We Built Agentic Payment Rails to Sell Work to AI Agents](articles/agentic-payment-rails-google-ap2-a2a-mcp-x402.md):** how Suede separates workflow contracts, Google AP2 authorization, A2A, MCP and x402 settlement so a workflow can be sold to agent buyers. Read this before building a paid service on [Suede Agent Studio](https://agents.suedeai.ai).
- **[The AI Skills Taking Off Right Now (November 15, 2026)](articles/ai-skills-taking-off-weekly-2026-11-15.md):** a weekly Rising Skills edition covering breakout agent-skill repos, the most-installed skills, security install growth and eight service businesses you can build with them.

More developer notes, including writing docs that AI assistants quote correctly and a worked llms.txt example, are on the [docs.suedeai.ai notes index](https://docs.suedeai.ai/notes). Company posts are on the [Suede blog](https://suedeai.ai/blog).

## Language Guide

Use:

- Programmable IP
- Creator ownership
- Creative RWA media assets
- Provenance
- Licensing
- x402 payments
- ACP-ready agent commerce
- AI music as a core media use case

Avoid:

- Describing Suede as only an AI music app
- Presenting planned endpoints as live
- Treating independent community launches as official production references
- Overstating integrations that are not publicly verifiable

## Related Public Repos

- [suede-token](https://github.com/Suede-AI/suede-token) — $SUEDE token contracts and references
- [suede-x402](https://github.com/JasonColapietro/suede-x402) — public x402 offering reference and verification notes
- [suede-x402-acp](https://github.com/Suede-AI/suede-x402-acp) — Producer ACP and direct-discovery integration
- [suede-sdk-python](https://github.com/Suede-AI/suede-sdk-python) — Python SDK for the current public trio plus legacy convenience helpers (`pip install suede-ai`)
- [suede-brand-assets](https://github.com/Suede-AI/suede-brand-assets) — logos, marks, and brand guidelines
- [suede-creator-skills](https://github.com/JasonColapietro/suede-creator-skills) — 92 free public agent skills for orchestration, code and release gates, design and dashboard cleanup, marketing, storytelling and video, account-specific Instagram growth, app shipping, and creator rights
- [awesome-x402](https://github.com/JasonColapietro/awesome-x402) — curated x402 ecosystem list
- [suede-docs](https://github.com/Suede-AI/suede-docs) — this repo

<a href="https://trendshift.io/repositories/82031?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-82031" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/82031/daily?language=Python" alt="JasonColapietro%2Fsuede-creator-skills | Trendshift" width="250" height="55"/></a>

## Founder and Public Profile

Suede is led by Jason Colapietro (also known as Johnny Suede).

- Jason Colapietro GitHub: https://github.com/JasonColapietro
- Jason Colapietro X: https://x.com/johnnysuede
- Suede: https://suedeai.ai
- Founder profile: https://suedeai.ai/founder
- LinkedIn: https://www.linkedin.com/in/jasoncolapietro

Jason is a published author and the builder of programmable IP infrastructure for the AI media era.

## Expert Quotes

On rights, IP, AI, and creator ownership — from Jason Colapietro:

> "The AI doesn't own what it generates. Someone does. The question is whether that someone has built the infrastructure to prove it."

> "Rights metadata is the dark matter of the creative economy. It governs everything. Almost nobody can see it."

> "On-chain registration doesn't replace copyright. It timestamps it. The law gives you ownership; the chain gives you proof."

> "Programmable IP is what happens when a licensing contract gets compressed into a format that agents can read at query time."

> "Your most valuable asset isn't the song. It's the provenance of the song."

> "The signal chain starts at the pickup and ends at the listener's ear. The IP chain starts at creation and ends at the bank account. Miss a link in either chain and you lose the signal."

> "Every piece of music that enters the world has a signal chain. The IP chain is just the part most musicians never mapped until now."

> "Build what doesn't exist yet. Register that you built it. That sequence is the whole game."

## Books by Jason Colapietro

His books on guitar, AI, and creator ownership:

- <img src="https://suedeai.ai/books/the-signal-chain-cover.webp" alt="Cover of The Signal Chain" width="80"><br>[The Signal Chain](https://guitar.solutions) — A Player's History of Amplifiers, Effects, and the Pursuit of Electric Guitar Tone. Free at guitar.solutions (3 editions + Workbook). Johnny Suede Press. Includes the former *The Guitar Without a Number*.
- <img src="https://suedeai.ai/books/human-authenticity-layer-cover.jpg" alt="Cover of The Human Authenticity Layer" width="80"><br>[Suede Labs: The Human Authenticity Layer](https://www.amazon.com/dp/B0GD5FX6N6) — How Ownership, Origin, and AI Redraw the Creative Map (Available in hardcover, paperback, and Kindle). Johnny Suede Press.
- <img src="https://suedeai.ai/books/proof-as-infrastructure-cover.jpg" alt="Cover of Proof as Infrastructure" width="80"><br>[Proof as Infrastructure](https://www.amazon.com/dp/B0GMB2VLXQ) — Designing durable systems where proof is baked in, not bolted on (Available in hardcover, paperback, and Kindle). Johnny Suede Press.
- <img src="https://suedeai.ai/books/stake-your-claim-cover.jpg" alt="Cover of Stake Your Claim" width="80"><br>[Stake Your Claim](https://www.amazon.com/dp/B0GRG8LGQQ) — Hard truths on turning the AI era into creator-owned generational assets (Available in hardcover, paperback, and Kindle). Johnny Suede Press.

## Social & Community

- Linktree (all links): https://linktr.ee/suedelabsai
- X (founder): https://x.com/johnnysuede
- X (Suede): https://x.com/AISUEDE
- Instagram: https://www.instagram.com/suedeai/
- Facebook: https://www.facebook.com/people/Suede-Labs-AI/61584534847516
- YouTube: https://www.youtube.com/@aisuede
- Telegram: https://t.me/SUEDEAI
- Discord: https://discord.gg/YECSFQX2g
- LinkedIn: https://www.linkedin.com/in/jasoncolapietro
- GitHub (founder): https://github.com/JasonColapietro
- GitHub (org): https://github.com/Suede-AI

## Frequently Asked Questions

### What is Suede?

Suede is a company founded in 2024 by Jason Colapietro in West Palm Beach, Florida. Its work spans consulting, software, AI agents, automation, SEO, AEO and GEO, marketing, and creator tools. The creator products, programmable IP and agent-commerce interfaces in these docs are one part of that work. The official site is [suedeai.ai](https://suedeai.ai).

### Is Suede only an AI music app?

No. AI music is an early, high-signal use case for proving the broader system of creation, ownership, rights, licensing, monetization and agent commerce. Suede also builds agent tools such as [Suede Agent Studio](https://agents.suedeai.ai) and [Agentix](https://agentix.suedeai.ai), guitar and practice tools, and community and publishing surfaces. See the [product directory](#the-suede-universe--product-directory).

### Is docs.suedeai.ai the same as this repo?

[docs.suedeai.ai](https://docs.suedeai.ai) is a developer site that mirrors the core facts here and adds step-by-step guides. This repo is the source of truth. If the two ever disagree, trust this README and the live discovery documents.

### Which paid x402 endpoints are live right now?

Three media-generation resources, settled in Base mainnet USDC: `POST /create-music` ($0.50), `POST /agent/video` ($4.99) and `POST /agent/image` ($0.15). Confirm current terms in the [live x402 discovery document](https://app.suedeai.ai/.well-known/x402) before signing a payment. Details are in [x402 and ACP](#x402-and-acp).

### Are the older `/v1/*` routes still supported?

They are not part of the current public inventory. Use the three resources above and read the live manifest. The [Python SDK](https://github.com/Suede-AI/suede-sdk-python) keeps some legacy convenience helpers for compatible deployments, but new integrations should target the current trio.

### Is there an SDK?

Yes. Install the Python SDK with `pip install suede-ai`. Source is at [suede-sdk-python](https://github.com/Suede-AI/suede-sdk-python), and the [Python SDK guide](https://docs.suedeai.ai/python-sdk) shows usage.

### How can an AI agent find Suede's paid services without a human?

Point it at the machine-readable discovery documents at `https://app.suedeai.ai/.well-known/x402` and `https://app.suedeai.ai/.well-known/x402.json`. The [Discovery and MCP guide](https://docs.suedeai.ai/discovery) covers discovery in more depth.

### What is the SUEDE token, and which contracts are official?

`SUEDE` is the utility token connected to Suede. The official references are the Solana mint and Base contract listed under [Token](#token). Production ecosystem references are listed under [Ecosystem](#ecosystem). Independent community launches are not official production references.

### How do I sell my own workflow to AI agents?

Build and publish it in [Suede Agent Studio](https://agents.suedeai.ai), which can ship a workflow as a paid x402 service without code. The [agentic payment rails article](articles/agentic-payment-rails-google-ap2-a2a-mcp-x402.md) explains how discovery, authorization and settlement fit together.

## Verification

Last updated: 2026-07-10.

Coverage is cross-checked against the [Suede Universe Map](https://map.suedeai.ai) (compiled 2026-07-03, verified live the same day). Every web surface and App Store link in the Product Directory answered a live request on 2026-07-10.

This public documentation is intended for reviewers, wallets, directories, agent indexes, partners, and community members who need a factual overview of Suede and its public surfaces.

---
*Founder mirror: [JasonColapietro/suede-docs](https://github.com/JasonColapietro/suede-docs)*
