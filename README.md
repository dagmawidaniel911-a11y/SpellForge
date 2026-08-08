# SpellForge

SpellForge is a local-first spelling practice app that now uses Supabase Auth for account access and browser localStorage for application data.

## Prerequisites

1. Install dependencies: `npm install`.
2. Create a `.env` file with the Supabase values for `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
3. Start the app with `npm run dev`.

## App architecture

- Authentication: Supabase Auth
- Application data: local browser storage, scoped by authenticated user ID
- No Supabase database tables are required for words, folders, practice sessions, or statistics
