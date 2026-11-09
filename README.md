# Danila Popusoi

**Final-year AI student who builds agents and pipelines. 3rd place at Accel AI Innovate 2026. Most of it is public, several things are running live.**

[![Kaolin](https://img.shields.io/badge/kaolin-live-0b7285?style=flat-square)](https://kaolin18.vercel.app)
[![kaolin-rag](https://img.shields.io/badge/kaolin--rag-live-0b7285?style=flat-square)](https://kaolin-rag.vercel.app)
[![Portativ SRL](https://img.shields.io/badge/portativ--srl-live-0b7285?style=flat-square)](https://portativ-srl.vercel.app)
[![Nook](https://img.shields.io/badge/nook-live-0b7285?style=flat-square)](https://nook-liard.vercel.app)
[![Demo clinic](https://img.shields.io/badge/demo--clinic-live-0b7285?style=flat-square)](https://kaolin-demo-clinic.vercel.app)
[![kaolin classic](https://img.shields.io/badge/kaolin--classic-live-0b7285?style=flat-square)](https://kaolin-classic.vercel.app)

Final-year BSc Artificial Intelligence student at VU Amsterdam. I put language
models into real products and then handle the parts that decide whether they
survive: streaming, guardrails, rate limiting, cost control, what the thing says
when it doesn't know, and keeping keys off the client. Everything below is live,
not a notebook.

Currently open to **AI internships and working student roles in the Netherlands**.

## What I'm building now

| Project | What it is | Stack |
|---|---|---|
| **[Fukidashi](https://github.com/Danila1801/fukidashi)** <br> [live](https://fukidashi.lovable.app) · 🥉 **3rd place, Accel AI Innovate 2026** | Translates a whole Japanese manga chapter into English and puts the text back into the speech bubbles. One model reads the page, a memory keeps character names the same from page to page. Built in one day with Ilya Gusev and Takako Kunugi; I did the frontend, the demo and the pitch | Nebius Token Factory, vision LLMs, React |
| **[Shortsmith](https://github.com/Danila1801/shortsmith-showcase)** | My own AI video studio. It transcribes long footage, a model picks the moments, the frame follows the speaker's face into 9:16, captions appear with the words, and a separate evidence check rejects any script that invents a claim. Since November it also lip-syncs my own face for my own content | Python, faster-whisper on CUDA, Nebius (Qwen, Kimi), FFmpeg/libass, MuseTalk |
| **[kaolin-rag](https://github.com/Danila1801/kaolin-rag)** <br> [live](https://kaolin-rag.vercel.app) | Retrieval-augmented QA over a real document set, with its own eval harness: **hit@5 100%, MRR 0.964** on an 18-question test set, and a measured refusal threshold so it says "I don't know" instead of guessing | TypeScript, NVIDIA NIM embeddings, pgvector, Neon Postgres |


## OblastZero

A Unity 6 roguelite I build when I want to stop thinking about web apps.
Day after day in a bunker after everything went wrong: you send people out,
they bring back only what they can carry, and the day ends whether you were
ready or not. [Source](https://github.com/Danila1801/OblastZero).

```
   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
   │  SCAVENGE   │ ──▶ │   BUNKER    │ ──▶ │   DAY END   │
   │  3D, timed  │     │  2D events  │     │   resolve   │
   └─────────────┘     └─────────────┘     └─────────────┘
          ▲                                       │
          └───────────────────────────────────────┘
                     repeat; endings open from day 15


   SITES     [1] GRAIN DEPOT   [2] CENSUS OFFICE   [3] RESERVOIR
             fixed layouts, each emitted by a Python generator
             that reproduces the scene file byte for byte

   SEED      events, loot rolls and mutant spawns all draw from
             the run seed and survive save and load, so a seed
             replays the run and reproduces a bug

   CREW      MARINA  12 kg  ·  YURI  15 kg  ·  SASHA  19 kg
             carry weight is the whole economy; who you send
             decides what comes home

   ENDINGS   STABILIZATION    Scale Society at +60 or more, day 15 on
             RELIEF           Cordon at +60 or more, day 15 on
             ADAPTATION       Kafedra at +60 or more, day 15 on
             INDEPENDENT      day 25 on, no faction at +60, none hunted

   META      traits -> anomalies -> mutants -> expeditions -> artifacts
             21 achievements and 15 stats wired to Steamworks
```

143 C# scripts on URP. The interesting constraint is determinism: the run is
seeded and replayable, so a seed is a bug report.

## Web projects

| Project | What it is | Stack | Status |
|---|---|---|---|
| **[Kaolin](https://github.com/Danila1801/Kaolin)** <br> [live](https://kaolin18.vercel.app) | Four-language studio site: live WebGL scene, streaming AI assistant grounded in the studio's own documents, password-gated admin dashboard with lead capture | Next.js 16, React 19, TypeScript, three.js/GLSL, Groq, Neon Postgres, Upstash, TinaCMS | Live |
| **[kaolin-rag](https://github.com/Danila1801/kaolin-rag)** <br> [live](https://kaolin-rag.vercel.app) | Retrieval-augmented QA with a real eval harness, MMR diversification and a measured refusal threshold | TypeScript, NVIDIA NIM, pgvector, Neon Postgres | Measured |
| **[Portativ SRL](https://github.com/Danila1801/PortativSRL)** <br> [live](https://portativ-srl.vercel.app) | Bilingual site for a Romanian electrical contractor. Real client work: local SEO, JSON-LD, and a document assistant that cites its sources or says it doesn't know | Next.js 15, TypeScript, Neon Postgres, Resend, JSON-LD | Live, continuing |
| **[Nook](https://github.com/Danila1801/Nook)** <br> [live](https://nook-liard.vercel.app) | Installable wellness PWA. 45 guided rituals across 5 categories, scheduling engine, four locales, offline support, push reminders, no backend and no gamification | React 19, Vite, PWA, Web Push, Web Audio | In progress |
| **[kaolin-demo-clinic](https://github.com/Danila1801/kaolin-demo-clinic)** <br> [live](https://kaolin-demo-clinic.vercel.app) | Clinic intake assistant that is explicit about not diagnosing. Server-side keys, per-IP rate limiting, streaming replies | Next.js 16, Groq, Upstash | Live |
| **[kaolin_classic](https://github.com/Danila1801/kaolin_classic)** <br> [live](https://kaolin-classic.vercel.app) | The same product built again without 3D: lighter, faster, four locales. The same brief under different constraints | Next.js 16, next-intl, Tailwind v4 | In progress |

Also **[yt_to_md](https://github.com/Danila1801/yt_to_md)**, a Python tool that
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

**Also** three.js / WebGL / GLSL shaders, Unity 6 URP and C# gameplay systems,
deterministic procedural generation, PWAs and service workers,
internationalisation (four locales, including Cyrillic and Romanian diacritics),
accessibility to WCAG AA

## Spoken languages

English, Dutch, Romanian, Russian

## Elsewhere

Amsterdam. Reach me through
[kaolin18.vercel.app](https://kaolin18.vercel.app), the studio I run with my
father, where most of the work above comes from.
