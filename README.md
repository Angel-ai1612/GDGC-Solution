# GDGC Solution

A TypeScript/Express backend for checking a media URL against source credibility, reference image fingerprints and image metadata. The tracked frontend directory has no application files.

## Backend setup

Run from the repository root:

```bash
cd backend
npm ci
```

Create `backend/.env` with values for your own services:

```dotenv
REDIS_URL=redis://127.0.0.1:6379
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-server-side-key
FRONTEND_URL=http://localhost:3000
PORT=4000
```

Redis and Supabase are initialized during startup. Keep the Supabase key on the server. The source queries `trusted_sources` (`name`, `domain`, `category`, `is_active`) and `reference_hashes` (`label`, `phash`, `is_manipulated`); this checkout does not include database migrations or seed data.

```bash
npm run dev
```

For the compiled server:

```bash
npm run build
npm start
```

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/` | Service information |
| GET | `/health` | Process health response |
| GET | `/api/v1/sources` | Active trusted sources from Supabase |
| POST | `/api/v1/check` | Check a JSON body containing a `url` string |

The default address is http://localhost:4000. `/health` returns a fixed process-health response; it does not confirm Redis connectivity, database schema readiness or successful media checks. Verify those separately before relying on results.

The score combines heuristic signals and reference data. A label is not proof of authenticity; inspect the returned reasons and verify the original source.
