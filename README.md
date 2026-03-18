# Wednesday 5 a Side Darts League

Production-ready starter package for your darts league website.

## What this includes

- Next.js app router project
- Supabase client setup
- Public pages for:
  - Home
  - Tables
  - Fixtures
  - Player stats
  - Squads
- Admin login page
- Admin dashboard starter
- SQL schema
- Seed API route for your divisions and teams

## 1. Install

```bash
npm install
```

## 2. Environment variables

Copy `.env.example` to `.env.local` and add:

```env
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

## 3. Create database tables

In Supabase SQL Editor, run:

- `supabase/schema.sql`

## 4. Create your admin user

In Supabase Auth:
- enable Email sign-in
- add user `wednesdaydarts.ashford@gmail.com`

## 5. Seed divisions and teams

Start the app locally:

```bash
npm run dev
```

Then open:

```text
http://localhost:3000/api/seed
```

This inserts your three divisions and teams.

## 6. Deploy

Push to GitHub and import into Vercel.
Add the same environment variables in Vercel project settings.

## Important

This starter uses the anon key on the frontend, which is normal.
Never expose your Supabase service role key in the frontend.

## Next improvements

- Row Level Security policies
- Password reset flow
- Match sheets
- Separate admin-only routes with real auth checks
- Image/logo upload
