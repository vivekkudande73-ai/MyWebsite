# Vivek Anil Kudande — Full-Stack Developer Portfolio

A modern, responsive, full-stack developer portfolio and project management system built for **Vivek Anil Kudande** (B.E. in Electronics & Telecommunication Engineering at SPPU | NxtWave CCBP 4.0 Technology Fellow).

## Features

- **Modern Dark Navy & Black Theme**: Clean typography (`Space Grotesk`, `Inter`, `JetBrains Mono`), subtle cyan/indigo gradients, glassmorphic cards, and responsive layouts for mobile, tablet, and desktop.
- **Complete Portfolio Sections**:
  - **Home**: Prominent introduction, profile portrait, `View Projects`, `Download Resume`, `Contact Me`, and social links.
  - **About Me**: Academic background, NxtWave CCBP 4.0 Technology Fellowship, career goals, and experience highlights.
  - **Technical Skills**: Categorized skills (`Programming Languages`, `Frontend Technologies`, `Backend Technologies`, `Databases & Development Tools`) driven by `frontend/src/data/skills.js`.
  - **Projects Showcase**: Reusable `ProjectCard` components with live filtering by **category**, **technology**, and **search**.
  - **Education, Certifications & Achievements**: Dedicated, data-driven sections.
  - **Contact Form**: Validated contact form connected to `POST /api/contact`.
- **Flexible Project Management System (Admin CMS)**:
  - Protected `/admin` dashboard secured with JWT authentication (`POST /api/auth/login`).
  - Add, edit, and delete projects without modifying source code.
  - View and manage contact form inquiries.
  - Supports **MongoDB** when `MONGODB_URI` is set, and automatically falls back to local JSON persistence (`backend/data/`) when running without a database server.

---

## Project Architecture

```text
.
├── frontend/
│   ├── public/                 # Static assets, profile/project images, printable resume
│   └── src/
│       ├── assets/             # Local imported assets
│       ├── components/         # Reusable UI components (Navbar, Footer, ProjectCard, etc.)
│       ├── data/               # Centralized portfolio content (profile, skills, education, etc.)
│       ├── hooks/              # Custom React hooks (useProjects)
│       ├── pages/              # Route pages (PortfolioPage, AdminPage)
│       ├── services/           # REST API client (api.js)
│       ├── styles/             # CSS variables & global dark-theme styles
│       └── utils/              # Formatters & URL helpers
├── backend/
│   └── src/
│       ├── config/             # Environment config & MongoDB connection
│       ├── controllers/        # Auth, Project, and Contact route handlers
│       ├── middleware/         # JWT auth guard & global error handler
│       ├── models/             # Mongoose schemas (Project, ContactMessage)
│       ├── routes/             # Express routers (/api/auth, /api/projects, /api/contact)
│       ├── services/           # Unified MongoDB + JSON file-store business logic
│       ├── utils/              # ApiError & atomic JSON fileStore
│       ├── validators/         # Request payload validation
│       └── server.js           # Express app entry point
├── docs/
│   └── ARCHITECTURE.md         # Detailed architecture, API docs & content guide
├── .env.example
├── .gitignore
└── README.md
```

---

## Getting Started

### Prerequisites

- **Node.js** v18+ and **npm**
- *(Optional)* **MongoDB** Atlas or local MongoDB URI (leave `MONGODB_URI` blank to use built-in JSON storage)

### 1. Configure Environment Variables

Copy `.env.example` into `backend/.env` and `frontend/.env` (or create them):

**`backend/.env`**:
```env
PORT=5000
NODE_ENV=development
CLIENT_URL=http://localhost:5173
MONGODB_URI=
ADMIN_USERNAME=admin
ADMIN_PASSWORD=your_secure_password
JWT_SECRET=your_long_random_jwt_secret
```

**`frontend/.env`**:
```env
VITE_API_URL=http://localhost:5000/api
```

### 2. Install Dependencies

```bash
cd backend && npm install
cd ../frontend && npm install
```

### 3. Run in Development

Start the backend API server:
```bash
cd backend
npm run dev
```

Start the frontend Vite dev server (in a second terminal):
```bash
cd frontend
npm run dev
```

- Portfolio Website: `http://localhost:5173`
- Admin Dashboard: `http://localhost:5173/admin`
- Backend Health Check: `http://localhost:5000/api/health`

### 4. Production Build

```bash
cd frontend
npm run build
```

---

## Updating Portfolio Content

- **Projects**: Use the **Admin CMS** (`/admin`) to add, edit, or remove projects dynamically, or edit `frontend/src/data/projects.js` for static fallback data.
- **Skills**: Edit `frontend/src/data/skills.js` to add new programming languages, frameworks, or categories.
- **Certifications, Education, Achievements, Experience**: Edit the corresponding files in `frontend/src/data/`.
- **Profile & Social Links**: Edit `frontend/src/data/profile.js`.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for full API reference and deployment notes.
