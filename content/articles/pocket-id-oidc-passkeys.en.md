Title: Pocket ID: passkey-only SSO for self-hosted apps (plus an app launcher)
Date: 2026-12-21 12:10
Category: Infraestructura
Tags: pocket-id, oidc, passkeys, self-hosted, docker, security, unraid
Slug: pocket-id-oidc-passkeys
Lang: en
featured_image: /images/pocket-id.png
Summary: Pocket ID is a lightweight, single-container OIDC provider built for passkey-only self-hosted authentication without passwords. Reference tutorial from atareao and a matching app launcher for family dashboards.

[Pocket ID](https://pocket-id.org/) is a self-hosted **OpenID Connect (OIDC)** and OAuth 2.0 provider built around one simple idea: **passkeys only**. No passwords, no login forms, and no separate TOTP setup. Fingerprint, face unlock, or hardware security key and you're in.

![Pocket ID homepage](/images/pocket-id.png)

Why it looks so good for a homelab compared to Authentik (which eats 1–2 GB of RAM across server, worker, PostgreSQL, and Redis) or Authelia:

- **Single container with SQLite**: runs in ~50–100 MB of RAM (`ghcr.io/pocket-id/pocket-id:latest`), with optional PostgreSQL support.
- **Simple without feeling barebones**: users, per-client group restrictions, audit log, one-time login codes for onboarding new devices, REST API, Terraform provider, and optional LDAP/SCIM sync.
- **Phishing-resistant by design**: passkeys are bound to the exact domain and the private key never leaves your device or password manager.

A couple of practical caveats before deploying: **HTTPS is mandatory** (a browser requirement for WebAuthn), you always want a **backup passkey plus recovery codes**, and since Pocket ID has no built-in forward-auth proxy, apps without native OIDC support (unlike Grafana, Nextcloud, Home Assistant, or MinIO) need **OAuth2 Proxy** in front.

## Links worth keeping for deployment

- **[Full guide on atareao.es (Spanish)](https://atareao.es/tutorial/seguridad-esencial-en-self-hosted/pocket-id-autenticacion-sin-contrasenas/)**: solid walkthrough covering Docker Compose + Traefik, OAuth2 Proxy for non-OIDC services, native OIDC setups (Grafana, Nextcloud, Home Assistant, MinIO), LLDAP sync, and a head-to-head comparison with Authelia and Authentik.
- **[kc9wwh/app-launcher](https://github.com/kc9wwh/app-launcher)**: a clean web launcher built specifically for Pocket ID (`ghcr.io/kc9wwh/app-launcher:latest`, with ready-to-use **Unraid** and Docker Compose setups). It authenticates via OIDC, pulls each user's allowed apps dynamically from the Pocket ID API —handy for a family portal— and can optionally show an **Uptime Kuma** health pill in the header and forward support tickets to a Discord webhook.

*Original sources*: [pocket-id.org](https://pocket-id.org/), [atareao.es](https://atareao.es/tutorial/seguridad-esencial-en-self-hosted/pocket-id-autenticacion-sin-contrasenas/), and [kc9wwh/app-launcher](https://github.com/kc9wwh/app-launcher)
