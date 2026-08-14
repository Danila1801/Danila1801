# Danila Popusoi

**Applied AI engineer. I build and ship production web apps with LLMs inside them.**

[![Kaolin](https://img.shields.io/badge/kaolin-live-0b7285?style=flat-square)](https://kaolin18.vercel.app)
[![kaolin-rag](https://img.shields.io/badge/kaolin--rag-live-0b7285?style=flat-square)](https://kaolin-rag.vercel.app)
[![Portativ SRL](https://img.shields.io/badge/portativ--srl-live-0b7285?style=flat-square)](https://portativ-srl.vercel.app)
[![Nook](https://img.shields.io/badge/nook-live-0b7285?style=flat-square)](https://nook-liard.vercel.app)
[![Demo clinic](https://img.shields.io/badge/demo--clinic-live-0b7285?style=flat-square)](https://kaolin-demo-clinic.vercel.app)
[![kaolin classic](https://img.shields.io/badge/kaolin--classic-live-0b7285?style=flat-square)](https://kaolin-classic.vercel.app)

Third-year BSc Artificial Intelligence student at VU Amsterdam. I work on the
applied side: getting language models into real products, with the parts that
actually matter in production — streaming, guardrails, rate limiting, cost
control, refusal behaviour, and keeping keys off the client. Everything below is
live and running, not a notebook.

Currently open to **applied AI / LLM engineering internships in the Netherlands**.

## Retrieval, measured

Most RAG demos have no numbers attached. [**kaolin-rag**](https://github.com/Danila1801/kaolin-rag)
([live](https://kaolin-rag.vercel.app)) has an evaluation harness and reports what it scores.

| | |
|---|---|
| **Retrieval hit@5** | **100%** (14/14 answerable) |
| **Retrieval MRR** | **0.964** |
| Corpus | 7 real documents, chunked and embedded |
| Golden set | 18 questions — 15 answerable, 3 that must be refused |
| Refusal threshold | **0.68 cosine distance**, measured from a probe of the corpus rather than guessed |

Three things in it I'd point at in an interview:

- **The refusal is structural, not prompted.** Retrieval runs first. If nothing
  clears the distance threshold, the generator is never called at all — so "I
  don't know" is guaranteed by control flow instead of by asking a model nicely.
- **Asymmetric embeddings, used correctly.** `nv-embedqa-e5-v5` encodes passages
  and queries differently; the ingest and query paths pass the matching
  `input_type`, and the eval documents the caveat rather than hiding it.
- **A written-up negative result.** The repo records a HyDE implementation that
  did not improve retrieval, why it didn't, and why it was removed. Shipping the
  thing that didn't work is part of the evidence.

## Featured projects

| Project | What it is | Stack | Status |
|---|---|---|---|
| **[Kaolin](https://github.com/Danila1801/Kaolin)** <br> [live](https://kaolin18.vercel.app) | Four-language studio site: live WebGL scene, streaming AI assistant grounded in the studio's own documents, password-gated admin dashboard with lead capture | Next.js 16, React 19, TypeScript, three.js/GLSL, Groq, Neon Postgres, Upstash, TinaCMS | Shipped |
| **[kaolin-rag](https://github.com/Danila1801/kaolin-rag)** <br> [live](https://kaolin-rag.vercel.app) | Retrieval-augmented QA with a real eval harness, MMR diversification and a measured refusal threshold | TypeScript, NVIDIA NIM, pgvector, Neon Postgres | Measured |
| **[Portativ SRL](https://github.com/Danila1801/PortativSRL)** <br> [live](https://portativ-srl.vercel.app) | Bilingual site for a Romanian electrical contractor. Real client work — local SEO, JSON-LD, and a document assistant that cites its sources or declines | Next.js 15, TypeScript, Neon Postgres, Resend, JSON-LD | Live, continuing |
| **[Nook](https://github.com/Danila1801/Nook)** <br> [live](https://nook-liard.vercel.app) | Installable wellness PWA. 45 guided rituals across 5 categories, scheduling engine, four locales, offline support, push reminders, no backend and no gamification | React 19, Vite, PWA, Web Push, Web Audio | In progress |
| **[kaolin-demo-clinic](https://github.com/Danila1801/kaolin-demo-clinic)** <br> [live](https://kaolin-demo-clinic.vercel.app) | Clinic intake assistant that is explicit about not diagnosing. Server-side keys, per-IP rate limiting, streaming replies | Next.js 16, Groq, Upstash | Live |
| **[kaolin_classic](https://github.com/Danila1801/kaolin_classic)** <br> [live](https://kaolin-classic.vercel.app) | The same product built again without 3D: lighter, faster, four locales. The same brief under different constraints | Next.js 16, next-intl, Tailwind v4 | In progress |

Also **[yt_to_md](https://github.com/Danila1801/yt_to_md)** — a Python tool that
turns YouTube videos and playlists into clean Markdown transcripts formatted as
LLM context, with paragraph reconstruction and chapter splitting.

## What I work with

**Languages** TypeScript, Python, JavaScript, C#

**Web** Next.js (App Router), React 19, Tailwind v4, Vite, Node

**LLM engineering** OpenAI-compatible SDKs, streaming responses, retrieval
pipelines (pgvector, asymmetric embeddings, MMR), evaluation harnesses (hit@k,
MRR, routing accuracy), threshold-based refusal, system-prompt design,
prompt-injection hardening, conversation-history trimming, per-IP rate limiting
and cost control, graceful degradation when a provider is unavailable

**Data and infra** Postgres (Neon serverless), pgvector, Redis (Upstash),
Vercel, GitHub Actions, HMAC sessions and cookie auth

**Also** three.js / WebGL / GLSL shaders, PWAs and service workers,
internationalisation (four locales, including Cyrillic and Romanian diacritics),
accessibility to WCAG AA

## Spoken languages

English, Dutch, Romanian, Russian

## Elsewhere

Amsterdam. Reach me through
[kaolin18.vercel.app](https://kaolin18.vercel.app), the studio I run with my
father, where most of the work above comes from.
