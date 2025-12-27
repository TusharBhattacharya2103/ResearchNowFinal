# � ResearchNow

**ResearchNow** — a modern, full-stack platform that connects professors and students for research collaboration, role postings, and real-time communication.

---

## ✨ Highlights

- Role-based dashboards for **Professors** and **Students**
- Create/search research projects and manage applications
- Real-time chat powered by **Socket.io** (available after application acceptance)
- Clean, responsive UI built with **React** and smooth animations using **GSAP**
- Backend APIs with **Express** + **MongoDB Atlas**

---

## 🏗️ Tech stack

| Frontend | Backend | Database | Real-time | Build tools |
|---|---|---:|---|---|
| React + Vite | Node.js + Express | MongoDB Atlas | Socket.io | Vite, npm |

---

## 📁 Project structure (top-level)

- `researchnow_frontend/` — React app (Vite)
- `researchnow_backend/` — Express API server
  - `Routes/` — API route modules (`/api/auth`, `/api/projects`, `/api/chat`, etc.)
  - `Models/` — Mongoose schemas
  - `Controller/` — Request handlers

---

## ⚙️ Quick start (local development)

Prerequisites:
- Node.js (16+ recommended)
- npm
- A MongoDB Atlas connection string (or local MongoDB)

Steps:

1. Clone the repo

```bash
git clone https://github.com/TusharBhattacharya2103/ResearchNowFinal.git
cd researchnow
```

2. Backend

```bash
cd researchnow_backend
npm install
# create a .env file (see template below)
npm start
```

3. Frontend

```bash
cd ../researchnow_frontend
npm install
npm run dev
```

Open the frontend in your browser (Vite usually serves at `http://localhost:5173`) and ensure the backend is running (default backend port: `8000`).

> Tip: Use two terminal windows/tabs: one for backend and one for frontend.

---

## 🔐 Environment variables (.env template)

Create a `.env` file in `researchnow_backend/` with the following values:

```
MONGO_URL=your_mongodb_connection_string
DB_NAME=Researchnow
JWT_SECRET=your_jwt_secret
PORT=8000
```

> Important: Never commit real credentials to version control.

---

## 🧭 API (overview)

Main API prefixes (see `researchnow_backend/Routes/`):

- `POST /api/auth/register` — Sign up
- `POST /api/auth/login` — Login
- `GET /api/dashboard` — User dashboard data
- `POST /api/projects` — Create projects (professor)
- `GET /api/projects` — List/search projects
- `POST /api/chat` — Start/append to chat
- `GET /api/professors/:id` — Professor profile
- `GET /api/students/:id` — Student profile

(Refer to route files for full details and request shapes.)

---

## 🛠 Development notes

- Frontend uses relative API paths (`/api/...`) — during development, ensure frontend and backend are accessible from the same origin or configure a proxy in Vite.
- The real-time chat uses WebSockets (Socket.io); make sure the backend is reachable and allowed by CORS.
- Build the frontend for production with `npm run build` from `researchnow_frontend` and serve it from any static server (or integrate with the backend).

---

## ✅ Contributing

Contributions are welcome! Suggested workflow:

1. Fork the repo
2. Create a feature branch: `git checkout -b feat/your-feature`
3. Make changes, add tests where relevant
4. Open a PR with a clear description

Please follow consistent code styling and add brief documentation for new endpoints or UI flows.

---

## 📬 Contact & credits

For questions, reach out to: `tusharbhattacharya2022@gmail.com`.

---

## 📜 License

This repository does not include a license file. If you intend to make this project open-source, consider adding an `MIT` or other appropriate license (create a `LICENSE` file).

---

> Built with ❤️ for academic collaboration. If you'd like, I can also add a `CONTRIBUTING.md`, code of conduct, or a `LICENSE` file.
