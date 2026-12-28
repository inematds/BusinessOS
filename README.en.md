# BusinessOS

[![BusinessOS: your company on a single screen](guia/assets/banner-en.jpg)](https://inematds.github.io/BusinessOS/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

> **Notice from INEMA: this is a foundation, not a ready-made system.** This is a fork of the open project [Miosa-osa/BusinessOS](https://github.com/Miosa-osa/BusinessOS), created by Miosa (Apache 2.0 license). **INEMA has not installed or tested it yet.** Compared with the original, we have only added this opening block, the READMEs in English and Spanish, the `guia/` folder and its publication.

## What it is

BusinessOS is an open program that brings clients, projects, tasks and AI agents together in a desktop on your computer. It is for people who run a business and are tired of looking for each thing in a different place. It comes empty: the structure is there, and you enter the data and create the windows for your business. To install it, you need programming experience or someone technical nearby. INEMA has not tested it yet: what is written here comes from Miosa's documentation and code.

## 📖 User guide

Full guide: **https://inematds.github.io/BusinessOS/guia/en/**

## Ask your AI to do it with you

```
Read the repository https://github.com/inematds/BusinessOS (README.md, AGENTS.md and docs/development/DEVELOPER_QUICKSTART.md). It is an open foundation from Miosa that INEMA has not tested yet.
1. Explain to me in plain language what it already includes, what comes empty and what it does not do.
2. Help me plan a single module for my business. One question at a time: what the work is, who takes part, what gets stored, who decides and which tools I already use. Then write the one-page module plan.
3. Tell me whether this computer has what the installation requires and what is missing. Do not install or change anything before I say yes.
4. Once I say yes: download it into a test folder, follow the installation in the README and check that everything came up. If something fails, show me the actual error, without saying it worked.
5. Confirm that the AI is configured to run on my machine and warn me before using any paid service or key.
Use only made-up data. Do not register any real client.
```

## How much it costs

The guide and the program are free. With the AI on your machine, there are no usage charges, but you need a computer that can handle it. If you choose an online AI, the service may charge per use: check the price on the official website. The ready-made request uses your Claude or ChatGPT plan.

- **🧠 AI by subscription:** Claude Code or Codex reads, explains and installs once you say yes. It counts toward your plan's usage limit.
- **⚙️ Program on your machine:** screens, records, memory and, if you install Ollama, the local AI.
- **🔌 Service API (optional):** Ollama Cloud, Anthropic or Groq, with your own key. Choose it in `AI_PROVIDER`, in the `desktop/backend-go/.env` file.

## What's in the kit

This kit is for building your company's system, with people and AI agents on the same screen. For that, you get:

**Miosa's program**

- **Desktop:** opens each part of the company in a window.
- **Modules:** 38 in the code, 15 already enabled in a new workspace.
- **Module builder:** creates the window your business is missing.
- **Company memory (`optimal-engine/`):** stores what is known, along with its source, for people and agents.
- **People and roles:** separates those who administer from those who only take part.

**And what comes with it**

- **Guided installer (`make onboard`):** checks what is missing and prepares the first launch.
- **Instructions for agents (`AGENTS.md`):** tell your AI what to read before making changes.
- **Miosa's documentation and tests:** in English, for those who are going to change the code.
- **Guide and ready-made request:** made by INEMA, in Portuguese, English and Spanish.

---

## Technical installation

Summary of Miosa's documentation. **INEMA has not run these commands.** The original instructions are for macOS; the code has adjustments for Linux.

| You need | Required version |
|---|---|
| Node.js | 22 or newer |
| pnpm | 9.15.4 |
| Go | 1.26.2 |
| PostgreSQL | 14 or newer |
| Redis | 7 or newer |
| Elixir and Mix | current stable |
| Python | 3 |

The local AI uses Ollama, installed separately. The installer also requires `curl` and OpenSSL.

**Which AI is in use.** The server reads `AI_PROVIDER` first from the environment and then from `desktop/backend-go/.env`. The example file sets `ollama_local`, and the installation preserves the choice in an existing `.env`. If it is missing from both places, the default is `ollama_cloud`. In any case, a provider without its corresponding key falls back to local Ollama.

## The process, from start to finish

1. 🧠 Plan a single module, using the request above. You don't need to install anything.
2. ⚙️ Download: `git clone https://github.com/inematds/BusinessOS.git && cd BusinessOS`
3. ⚙️ First installation: `make onboard`
4. ⚙️ Check the services: `make dev-local-verify`
5. 🧠 Open `http://localhost:5273/register` and create the local account.
6. 🧠 Confirm `AI_PROVIDER` in `desktop/backend-go/.env` before registering anyone.
7. ⚙️ Day to day: `make dev-local` to start and `make dev-local-stop` to stop.

## More at INEMA.CLUB

Guide: https://inematds.github.io/BusinessOS/guia/en/ · Portal: https://inema.club

The original README, by Miosa, is in English at the end of [README.md](README.md).
