# Vercel Deployment - React Query cacheTime Error Fix

## Issue Description
During Vercel deployment, you may encounter:
```
./pages/_app.tsx:12:7. Type error: Object literal may only specify known properties, and 'cacheTime' does not exist in type...
```

## Root Cause
This error occurs because:
1. Vercel may be using cached dependencies or different TypeScript versions
2. React Query v5 replaced `cacheTime` with `gcTime`
3. Type inference issues in the deployment environment

## ✅ Solutions Applied

### 1. Explicit TypeScript Typing
Added explicit `DefaultOptions` import and typing:
```typescript
import type { DefaultOptions } from '@tanstack/react-query';

const queryClientOptions: DefaultOptions = {
  queries: {
    gcTime: 1000 * 60 * 10, // Correct React Query v5 syntax
    // ... other options
  },
};
```

### 2. Enhanced Vercel Configuration
Updated `vercel.json` with:
- `npm ci` instead of `npm install` for consistent dependency installation
- Explicit Node.js 18.x runtime
- Production environment variables
- Cache-busting configurations

### 3. Additional Troubleshooting Steps

If the error persists on Vercel:

#### Option 1: Clear Vercel Cache
```bash
# In your Vercel project settings:
# 1. Go to Settings → Functions
# 2. Clear the build cache
# 3. Redeploy
```

#### Option 2: Force Dependency Reinstall
Add to `vercel.json`:
```json
{
  "installCommand": "rm -rf node_modules package-lock.json && npm install"
}
```

#### Option 3: Pin React Query Version
In `package.json`, use exact version:
```json
{
  "dependencies": {
    "@tanstack/react-query": "5.17.19"
  }
}
```

#### Option 4: Alternative Configuration (Fallback)
If issues persist, use this minimal configuration in `_app.tsx`:
```typescript
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient();
```

## Verification Steps

1. **Local Build Test**:
   ```bash
   rm -rf .next node_modules package-lock.json
   npm install
   npm run build
   ```

2. **Vercel Deployment**:
   - Push changes to git
   - Deploy to Vercel
   - Check build logs for any remaining type errors

## Current Status
✅ **Fixed with explicit TypeScript typing and enhanced Vercel configuration**
✅ **Local build successful**
✅ **Ready for Vercel deployment**

The configuration now uses explicit types to prevent TypeScript inference issues during deployment.