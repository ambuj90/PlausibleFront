# Analytics & Bookings Dashboard: Vue 3 Frontend

The admin and customer dashboard for a **website-analytics and appointment-booking SaaS**. It covers website analytics reports, AI-assisted reports and chat, booking pages and calendars, membership plans and payments, email and form templates, and user management.

![Vue.js](https://img.shields.io/badge/Vue_3-35495E?logo=vuedotjs&logoColor=4FC08D)
![Vue Router](https://img.shields.io/badge/Vue_Router-4FC08D?logo=vuedotjs&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?logo=bootstrap&logoColor=white)
![ECharts](https://img.shields.io/badge/ECharts-AA344D?logo=apacheecharts&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)
![FullCalendar](https://img.shields.io/badge/FullCalendar-1f6feb)

## Features

- **Website analytics:** per-site reports (`/web_report/:web_id`) with ECharts and Chart.js charts and world maps (jqvmap and Leaflet), plus a "My websites" list.
- **AI reports and AI chat** (`/ai_reports`), backed by the API's chat endpoints.
- **Bookings:** public booking pages (`/booking/:id`), a FullCalendar calendar, appointment reports and Google Calendar event creation.
- **Memberships:** plans, packages, a pricing page and plan purchase.
- **Templates:** email and form template builders.
- **Productivity:** to-do lists and boards.
- **Accounts:** login (including Google sign-in via `vue3-google-login`), password change, settings, all users and subscribers.

## Architecture

```mermaid
flowchart LR
  V[Vue 3 SPA] -->|axios · src/apis/*| API[CodeIgniter 4 REST API]
  API --> DB[(MySQL)]
  API --> P[Stripe / PayPal]
  API --> AI[OpenAI]
  V --> G[Google Sign-In]
```

The backend is [analytics-api-codeigniter](https://github.com/ambuj90/analytics-api-codeigniter). API modules live in `src/apis/` (appointments, boards, booking pages, calendar, chat, email, membership plans, packages, tasks, templates, web reports).

## Project setup

```bash
npm install
echo "VUE_APP_API_URL=http://localhost:8080/" > .env
npm run serve      # dev server
npm run build      # production build
```

---

Frontend built by [Ambuj Sharma](https://ambujsharma.com)
