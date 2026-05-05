# ✅ Integration Checklist

Copy these files exactly to these locations in your Operix GitHub repo:

## Frontend Files

```
FROM                                    → TO
======================================  ==========================================
artifacts/operix/src/App.tsx           → artifacts/operix/src/App.tsx
artifacts/operix/src/pages/onboarding.tsx → artifacts/operix/src/pages/onboarding.tsx
artifacts/operix/src/pages/sessions.tsx → artifacts/operix/src/pages/sessions.tsx
artifacts/operix/src/pages/settings.tsx → artifacts/operix/src/pages/settings.tsx
artifacts/operix/src/components/empty-state.tsx → artifacts/operix/src/components/empty-state.tsx
```

## Backend Files

```
FROM                                    → TO
======================================  ==========================================
artifacts/api-server/src/lib/activity-logger.ts → artifacts/api-server/src/lib/activity-logger.ts
artifacts/api-server/src/routes/staff.ts → artifacts/api-server/src/routes/staff.ts
artifacts/api-server/src/routes/cases.ts → artifacts/api-server/src/routes/cases.ts
artifacts/api-server/src/routes/sessions.ts → artifacts/api-server/src/routes/sessions.ts
```

## API Files

```
FROM                                    → TO
======================================  ==========================================
lib/api-spec/openapi.yaml             → lib/api-spec/openapi.yaml
```

---

## Copy Commands (Paste in Terminal)

### All at Once
```bash
# Frontend
cp artifacts/operix/src/App.tsx YOUR_REPO/artifacts/operix/src/
cp artifacts/operix/src/pages/onboarding.tsx YOUR_REPO/artifacts/operix/src/pages/
cp artifacts/operix/src/pages/sessions.tsx YOUR_REPO/artifacts/operix/src/pages/
cp artifacts/operix/src/pages/settings.tsx YOUR_REPO/artifacts/operix/src/pages/
cp artifacts/operix/src/components/empty-state.tsx YOUR_REPO/artifacts/operix/src/components/

# Backend
cp artifacts/api-server/src/lib/activity-logger.ts YOUR_REPO/artifacts/api-server/src/lib/
cp artifacts/api-server/src/routes/staff.ts YOUR_REPO/artifacts/api-server/src/routes/
cp artifacts/api-server/src/routes/cases.ts YOUR_REPO/artifacts/api-server/src/routes/
cp artifacts/api-server/src/routes/sessions.ts YOUR_REPO/artifacts/api-server/src/routes/

# API
cp lib/api-spec/openapi.yaml YOUR_REPO/lib/api-spec/
```

---

## After Copying Files

### 1. Regenerate API Types
```bash
pnpm --filter @workspace/api-spec run codegen
```

### 2. Verify Imports
Check that these imports exist in your files:
- `import { logActivity } from "../../lib/activity-logger";` (in staff.ts, cases.ts, sessions.ts)
- `import { EmptyState } from "../../components/empty-state";` (in sessions.tsx, staff.tsx, etc.)

### 3. Test Locally
```bash
# Terminal 1
pnpm --filter @workspace/api-server run dev

# Terminal 2
pnpm --filter @workspace/operix run dev
```

### 4. Verify No TypeScript Errors
```bash
pnpm --filter @workspace/operix run build
pnpm --filter @workspace/api-server run build
```

---

## Final Steps Before Deploying

- [ ] All files copied to correct locations
- [ ] `pnpm --filter @workspace/api-spec run codegen` run successfully
- [ ] No TypeScript errors in IDE
- [ ] Local dev servers start without errors
- [ ] Created `.env.local` with Clerk keys
- [ ] Database migrations run: `pnpm --filter @workspace/db run push`
- [ ] Commit and push to GitHub

---

## Ready to Deploy?

✅ Go to [RAILWAY_DEPLOYMENT.md](./RAILWAY_DEPLOYMENT.md)
