# authentik-oidc-homelab

How I run Authentik as the OIDC provider for a family lab, and how a family app signs in through it.

I'm a technical seller with an identity background (OIDC and SAML, 6+ years). This is the stack I actually run. The compose file is real, with placeholders for names, addresses and secrets. It holds no live config, no users and no keys.

Family apps speak OIDC to Authentik themselves. There is no forward auth, and no access policy in front of those apps. I learned that the hard way: an edge gate on a whole hostname broke the native phone client, because the app asked for JSON and got a login redirect instead. The writeup of that call is in my [homelab-architecture](https://github.com/ajrod-ai/homelab-architecture) repo, decision 0001.

## What's in this repo

- `compose.yaml` - Authentik server, worker and PostgreSQL 16, pinned. Outpost discovery is off, because this stack is an OIDC provider, not a proxy. Vendor error reporting is off. The database network is internal.
- `.env.example` - key names only. Secret values live in root-owned files outside the checkout, mode 600, and containers read them as Docker secrets.
- [docs/connecting-an-app.md](docs/connecting-an-app.md) - how I hook a family app up, including two gotchas I hit.

## Deploy

1. Copy `.env.example` to `.env` and fill the paths and the public URL.
2. Create the two secret files. Don't put the values in `.env`.
3. Create the state folders (`pgdata`, `data`, `custom-templates`) on the host. The compose file will not create them for you.
4. `docker compose up -d`.
5. Put the reverse proxy in front, with a trusted-proxy CIDR that matches `NPM_DIRECT_SOURCE_CIDRS`.

The host folder is a git clone. Changes go through a pull request, a merge, then `git pull` and `docker compose up -d` on the host. Don't edit compose on the host.

## Pins

- Authentik `2026.8.7`
- Postgres `16-alpine`, pinned by digest

I bump these on purpose, after I've read the release notes and tested a login.

## What this repo does not hold

Users, groups, OIDC application definitions, the database, or secret values. Those live on the host and in backups. Keep one local admin path in Authentik for recovery, and protect it with a passkey.

## Licence

MIT. See [LICENSE](LICENSE).
