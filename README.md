<div align="center">

<!-- Header banner: instant crisp contrast without fade delay -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1120,50:1E3A8A,100:2563EB&height=175&section=header&text=Harsh%20Singh&fontSize=50&fontColor=ffffff&fontAlignY=38&desc=Full-Stack%20%C2%B7%20Backend%20Developer&descSize=18&descAlignY=62" width="100%" alt="Harsh Singh — Full-Stack and Backend Developer" />

<!-- Typing animation: adapts cleanly to light and dark mode -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&duration=3200&pause=1100&color=60A5FA&center=true&vCenter=true&width=660&height=36&lines=React+%C2%B7+Next.js+%C2%B7+Node.js+%C2%B7+PostgreSQL+%C2%B7+MongoDB;Secure+auth+%C2%B7+Real-time+apps+%C2%B7+Event-driven+APIs;Automated+tests+%C2%B7+CI%2FCD+%C2%B7+Shipping+to+production">
  <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&duration=3200&pause=1100&color=2563EB&center=true&vCenter=true&width=660&height=36&lines=React+%C2%B7+Next.js+%C2%B7+Node.js+%C2%B7+PostgreSQL+%C2%B7+MongoDB;Secure+auth+%C2%B7+Real-time+apps+%C2%B7+Event-driven+APIs;Automated+tests+%C2%B7+CI%2FCD+%C2%B7+Shipping+to+production">
  <img alt="React, Next.js, Node.js, PostgreSQL, MongoDB. Secure auth, real-time apps, event-driven APIs." src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&duration=3200&pause=1100&color=2563EB&center=true&vCenter=true&width=660&height=36&lines=React+%C2%B7+Next.js+%C2%B7+Node.js+%C2%B7+PostgreSQL+%C2%B7+MongoDB;Secure+auth+%C2%B7+Real-time+apps+%C2%B7+Event-driven+APIs;Automated+tests+%C2%B7+CI%2FCD+%C2%B7+Shipping+to+production">
</picture>

<p>
  <a href="https://harshsingh.vercel.app"><img src="https://img.shields.io/badge/Portfolio-harshsingh.vercel.app-2563EB?style=flat" alt="Portfolio" /></a>
  &nbsp;
  <a href="https://www.linkedin.com/in/harshcans"><img src="https://img.shields.io/badge/LinkedIn-%2Fin%2Fharshcans-0A66C2?style=flat" alt="LinkedIn" /></a>
  &nbsp;
  <a href="mailto:harshcans@gmail.com"><img src="https://img.shields.io/badge/Email-harshcans%40gmail.com-1E293B?style=flat" alt="Email" /></a>
</p>

</div>

## About

I'm a full-stack and backend developer based in India (B.Tech CS). My work spans responsive React interfaces, real-time Socket.IO messaging, hardened REST APIs, and ML-backed services—built end-to-end from schema design to live deployment.

I care about **clean API contracts, strict input validation, automated testing, and simple, dependable software**.

- **Currently:** Building [HookFlow](https://github.com/harshcans/hookflow) (Node.js 24, PostgreSQL, Prisma 7, Redis/BullMQ, Jest + Supertest CI) and expanding into TypeScript
- **Open source:** Contributor to [jdhart81/verge-common](https://github.com/jdhart81/verge-common/pull/149)
- **Open to:** Full-time SDE and internship roles

<br>

## Featured projects

<p align="center">
  <a href="https://github.com/harshcans/chat-application"><img src="./assets/project-chat.svg" width="48.5%" alt="Real-Time Chat Application — GitHub" /></a>
  &nbsp;
  <a href="https://github.com/harshcans/educans"><img src="./assets/project-educans.svg" width="48.5%" alt="Educans — GitHub" /></a>
</p>

<p align="center">
  <a href="https://github.com/harshcans/hookflow"><img src="./assets/project-hookflow.svg" width="48.5%" alt="HookFlow — GitHub" /></a>
  &nbsp;
  <a href="https://github.com/harshcans/EcoSort-Ai"><img src="./assets/project-ecosort.svg" width="48.5%" alt="EcoSort AI — GitHub" /></a>
</p>

<p align="center">
  <a href="https://educans.vercel.app/"><img src="https://img.shields.io/badge/Educans_Live_Demo_%E2%86%97-2563EB?style=flat" alt="Educans Live Demo" /></a>
  &nbsp;
  <a href="https://github.com/harshcans?tab=repositories"><img src="https://img.shields.io/badge/Browse_All_Repositories_%E2%86%92-1E293B?style=flat" alt="Browse all repositories" /></a>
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

<p>
  <b>Front end</b><br>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white" alt="Vite" />
</p>

<p>
  <b>Back end</b><br>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=flat&logo=socketdotio&logoColor=white" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white" alt="JWT" />
</p>

<p>
  <b>Data &amp; infra</b><br>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase" />
</p>

<p>
  <b>Testing &amp; tools</b><br>
  <img src="https://img.shields.io/badge/Jest-C21325?style=flat&logo=jest&logoColor=white" alt="Jest" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white" alt="Postman" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white" alt="Vercel" />
</p>

<sub>Also used: HTML/CSS · Mongoose · BullMQ · Zod · TensorFlow/Keras · Cloudinary · bcrypt · Nodemailer · pdf.js · Tesseract.js</sub>

<br>

## How I build

- **Security by default:** bcrypt password hashing, email OTP verification, JWT access/refresh rotation, rate limiting, and authorization checks across both REST routes and WebSocket channels.
- **Resilient APIs:** strict request validation, `X-Request-Id` tracing, graceful shutdowns, consistent error responses, and Postman collections.
- **Tested & shipped:** Jest + Supertest suites wired into GitHub Actions CI alongside live deployments on Vercel.

<br>

## Get in touch

Always open to talking about full-stack engineering, backend architecture, open source, or SDE/internship opportunities.

<p align="left">
  <a href="https://harshsingh.vercel.app"><img src="https://img.shields.io/badge/Portfolio-harshsingh.vercel.app-2563EB?style=flat" alt="Portfolio" /></a>
  &nbsp;
  <a href="https://www.linkedin.com/in/harshcans"><img src="https://img.shields.io/badge/LinkedIn-%2Fin%2Fharshcans-0A66C2?style=flat" alt="LinkedIn" /></a>
  &nbsp;
  <a href="https://github.com/harshcans"><img src="https://img.shields.io/badge/GitHub-%40harshcans-181717?style=flat&logo=github&logoColor=white" alt="GitHub" /></a>
  &nbsp;
  <a href="mailto:harshcans@gmail.com"><img src="https://img.shields.io/badge/Email-harshcans%40gmail.com-1E293B?style=flat" alt="Email" /></a>
</p>

<div align="center">

<!-- Animated footer to match the header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1120,50:1E3A8A,100:2563EB&height=90&section=footer" width="100%" alt="" />

</div>
