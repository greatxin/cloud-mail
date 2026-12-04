# greatxin.com deployment

- Web application: https://mail.greatxin.com
- Mail domain: `greatxin.com`
- Administrator: `admin@greatxin.com`
- Cloudflare Worker: `cloud-mail`
- Attachments: `cloud-mail-attachments` (R2)
- The `greatxin.com` catch-all routes to `cloud-mail`.
- `greatxin.ccwu.cc` stays on `cloudflare-temp-email`; existing mailbox data is not migrated.

The upstream `deploy-cloudflare.yml` uses repository Actions Secrets for the account, domain, initial administrator password, and JWT secret. Passwords and tokens are not committed. `EMAIL` enables Cloudflare Email Sending.

`sync-upstream.yml` merges `maillab/cloud-mail:main` daily at 20:17 UTC (04:17 Asia/Shanghai), and supports manual dispatch. A writable deploy key is restricted to this repository; its private key is stored in `UPSTREAM_SYNC_SSH_KEY`. SSH pushes can trigger the upstream deployment workflow when backend or frontend files change. Fork configuration and documentation are preserved. Conflicts or rewritten upstream history stop the job instead of force-overwriting the branch.

The original revision is preserved in `backup/main-before-deploy-20261205`. To rotate credentials, update both the relevant Cloudflare API token / GitHub deploy key and its Actions Secret.

GitHub may disable scheduled workflows after prolonged inactivity in a public repository; re-enable the workflow in Actions if needed.
