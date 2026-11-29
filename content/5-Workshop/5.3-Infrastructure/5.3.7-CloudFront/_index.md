---
title: "5.3.7 Amazon CloudFront"
weight: 7
draft: false
---

Goal: OAC, HTTPS, bucket policy, and a SPA Function.

Prerequisites: Complete [5.2 Preparation]({{< relref "/5-Workshop/5.2-Prerequisite/" >}}) and preceding 5.3 sections. Use us-east-1 and replace YOUR_AWS_ACCOUNT_ID with your account ID.

### 5.3.7.1 Create the distribution and OAC

In AWS Management Console, search for CloudFront → Distributions → Create distribution:

![Open CloudFront distributions.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-001.png)

*Figure 5.3.7.1. Open CloudFront distributions.*

Step 1 Choose a plan:

Select the Pay as you go tile on the right, not Flat-rate plans.

Choose Next.

Check that the Pay as you go tile has a blue border.

![Select Pay as you go.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/image-02.png)

*Figure 5.3.7.2. Select Pay as you go.*

Step 2 Get started:

Distribution name: Enter flashrush-manual-web or another recognizable name.

Distribution type: Keep Single website or app.

Choose Next.

![Name the distribution.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/image-03.png)

*Figure 5.3.7.3. Name the distribution.*

Step 3 Specify origin:

Origin type: Select Amazon S3.

![Select Amazon S3 origin.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/image-04.png)

*Figure 5.3.7.4. Select Amazon S3 origin.*

Origin: Choose Browse S3 and select the correct bucket REST endpoint:

flashrush-manual-web-YOUR_AWS_ACCOUNT_ID-us-east-1.s3.us-east-1.amazonaws.com

Origin path: Leave empty.

![Select the correct S3 REST origin.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-005.png)

*Figure 5.3.7.5. Select the correct S3 REST origin.*

Allow private S3 bucket access to CloudFront: Keep the recommended option selected.

Origin settings: Select Use recommended origin settings.

Cache settings: Select Use recommended cache settings tailored to serving S3 content. After saving, open Behaviors → Default (*) and verify Redirect HTTP to HTTPS, GET/HEAD, Managed-CachingOptimized, and Compress objects automatically = Yes.

Choose Next.

![Allow private S3 access and select cache settings.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/image-06.png)

*Figure 5.3.7.6. Allow private S3 access and select cache settings.*

Step 4 Enable security:

Under Web Application Firewall (WAF), select Do not enable security protections for this lab to avoid unintended WAF charges.

Choose Next.

![WAF selection for the lab.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/image-07.png)

*Figure 5.3.7.7. WAF selection for the lab.*

Step 5 Review and create:

Review the settings and choose Create distribution.

Verify that the browser opens the new distribution details with General, Origins, Behaviors, and other tabs.

![Review before creating the distribution.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-008.png)

*Figure 5.3.7.8. Review before creating the distribution.*

![Distribution details.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-009.png)

*Figure 5.3.7.9. Distribution details.*

Baseline and OAC configuration:

On the new distribution details page, complete these two settings to match the lab:

**Step 1.** Configure Default root object and Price class in General:

In General, choose Edit at the top right of Settings.

![Edit General Settings.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-010.png)

*Figure 5.3.7.10. Edit General Settings.*

Price class: Select Use only North America and Europe (PriceClass_100).

Default root object: Enter index.html exactly.

![PriceClass_100 and default root object index.html.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-011.png)

*Figure 5.3.7.11. PriceClass_100 and default root object index.html.*

Choose Save changes.

**Step 2.** Create and assign the intended OAC in Origins:

Open Origins → select the S3 origin → Edit.

![Edit the S3 origin.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-012.png)

*Figure 5.3.7.12. Edit the S3 origin.*

Under Origin access control, select flashrush-manual-oac if it exists. Choose Create new OAC only when creating it for the first time.

![Select or create OAC.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-013.png)

*Figure 5.3.7.13. Select or create OAC.*

Name: flashrush-manual-oac

Signing behavior: Keep Sign requests (recommended) (SigV4).

Origin type: S3 → Create.

![OAC name and request signing.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/image-14.png)

*Figure 5.3.7.14. OAC name and request signing.*

Select flashrush-manual-oac in the dropdown → Save changes.

After saving, reopen Origins and confirm the S3 REST origin uses flashrush-manual-oac with Sign requests (recommended). The Edit origin screenshot below shows the selection before saving.

![Assign OAC to the S3 origin.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-015.png)

*Figure 5.3.7.15. Assign OAC to the S3 origin.*

### 5.3.7.2 Update the S3 bucket policy for OAC and HTTPS

Open Amazon S3 → flashrush-manual-web-YOUR_AWS_ACCOUNT_ID-us-east-1 → Permissions.

![Open S3 Permissions.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-016.png)

*Figure 5.3.7.16. Open S3 Permissions.*

Scroll to Bucket policy → Edit. Add or update the CloudFront read permission and HTTP-deny condition in the Statement array using this template. Preserve other required statements, replace YOUR_AWS_ACCOUNT_ID and YOUR_DISTRIBUTION_ID, then Save changes.

```json
{
"Version": "2012-10-17",
"Statement": [
{
"Effect": "Allow",
"Principal": {"Service": "cloudfront.amazonaws.com"},
"Action": "s3:GetObject",
"Resource": "arn:aws:s3:::flashrush-manual-web-YOUR_AWS_ACCOUNT_ID-us-east-1/*",
"Condition": {"StringEquals": {
"AWS:SourceArn": "arn:aws:cloudfront::YOUR_AWS_ACCOUNT_ID:distribution/YOUR_DISTRIBUTION_ID"
}}
},
{
"Effect": "Deny",
"Principal": "*",
"Action": "s3:*",
"Resource": [
"arn:aws:s3:::flashrush-manual-web-YOUR_AWS_ACCOUNT_ID-us-east-1",
"arn:aws:s3:::flashrush-manual-web-YOUR_AWS_ACCOUNT_ID-us-east-1/*"
],
"Condition": {"Bool": {"aws:SecureTransport": "false"}}
}
]
}
```

![Edit the bucket policy for CloudFront OAC.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-017.png)

*Figure 5.3.7.17. Edit the bucket policy for CloudFront OAC.*

![Restrict read permission to the distribution ARN.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-018.png)

*Figure 5.3.7.18. Restrict read permission to the distribution ARN.*

![Save the bucket policy and HTTPS requirement.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-019.png)

*Figure 5.3.7.19. Save the bucket policy and HTTPS requirement.*

Keep Block Public Access enabled. OAC requires an S3 REST origin; website endpoints do not support this same configuration. Refer to OAC and bucket policy documentation.

![Verify S3 Block Public Access.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/image-20.png)

*Figure 5.3.7.20. Verify S3 Block Public Access.*

### 5.3.7.3 Create a CloudFront Function for React SPA routing

Return to CloudFront → Functions in the left menu → Create function:

![Open CloudFront Functions.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/image-21.png)

*Figure 5.3.7.21. Open CloudFront Functions.*

Name: flashrush-manual-spa-rewrite

Runtime: cloudfront-js-2.0

Choose Create function.

![Function name and runtime.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/image-22.png)

*Figure 5.3.7.22. Function name and runtime.*

In Build, replace the sample code with the following → Save changes:

JavaScript

```javascript
function handler(event) {
var request = event.request;
var appRoute = /^\/(products|checkout|orders|admin|monitoring|cart|account|auth|staff)(\/.*)?$/.test(request.uri);
var filePath = /\.[^/]+$/.test(request.uri);
if (appRoute && !filePath) request.uri = '/index.html';
return request;
}
```

![Save the SPA rewrite code.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/image-23.png)

*Figure 5.3.7.23. Save the SPA rewrite code.*

Open Test:

![Open Function Test.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/image-24.png)

*Figure 5.3.7.24. Open Function Test.*

Set URL path to /products/manual-sku-001 → Run test.

![Test the product route in DEVELOPMENT.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-025.png)

*Figure 5.3.7.25. Test the product route in DEVELOPMENT.*

Change URL path to /assets/missing.js → Run test.

![Test that an asset path retains its URI.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-026.png)

*Figure 5.3.7.26. Test that an asset path retains its URI.*

Inspect uri in the output. /products/manual-sku-001 must become /index.html; /assets/missing.js must remain unchanged. The two screenshots show Success in DEVELOPMENT, but Output screenshots are needed to confirm the URIs.

When deploying a new version, open Publish → Publish function to promote it to LIVE. For an existing Function, inspect LIVE before making changes.

![Publish the Function to LIVE.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/image-27.png)

*Figure 5.3.7.27. Publish the Function to LIVE.*

Return to Distributions → YOUR_DISTRIBUTION_ID → Behaviors → select Default (*) → Edit.

![Edit the default behavior.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-028.png)

*Figure 5.3.7.28. Edit the default behavior.*

Under Function associations → Viewer request, verify CloudFront Functions and flashrush-manual-spa-rewrite (LIVE). Keep a correct saved association. Otherwise select the Function, Save changes, and wait for deployment.

![Associate the Function with Viewer request.](/images/5-Workshop/FLASHRUSH/evidence/5.3.7-CloudFront/update-029.png)

*Figure 5.3.7.29. Associate the Function with Viewer request.*

Checks after saving and deployment

If the S3 bucket has no build or the website returns HTTP 403, inspect the uploaded content before blaming distribution settings. Upload the build contents to the private bucket root, assets before index.html, keep Block Public Access enabled, invalidate /*, and wait for Completed.

Once the frontend is deployed and its origin is allowed in API Gateway CORS, test the HTTPS homepage, product page, refresh /orders, and inspect API responses in Network → Fetch/XHR.


## Full-project configuration

Use this page with [5.3.10 Cognito]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.10-Cognito/" >}}). Do not reuse the reference lab User Pool/client/tables in a different manual environment.


SPA rewrite must include `/auth`, `/staff/login`, `/cart`, `/cart/checkout`, `/account/*`, and `/admin/*` as well as products/orders/checkout. Publish LIVE and associate Viewer request; Save alone is insufficient. Do not rewrite missing assets to HTML 200. `/staff/login` now redirects in React to `/auth?next=/admin`, rather than a separate admin login view.

Upload assets first and index last, invalidate `/*`, and wait for Completed. Check the homepage, `/auth`, `/account/orders`, `/admin`, and `/cart/checkout` with the new index. HTTP 200 confirms SPA delivery only; test login/JWT separately. The CORS origin must match the published domain.

### Cognito mapping

SPA rewrite must serve /auth, /account, and /admin without converting API errors into HTML. The CloudFront domain must match API CORS. Direct password authentication does not require hosted-login callbacks.
