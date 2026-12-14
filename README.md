# AI Energy Analyzer & Bill Generator

An energy usage analyzer and electricity bill estimator with account sign-in, saved analyses, user reviews, and an administrator dashboard.

## Live demo

[Open AI Energy Analyzer](https://sachitsingh20-droid.github.io/MSPS/)

The GitHub Pages deployment runs automatically when changes are pushed to `main`. The repository also includes a Vercel configuration for serving this plain HTML, CSS, and JavaScript app from its root directory.

## Stack

- HTML, CSS, and browser JavaScript
- Supabase Auth and PostgreSQL
- GitHub Pages and Vercel static hosting

## Supabase setup

See [SUPABASE_SETUP.md](SUPABASE_SETUP.md) for the database schema, Auth settings, and deployment configuration. The browser app uses the Supabase anon key; database security depends on the row-level security policies in `supabase_schema.sql`.

## Local preview

Open `index.html` in a local static web server. With Supabase credentials configured in the page's meta tags, the app uses the hosted database. Without those credentials, it uses browser local storage for a local-only preview.
