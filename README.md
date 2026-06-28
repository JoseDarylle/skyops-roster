# SkyOps v2

Professional Sky Tower roster system using Vue + Supabase.

## Setup

1. Extract this ZIP.
2. Open folder in VS Code.
3. Run:

```bash
npm install
npm run dev
```

## Supabase

This project already contains the Supabase URL/key Jose provided in `src/services/supabase.js`.

For Vercel deployment, create environment variables:

- VITE_SUPABASE_URL
- VITE_SUPABASE_PUBLISHABLE_KEY

## Required tables

Run this in Supabase SQL Editor if needed:

```sql
drop table if exists daily_rosters;
drop table if exists supervisors;
drop table if exists staff;

create table staff (
  id uuid primary key default gen_random_uuid(),
  name text not null unique,
  role text default 'Staff',
  active boolean default true,
  created_at timestamp default now()
);

create table supervisors (
  id uuid primary key default gen_random_uuid(),
  roster_date date not null,
  slot_no int not null,
  staff_name text,
  created_at timestamp default now()
);

create table daily_rosters (
  id uuid primary key default gen_random_uuid(),
  roster_date date not null,
  assignment_type text not null,
  assignment_no int,
  staff_name text,
  notes text,
  created_at timestamp default now()
);
```

## Features

- Professional UI
- Supabase staff management
- Supabase roster saving/loading
- Maxim 1-25
- 4 supervisors
- AM Houseman
- PM Houseman
- B1 Duties
- All Rounder
- Room Prep
- Special Task
- Notes
- Reports
- Print/PDF
