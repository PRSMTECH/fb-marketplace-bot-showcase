<div align="center">

# 💬 FB Marketplace Bot

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&color=1877F2&center=true&vCenter=true&width=640&height=50&lines=Auto-Reply+to+Marketplace+DMs;Intent+Classification+Built-In;Obsidian-Backed+Listing+Source;Hand-Off+Serious+Buyers" alt="Typing SVG" />

[![Status](https://img.shields.io/badge/Status-Active_Use-10B981?style=for-the-badge&logo=statuspage&logoColor=white)](#)
[![Language](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![Automation](https://img.shields.io/badge/Browser-Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)](#)
[![API](https://img.shields.io/badge/API-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](#)
[![Model](https://img.shields.io/badge/Model-Gemini_2.0_Flash-1877F2?style=for-the-badge&logo=google&logoColor=white)](#)

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" alt="rainbow line" />

**A local-first Facebook Marketplace assistant that triages incoming buyer messages, classifies intent, and replies with listing-aware context — so the seller only has to step in when a buyer is actually serious.**

</div>

---

## 🎯 What It Is

FB Marketplace Bot reads incoming Marketplace DMs through a persistent Playwright session, classifies each buyer (tire-kicker, casual, negotiator, serious), and matches the conversation to the right listing pulled from an Obsidian vault.

Casual chatter gets a pattern-matched reply — no LLM call. Serious buyers and negotiators get a contextual reply from Gemini 2.0 Flash. Anyone clearly worth a human handoff is flagged so the seller can take over without scrolling through dozens of low-signal threads.

A FastAPI control surface exposes the bot's state and stats locally — no cloud required.

---

<details>
<summary><b>🛠️ Built With</b></summary>

| Layer | Technology |
|-------|------------|
| Language | Python 3.11+ |
| Browser Automation | Playwright 1.49+ (persistent Chromium) |
| API + CLI | FastAPI 0.115, Uvicorn 0.34 |
| Validation | Pydantic 2.10, Pydantic Settings |
| LLM | Google Gemini 2.0 Flash |
| HTTP | HTTPX 0.27 |
| Listing Source | Obsidian vault (mounted read-only) |
| Packaging | Docker, docker-compose |

</details>

<details>
<summary><b>⚠️ Operating Notes</b></summary>

Acknowledged risks: Facebook ToS, DOM-fragility from upstream UI changes, and built-in rate limiting (5–10s delays, 50-reply safety cap per session). The bot is designed to be polite to FB's surface and to the people on the other end.

</details>

---

<div align="center">

**Maintained by [@MrJPTech](https://github.com/MrJPTech)** · Part of the PRSMTECH portfolio

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,12,24&height=80&section=footer" width="100%" />

</div>
