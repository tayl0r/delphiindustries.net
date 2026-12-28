# delphiindustries.net

Delphi Industries' company site: static files, published by GitHub Pages from `main`.

## Domains

All three domains are registered at Namecheap and renew there.

| Domain | DNS | Web | Email |
|---|---|---|---|
| delphiindustries.net | Namecheap | this site | forwarded by Namecheap |
| delphienterprises.net, delphidigital.net | Cloudflare | redirect to this site | forwarded by Cloudflare |

The two spare domains use Cloudflare because Namecheap's redirect has no https. Both are set up the same way:

- **Web:** one redirect rule sends every request, http or https, to the same path on https://delphiindustries.net (301).
  The `A` records for `@` and `www` point to `192.0.2.1`, a placeholder where nothing runs. Keep them proxied: the
  redirect and https only work that way.
- **Email:** Email Routing's catch-all forwards every address to Taylor.

Change them in Cloudflare. Namecheap's own redirect, record and email settings don't apply to them.
