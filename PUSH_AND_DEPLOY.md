# November AI — push the branch, then deploy on Vercel (free tier)

The full app is built and green locally, but this session could not push to
GitHub: every write to `pallantisravanpro/november-ai` came back
`403 Permission ... denied` even though the API reports `push: true`.
Reads and clones work. So the work ships as a git bundle instead.

Bundle: `november-ai-reconstruction.bundle`
Branch inside it: `release/reconstruct-and-deploy` (5 commits on top of `main`)

## 1. Get the branch onto GitHub (about 1 minute)

```bash
git clone https://github.com/pallantisravanpro/november-ai.git
cd november-ai
git fetch /path/to/november-ai-reconstruction.bundle 'refs/heads/*:refs/heads/*'
git push -u origin release/reconstruct-and-deploy
```

Then open the pull request:

```bash
gh pr create --base main --head release/reconstruct-and-deploy \
  --title "Rebuild November AI end to end: src/, server/, tests, CI and Vercel" \
  --body "Restores the documented layout, the React app, the Express API, the test suites, GitHub Actions CI and a guarded Vercel deploy."
```

Merge it when you are happy. `main` only changes when you merge.

## 2. Vercel, Hobby plan, no card

1. Sign in to https://vercel.com with the GitHub account (`pallantisravanpro`).
   Choose the **Hobby** plan. Nothing here needs a payment method.
2. **Add New → Project → Import** `pallantisravanpro/november-ai`.
   Framework preset: **Vite**. Build command, output directory and the API
   function already come from `vercel.json`, so leave them alone.
3. **Settings → Environment Variables**, add for Production (and Preview):

   | Name | Value |
   | --- | --- |
   | `GEMINI_API_KEY` | your Gemini key from https://aistudio.google.com/apikey |
   | `QUIZ_SIGNING_SECRET` | a long random string, e.g. `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |

   Set the values yourself in the Vercel dashboard. Do not paste them into a
   file, a commit or a chat message.
4. **Deploy**. The first build takes a couple of minutes.
5. Check it: `https://<your-project>.vercel.app/api/health` should answer
   `{"ok":true,"service":"november-ai","configured":true,...}`.
   `configured:false` means `GEMINI_API_KEY` is missing or was added after the
   build — redeploy after adding it.

## 3. Optional: let GitHub Actions do the deploying

`vercel.json` and `.github/workflows/deploy.yml` are already in the branch.
The workflow is guarded: with no secrets it finishes green and skips the
deploy with a notice instead of failing.

1. Link the project once, from your own machine:

   ```bash
   npm i -g vercel
   vercel login
   vercel link          # creates .vercel/project.json
   ```

2. Copy `orgId` and `projectId` out of `.vercel/project.json`.
3. Create a token: Vercel → Account Settings → Tokens.
4. Repo → Settings → Secrets and variables → Actions → New repository secret:

   | Secret name | Where it comes from |
   | --- | --- |
   | `VERCEL_TOKEN` | the token you just created |
   | `VERCEL_ORG_ID` | `orgId` in `.vercel/project.json` |
   | `VERCEL_PROJECT_ID` | `projectId` in `.vercel/project.json` |

   `GEMINI_API_KEY` stays a Vercel project environment variable. The function
   reads it at request time; it is not needed by the workflow.

5. Push to `main` (or run **Actions → Deploy → Run workflow**). The job
   deploys, then polls `/api/health` up to five times and fails loudly if the
   URL never answers.

## 4. What the free tier gives you

- Vercel Hobby: 100 GB bandwidth/month, functions capped at 30 s here
  (`maxDuration` in `vercel.json`), no writable disk — the app stores nothing
  server-side, so that is fine.
- Rate limiting is in memory, so it is per function instance. That is a
  deliberate limitation, not a bug.
- GitHub Actions on a public repo: unlimited minutes.

## 5. If the deploy fails

| Symptom | Cause | Fix |
| --- | --- | --- |
| Build fails on `tsc` | a type error in a local change | `npm run typecheck` locally, same command CI runs |
| `/api/health` returns 404 | function not detected | confirm `api/index.ts` exists and `vercel.json` is in the repo root |
| `/api/*` returns 500 | `GEMINI_API_KEY` missing or wrong | check the env var, then redeploy |
| AI routes return 503 `not_configured` | no key at request time | add `GEMINI_API_KEY` to the project environment and redeploy |
| Everything 404s except `/` | rewrite order changed | keep the `/api/(.*)` rewrite before the SPA fallback |
