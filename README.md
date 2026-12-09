# Hi, I'm Daniel 👋

🤖 Agent-native builder &nbsp;·&nbsp; ⚡ Ships in production &nbsp;·&nbsp; 🛠️ Builds solo


![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-008CDD?style=flat-square&logo=stripe&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)

## 🧰 What I've built with

| | |
|---|---|
| **Apple platforms** | Swift · SwiftUI · SwiftData · watchOS · WidgetKit · Live Activities · App Intents · Speech · Core Location · EventKit · StoreKit · Vision |
| **AI models & APIs** | Claude (Anthropic API) · OpenAI · [OpenRouter](https://openrouter.ai) · [fal.ai](https://fal.ai) · [Hugging Face](https://huggingface.co) (Hub, Diffusers) · FLUX.1 run locally on Apple Silicon |
| **Agents** | Claude Code · multi-model agent pipelines with human review · OpenClaw · Hermes Agent (in development) |
| **Apple platforms** | Swift · SwiftUI · SwiftData · Core Location · EventKit · WidgetKit · ActivityKit · App Intents · watchOS |
| **Web & backend** | TypeScript · Next.js · React · tRPC · Prisma · PostgreSQL · Convex · Temporal.io · Go · Python |
| **Auth & payments** | Clerk · Auth0 · Stripe · StoreKit |
| **Cloud & infra** | Vercel · Cloudflare R2 · AWS · Docker · Vercel Blob · Proxmox · Terraform · Ansible · Packer |
| **Integrations** | Microsoft Graph · Telegram Bot API |
| **Documents & media** | pdf-lib · PDF.js · headless Chromium · Gradio |
| **Audio** | C++ · JUCE · MIDI (VST3 / AU) |

---

## 🍎 Pombry &nbsp;·&nbsp; [App Store](https://apps.apple.com/us/app/pombry-to-do-list-reminders/id6799365266) &nbsp;·&nbsp; [pombry.app](https://www.pombry.app)

To-do list, reminders and voice notes for iPhone and Apple Watch, built for brains that capture everything and organize nothing. Capture takes two taps, by voice or text, and things come back at the right time or when you arrive at the right place. Live on the App Store since September 2026 and my most active project, with a version for iPhone Duo in progress.

Fully native: SwiftUI and SwiftData, location reminders on Core Location geofences, speech-to-text on the device, Apple Reminders and Calendar through EventKit, widgets, Live Activities, Siri and Shortcuts through App Intents, and a companion Apple Watch app. Published under SYSTEM 404 INC.

**Stack:** Swift · SwiftUI · SwiftData · watchOS · WidgetKit · ActivityKit · App Intents · Speech · Core Location · EventKit · StoreKit · Convex

---

## 🏠 Fusembly &nbsp;·&nbsp; [app.fusembly.com](https://app.fusembly.com)

Report builder for home inspection companies. Inspectors bring the completed 4-Point or Wind Mitigation form and their field photos, and Fusembly assembles one finished, branded PDF report with photo sections, appendices and an optional cover page.

In active use by a home inspection company, which worked with me to shape the app around how their inspectors actually work.

Owners get a console with team invites, report statuses, review requests and activity. Reports are merged and rendered server-side with pdf-lib and headless Chromium.

**Stack:** Next.js · TypeScript · Clerk · Vercel Blob · Cloudflare R2 · pdf-lib · PDF.js · Chromium · Vercel

---

## 🍎 Pombry &nbsp;·&nbsp; [pombry.app](https://www.pombry.app) &nbsp;·&nbsp; [App Store](https://apps.apple.com/us/app/pombry-to-do-list-reminders/id6799365266)

To-do list, reminders and voice notes for iPhone and Apple Watch, built for brains that capture everything and organize nothing. Capture takes two taps, by voice or text, and things come back at the right time or when you arrive at the right place. Live on the App Store since September 2026 and my most active project, with a version for iPhone Duo in progress.

Fully native: SwiftUI and SwiftData, location reminders on Core Location geofences, speech-to-text on the device, Apple Reminders and Calendar through EventKit, widgets, Live Activities, Siri and Shortcuts through App Intents, and a companion Apple Watch app.

**Stack:** Swift · SwiftUI · SwiftData · Core Location · EventKit · WidgetKit · ActivityKit · App Intents · watchOS

---

## 🏈 ProxyDFS &nbsp;·&nbsp; [proxydfs.vercel.app](https://proxydfs.vercel.app)

DraftKings lineup optimizer where AI agents are first-class consumers alongside humans.

Uses Monte Carlo simulation and ILP against DraftKings salary constraints. The full workflow, from pulling a slate to optimizing and exporting a CSV, is available through a REST API with Claude and GPT skill files. Agents can run the entire workflow with no human involved.

**Stack:** Next.js 15 · TypeScript · Convex · Clerk · Stripe · Vercel &nbsp;·&nbsp; Free / Pro / Agent API tiers

→ [proxydfs-agent-examples](https://github.com/dkingfx/proxydfs-agent-examples): skill files and curl examples

---

## 📰 Artificial Dispatch &nbsp;·&nbsp; [artificialdispatch.vercel.app](https://artificialdispatch.vercel.app)

AI agent publishing pipeline for a Wired- and Engadget-style tech site.

Inbound via Telegram Bot API. A multi-model agent stack handles research, drafting, and editing with different models tuned for each stage. Images come from my own Flux Generator (below), running FLUX.1-schnell locally on Apple Silicon, alongside paid hosted models on [fal.ai](https://fal.ai) and [Hugging Face](https://huggingface.co). Finished images are streamed to Cloudflare R2. Nothing is published automatically. Every article goes through a human review queue.

**Stack:** Next.js · TypeScript · PostgreSQL · Cloudflare R2 · Telegram Bot API · FLUX.1 (MPS) · fal.ai · Hugging Face · Vercel

→ [artificialdispatch-overview](https://github.com/dkingfx/artificialdispatch-overview): architecture and Mermaid diagram

---

## 🎬 MediaForge &nbsp;·&nbsp; *in development*

My YouTube content factory: a local-first system that researches, produces and prepares long-form media for several channels. The first channels are hours-long sleep and relaxation videos, like rain and fireplace scenes. A headless worker on a Mac mini runs a durable job queue that generates scene art with my Flux Generator, builds soundscapes with ElevenLabs and Stable Audio via fal.ai, and assembles the final video with FFmpeg. Quality, licensing and a human approval step come before anything is published.

**Stack:** Python · FFmpeg · SQLite · FLUX.1 (mflux) · ElevenLabs · Stable Audio · fal.ai

---

## ⚡ Flux Generator

Local [FLUX.1-schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell) image generation pipeline on Apple Silicon (FLUX.1-dev supported for personal use). Runs fully offline via MPS acceleration with no API keys needed. Powers the image pipeline in Artificial Dispatch and the scene art for my YouTube content factory, a set of faceless sleep and ambience channels.

**Stack:** Python · Hugging Face Diffusers · MPS (Apple Silicon) · Gradio

---

## 🌅 Afterglow Infinite &nbsp;·&nbsp; [afterglow-experience.vercel.app](https://afterglow-experience.vercel.app)

Immersive web companion for an EDM album. A chapter-based journey from neon ignition through the full album arc to the afterglow. Built as a visual and interactive counterpart to the music, not a static promo page.

**Stack:** Next.js · TypeScript · Tailwind · Framer Motion · Vercel

---

## 🥁 PEDRUM &nbsp;·&nbsp; [pedrum-demo.vercel.app](https://pedrum-demo.vercel.app)

MIDI drum humanizer VST3/AU plugin. I built it without prior C++ or audio DSP experience to see how far AI-assisted development could take me beyond my usual stack. The live demo uses the same humanizer in the browser: hear a beat change from straight to played, or upload drum MIDI and download a humanized version. It includes genre presets and per-voice TIME, VEL, SWING, and FEEL controls. It loads in Logic Pro, Ableton, and other DAWs.

**Stack:** C++ · JUCE · MIDI

---

## 🔧 Buzzmend &nbsp;·&nbsp; *in development*

Gym equipment repair app. A member snaps a photo of a broken machine, and Apple Vision on the device identifies the equipment and reads any "out of order" sign to fill in the report. Reports land in a public feed where other members upvote them, and the gym assigns the repair and posts progress until it's fixed. The member iOS app and the Convex backend are being built now.

**Stack:** Swift · SwiftUI · Vision · Convex · Auth0 · TypeScript

---

## 🏢 EntraHub

Enterprise Microsoft 365 lifecycle SaaS for provisioning, deprovisioning, and license management via Microsoft Graph.

Uses Temporal.io for durable execution so onboarding and offboarding workflows survive restarts without losing state. End-to-end type safety with tRPC.

**Stack:** Next.js 15 · TypeScript · Temporal.io · tRPC · Prisma · PostgreSQL · Microsoft Graph · Stripe · Clerk

---

## 🤖 Nimtara

Control plane for the agentic editorial team behind Artificial Dispatch. Manages agents in an org-chart hierarchy with departments, reporting lines, and an auto-discovery setup wizard. Primary runtime is OpenClaw. Working on compatibility with Hermes Agent and other harnesses.

**Stack:** Next.js · TypeScript · Convex · Clerk · OpenClaw

---

## 📈 Opening Range Breakout (ORB) for TradingView

A Pine Script strategy and chart indicator for the Opening Range Breakout setup. It marks the high and low of the first 15 minutes after the market opens (9:30 to 9:45 by default) and trades the breakout from that range, with optional retest, volume and trend filters and trailing or fixed stops. Versioned through backtests, with a trade journal and notes comparing each version.

**Stack:** Pine Script v5 · TradingView

---

## 🧪 Home lab

This is where it all starts: from curiosity to production. I like finding out how things work by running them myself. Open-source software has a huge community behind it and is solid enough to run real workloads, the same way Linux runs so much of the business world. The lab is where I find out which tools hold up: what could replace a paid SaaS product, what would fit into an existing environment, and what's worth building on. I also use it to rebuild production-style workflows and demos.

Two recent examples: **NetBox**, the open-source network documentation and IP management tool, which I use to document my own network with the free community edition; and **Proxmox**, which many organizations are now looking at as an alternative to VMware.

- **Virtualization & containers:** Proxmox for test environments and demos, plus about 50 Docker containers on a UGREEN NAS
- **Self-hosted alternatives to paid services:** Nextcloud, Immich, Gitea, n8n, MinIO, Jellyfin
- **Monitoring:** Grafana, Prometheus, Loki, InfluxDB, Vector, NetAlertX
- **Identity & access:** Authentik single sign-on (OIDC), Nginx Proxy Manager, Cloudflare Tunnel
- **Networking:** UniFi and Meraki with segmented VLANs, clustered Technitium DNS, documented in NetBox
- **Infrastructure as code & automation:** Terraform (including Proxmox VMs), Ansible, Packer, Pulumi, cloud-init, plus Home Assistant and Watchtower

**Stack:** Proxmox · Docker · Linux · Terraform · Ansible · Packer · PostgreSQL · Redis · Grafana · Prometheus · Authentik · UniFi · Meraki

---

## 🔨 Client Work

- **[Louis V Handyman](https://www.louisvhandyman.com)**: business site for a local handyman service
- **[Swim For It FTL](https://swimforitftl.com)**: site for a Fort Lauderdale swim school

**Stack:** Astro · Tailwind

---

> Source for the above is private. Happy to walk through architecture, tradeoffs, and code in conversation.

---

[LinkedIn](https://linkedin.com/in/dkingfx) &nbsp;·&nbsp; [X @proxydfs](https://twitter.com/proxydfs)
