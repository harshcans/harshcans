<div align="center">

<!-- Animated header: waving gradient banner with fade-in name -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1120,50:1E3A8A,100:2563EB&height=205&section=header&text=Harsh%20Singh&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Full-Stack%20%C2%B7%20Backend%20Developer&descSize=19&descAlignY=58" width="100%" alt="Harsh Singh — Full-Stack and Backend Developer" />

<!-- Typing animation: adapts cleanly to light and dark mode -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&duration=3200&pause=1100&color=60A5FA&center=true&vCenter=true&width=660&height=40&lines=React+%C2%B7+Next.js+%C2%B7+Node.js+%C2%B7+PostgreSQL+%C2%B7+MongoDB;Secure+auth+%C2%B7+Real-time+apps+%C2%B7+Event-driven+APIs;Automated+tests+%C2%B7+CI%2FCD+%C2%B7+Shipping+to+production">
  <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&duration=3200&pause=1100&color=2563EB&center=true&vCenter=true&width=660&height=40&lines=React+%C2%B7+Next.js+%C2%B7+Node.js+%C2%B7+PostgreSQL+%C2%B7+MongoDB;Secure+auth+%C2%B7+Real-time+apps+%C2%B7+Event-driven+APIs;Automated+tests+%C2%B7+CI%2FCD+%C2%B7+Shipping+to+production">
  <img alt="React, Next.js, Node.js, PostgreSQL, MongoDB. Secure auth, real-time apps, event-driven APIs." src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&duration=3200&pause=1100&color=2563EB&center=true&vCenter=true&width=660&height=40&lines=React+%C2%B7+Next.js+%C2%B7+Node.js+%C2%B7+PostgreSQL+%C2%B7+MongoDB;Secure+auth+%C2%B7+Real-time+apps+%C2%B7+Event-driven+APIs;Automated+tests+%C2%B7+CI%2FCD+%C2%B7+Shipping+to+production">
</picture>

<br>

[![Portfolio](https://img.shields.io/badge/Portfolio-harshsingh.vercel.app-2563EB?style=flat-square)](https://harshsingh.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%2Fin%2Fharshcans-0A66C2?style=flat-square)](https://www.linkedin.com/in/harshcans)
[![Email](https://img.shields.io/badge/Email-harshcans%40gmail.com-1E293B?style=flat-square)](mailto:harshcans@gmail.com)

</div>

<br>

## About

I'm a full-stack and backend developer based in India (B.Tech CS). My work spans responsive React interfaces, real-time Socket.IO messaging, hardened REST APIs, and ML-backed services—built end-to-end from schema design to live deployment.

I care about **clean API contracts, strict input validation, automated testing, and simple, dependable software**.

- **Currently:** Building [HookFlow](https://github.com/harshcans/hookflow) (Node.js 24, PostgreSQL, Prisma 7, Redis/BullMQ, Jest + Supertest CI) and expanding into TypeScript
- **Open source:** Contributor to [jdhart81/verge-common](https://github.com/jdhart81/verge-common/pull/149)
- **Open to:** Full-time SDE and internship roles

<br>

## Featured projects

<table>
<tr>
<td valign="top" width="50%">

<a href="https://github.com/harshcans/chat-application">
  <img src="./assets/card-chat.svg" width="100%" alt="Real-Time Chat Application" />
</a>

### [Real-Time Chat Application](https://github.com/harshcans/chat-application)

Real-time messaging backend and client featuring email OTP verification, JWT access/refresh rotation, and membership-checked Socket.IO rooms.

<a href="https://github.com/harshcans/chat-application">
  <img src="./assets/btn-github.svg" width="100%" alt="View Real-Time Chat Application on GitHub" />
</a>

</td>
<td valign="top" width="50%">

<a href="https://github.com/harshcans/educans">
  <img src="./assets/card-educans.svg" width="100%" alt="Educans" />
</a>

### [Educans](https://github.com/harshcans/educans)

Education-resources web app with in-browser PDF rendering via pdf.js, client-side OCR using Tesseract.js, and Firebase/Supabase integrations.

<a href="https://github.com/harshcans/educans"><img src="./assets/btn-github-half.svg" width="49%" alt="View Educans on GitHub" /></a>
<a href="https://educans.vercel.app/"><img src="./assets/btn-live-half.svg" width="49%" alt="Open Educans Live Demo" /></a>

</td>
</tr>
<tr>
<td valign="top" width="50%">

<a href="https://github.com/harshcans/hookflow">
  <img src="./assets/card-hookflow.svg" width="100%" alt="HookFlow" />
</a>

### [HookFlow](https://github.com/harshcans/hookflow)

Event-ingestion and webhook delivery platform built with Express 5, PostgreSQL + Prisma 7, Redis/BullMQ, Docker, and Jest + Supertest CI.

<a href="https://github.com/harshcans/hookflow">
  <img src="./assets/btn-github.svg" width="100%" alt="View HookFlow on GitHub" />
</a>

</td>
<td valign="top" width="50%">

<a href="https://github.com/harshcans/EcoSort-Ai">
  <img src="./assets/card-ecosort.svg" width="100%" alt="EcoSort AI" />
</a>

### [EcoSort AI](https://github.com/harshcans/EcoSort-Ai)

AI waste classification system pairing a FastAPI + TensorFlow/Keras CNN service with an OTP-authenticated, rate-limited Express API and Jest tests.

<a href="https://github.com/harshcans/EcoSort-Ai">
  <img src="./assets/btn-github.svg" width="100%" alt="View EcoSort AI on GitHub" />
</a>

</td>
</tr>
</table>

<p align="right">
  <a href="https://github.com/harshcans?tab=repositories"><b>Browse all repositories →</b></a>
</p>

<details>
<summary><b>How the chat application works</b> (architecture)</summary>

<br>

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant API as Express REST API
    participant DB as MongoDB
    participant WS as Socket.IO

    C->>API: Register (name, email, password)
    API->>DB: Store user with hashed password
    API-->>C: Email OTP
    C->>API: Verify OTP, then log in
    API-->>C: JWT access + refresh tokens
    C->>API: Load conversations and message history
    C->>WS: Connect with access token (handshake auth)
    C->>WS: joinConversation (membership checked)
    C->>WS: sendMessage (validated & persisted)
    WS-->>C: newMessage broadcast to room
```

</details>

<br>

## Tech stack

<table>
<tr>
<td width="150"><b>Front end</b></td>
<td>

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

</td>
</tr>
<tr>
<td><b>Back end</b></td>
<td>

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

</td>
</tr>
<tr>
<td><b>Data &amp; infra</b></td>
<td>

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)

</td>
</tr>
<tr>
<td><b>Testing &amp; tools</b></td>
<td>

![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

</td>
</tr>
</table>

<sub>Also used: HTML/CSS · Mongoose · BullMQ · Zod · TensorFlow/Keras · Cloudinary · bcrypt · Nodemailer · pdf.js · Tesseract.js</sub>

<br>

## How I build

- **Security by default:** bcrypt password hashing, email OTP verification, JWT access/refresh rotation, rate limiting, and authorization checks across both REST routes and WebSocket channels.
- **Resilient APIs:** strict request validation, `X-Request-Id` tracing, graceful shutdowns, consistent error responses, and Postman collections.
- **Tested & shipped:** Jest + Supertest suites wired into GitHub Actions CI alongside live deployments on Vercel.

<br>

## Get in touch

Always open to talking about full-stack engineering, backend architecture, open source, or SDE/internship opportunities.

[Portfolio](https://harshsingh.vercel.app) · [LinkedIn](https://www.linkedin.com/in/harshcans) · [Email](mailto:harshcans@gmail.com)

<div align="center">

<!-- Animated footer to match the header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1120,50:1E3A8A,100:2563EB&height=90&section=footer" width="100%" alt="" />

</div>
