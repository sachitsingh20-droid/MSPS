# Supabase (PostgreSQL) Integration

## 1) Create Supabase project
- Open https://supabase.com
- Create a new project
- Wait until database is ready

## 2) Create tables + policies
- Open `SQL Editor` in Supabase dashboard
- Run the SQL in `supabase_schema.sql`
- After sign-up, promote your admin user:
  - `update public.profiles set is_admin = true where email = 'your-email@example.com';`

## 3) Get project credentials
- Open `Project Settings` -> `API`
- Copy:
  - `Project URL`
  - `anon public` key

## 4) Add credentials in `index.html`
Update these meta tags in the `<head>`:

```html
<meta name="supabase-url" content="https://YOUR_PROJECT_ID.supabase.co">
<meta name="supabase-anon-key" content="YOUR_SUPABASE_ANON_KEY">
```

## 5) Auth setting
- In `Authentication` -> `Providers` -> `Email`
- Enable Email provider.
- The app expects an active session immediately after sign-up. For a demo, either turn off email confirmation or keep it on and verify the registration flow using the email link.
- In `Authentication` -> `URL Configuration`, set the Site URL to the deployed app URL and add the production URL plus `http://localhost:4173/**` to Redirect URLs.

## 6) Deploy on GitHub Pages

The workflow in `.github/workflows/deploy-pages.yml` deploys the static app automatically after a push to `main`. The live site is:

```text
https://sachitsingh20-droid.github.io/MSPS/
```

## 7) Deploy on Vercel

Connect the repository to Vercel. The included `vercel.json` sets the project to the `Other` framework, skips a build command, and serves the repository root. The Supabase Auth Site URL and Redirect URLs must also include the Vercel production URL.

To deploy from PowerShell with the Vercel CLI:

```powershell
npx.cmd vercel --prod --yes
```

## Notes
- If Supabase keys are missing, app auto-falls back to local storage mode.
- Keep the Supabase service-role key private. Only the anon key belongs in the browser page.
- App collection mapping:
  - `users` -> `profiles`
  - `analyses` -> `analyses`
  - `reviews` -> `reviews`
  - `payments` -> `payments`
  - `loans` -> `loans`
  - `rates` -> `rates`
