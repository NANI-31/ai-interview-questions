# Vercel — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What files does a React production build need to serve on Vercel?

**Answer**  
Vercel serves the static build output (typically `dist/` for Vite or `build/` for Create React App): `index.html`, content-hashed JavaScript and CSS bundles, static assets (images, fonts, favicon), and optional web manifest or source maps kept private. It does **not** need `node_modules/` or source JSX files at runtime.

## 2. How do preview and production environments differ?

**Answer**  
Production deploys from your main branch onto the live custom domain with production environment variables, caching, and analytics. Preview deployments spin up isolated HTTPS URLs for every pull request or feature branch using preview-scoped env vars (pointing to staging APIs/test data), letting teams review UI changes and run checks safely before merging.

## 3. What determines the build command and output directory?

**Answer**  
Vercel auto-detects the framework preset from `package.json` (for example, Vite defaults to `npm run build` and `dist`, Next.js to `next build` and `.next`), and any overrides set in Project Settings or `vercel.json` take precedence. Monorepos also require configuring the Root Directory so Vercel reads the right app's `package.json`.

## 4. Why can a frontend environment variable be visible to browser users?

**Answer**  
Frameworks inline variables prefixed with `VITE_`, `NEXT_PUBLIC_`, or `REACT_APP_` directly into the compiled JavaScript bundle sent to every visitor's browser. Anyone can read them in DevTools or View Source. Only store public values (such as an API base URL or public analytics ID) there; keep secrets strictly on the backend or serverless functions.

## 5. How would you point a preview deployment to a test API?

**Answer**  
In Vercel Project Settings → Environment Variables, define the same key (for example, `VITE_API_URL`) separately for **Preview** (`https://staging-api.example.com`) and **Production** (`https://api.example.com`). Trigger a rebuild afterward, because frontend env vars are baked in at build time rather than read dynamically on page load.

```bash
vercel env add VITE_API_URL preview
# Enter: https://staging-api.example.com
vercel env add VITE_API_URL production
# Enter: https://api.example.com
```

## 6. Why might a nested route work through navigation but fail on refresh?

**Answer**  
During in-app navigation, React Router intercepts the click client-side and swaps components without requesting the server. On a full browser refresh of `/orders/42`, the browser requests that exact path from the CDN; without an SPA rewrite sending unknown paths to `/index.html`, Vercel looks for a static file named `orders/42` and returns `404`.

## 7. How would you configure a single-page app fallback without hiding missing assets?

**Answer**  
Order rewrite rules so real static files are served first—or restrict the fallback regex to exclude `/assets/`, `/api/`, and paths containing file extensions—sending only unmatched extensionless routes to `/index.html`. That way, broken `.js` or `.png` links still return honest `404` responses instead of HTML causing cryptic MIME errors.

```json
{
  "rewrites": [
    {
      "source": "/((?!api/|assets/|.*\\..*).*)",
      "destination": "/index.html"
    }
  ]
}
```

## 8. Why might a deployed page still call localhost?

**Answer**  
Usually because the frontend environment variable (like `VITE_API_URL`) is missing in Vercel, misspelled without the required framework prefix (`VITE_`), hardcoded as a fallback (`|| "http://localhost:8000"`), or was added **after** the build ran without triggering a fresh rebuild. Inspect the bundled JS or Network tab to confirm which URL actually shipped.

## 9. How would you investigate a browser request blocked only on a preview domain?

**Answer**  
Check the browser DevTools Console and Network tabs for the exact block reason: most commonly the backend's CORS `allow_origins` only lists `https://app.example.com` and rejects the dynamic `*.vercel.app` preview origin (often failing on the `OPTIONS` preflight). Also verify `SameSite`/`Secure` cookie flags, mixed-content HTTP calls from HTTPS previews, and Vercel Deployment Protection headers blocking API callbacks.

## 10. What can explain stale JavaScript after a new release?

**Answer**  
Stale code occurs when `index.html` or a service worker stays cached aggressively, pointing the browser to old hashed JS bundles instead of the new manifest. Set `Cache-Control: no-cache` on `index.html` while keeping `immutable` long-term caching on content-hashed assets, and update or prompt reloads when a service worker activates. Also check whether an open tab simply never refreshed after deployment.

## 11. How would you verify a production deployment on a slow mobile connection?

**Answer**  
Run Lighthouse mobile audits and Chrome DevTools Network throttling (Slow 4G, 4× CPU slowdown) against the live URL, verifying Core Web Vitals (LCP, INP, CLS), loading skeletons, timeout/retry states, bundle sizes, and image compression—then sanity-check on a real mobile device to catch touch, viewport, and Safari rendering issues desktop emulation misses.

## 12. When would reverting a frontend deployment require coordinating with the API team?

**Answer**  
Coordinate before rolling back whenever a recent backend release introduced a breaking change—removed/renamed endpoints, changed response shapes, new required fields, or rotated auth flows—that the older frontend bundle cannot speak to. Rolling back only the frontend in that state restores incompatible requests; you must either revert both together or keep the API backward-compatible first.
