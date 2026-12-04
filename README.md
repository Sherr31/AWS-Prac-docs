# Portfolio on AWS S3 + CloudFront

Recreating the portfolio deployment outside Vercel: a React 18 + Vite build served from a **private S3 bucket** through a **CloudFront** distribution.

| | |
|---|---|
| Bucket | `www.shehryar-s-portfolio.vercel.app` (us-east-1) |
| CloudFront distribution | `E1YV0CZROM1P7X` (`cdn-test`) |
| CloudFront domain | https://d1ksito63iy7u2.cloudfront.net |
| Origin access control | `E3P5UUXYEE1NQP` (SigV4 / OAC) |
| Live app | https://d1ksito63iy7u2.cloudfront.net |
| Original (Vercel) | https://shehryar-s-portfolio.vercel.app/#home |

The Vercel deployment keeps running as before — this is a parallel, self-managed copy of the same site on AWS.

## What happened

I wanted to host the portfolio myself instead of relying only on Vercel, so the goal was a CDN in front of object storage with **no public S3 access** at all.

1. **Created a bucket then uploaded the build.** The React/Vite project was built locally and only the contents of `dist/` were uploaded — `index.html` at the bucket root, plus the hashed `assets/` bundles, `favicon/`, and the resume PDF. In total 18 objects, 590.2 KB, all uploaded successfully.
2. **Locked the bucket down before wiring the CDN.** All four Block Public Access settings were turned on, so the S3 endpoint cannot be reached directly — every request has to go through CloudFront.
3. **Gave CloudFront permission via OAC.** The distribution uses an Origin Access Control and a bucket policy that allows `s3:GetObject` only to the CloudFront service principal, and only for this one distribution (matched on `AWS:SourceArn`).
4. **Created the distribution and pointed it at the S3 REST endpoint.** Requests are signed by OAC, cached at the edge, and served over the `*.cloudfront.net` domain.
5. **Set `index.html` as the default root object, then invalidated `/*`** to flush the stale copies that were already cached at the edge.

Two things went wrong along the way and are documented at the end: an `AccessDenied` XML page at the CloudFront root, and an unstyled, header-only render from uploading an incomplete build.

## Architecture

```
Browser
  │  https://d1ksito63iy7u2.cloudfront.net
  ▼
CloudFront distribution E1YV0CZROM1P7X
  │  SigV4-signed request via OAC E3P5UUXYEE1NQP
  ▼
S3 REST endpoint (us-east-1)
  www.shehryar-s-portfolio.vercel.app.s3.us-east-1.amazonaws.com
  │  Block Public Access: all four settings on
  ▼
Bucket objects: index.html · assets/*.js|*.css · favicon/favicon.svg · Shehryar's Resume.pdf
```

## Walkthrough

### 1. The bucket and the uploaded build

![S3 bucket objects](pics/01-s3-bucket-created.png)

The bucket holds exactly what Vite emitted, with `index.html` at the root so it can act as the website entry point. `assets/` contains the hashed JS/CSS bundles, `favicon/` the icon, and the resume PDF sits at the top level for a stable link.

### 2. Upload result — 18 files, 590.2 KB, 0 failed

![S3 upload succeeded](pics/02-s3-files-uploaded.png)

The upload summary confirms the whole build made it across: `index.html` (2.1 KB), `favicon.svg` (1.5 KB), the large `react-*.js` vendor chunk (137.4 KB), the per-section `Contact`/`Skills`/`Learning`/`index` chunks, two section CSS files, and `Shehryar's Resume.pdf` (255.1 KB). Nothing failed, so no missing-asset 404s later.

### 3. Public access fully blocked

![Block public access settings](pics/03-block-public-access.png)

`Block all public access` is **On**, with all four individual settings checked — ACLs (existing and new), bucket policies, and cross-account access. This is what guarantees the S3 endpoint returns `403 AccessDenied` and cannot be used to bypass the CDN.

### 4. Bucket policy granting CloudFront only

![S3 bucket policy JSON](pics/04-s3-bucket-policy.png)

The policy is scoped as tightly as possible:

```json
{
  "Version": "2008-10-17",
  "Id": "PolicyForCloudFrontPrivateContent",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipal",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::www.shehryar-s-portfolio.vercel.app/*",
      "Condition": {
        "ArnLike": {
          "AWS:SourceArn": "arn:aws:cloudfront::05511817997:distribution/E1YV0CZROM1P7X"
        }
      }
    }
  ]
}
```

Read-only (`s3:GetObject`), on objects only, to the CloudFront service — and the `AWS:SourceArn` condition means even another CloudFront distribution in the same account could not read the bucket.

### 5. The distribution

![CloudFront distribution General tab](pics/05-cloudfront-distribution.png)

Distribution `E1YV0CZROM1P7X` (`cdn-test`) on all edge locations, HTTP/2 enabled, served from `d1ksito63iy7u2.cloudfront.net`. The key setting visible here is **Default root object: `index.html`** — without it a request for `/` has no object to resolve. No alternate domain name or certificate is attached yet, so it is reached via the CloudFront domain.

### 6. Origin and Origin Access Control

![CloudFront origin settings](pics/06-cloudfront-origin-oac.png)

The origin is the **REST** endpoint `www.shehryar-s-portfolio.vercel.app.s3.us-east-1.amazonaws.com` (not the S3 website endpoint, which would be public), with origin access `E3P5UUXYEE1NQP` — the OAC that signs requests. No origin path, so object keys map straight onto the URL path. Origin Shield and mutual TLS are left off for a single-origin static site.

### 7. Cache invalidation

![CloudFront invalidation completed](pics/07-cloudfront-invalidation.png)

After replacing the build, the old `index.html` was still being served from edge locations. An invalidation for `/*` (ID `IEWP40TUQWBFXX982RAQMH563D`) completed, forcing every edge to refetch from S3. This is the step to repeat after each new deploy.

### 8. Deployed app

![Portfolio served from CloudFront](pics/08-app-deployed.png)

The live site at https://d1ksito63iy7u2.cloudfront.net rendering fully — styled hero, custom illustration, navigation, and the resume link working. Browser DevTools showed `x-cache: Hit from cloudfront` on reloads, confirming requests are being served from the edge rather than hitting S3 each time.

## Deploying again

```bash
cd <portfolio-project>
npm run build
aws s3 sync dist/ s3://www.shehryar-s-portfolio.vercel.app --delete
aws cloudfront create-invalidation \
  --distribution-id E1YV0CZROM1P7X \
  --paths "/*"
```

`--delete` removes bundles from previous builds so stale hashed files don't pile up; the invalidation makes the new `index.html` visible immediately.

## Problems hit and fixes

**`<Code>AccessDenied</Code>` XML at the CloudFront root.** Even with a correct OAC policy, `https://…cloudfront.net/` failed. With no default root object, CloudFront asks S3 for the bucket root, which is a `ListBucket` call — not permitted by design. Fixed by setting **Default root object** to `index.html` under the distribution's General settings, so `/` resolves to a `GetObject`. (The correct fix; loosening the policy to allow listing would have been the wrong one.)

**Unstyled page, only the header visible.** The first attempt uploaded `index.html` on its own. S3 serves static files and runs no build step, so the `<script>`/`<link>` tags pointed at bundles that were never uploaded. Fixed by building locally and uploading the entire contents of `dist/`.

**Stale content after re-upload.** New files were in the bucket, but the edge kept returning the previously cached `index.html` for up to the TTL. Fixed with a `/*` invalidation after the upload, now part of the deploy routine above.

## Notes

- Bucket and distribution ARNs use account `05511817997`; the distribution ID and OAC ID are specific to this setup.
- No custom domain or ACM certificate is configured yet — the site is reached over the `cloudfront.net` domain.
- This repository contains the deployment walkthrough and screenshots; the React/Vite source lives in the portfolio project itself.
