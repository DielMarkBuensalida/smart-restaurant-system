# MAKSILOG - Restaurant Monitoring and Ordering System

Modern full-stack web app for **MAKSILOG - Silog x Biryani** with customer ordering, kitchen workflow, admin analytics, inventory monitoring, and report exports.

## Tech Stack

- Frontend: React + Vite + TypeScript + TailwindCSS
- Backend: Supabase (PostgreSQL + Auth + Realtime-ready schema)
- Charts/Reports: Recharts, jsPDF, CSV export

## Project Structure

```text
maksilog-system/
├─ src/
│  ├─ components/        # Reusable UI widgets
│  ├─ context/           # Auth + system state
│  ├─ hooks/             # Custom hooks
│  ├─ pages/             # Dashboard, POS, KDS, Inventory, Reports
│  ├─ services/          # Supabase client
│  └─ utils/             # Constants and formatters
├─ supabase/
│  └─ schema.sql         # Full DB schema + triggers + seed data
├─ .env.example
└─ README.md
```

## Features Implemented

- Customer ordering with menu images, cart, quantity controls, dine-in/takeout, and order confirmation
- Kitchen Display System (KDS) with status flow (`pending -> cooking -> ready -> served`) and urgent-order highlighting
- Admin dashboard with KPI cards, most-ordered items chart, and service snapshots
- Inventory monitoring with low-stock alerts
- Role-based navigation: `admin`, `cashier`, `kitchen`
- Sales reports with CSV/PDF export, category filter, top products, and profit estimate
- Local fallback mode when Supabase env keys are missing

## Local Setup

1. Install dependencies:
   - `npm install`
2. Configure environment:
   - Copy `.env.example` to `.env`
   - Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`
3. Run app:
   - `npm run dev`
4. Build production:
   - `npm run build`

## Supabase Setup

1. Create a new Supabase project.
2. Open SQL Editor and run `supabase/schema.sql`.
3. (Optional) Enable Row Level Security policies based on your auth model.
4. Create Auth users and map them in `public.users` with roles (`admin`, `cashier`, `kitchen`).

## Deployment Guide

### Deploy Frontend to Netlify

1. Push project to GitHub.
2. In Netlify, choose **Add new site -> Import from Git**.
3. Build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
4. Add Netlify environment variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
5. Deploy site.

### Deploy Backend on Supabase

1. Keep schema in Supabase SQL Editor synced with `supabase/schema.sql`.
2. Manage auth users and roles in Supabase dashboard.
3. Monitor DB and API in Supabase logs.

## Included Sample Data

- Tapsilog - `179`
- Tocilog - `169`
- Chicken Biryani - `289`
- Coke - `65`
- Placeholder images included via `placehold.co` URLs
# MAKSILOG - Restaurant Monitoring and Ordering System

Full-stack web app for a Filipino-Indian fusion restaurant with POS ordering, KDS order tracking, admin dashboard, inventory monitoring, and reports export.

## Project Structure

- `public/` static files and menu images
- `src/components/` reusable UI blocks
- `src/pages/` route pages (`Dashboard`, `POS`, `Orders`, `Inventory`, `Reports`, `Login`)
- `src/services/` Supabase integration services
- `src/context/` auth and cart state
- `src/hooks/` custom hooks
- `supabase/schema.sql` database schema + seed data

## Setup

1. Install dependencies:
   - `npm install`
2. Copy env:
   - create `.env` from `.env.example`
3. Set:
   - `VITE_SUPABASE_URL=...`
   - `VITE_SUPABASE_ANON_KEY=...`
4. Run:
   - `npm run dev`

## Supabase Setup

1. Open Supabase SQL Editor.
2. Paste `supabase/schema.sql`.
3. Run SQL to create tables, constraints, trigger, and sample menu rows.

## Features Included

- Customer ordering (digital menu, add to cart, quantity, dine-in/takeout, total)
- KDS status workflow (pending -> cooking -> ready -> served)
- Admin dashboard metrics (daily/weekly/monthly/profit estimate)
- Inventory table with low-stock alert logic
- Reports export (CSV and PDF)
- Role-based login selector (Admin, Cashier, Kitchen)

## Deployment (Netlify + Supabase)

1. Push project to GitHub.
2. In Netlify: New Site from Git.
3. Build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
4. Add Netlify environment variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
5. Deploy.
6. Ensure Supabase project is active and schema is already applied.

## Notes

- Placeholder images are used through `placehold.co` links.
- If Supabase env vars are missing, the app falls back to local sample data for quick demo.
