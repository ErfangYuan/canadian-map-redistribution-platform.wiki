# Local setup

1. Use a Node version compatible with the locked Vite release and run `npm ci`.
2. Create your own Supabase project. Review and apply the migrations in `supabase/` in their documented order to that project only. Do not reuse classroom service-role credentials or account seeds.
3. Copy `.env.example` to `.env` and fill the variables used by `server/lib/supabase.js`, authentication and map/search clients. Service-role credentials remain server-only. Restrict browser map keys to your own development/production origins.
4. Install Python 3.11+ and run `python scripts/download-map-assets.py`. It installs the pinned public data release and verifies the archive and individual files. A source checkout without these assets is incomplete. See [Data release](Data-release).
5. For development, run `npm run dev`. The original Vite client defaults to 5173 and proxies `/api` to 3000. Set the backend port, client origin and cookie settings consistently. For production-style local use, build and serve both from the Node application.
6. Provision synthetic public and commissioner users in your own project. Commissioner jurisdiction must match the region being reviewed. Keep all demonstration submissions separate from real records.

The portfolio capture used a separate launch wrapper that skipped automatic release registration/backfill against the existing development database. A new installation must initialize its own release registry deliberately; do not copy that capture shortcut into a deployment without understanding the initialization requirements.

Publication checks covered the staged source/private-data scan, independent install/build and pinned data archive inventory. Connecting an entirely new Supabase project remains an operator setup step. Classroom seeds and old deployment workflows are deliberately excluded. Open engineering work is tracked in [Issues](Open-issues).
