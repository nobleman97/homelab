# cognitaid.com: WordPress decommission

> **Decommissioned 2026-12-10.** cognitaid.com now runs as a static site on Cloudflare Pages (repo `nobleman97/cognitaid-site`). The cluster no longer hosts it. The manifests in `k8s/manifest/wordpress/` are kept for reference only; don't re-apply them.

## Why

The WordPress site was 4 pages and one contact form, and it had already been compromised once (see `wordpress-compromise-2026-10-incident.md`). A static site removes the PHP, database and plugin attack surface and frees cluster resources.

## What replaced it

| Old | New |
|---|---|
| WordPress + Elementor pages | Plain HTML/CSS on Cloudflare Pages |
| Formidable form + WP Mail SMTP (Brevo) | Pages Function `/api/contact`: Turnstile check, then Brevo transactional API |
| Own `cloudflared` tunnel `eb66176a…` | Pages custom domains `cognitaid.com` and `www` (www → apex 301 in `functions/_middleware.js`) |
| Old WP URLs (`/about-2/`, `/contact-2/`, `/wp-admin/` …) | 301s in `_redirects` |

## What was removed (2026-12-10)

- Namespace `wordpress`: the WordPress, Redis and `cloudflared` Deployments, the MariaDB StatefulSet, Services, ConfigMaps, and the Secrets (DB passwords, tunnel credentials).
- PVs `smaller-mariadb-pv` (3Gi) and `smaller-wordpress-pv` (6Gi) and their Longhorn volumes.

This also closes the open "WordPress tunnel still leaks" item in `pihole-dns-outage-nic-hang.md`: that `cloudflared` pod no longer exists.

## Backups

Taken 2026-12-10, outside the repo, in `~/Documents/backups/cognitaid/2026-12-10/`:

- `wordpress-db.sql`: full MariaDB dump (table prefix `wpz7_`). Test-restored into MariaDB 11.4 before deletion: 63 tables, 137 form entries.
- `wp-content.tar.gz`: themes, plugins, uploads.
- `form-entries.tsv`, `mirror/` (wget copy of the rendered site), `screenshots/`.

## Cleanup outside the cluster

- Delete the Cloudflare tunnel `eb66176a-b390-43e3-a298-c302d7180175` (Zero Trust → Networks → Tunnels).
- Revoke the old Brevo API key that WP Mail SMTP used. The Pages site uses its own key.
