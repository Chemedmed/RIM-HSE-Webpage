# Certificate verification

The "Verify Certificate" section calls the Cloudflare Worker `rim-hse-verify`
at `https://rim-hse-verify.elychemade.workers.dev/verify` (set as `VERIFY_API`
in `index.template.html`, and allowed in the page's Content-Security-Policy
`connect-src`).

The Worker code, the certificate records and the deployment workflow are in the
private repository `rim-hse-certificates`. Certificates are added and edited in
Pages CMS from that repository, and a GitHub Action there publishes every change
to Cloudflare. Its README has the one-time Cloudflare setup.

Nothing in this repository needs to change when certificates change.
