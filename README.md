# AarogyaAI

Pharmacogenomics (PGx) smart pharmacy platform. Patients upload a VCF genome file, the engine works out their pharmacogene phenotypes (CYP2C19, CYP2D6, CYP2C9, SLCO1B1, TPMT, DPYD, VKORC1), and every prescription or medicine order is checked against CPIC guidelines before it goes through. Gemini adds plain-language explanations.

**Stack:** Node.js + Express + MongoDB (Mongoose) backend, React + Vite + Tailwind frontend, Google Gemini.

Roles: **Patient** (genomic vault, prescriptions, medicine shop, safety history), **Doctor** (patient cohort, genomic reports, Rx creator with safety intercepts), **Admin**.

## Getting started

Requirements: Node.js 18+ and a MongoDB database (local or Atlas).

```bash
# 1. Install backend dependencies
npm install

# 2. Configure environment
cp .env.example .env        # then fill in GEMINI_API_KEY, MONGO_URL, JWT_SECRET

# 3. Install and build the frontend
npm run build

# 4. Start the server (serves the API and the built frontend)
npm start
```

Open http://localhost:3000.

### Frontend development with hot reload

```bash
npm run dev                 # backend on :3000 (restarts on change)
cd frontend && npm run dev  # frontend on :5173, proxies /api to :3000
```

### Seeding the database

```bash
npm run seed
```

Loads pharmacogenes, medications, drug–gene interaction rules and demo data.

## Project layout

```
server.js        Express entry point
config/          MongoDB connection
controllers/     Route handlers
middleware/      Auth (JWT), roles, audit log, error handler
models/          Mongoose schemas
routes/          API routes under /api/*
services/        Genomic (VCF parsing), medication (CPIC rules), AI, reports
scripts/seed.js  Database seeding
frontend/        React + Vite app
public/          Fallback static UI used when frontend/dist is missing
```

Health check: `GET /api/health`
