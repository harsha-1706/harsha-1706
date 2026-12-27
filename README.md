<div align="center">

# Harsha

**B.Tech CSE Student · Aspiring Full-Stack Developer · Hyderabad, India**

Building reliable, database-backed web applications with clean architectures and practical user workflows.

<p>
  <a href="https://www.linkedin.com/in/harshavardhan-varma/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://leetcode.com/u/Harsha0_0/">
    <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" />
  </a>
  <a href="mailto:harsha68699@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

</div>

---

## About Me

I am **Harshavardhan Varma (Harsha)**, a B.Tech Computer Science & Engineering student based in Hyderabad focused on full-stack web development and relational backend engineering.

My development journey has progressed from foundational JavaScript and Node.js/MySQL academic systems to building and deploying multi-role web applications using **Next.js**, **React**, **Express.js**, **PostgreSQL (Supabase)**, and **Vercel**. Across my projects, I enjoy designing normalized schemas, database-enforced access controls, REST APIs, and interactive data visualizations—while practicing data structures and algorithms on LeetCode.

---

## Featured Projects

### 1. TransitOps — Smart Transport Operations Platform

[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github)](https://github.com/harsha-1706/TransitOps-Smart_Transport_Operations_Platform)
[![Live Demo](https://img.shields.io/badge/Live_App-Vercel-000000?style=flat-square&logo=vercel)](https://transitops-platform-one.vercel.app)

A full-stack, role-based fleet and transport operations platform built to replace fragmented spreadsheets with centralized lifecycle management across vehicles, drivers, trips, maintenance, fuel, expenses, and operational analytics.

- **Implemented Features:**
  - **Role-Based Access Control:** Four operational roles (`Manager`, `Safety Officer`, `Dispatcher`, `Financial Analyst`) enforced via Supabase Auth, PostgreSQL Row Level Security (RLS), and a Manager-only `admin-users` Deno/TypeScript Edge Function.
  - **Transactional Dispatch & Safety Guards:** PostgreSQL RPCs using row-level locking (`FOR UPDATE`) and partial unique indexes to prevent concurrent vehicle/driver double-booking and block dispatch for expired licenses or `In Shop` vehicles.
  - **Operations & Reporting Modules:** Live dashboard KPIs, vehicle/driver registries, maintenance workshop tracking, fuel/expense logs, interactive Chart.js reports, and CSV / Excel (`.xls`) exports.
- **Simulated / Estimated Functionality:**
  - Route previews (`geo-route` Edge Function with Nominatim and OSRM) fall back to estimated Indian hub corridors (`js/geo.js`), and vehicle telemetry uses simulated GPS pings (`record_simulated_location`) rather than live hardware tracking.
- **Tech Stack:** HTML5, CSS3, JavaScript (ES Modules), Supabase (PostgreSQL 17, Auth, RLS, Edge Functions), Leaflet.js, Chart.js, Vercel.

---

### 2. TrafficPulse

[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github)](https://github.com/harsha-1706/TrafficPulse)
[![Live Demo](https://img.shields.io/badge/Live_Web_App-Vercel-000000?style=flat-square&logo=vercel)](https://trafficpulse-web.vercel.app)
[![API Health](https://img.shields.io/badge/REST_API-Health_Check-0F766E?style=flat-square&logo=express)](https://trafficpulse-api.vercel.app/api/v1/health)

A Mobility Tech traffic analytics, demand simulation, statistical forecasting, and experimental ML prediction platform built by **Team TRINETRA-X** for **YUGMORA '26** (where I served as repository owner and led **Backend & Database** development).

- **Implemented Features:**
  - **Control Tower Frontend:** 7-route Next.js App Router application (`/`, `/dashboard`, `/junctions`, `/analytics`, `/turning-patterns`, `/forecasting`, `/simulation`) with interactive Leaflet corridor maps and Recharts time-series visualizations.
  - **Modular REST API:** 23-endpoint Express.js backend (`routes -> controllers -> services -> repositories`) with OpenAPI 3.1.0 documentation and serverless Vercel deployment.
  - **PostgreSQL Database Layer:** 7 normalized tables, 4 SQL migrations, 8 `SECURITY INVOKER` RPCs, and strict RLS (`default-deny` for `anon`/`authenticated`).
  - **ML Inference & Grounded Explanations:** Offline Python 3 training pipeline (`ml/pure_ml.py`) exporting a serialized Ridge Regression model (`traffic_ml_model_v1.json`) for in-process Node.js inference, paired with a deterministic analytics fallback explainer.
- **Simulated / Experimental Functionality:**
  - Traffic observations (`isSimulated: true`) and short-term statistical/ML forecasts (`isPredicted: true`) operate on synthetic 15-minute data inspired by the Bengaluru Mobility Challenge 2024 rather than live CCTV feeds or official city traffic sensors.
- **Tech Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS 4, Node.js, Express.js, Supabase PostgreSQL, Leaflet.js, Recharts, Python 3, Vercel, GitHub Actions.

---

## Skills & Technologies

| Category | Verified Technologies |
| --- | --- |
| **Languages** | JavaScript (ES6+), TypeScript, Python, SQL / PLpgSQL, Java, HTML5, CSS3 |
| **Frontend** | React, Next.js, Tailwind CSS, Leaflet.js, Chart.js, Recharts, Vite |
| **Backend & APIs** | Node.js, Express.js, REST APIs, JWT Authentication, Supabase Edge Functions |
| **Databases & BaaS** | PostgreSQL (Supabase, RLS, RPCs), MySQL, SQLite, Firebase |
| **Tools & Platforms** | Git, GitHub, GitHub Actions, Vercel, OpenAPI, Maven, npm / pnpm |

---

## GitHub Activity

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=harsha-1706&theme=github-dark-blue&hide_border=true" alt="GitHub Streak Stats for harsha-1706" />
</div>
