# AGENTS.md

## Project Context

This is the SpellForge app. Treat it as user-owned application code, keep changes focused on the user's request, and preserve existing project conventions.

Start with `README.md` for local setup, environment variables, and development workflow.

## Project Notes

- Authentication is handled with Supabase Auth.
- Application data is stored locally in the browser and scoped to the authenticated user ID.
- Keep the current UI and behavior intact while migrating away from Base44.

## Key Files

- `src/`: frontend application source.
- `src/lib/auth.jsx`: authentication state management.
- `src/lib/storage.js`: local application data storage.
- `.env`: local-only environment values; never commit secrets.

## Working Notes

- Use `npm run dev` for local development.
- Run the relevant checks from `package.json` before finishing code changes.
