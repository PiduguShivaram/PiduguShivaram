<div align="center">

# Pidugu Shivaram

**B.Tech CSE @ Kakatiya University College of Engineering & Technology (KUCE&T)**  
*Full-Stack Systems · Evidence-Grounded AI · Interactive 3D Web*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-shivarampidugu-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shivarampidugu)
[![Email](https://img.shields.io/badge/Email-pidugushivaram%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pidugushivaram@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-PiduguShivaram-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PiduguShivaram)
[![Location](https://img.shields.io/badge/India-KUCE%26T-138808?style=for-the-badge)](#)

</div>

---

## Engineering Focus

I build **deterministic, provenance-first systems** and **expressive 3D web interfaces**. Across climate intelligence, financial document analysis, developer tooling, and WebGL experiences, my focus is keeping outputs grounded in verifiable data rather than guesswork:

- **Zero-Fabrication Data Pipelines** — Missing sensor or model fields stay explicitly absent (`None` / `INSUFFICIENT_MODELS`) instead of being masked with synthetic defaults.
- **Evidence-Cited AI** — Outputs trace back to source coordinates, OCR bounding boxes, or authoritative observational datasets before reaching the user.
- **Motion & Spatial Interfaces** — Combining Next.js, Vite, Three.js, GLSL shaders, GSAP, and Lenis for responsive, interactive frontend experiences.

---

## Featured Systems & Repositories

### Flagship Platforms & AI Tooling

| Project | Summary | Core Stack |
| :--- | :--- | :--- |
| [**SKYGUARD**](https://github.com/PiduguShivaram/SKYGUARD) | Predictive climate, multi-model weather consensus (ECMWF IFS, NOAA GFS, DWD ICON, UKMO, JMA), MOS error correction, CAP 1.2 emergency alerts (Telegram & VAPID Web Push), and gated Farmer Mode. | `TypeScript` `Python` `FastAPI` `Next.js` `Supabase` `Leaflet` `Playwright` |
| [**BEFORE_YOU_PAY_SYS**](https://github.com/PiduguShivaram/BEFORE_YOU_PAY_SYS) | Phone-first AI financial decision-support platform that inspects bills, quotations, invoices, and contracts using spatial OCR pointers, local SQLite RAG, and non-committal, citation-backed guardrails. | `Python` `FastAPI` `Next.js` `TypeScript` `Groq` `Tesseract.js` `pytest` |
| [**inkwell**](https://github.com/PiduguShivaram/inkwell) | Architecture compiler & developer workspace *(iQOO Hackathon 2026)*. Validates Graph IR topologies, deterministically compiles runnable Docker Compose stacks, and probes live `/health` telemetry. | `TypeScript` `Next.js` `Docker` `Vitest` `Kotlin` `Python` |
| [**terrtask**](https://github.com/PiduguShivaram/terrtask) | Observational cyclone & geospatial intelligence prototype combining NOAA NCEI IBTrACS best-track records, NASA GIBS MODIS Terra imagery, and ECMWF ERA5 reanalysis. | `TypeScript` `Next.js` `React` `Leaflet` `Tailwind CSS` |

### Interactive 3D & Creative Web

| Project | Summary | Core Stack |
| :--- | :--- | :--- |
| [**silva**](https://github.com/PiduguShivaram/silva) | Interactive 3D web experience powered by React Three Fiber, custom GLSL shaders, post-processing effects, and choreographed scroll animations. | `TypeScript` `Next.js` `Three.js` `GLSL` `GSAP` `Lenis` |
| [**ms-track-tyres**](https://github.com/PiduguShivaram/ms-track-tyres) | Motorcycle tyre storefront featuring interactive 3D visuals, catalogue browsing, size search, and WhatsApp enquiry workflows. | `JavaScript` `Vite` `Three.js` `GSAP` `Lenis` |
| [**Portfolio_SR**](https://github.com/PiduguShivaram/Portfolio_SR) | Interactive 3D developer portfolio built with WebGL scenes and smooth scroll choreography. | `JavaScript` `Vite` `Three.js` `GSAP` `Lenis` |

<details>
<summary><strong>Architectural Highlights Across Projects</strong></summary>

- **SkyGuard**: Synchronizes 5 NWP models on aligned 48-hour UTC forecast steps, runs a scikit-learn Ridge MOS correction pipeline, enforces Row Level Security on Supabase Realtime alert streams, and separates real observational/satellite feeds (ISRO MOSDAC, Copernicus Sentinel-2) from uncalibrated outputs.
- **Before You Pay**: Pairs a precondition checker and normalized spatial OCR bounding boxes (`0.0–1.0`) with multi-tenant SQLite RAG and curated JSON rule catalogs so every flagged fee or contract term points directly to document evidence.
- **Inkwell**: Models `service`, `queue` (Redis), `worker`, and `database` (PostgreSQL) primitives as a validated Graph IR, generating byte-for-byte reproducible Dockerfiles and `docker-compose.yml` definitions without mocking daemon or HTTP probe failures.
- **TerraTask**: Separates direct best-track observations (IBTrACS), optical satellite imagery (MODIS Terra), and model reanalysis (ERA5) with explicit scientific-language audit scripts.

</details>

---

## Tech Stack

**Languages**  
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![GLSL](https://img.shields.io/badge/GLSL-5586A4?style=flat-square&logo=opengl&logoColor=white)

**Backend, Data & AI**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

**Frontend, 3D & Motion**  
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)

**Tooling, Testing & Infra**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white)
![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=astral&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

<div align="center">

![GitHub Followers](https://img.shields.io/github/followers/PiduguShivaram?style=flat-square&logo=github&color=24292F)
![GitHub Stars](https://img.shields.io/github/stars/PiduguShivaram?affiliations=OWNER&style=flat-square&logo=github&color=24292F)

*Open to collaborating on full-stack systems, applied AI tooling, geospatial intelligence, and interactive web engineering.*

</div>
