<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="Rajesh Roshan - Full-Stack Developer" src="./assets/banner.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <img src="./assets/status.svg" alt="Open to Full-Stack and Backend Roles" />
</p>

<p align="center">
  <a href="https://rrajesh-portfolio.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-0F172A?style=for-the-badge&logo=vercel&logoColor=38BDF8" alt="Portfolio" />
  </a>
  <a href="https://linkedin.com/in/rajeshroshan89">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:rrajeshroshan89@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/Rajesh-Roshan98">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## About Me

Full-Stack Developer focused on building **scalable web applications** and **resilient backend architectures** with the MERN stack. I care about clean API design, production readiness, and application security.

- **Core Focus:** End-to-end MERN applications, RESTful APIs, Role-Based Access Control (RBAC), and JWT authentication
- **Engineering Interests:** System design, Redis rate limiting, ML-driven anomaly detection, and secure-by-default architectures
- **Currently:** Refining backend scalability patterns and building full-stack products

<p align="center">
  <img src="./assets/terminal.svg" alt="Engineering Focus Terminal" width="92%" />
</p>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Featured Projects

| Project | Overview | Stack | Links |
| :--- | :--- | :--- | :--- |
| **SAMVOX** | Full-stack web application with decoupled client and API architecture | React, Node.js, Express, MongoDB | [Frontend](https://github.com/Rajesh-Roshan98/SAMVOX_FRONTEND) · [Backend](https://github.com/Rajesh-Roshan98/SAMVOX_BACKEND) |
| **UBA** | Cloud User Behavioral Analytics & data exfiltration detection system using ML anomaly scoring | React, Node.js, Express, MongoDB, Python, FastAPI, Scikit-Learn | [Live](https://cloud-uba.vercel.app/) · [Frontend](https://github.com/Rajesh-Roshan98/UBA-FRONTEND) · [Backend](https://github.com/Rajesh-Roshan98/UBA-BACKEND) |
| **Blog Master** | Content publishing platform with separate frontend and backend services | React, Express, MongoDB | [Frontend](https://github.com/Rajesh-Roshan98/Blog-Master-Frontend) · [Backend](https://github.com/Rajesh-Roshan98/Blog-Master-Backend) |
| **ClimaCast** | Real-time weather forecasting web app with interactive charts and timezone-aware analytics | React, Tailwind CSS, Recharts, Framer Motion | [Live](https://climacast-app.vercel.app/) · [Repository](https://github.com/Rajesh-Roshan98/WeatherApp) |

<details>
<summary><b>Architecture Spotlight: Cloud UBA (System Design)</b></summary>
<br />

```mermaid
flowchart LR
    Client["React Client (UBA-FRONTEND)"] -->|HTTPS / JWT| Gateway["Node.js + Express API Gateway"]
    Gateway -->|Rate Limiting| Redis[("Redis Store")]
    Gateway -->|Telemetry & Logs| Mongo[("MongoDB")]
    Gateway -->|Feature Payload| ML["FastAPI ML Service (Isolation Forest)"]
    ML -->|Risk Score| Gateway
    Gateway -->|Socket.io Alerts| Client
```

</details>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat-square&logo=tailwind-css&logoColor=38BDF8) ![Vite](https://img.shields.io/badge/Vite-1E293B?style=flat-square&logo=vite&logoColor=646CFF) ![JavaScript](https://img.shields.io/badge/JavaScript-1E293B?style=flat-square&logo=javascript&logoColor=F7DF1E) ![Framer Motion](https://img.shields.io/badge/Framer_Motion-1E293B?style=flat-square&logo=framer&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-1E293B?style=flat-square&logo=html5&logoColor=E34F26) ![CSS3](https://img.shields.io/badge/CSS3-1E293B?style=flat-square&logo=css3&logoColor=1572B6) |
| **Backend & APIs** | ![Node.js](https://img.shields.io/badge/Node.js-1E293B?style=flat-square&logo=node.js&logoColor=339933) ![Express.js](https://img.shields.io/badge/Express.js-1E293B?style=flat-square&logo=express&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-1E293B?style=flat-square&logo=fastapi&logoColor=009688) ![Socket.io](https://img.shields.io/badge/Socket.io-1E293B?style=flat-square&logo=socket.io&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-1E293B?style=flat-square&logo=jsonwebtokens&logoColor=white) ![Python](https://img.shields.io/badge/Python-1E293B?style=flat-square&logo=python&logoColor=3776AB) |
| **ML & Data** | ![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1E293B?style=flat-square&logo=scikit-learn&logoColor=F7931E) ![Pandas](https://img.shields.io/badge/Pandas-1E293B?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-1E293B?style=flat-square&logo=numpy&logoColor=013243) |
| **Databases & Caching** | ![MongoDB](https://img.shields.io/badge/MongoDB-1E293B?style=flat-square&logo=mongodb&logoColor=47A248) ![Redis](https://img.shields.io/badge/Redis-1E293B?style=flat-square&logo=redis&logoColor=DC382D) |
| **Tooling** | ![Git](https://img.shields.io/badge/Git-1E293B?style=flat-square&logo=git&logoColor=F05032) ![GitHub](https://img.shields.io/badge/GitHub-1E293B?style=flat-square&logo=github&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-1E293B?style=flat-square&logo=postman&logoColor=FF6C37) |

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## GitHub Analytics

<p align="center">
  <img src="https://img.shields.io/github/followers/Rajesh-Roshan98?label=Followers&style=for-the-badge&color=1E293B&labelColor=0F172A&logo=github&logoColor=38BDF8" alt="GitHub Followers" />
  <img src="https://img.shields.io/github/stars/Rajesh-Roshan98?affiliations=OWNER&style=for-the-badge&color=1E293B&labelColor=0F172A&logo=github&logoColor=FBBF24" alt="Total Stars" />
</p>

<p align="center">
  <img src="./github-metrics.svg" alt="GitHub Metrics Dashboard" width="90%" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Rajesh-Roshan98&theme=tokyonight&hide_border=true&border_radius=10" alt="GitHub Streak Stats" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-rainbow.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./profile-3d-contrib/profile-green-animate.svg" />
    <img alt="3D Contribution Graph" src="./profile-3d-contrib/profile-night-rainbow.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rajesh-Roshan98/Rajesh-Roshan98/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Rajesh-Roshan98/Rajesh-Roshan98/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/Rajesh-Roshan98/Rajesh-Roshan98/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</p>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

<p align="center">
  <sub>Always open to discussing scalable backend systems, MERN architecture, and security-first engineering · <a href="mailto:rrajeshroshan89@gmail.com">Get in touch</a></sub>
</p>
