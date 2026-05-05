# 🚀 Deploy Operix to Railway

## Quick Start (5 Minutes)

### Step 1: Prepare Your GitHub Repo

1. Clone your Operix Replit project to your local machine:
   ```bash
   git clone https://github.com/YOUR-USERNAME/operix.git
   cd operix
   ```

2. Copy files from this package into your project:
   ```bash
   # Frontend
   cp artifacts/operix/src/App.tsx YOUR_PROJECT/artifacts/operix/src/
   cp artifacts/operix/src/pages/*.tsx YOUR_PROJECT/artifacts/operix/src/pages/
   cp artifacts/operix/src/components/empty-state.tsx YOUR_PROJECT/artifacts/operix/src/components/
   
   # Backend
   cp artifacts/api-server/src/lib/activity-logger.ts YOUR_PROJECT/artifacts/api-server/src/lib/
   cp artifacts/api-server/src/routes/*.ts YOUR_PROJECT/artifacts/api-server/src/routes/
   
   # API
   cp lib/api-spec/openapi.yaml YOUR_PROJECT/lib/api-spec/
   ```

3. Update types:
   ```bash
   pnpm --filter @workspace/api-spec run codegen
   ```

4. Commit and push to GitHub:
   ```bash
   git add .
   git commit -m "feat: add all 5 priorities"
   git push origin main
   ```

---

### Step 2: Deploy on Railway

1. Go to [Railway.app](https://railway.app)
2. Click **"Start New Project"** → **"Deploy from GitHub"**
3. Select your Operix repository
4. Railway auto-detects `pnpm` monorepo and builds both services

---

### Step 3: Configure Environment Variables

In Railway dashboard, go to **Variables** and add:

```
VITE_CLERK_PUBLISHABLE_KEY=pk_test_xxx (get from Clerk)
CLERK_SECRET_KEY=sk_test_xxx (get from Clerk)
DATABASE_URL=postgresql://... (Railway auto-provides PostgreSQL)
VITE_API_URL=${{ services.api-server.public.url }}/api
```

---

### Step 4: Deploy PostgreSQL

Railway → **Add Service** → **PostgreSQL**

Railway automatically connects it to your `DATABASE_URL` environment variable.

---

### Step 5: Start Deployment

Click **Deploy** → Watch logs → Get live URL ✅

---

## Testing After Deployment

1. **New User Test:** Sign up with new email → should redirect to onboarding
2. **Settings Test:** Enter Roblox Group ID → should save
3. **Activity Log:** Add staff member → check dashboard activity feed
4. **Sessions Polling:** Open sessions page → should auto-refresh every 10s
5. **Empty States:** Create empty group → all pages show helpful CTAs

---

## Troubleshooting

### "Module not found" errors?
```bash
# In Railway deployment logs, this happens if dependencies weren't installed
# Solution: Railway runs `pnpm install` automatically. If it fails:
# 1. Check package.json syntax
# 2. Check pnpm-workspace.yaml exists
# 3. Redeploy
```

### "API_URL is undefined"?
```bash
# Make sure VITE_API_URL is set in Railway Variables
# Should point to your API server instance:
# https://your-api-server.railway.app/api
```

### Database connection fails?
```bash
# Railway adds DATABASE_URL automatically
# Just make sure PostgreSQL service is running in your project
```

### Frontend can't reach backend?
```bash
# CORS issue - backend needs to allow frontend origin
# In artifacts/api-server/src/index.ts:
// cors({ origin: ['https://your-frontend.railway.app', 'http://localhost:5173'] })
```

---

## Logs & Monitoring

Railway Dashboard → **Deployments** → **Logs**

- Frontend logs: Look for Vite build messages
- Backend logs: Look for "listening on port 8080"

---

## Next Steps

Once deployed:
1. Share your live URL with team
2. Test all 5 features in production
3. Monitor activity logs for issues
4. Scale if needed (Railway has generous free tier)

---

**You're live! 🎉**
