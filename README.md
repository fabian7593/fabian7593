<p align="center">
  <a href="https://fabian7593.github.io/">
    <img src="assets/banner.svg" width="100%" alt="Fabián Rosales · Arcane Coder 777 — AI-native senior full-stack engineer, 13 years in production">
  </a>
</p>

<p align="center">
  <a href="https://fabian7593.github.io/"><img src="https://img.shields.io/badge/Portfolio-fabian7593.github.io-587abc?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/frosales-softdev/"><img src="https://img.shields.io/badge/LinkedIn-frosales--softdev-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:fabianr7593@gmail.com"><img src="https://img.shields.io/badge/Email-fabianr7593%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://x.com/ArcaneCoder7"><img src="https://img.shields.io/badge/X-%40ArcaneCoder7-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"></a>
</p>

## Hi, I'm Fabián 👋

I'm an **AI-native senior full-stack engineer** in Costa Rica (UTC−6, overlaps U.S. hours) with **13 years** shipping
production software for banking, fintech, healthcare, government and streaming.

I take products **from zero to production**: the spec comes first, AI agents build under my direction, I review every
change, and security is checked at every step, not at the end. I publish my open-source and creative work as
**Arcane Coder**.

- 🏗️ Building **[Tenshi](#-tenshi--the-open-source-ai-saas-framework)**, an open-source AI SaaS framework: backend, frontend and docs site
- 📺 Running **[Vortex](https://www.vortexvip.org/)**, my white-label streaming SaaS, in production since 2024: 4 apps, 534 API routes
- 🤖 Automating business teams with Claude Code plugins and skills: pre-sales quotes went from 4–8 hours to about 20 minutes
- 🌐 Everything else is on my portfolio: **[fabian7593.github.io](https://fabian7593.github.io/)**

---

## ⚡ Tenshi — the open-source AI SaaS framework

<img src="assets/tenshi-logo.jpg" align="right" width="220" alt="Tenshi logo">

Everything a serious SaaS needs, so you only write the business rules.

A **modular monolith**: each module is turned on or off in the configuration and talks through events and queues, so
any of them can later become a microservice.

Three repositories, one product, all open source under Apache-2.0.

🌐 **[Website and docs →](https://fabian7593.github.io/Tenshi-Website/)**

<br clear="right">

| Repository | What it is | Built with |
| --- | --- | --- |
| **[Tenshi-Backend](https://github.com/fabian7593/Tenshi-Backend)** | The API. 20+ modules: auth with 2FA and OAuth, roles, multi-tenant organizations, plans, payments (Stripe, PayPal, Tilopay), AI credits, queues, cron and files. AI built in: resumable agents, RAG with mandatory citations, MCP server and client, versioned prompts with evals and guardrails for the OWASP LLM Top 10. A generator writes a whole module from a JSON spec. | TypeScript · Express 5 · TypeORM · MariaDB/MySQL · Redis |
| **[Tenshi-Frontend](https://github.com/fabian7593/Tenshi-Frontend)** | The app. It asks the backend what it offers and shows only that. Backend-for-frontend with sealed `httpOnly` cookies, a strict CSP and no secret in the browser. Sign-in with 2FA, users, roles, audit log, three templates, five languages and an installer. | Next.js 16 · React 19 · Tailwind · Playwright |
| **[Tenshi-Website](https://github.com/fabian7593/Tenshi-Website)** | The product and docs site: the docs of both repositories, the course, the roadmap and the videos, exported as a static site. **[Open it ↗](https://fabian7593.github.io/Tenshi-Website/)** | Next.js · Fumadocs |

<sub>Spec first, then code · CI on Node.js 22, 24 and 26 · Tenshi v1 is the backend Vitalink and Vortex run on.</sub>

---

## 🚀 More of my work

| Project | What it is |
| --- | --- |
| 📺 **[Vortex](https://www.vortexvip.org/)**<br>![Private code](https://img.shields.io/badge/code-private-555?style=flat-square) | White-label streaming SaaS. Four apps (API, admin console, sign-up web app and a native app for Android TV, Fire TV, phone and tablet); one store-approved app that takes on each client's brand; load balancers that scale out. Designed, built and run by me. |
| 🎞️ **[Wizard Player](https://github.com/fabian7593/Wizard-Player)**<br>![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) | A VLC-powered video player for Android in one Jetpack Compose function. Made for the TV remote and for touch: audio and subtitle panels, continue watching, picture-in-picture, and it survives bad networks. It's the player inside Vortex. |
| 🎬 **[Cinematic Helper](https://github.com/fabian7593/cinematic-helper)**<br>[![Live](https://img.shields.io/badge/open-live_site-2ea44f?style=flat-square)](https://fabian7593.github.io/cinematic-helper/) | An interactive guide to AI video production: a prompt generator that keeps characters and locations consistent, plus a 3D camera lab. Spanish, English and Portuguese. |
| 🇨🇷 **[CRTaxes](https://github.com/fabian7593/CRTaxes2026)**<br>[![Live](https://img.shields.io/badge/open-live_site-2ea44f?style=flat-square)](https://crtaxes.vercel.app) | A tax calculator for independent workers in Costa Rica: social security, income tax and VAT, with live exchange rates and the law behind each number. |
| 📷 **[MagicalCamera](https://github.com/fabian7593/MagicalCamera)**<br>![Stars](https://img.shields.io/github/stars/fabian7593/MagicalCamera?style=flat-square) | An Android camera library in Java that reached 339 stars and 90 forks with no paid promotion, listed on Android Arsenal. Deprecated today: for new apps I recommend CameraX. |
| 🌐 **[This portfolio](https://github.com/fabian7593/fabian7593.github.io)**<br>[![Live](https://img.shields.io/badge/open-live_site-2ea44f?style=flat-square)](https://fabian7593.github.io/) | Plain HTML, CSS and JavaScript with a three.js scene. No framework and no build step, on purpose. |

---

## 🧭 How I work

- **Spec-driven development.** Specs and acceptance criteria before code. Vortex runs on 40 specs and 97 tasks.
- **AI agents, under my direction.** Claude Code skills, plugins, sub-agents and multi-agent workflows with review loops. The agents write; I decide and review.
- **Security at every step.** Least privilege, secrets out of the code, tenant isolation that fails closed, and guardrails for the OWASP LLM Top 10.
- **Ship without downtime.** GitHub Actions, PM2, NGINX and Docker, with health checks and graceful shutdown.

---

## 🛠️ Tech stack

**AI** &nbsp;
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-111?style=flat-square)
![RAG](https://img.shields.io/badge/RAG_with_citations-111?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000?style=flat-square&logo=ollama&logoColor=white)

**Backend** &nbsp;
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000?style=flat-square&logo=express&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**Frontend** &nbsp;
![Next.js](https://img.shields.io/badge/Next.js-000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Mobile & TV** &nbsp;
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Android TV](https://img.shields.io/badge/Android_TV-34A853?style=flat-square&logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-E76F00?style=flat-square)

**Data** &nbsp;
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)

**Cloud & DevOps** &nbsp;
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Ubuntu_Server-E95420?style=flat-square&logo=ubuntu&logoColor=white)

**Creative AI** &nbsp;
![Blender](https://img.shields.io/badge/Blender-E87D0D?style=flat-square&logo=blender&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000?style=flat-square)

---

## 🤝 Let's work together

Open to **remote senior roles** and to **freelance work**: APIs and SaaS architecture, web apps, native Android and
Android TV, AWS and Linux servers, and AI automation for business teams.

📬 **[fabianr7593@gmail.com](mailto:fabianr7593@gmail.com)** · 💼 **[LinkedIn](https://www.linkedin.com/in/frosales-softdev/)** · 🌐 **[Portfolio](https://fabian7593.github.io/)** · 📄 **[Resume (PDF)](https://fabian7593.github.io/assets/cv/CV-Fabian-Rosales-EN-2027.pdf)**

<p align="center"><sub>Pura vida from Costa Rica 🇨🇷</sub></p>
