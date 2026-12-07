# GDS Puppies EveryApp pilot

## Intended deployment

This checkout prepares a Gateway based on EveryApp Gateway `v0.4.3` for the
Cloudflare account `Design Spek Co`. It contains a narrow GDS OIDC ES256
compatibility patch and regression tests. No Cloudflare resources have been
created from this checkout yet.

| Component | Intended hostname | Pinned release |
| --- | --- | --- |
| Gateway | `ops.gdspuppies.com` | EveryApp Gateway `v0.4.3` + this checkout's patch |
| OpenSEO | `openseo.ops.gdspuppies.com` | `v0.1.34` |
| OpenCRM | `crm.ops.gdspuppies.com` | `v0.1.0-20261117-e4f7c49` |
| OpenAnalytics | `analytics.ops.gdspuppies.com` | `v0.7.1-20261113-976a93e` |

Workspace name: `GDS Puppies Ops`. Cloudflare Access is intentionally left off
for this pilot. Keep the owner password sign-in enabled as a recovery path.
Do not install OpenScribe, OpenMail, or other sample apps.

## Recorded versions

- Node.js `v24.19.0`; npm `11.6.0`; pnpm `10.34.5`
- EveryApp CLI `0.4.3` (run as `pnpm everyapp` from this checkout)
- Gateway source tag `gateway-v0.4.3`, upstream commit
  `726a0d6728669768d6af8d135e34c78d9825c883`
- Tested customization branch `gds-pilot/es256-oidc` in
  `https://github.com/rancherdx/every-app-gds-pilot`, current commit
  `186d4526ab69b7eb998c22a84be044edbc68411d`
- App releases: OpenSEO `v0.1.34`; OpenCRM
  `v0.1.0-20261117-e4f7c49`; OpenAnalytics
  `v0.7.1-20261113-976a93e`

The app versions were confirmed by install dry-runs. Pin installs to the
corresponding GitHub release page URLs rather than a moving `latest` alias.

## OIDC settings

- Issuer: `https://yqqetefbbhpezkbsgbmg.supabase.co/auth/v1`
- Discovery: `https://yqqetefbbhpezkbsgbmg.supabase.co/auth/v1/.well-known/openid-configuration`
- Callback to register: `https://ops.gdspuppies.com/api/auth/callback/oidc`
- Scopes: `openid email profile`; authorization code with PKCE (S256)
- Button label: `Continue with GDS Puppies`
- A dedicated confidential client was registered for this Gateway only:
  `f1aca781-f005-4243-ad88-dad9f9dbc84c`, exact callback above,
  `client_secret_post` (the method the pinned Gateway release uses). Its secret is in LocalVault as
  `EVERYAPP_GDS_OIDC_CLIENT_SECRET`. Keep it out of the checkout and shell
  history; when configuring the Gateway, pass an ephemeral environment
  variable name to `pnpm everyapp signin add oidc --client-secret-from-env`.
- Gateway membership remains invite-only and verified-email gated.
- GDS publishes ES256 with an EC P-256 JWK. The upstream Gateway supports
  RS256 only, so the patch accepts RS256 or ES256 only when the issuer's
  discovery document advertises it and a single matching public key is found.
- After a successful ID-token signature and claim verification, the Gateway
  records only the public `alg` and `kid` in the structured log event
  `signin.oidc.id_token_verified`; no token or claims are logged.

## App setup limits

- OpenSEO installs, but needs DataForSEO and OpenRouter credentials before
  research features work. No usable provider credentials were found in the
  approved LocalVault metadata. Do not run paid research or enable recurring
  checks without separately approved usage.
- OpenCRM's contact, deal, task, note, and permission trial can use sample data
  without optional AI. The previously stored Workers AI token failed Cloudflare
  token verification; obtain a valid Workers AI token before enabling the
  optional model feature. Mailbox and enrichment connections stay off.
- OpenAnalytics can run without provider credentials. Keep its tracking tag on
  a test page or staging site until production placement is separately chosen.
- Keep GDS's existing backend authoritative. Do not set up a production sync
  from OpenCRM during the pilot.

## Rollback

1. For an individual app, run `pnpm everyapp delete <app-id>` from the app
   checkout. This detaches it from the Gateway and keeps its Worker and data.
2. To remove the app's Worker and app-owned data permanently, use
   `pnpm everyapp delete <app-id> --purge` after reviewing the CLI's resource
   summary. Do not purge unrelated data.
3. To roll the Gateway back to the prior supported release, run
   `pnpm everyapp setup --domain ops.gdspuppies.com --account-id 75edeed6f14f0ede4fcb9977dbf07de5 --release <prior-release> --downgrade --no-access`.
   Gateway database migrations are retained on downgrade.
4. To remove only a named EveryApp Gateway after setup, use
   `pnpm everyapp teardown --account-id 75edeed6f14f0ede4fcb9977dbf07de5 --gateway <gateway-name> --dry-run`, inspect the complete list, then repeat
   without `--dry-run` and confirm the exact Worker name. This does not remove
   the zone or Workers Paid subscription. The default Gateway teardown is
   restricted by EveryApp to a dedicated test account; do not use it here.
5. Remove the dedicated OAuth client separately from GDS Auth only after the
   Gateway no longer needs it. Do not rotate GDS signing keys or alter other
   OAuth clients for rollback.

## Current state and remaining setup

At preparation time, the four requested hostnames had no DNS records or Worker
routes, and no matching Gateway was found. R2 is available in the account.
Cloudflare billing status could not be read with the connected API permissions;
Workers Paid must be confirmed in the dashboard before setup. No DNS or Worker
write has been made. No paid OpenSEO provider call has been made. The dedicated
GDS OAuth client is registered and its secret is in LocalVault, but it has not
yet been connected to a Gateway.

After Gateway setup, rename the workspace, add the dedicated OIDC client, then
install only the three pinned app releases. Record the deployment's actual URLs
and any deviations here before handoff.
