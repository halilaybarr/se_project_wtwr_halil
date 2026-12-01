# WTWR (What To Wear?) — Frontend

A weather-aware wardrobe application built with **React 18**, **Vite**, and **React Router** that pulls live forecast data, recommends weather-appropriate clothing, and lets authenticated users manage and like wardrobe items.

**[Backend API Repo →](https://github.com/halilaybarr/se_project_express)** · **[Portfolio / SE Playground →](https://integration-demo-dun.vercel.app/)**

---

## Features

- **Weather-Driven Recommendations:** Fetches live weather data and classifies conditions (`hot`, `warm`, `cold`) with an instant °F / °C temperature unit toggle via React Context.
- **Wardrobe CRUD & Likes:** Authenticated users can add new garments, delete items they own, and like/unlike items across the shared catalog.
- **JWT Authentication & Profile Management:** Sign up, sign in, persisted session checks, protected `/profile` route, and profile editing (display name & avatar).
- **Modular Modal System:** Accessible modals for login, registration, adding garments, item preview, and delete confirmation.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, Vite 5, React Router 6, React Context API, CSS3 |
| **Auth & State** | JWT Bearer token auth, custom form & modal hooks |
| **Companion Backend** | [se_project_express](https://github.com/halilaybarr/se_project_express) — Node.js, Express, MongoDB, Mongoose, Celebrate/Joi, `bcrypt`, JWT |
| **Code Quality** | ESLint (`react`, `react-hooks`, `react-refresh`) |

---

## Running Locally

Requires **Node.js 18+** and the companion [WTWR Express API](https://github.com/halilaybarr/se_project_express) running locally (or pointed at your deployed backend).

```bash
git clone https://github.com/halilaybarr/se_project_wtwr_halil.git
cd se_project_wtwr_halil/vite-project
npm install
npm run dev
```

### Scripts (inside `vite-project/`)

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Vite dev server |
| `npm run build` | Build production bundle into `dist/` |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint with `--max-warnings 0` |

---

## Project Structure

```text
vite-project/
└── src/
    ├── components/   # Header, Main, WeatherCard, ItemCard, Profile, ClothesSection, Modals
    ├── context/      # CurrentUserContext, CurrentTemperatureUnitContext
    ├── hooks/        # Custom form state & validation hooks
    ├── utils/        # REST API client, auth helpers, weather API integration
    └── assets/       # Icons & static media
```

---

## Author

**Halil Aybar** — Solutions Engineer & Full-Stack Developer  
[SE Playground](https://integration-demo-dun.vercel.app/) · [Resume](https://integration-demo-dun.vercel.app/resume) · [LinkedIn](https://www.linkedin.com/in/halil-aybar) · [GitHub](https://github.com/halilaybarr)
