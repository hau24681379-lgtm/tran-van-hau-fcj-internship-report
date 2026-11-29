---
title: "5.4 Application deployment"
weight: 4
draft: false
---

**Prerequisites:** Complete 5.3, especially the HTTP API endpoint, private S3 bucket, and CloudFront distribution belonging to the same manual environment.

**Backend:** In 5.3, create both Lambda functions and all five modules from the baseline. If incomplete, return to **5.3.4**. Do not use another project’s Lambda code.

## 5.4.1 Build React locally

This step produces application files locally; it does not deploy AWS infrastructure. S3 neither compiles React nor extracts frontend ZIPs. Use dist only if its source SHA and same-environment API/Cognito settings are verified; otherwise rebuild.

### 5.4.1.1 Create configuration in the editor

1. Open frontend in VS Code.

2. Create `.env.local` next to package.json.

3. Paste the following, replacing the URL with the manual endpoint from 5.3.5. Do not append /products.

```dotenv
VITE_ORDER_MODE=http
VITE_API_BASE_URL=https://YOUR_API_ID.execute-api.us-east-1.amazonaws.com
VITE_COGNITO_REGION=us-east-1
VITE_COGNITO_CLIENT_ID=YOUR_PUBLIC_CLIENT_ID
VITE_DEMO_SERVICE_ERROR=false
```

4. Save. Do not put secrets in VITE variables because they are included in public JavaScript.

5. Use Node.js 22.12 or later; the project machine has run with Node 24.

### 5.4.1.2 Build, then return to Console

Open a VS Code terminal and run these commands locally:

```powershell
Set-Location '<PATH_TO_APP_DIRECTORY>\frontend'
Remove-Item Env:VITE_ORDER_MODE -ErrorAction SilentlyContinue
Remove-Item Env:VITE_API_BASE_URL -ErrorAction SilentlyContinue
Remove-Item Env:VITE_DEMO_SERVICE_ERROR -ErrorAction SilentlyContinue
Remove-Item Env:VITE_COGNITO_CLIENT_ID -ErrorAction SilentlyContinue
Remove-Item Env:VITE_COGNITO_REGION -ErrorAction SilentlyContinue
npm.cmd ci
if ($LASTEXITCODE -ne 0) { throw 'Dependency installation failed' }
npm.cmd run lint
if ($LASTEXITCODE -ne 0) { throw 'Lint failed' }
npm.cmd test
if ($LASTEXITCODE -ne 0) { throw 'Tests failed' }
npm.cmd run build
if ($LASTEXITCODE -ne 0) { throw 'Build failed; do not upload' }
```

Remove-Item here clears only the current terminal environment variables, not files. This prevents stale shell values from overriding .env.local. Wait for a successful build and verify index.html and assets in frontend/dist. Continue with 5.4.3 to upload through the S3 Console.

Rebuild whenever the API URL changes. Do not substitute src, package.json, or an unextracted ZIP for dist files.

## 5.4.2 Prepare the frontend build

After obtaining the endpoint in 5.3.5, complete **5.4.1** to create frontend/dist targeting the manual API, then return here. S3 does not build React source; src/package.json do not replace dist.

## 5.4.3 Upload through the S3 Console

In the bucket, choose Upload and select **the contents of frontend/dist**, including index.html, assets, images, and other build files. Do not create a dist/ prefix by uploading the enclosing folder.

Use the upload interface:

1. Bucket → Objects → Upload → **Add folder**. Select assets inside dist, then images and any other folders.

2. Choose Add files for other root files, excluding index.html for now.

3. Upload → wait for all Succeeded → Close.

4. Upload again → Add files → select only dist/index.html.

5. Under Properties → Metadata, add Cache-Control=no-cache if available; this can also be edited later in object Properties.

6. Upload → wait for Succeeded.

7. In Objects, verify index.html is at the root beside assets/ and images/, not at dist/index.html.

8. Open index.html → Properties → Metadata; verify Content-Type=text/html.

9. Inspect a .js file for JavaScript MIME and a .css file for text/css. Correct and save metadata if needed.

10. Do not grant public read access. Invalidate CloudFront after updating the website as described in 5.4.4.

**Checkpoint:** index.html is at the bucket root. Anonymous access to its S3 object URL should be denied.

## 5.4.4 Connect CloudFront to the HTTP API

1. Open API Gateway → CORS and add `https://YOUR_DOMAIN.cloudfront.net`.

2. Wait for distribution deployment.

3. Open the HTTPS homepage, view a product, place a test order, and open My Orders.

4. Refresh `/products/manual-sku-001` and `/orders` directly.

5. In DevTools → Network, verify products/orders requests reach the manual API rather than browser mock data.

6. Open `/assets/definitely-missing.js`: expect 403/404, not index.html with HTTP 200.

7. After frontend changes, create invalidation `/*` in Invalidations and wait for Completed.

Managed-CachingOptimized has a minimum TTL; no-cache on index does not guarantee immediate CDN cache bypass. Invalidate after each Console upload as described here. Design and test a different production cache policy separately if needed.

**Checkpoint:** The homepage returns 200, product routes refresh, S3 objects remain private, and orders reach the real API. Test /auth, /account/orders, /cart/checkout, and /admin permissions in 5.5; HTTP 200 alone does not prove authorization.

## 5.4.5 Deployment checklist

- [ ] Upload `frontend/dist/index.html` to the bucket root, not under `dist/`.
- [ ] S3 Block Public Access remains enabled and CloudFront uses OAC.
- [ ] Configure the HTTP API endpoint at React build time.
- [ ] CORS includes the exact CloudFront HTTPS origin.
- [ ] The homepage and product details open through CloudFront and refresh without errors.
- [ ] DevTools Network shows `/products` requests reaching the manual API Gateway rather than only mock data.

Next: [5.5 Testing and monitoring]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}}).

## Align the build with the source baseline

Use the application root at the commit pinned in 5.2, not an untraceable ZIP/snapshot. Home/Listing/Detail read products and campaigns over HTTP. Fix missing schema/campaign data instead of switching to mocks. Signed-out purchases use /checkout; /orders is guest history scoped to the browser/API. The full version also requires authenticated cart, voucher, admin, and monitoring tests with Cognito and all five tables.

Do not put another environment’s VITE_COGNITO_CLIENT_ID or VITE_COGNITO_REGION in .env.local. Clear existing terminal values before building. Rebuild after endpoint changes and never upload .env or secrets to S3.

For updates, retain the old dist for rollback. Upload assets first and index last, verify hashes/names and MIME types, invalidate `/*`, and wait for Completed. Keep old assets while browsers may still cache the old index. Roll back with the saved dist in the same order, then invalidate.


## Full-project configuration

Use this page with [5.3.10 Cognito]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.10-Cognito/" >}}). Do not mix reference-lab User Pool/client/tables with another manual environment.


The full build requires a Cognito public client in the **same environment** as the API:

```dotenv
VITE_ORDER_MODE=http
VITE_API_BASE_URL=https://YOUR_API_ID.execute-api.us-east-1.amazonaws.com
VITE_COGNITO_REGION=us-east-1
VITE_COGNITO_CLIENT_ID=YOUR_PUBLIC_CLIENT_ID
VITE_DEMO_SERVICE_ERROR=false
```

Pool ID belongs to the backend. Never put client secrets, passwords, or access tokens in frontend .env files. Rebuild after API/client changes. Run npm ci, lint, test, then build; do not upload .env. Customers and staff log in at `/auth`; `/auth/me` roles select `/admin` for owner/manager/support, `/admin/inventory` for warehouse, or `/account` for customers. APIs still enforce endpoint permissions.

Current CI/CD publishes the **lab frontend** after main pushes and checks. It does not provision infrastructure or deploy backend. A separate manual bucket is not automatically updated. Release compatible backend before dependent frontend. Record commits/artifacts at handover; a successful pipeline does not prove data or schema migration.

### Cognito mapping

Use VITE_API_BASE_URL, VITE_COGNITO_CLIENT_ID, and VITE_COGNITO_REGION from the same environment. The shared /auth screen calls /auth/me for roles. Frontend-only CI does not update Cognito, API routes, or Lambda.
