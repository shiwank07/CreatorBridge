# Environment variables

Never commit real values. Local values belong in ignored `.env.local`, `.env.playwright`, or `.dev.vars` files. Cloudflare runtime secrets belong in Worker secrets; GitHub Actions credentials belong in GitHub environment or repository secrets.

## Build-time public variables

These values are embedded into browser bundles when referenced by client code and are therefore public.

| Variable | Required | Environments | Purpose | Configure in | Public |
| --- | --- | --- | --- | --- | --- |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Production authentication | Preview, production | Identifies the matching Clerk instance | GitHub environment variable for builds; Cloudflare variable for runtime | Yes |
| `NEXT_PUBLIC_APP_URL` | Production | Preview, production | Canonical application URL and metadata base | GitHub environment variable and Cloudflare variable | Yes |
| `NEXT_PUBLIC_CLERK_SIGN_IN_URL` | Optional; defaults to `/sign-in` | All | Clerk sign-in route | Build environment | Yes |
| `NEXT_PUBLIC_CLERK_SIGN_UP_URL` | Optional; defaults to `/sign-up` | All | Clerk sign-up route | Build environment | Yes |
| `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL` | Optional; defaults to app flow | All | Post-sign-in route | Build environment | Yes |
| `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL` | Optional; defaults to app flow | All | Post-sign-up route | Build environment | Yes |
| `NEXT_PUBLIC_CONTACT_EMAIL_DOMAIN` | Optional | All | Domain shown for public contact addresses | Build environment | Yes |
| `NEXT_PUBLIC_SUPPORT_EMAIL` | Optional | All | Public support address | Build environment | Yes |
| `NEXT_PUBLIC_PARTNERSHIPS_EMAIL` | Optional | All | Public partnerships address | Build environment | Yes |
| `NEXT_PUBLIC_LEGAL_EMAIL` | Optional | All | Public legal address | Build environment | Yes |

`NEXT_PUBLIC_*` values must never contain secrets. Changing one requires a new build because client-side values are compiled into output.

## Runtime secrets and server configuration

| Variable | Required | Environments | Purpose | Configure in | Public |
| --- | --- | --- | --- | --- | --- |
| `CLERK_SECRET_KEY` | Production authentication | Preview, production | Server-side Clerk API authentication | `wrangler secret put CLERK_SECRET_KEY` | No |
| `CLERK_WEBHOOK_SECRET` | Fallback if `CLERK_WEBHOOK_SIGNING_SECRET` is unset | Preview, production | Verifies Clerk webhook signatures | Hosting secret store | No |
| `CLERK_WEBHOOK_SIGNING_SECRET` | Preferred if Clerk webhooks are enabled | Preview, production | Verifies Clerk webhook signatures | Hosting secret store | No |
| `MONGODB_URI` | Database-backed features | Preview, production | TLS MongoDB Atlas connection URI | Hosting secret store | No |
| `MONGODB_DB_NAME` | Recommended | Preview, production | Selects the application database | Encrypted secret or env variable | No |
| `ADMIN_CLERK_USER_IDS` | **Required in production** | Production (optional preview) | Immutable comma-separated Clerk user ID allowlist for admin access | Hosting secret store | No |
| `ADMIN_EMAILS` | Non-production fallback only | Local/preview/E2E (ignored in strict production) | Comma-separated admin email allowlist | Hosting secret store | No |
| `R2_ENDPOINT` | Private proof uploads | Preview, production | Cloudflare R2 S3-compatible endpoint (`https://<account-id>.r2.cloudflarestorage.com`) | Hosting secret/env store | No |
| `R2_ACCESS_KEY_ID` | Private proof uploads | Preview, production | Scoped R2 S3 API access key ID | Hosting secret store | No |
| `R2_SECRET_ACCESS_KEY` | Private proof uploads | Preview, production | Scoped R2 S3 API secret access key | Hosting secret store | No |
| `R2_BUCKET_NAME` | Private proof uploads | Preview, production | Private R2 bucket name (use a separate bucket for preview) | Hosting env store | No |
| `RESEND_API_KEY` | If outbound email is enabled | Preview, production | Resend API credential | Hosting secret store | No |
| `RESEND_WEBHOOK_SECRET` | If Resend webhooks are enabled | Preview, production | Verifies Resend Svix webhook signatures | Hosting secret store | No |
| `EMAIL_FROM` | Optional (has default) | Preview, production | Verified sender identity (`@updates.branzzo.com`) | Hosting env store | Not sensitive, server-only |
| `EMAIL_SECURITY_FROM` | Optional (has default) | Preview, production | Verified security sender identity (`@updates.branzzo.com`) | Hosting env store | Not sensitive, server-only |
| `EMAIL_REPLY_TO` | Optional (has default) | Preview, production | Reply-to address | Hosting env store | Not sensitive |
| `EMAIL_LOGO_URL` | Optional override | Preview, production | Public HTTPS URL for email logo | Hosting env store | Yes |
| `EMAIL_ASSET_BASE_URL` | Optional | Preview, production | Public HTTPS asset origin for deriving `/branding/branzzo-logo.png` | Hosting env store | Yes |
| `APP_URL` | Optional fallback | Preview, production | Server-side fallback origin for email logo resolution | Hosting env store | Yes |
| `SEED_ALLOW_PRODUCTION` | Normally unset | Controlled maintenance only | Explicit guard for production seed execution | Operator shell only | No |
| `SEED_TEST_PASSWORD` | Seed operation only | Isolated test data only | Password used by the seed script | Operator or CI secret store | No |

Cloudflare Worker runtime variables are available through the Node compatibility `process.env` bridge. Configure secrets before deployment. Do not place them under `vars` in `wrangler.jsonc`.

## CI-only variables and secrets

| Variable | Required | Scope | Purpose | Configure in | Public |
| --- | --- | --- | --- | --- | --- |
| `CLOUDFLARE_API_TOKEN` | Deployment | GitHub `production` environment | Scoped Workers deployment credential | GitHub environment secret | No |
| `CLOUDFLARE_ACCOUNT_ID` | Deployment | GitHub `production` environment | Selects Cloudflare account | GitHub environment secret | No |
| `PRODUCTION_URL` | Deployment smoke test | GitHub `production` environment | Deployed canonical URL | GitHub environment variable | Yes |
| `ANALYTICS_TEST_MONGODB_URI` | Optional CI integration job | Repository or environment | Dedicated, disposable analytics test database | GitHub secret | No |
| `E2E_MONGODB_URI` | Authenticated E2E | E2E CI only | Dedicated E2E database, never production | GitHub secret | No |
| `E2E_CLERK_PUBLISHABLE_KEY` | Authenticated E2E | E2E CI only | Publishable key for test Clerk instance | GitHub secret | Technically public, retained with the test configuration |
| `E2E_CLERK_SECRET_KEY` | Authenticated E2E | E2E CI only | Secret key for test Clerk instance | GitHub secret | No |
| `E2E_CREATOR_EMAIL` | Authenticated E2E | E2E CI only | Seeded creator account | GitHub secret | No |
| `E2E_BRAND_EMAIL` | Authenticated E2E | E2E CI only | Seeded brand account | GitHub secret | No |
| `E2E_ADMIN_EMAIL` | Authenticated E2E | E2E CI only | Seeded admin account | GitHub secret | No |
| `E2E_CLERK_TEST_OTP` | Authenticated E2E | E2E CI only | Clerk test OTP | GitHub secret | No |
| `BASE_URL` | E2E runner | CI | Local server URL used by Playwright | Workflow environment | Yes |
| `CI` | Automatic | CI | Enables CI behavior and retries | GitHub Actions | Yes |

Forked pull requests do not receive repository secrets. Public tests still run; database integration and authenticated E2E explicitly skip when their isolated credentials are unavailable.

Trusted CI does not silently skip these gates: internal CI requires `ANALYTICS_TEST_MONGODB_URI`, while authenticated browser tests require the protected GitHub `e2e` environment. Only untrusted forks may run the public secret-free subset.
# Private proof uploads

Payment and campaign proof screenshots use the private Cloudflare R2 bucket via the AWS S3-compatible client (`@aws-sdk/client-s3`). Configure `R2_ENDPOINT`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, and `R2_BUCKET_NAME` in the hosting environment (for example Railway or Vercel). Production should target `branzzo-uploads`; preview/staging should use a separate bucket such as `branzzo-uploads-staging`. Never enable public bucket access.

On Vercel, `VERCEL_ENV` distinguishes `preview` from `production` even though Vercel sets `NODE_ENV=production` for both. `lib/clerk-config.ts` uses `VERCEL_ENV` so Preview deployments can safely use paired Clerk test keys (`pk_test_` / `sk_test_`), while Production strictly enforces live keys and `ADMIN_CLERK_USER_IDS`.

`EMAIL_LOGO_URL` remains an optional backward-compatible override. By default email templates derive the verified `/branding/branzzo-logo.png` asset from `APP_URL`, then `NEXT_PUBLIC_APP_URL`.
