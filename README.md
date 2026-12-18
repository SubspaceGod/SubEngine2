# SUBSPACE — Game creation platform starter

Subspace is a full-stack starter for a browser-based game creation platform. It includes:
- Email/password account registration and login
- Google sign-in through Supabase OAuth
- A personal dashboard with cloud-saved projects
- A starter 2D scene editor (add/select/move via inspector/change size and color/delete/save)
- Project data stored as JSON, ready for a larger 2D/3D engine

**Important:** this is a working foundation, not a finished Unity/Roblox-scale engine. The current editor is a small 2D prototype. The 3D renderer, multiplayer, publishing, asset pipeline, scripting runtime, moderation and production hardening are later milestones.

## Requirements
- Node.js 20.9+
- A Supabase project (free tier is enough to start)

## Run locally
1. Install Node.js.
2. In this folder, run `npm install`.
3. Copy `.env.example` to `.env.local`.
4. In Supabase, open Project Settings → API and copy the Project URL and anon/public key into `.env.local`.
5. In Supabase Dashboard → SQL Editor, run `supabase/schema.sql`.
6. In Supabase → Authentication → URL Configuration, set the Site URL to `http://localhost:3000` and add `http://localhost:3000/**` to Redirect URLs.
7. In Supabase → Authentication → Providers → Google, enable Google and add the OAuth Client ID and Client Secret from Google Cloud Console. Add the Supabase callback URL shown by Supabase to the Google OAuth client's authorized redirect URIs.
8. Run `npm run dev`, then open `http://localhost:3000`.

## Authentication notes
- Email/password uses Supabase Auth. Configure email confirmation and password policies in Supabase Auth settings.
- Google sign-in requires setting up the Google OAuth credentials in both Google Cloud and Supabase. The app does not contain or store Google passwords.
- Never put a Supabase service-role key in browser code. This project only uses the public anon key and database row-level security.
- For a real public launch, add rate limiting/abuse controls, account deletion/export flows, email deliverability setup, security review, privacy policy and terms.

## Deploy
Deploy to Vercel or another Next.js host. Add the two `NEXT_PUBLIC_SUPABASE_*` environment variables in the host's environment settings. Update Supabase Site URL and redirect allowlist to your deployed domain.

## Suggested engine roadmap
1. **2D core:** sprite assets, tilemaps, collision shapes, camera, animation timeline, scene hierarchy, undo/redo.
2. **3D core:** Three.js viewport, transforms, camera controls, materials, lights, imported models and physics.
3. **Logic:** visual node scripting plus a sandboxed code API.
4. **Play & publish:** builds, shareable game pages, version history and creator profiles.
5. **Multiplayer:** authoritative server, rooms, presence and moderation.

## Project structure
- `app/page.tsx` — welcome, login and signup
- `app/dashboard/page.tsx` — project dashboard
- `app/editor/[id]/page.tsx` — starter scene editor
- `lib/supabase.ts` — browser Supabase client
- `supabase/schema.sql` — projects table and row-level security policies
