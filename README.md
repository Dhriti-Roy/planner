# My Planner
## Supabase
1. Create a free project at supabase.com.
2. SQL Editor: paste `supabase/schema.sql` and run it once.
3. Authentication > URL Configuration: set Site URL and Redirect URL to `https://USER.github.io/REPO/`.
4. Copy the Project URL and the anon (publishable) key from the project's API settings.
## GitHub
1. Push these files to the `main` branch.
2. Settings > Secrets and variables > Actions: add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`. Never use the service_role key.
3. Settings > Pages > Source: GitHub Actions. Then run the Deploy workflow.
## Android
Open the site in Chrome, tap ⋮, then "Add to Home screen" or "Install app".
## Local
`npm install && npm run dev` (keys go in `.env.local`; without them the app is local-only).
