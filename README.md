# Yapping Hub

Mobile-first username-based DM app. No servers or channels.

## Supabase setup
1. Create/open your Supabase project.
2. Open SQL Editor -> New query.
3. Paste and run all of `supabase/schema.sql`.
4. Open Project Settings -> API (or API Keys).
5. Copy the Project URL and publishable key (or legacy anon key).
6. Paste both into `config.js`. Never use your database password or service_role secret in browser code.

## GitHub Pages
1. Create a GitHub repository named `yapping-hub`.
2. Upload the files inside this ZIP to the repository root.
3. Open Settings -> Pages.
4. Choose Deploy from a branch, branch `main`, folder `/(root)`, then Save.
5. Wait for the published Pages URL.

Add that URL to Supabase Authentication -> URL Configuration -> Redirect URLs. Email confirmation may need to be completed before first sign-in.

## Included
Email/password auth, unique username profiles, username search, friend request creation, persistent DMs, realtime message subscriptions, responsive sidebar with close button/backdrop/Escape.

## Important starter limitations
This is an early working scaffold, not a finished Discord replacement. The UI currently sends friend requests but does not yet include the accept/decline screen, so users need an accepted friendship row before a DM appears in the conversation list. Test with two accounts before sharing publicly. GitHub Pages is static hosting; Supabase supplies auth/database/realtime. Protect your Supabase project and never expose service_role keys.
