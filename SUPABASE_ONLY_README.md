# Ajeer Supabase-only update

This package replaces the MongoDB data layer with Supabase while preserving the existing API routes used by the frontend.

## Replace the files

Run these commands from the project root in PowerShell after extracting the ZIP:

```powershell
$fixDirectory = 'C:\path\to\extracted\ajeer-supabase-only'

Copy-Item "$fixDirectory\db.js" .\db.js -Force
Copy-Item "$fixDirectory\server.js" .\server.js -Force
Copy-Item "$fixDirectory\package.json" .\package.json -Force
Copy-Item "$fixDirectory\package-lock.json" .\package-lock.json -Force
Copy-Item "$fixDirectory\generate-config.js" .\generate-config.js -Force

node --check .\db.js
node --check .\server.js
node --check .\generate-config.js
git diff --check
git status --short
```

The expected changes are limited to `db.js`, `server.js`, `package.json`, `package-lock.json`, and `generate-config.js`.

## Commit and deploy

```powershell
git add -- db.js server.js package.json package-lock.json generate-config.js
git commit -m "Use Supabase as the only data backend"
git push origin main
```

Vercel will deploy the new commit automatically.

## Vercel environment variables

Keep these variables:

- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- `AUTH_SECRET`
- `PRODUCTION_URL`
- `SUPABASE_SECRET_KEY` when available

After the new deployment succeeds, remove:

- `MONGODB_URI`
- `MONGODB_DB_NAME`

`AUTH_SECRET` is required by the updated server. Never commit secret values to Git.

## Verification

Open these URLs after Vercel reports the deployment as Ready:

- `https://ajeer-vercel.vercel.app/login`
- `https://ajeer-vercel.vercel.app/api/db/status`
- `https://ajeer-vercel.vercel.app/`

The database status response should contain `"database":"supabase"` and must not reference `127.0.0.1:27017`.
