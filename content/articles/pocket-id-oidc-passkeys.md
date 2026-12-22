Title: Pocket ID: SSO con passkeys para servicios self-hosted (y su app launcher)
Date: 2026-12-21 12:10
Category: Infraestructura
Tags: pocket-id, oidc, passkeys, self-hosted, docker, seguridad, unraid
Slug: pocket-id-oidc-passkeys
Lang: es
featured_image: /images/pocket-id.png
Summary: Pocket ID es un proveedor OIDC ligero en un solo contenedor pensado para autenticar servicios self-hosted únicamente con passkeys, sin contraseñas. Guía de referencia en atareao y app-launcher para darle portal a la familia.

[Pocket ID](https://pocket-id.org/) es un proveedor **OpenID Connect (OIDC)** y OAuth 2.0 self-hosted con una premisa muy clara: **solo passkeys**. Sin contraseñas, sin formularios de login y sin configurar TOTP aparte. Un toque de huella, cara o llave física y dentro.

![Página principal de Pocket ID](/images/pocket-id.png)

Lo que lo hace muy apetecible para un homelab frente a Authentik (que se come 1-2 GB de RAM con worker, PostgreSQL y Redis) o Authelia:

- **Un solo contenedor con SQLite**: corre en ~50-100 MB de RAM (`ghcr.io/pocket-id/pocket-id:latest`), con soporte opcional para PostgreSQL.
- **Sencillo pero completo**: usuarios, control de acceso por grupos en cada cliente OIDC, audit log, códigos de un solo uso para dar de alta dispositivos nuevos, API REST, Terraform y sincronización LDAP/SCIM si algún día hace falta.
- **Resistencia real a phishing**: el passkey queda ligado al dominio exacto y la clave privada no sale del dispositivo ni del gestor de contraseñas.

Dos detalles prácticos antes de desplegarlo: **HTTPS es obligatorio** (requisito de WebAuthn en el navegador), conviene registrar siempre un **segundo passkey y códigos de recuperación**, y como no incluye *forward-auth* propio, las apps que no hablan OIDC nativo (a diferencia de Grafana, Nextcloud, Home Assistant o MinIO) necesitan poner **OAuth2 Proxy** delante.

## Referencias para cuando toque montarlo

- **[Guía completa en atareao.es](https://atareao.es/tutorial/seguridad-esencial-en-self-hosted/pocket-id-autenticacion-sin-contrasenas/)**: muy buen tutorial en español con Docker Compose + Traefik, configuración de OAuth2 Proxy para servicios sin OIDC, ejemplos nativos (Grafana, Nextcloud, Home Assistant, MinIO), integración con LLDAP y comparativa directa con Authelia y Authentik.
- **[kc9wwh/app-launcher](https://github.com/kc9wwh/app-launcher)**: portal de aplicaciones ligero pensado específicamente para Pocket ID (con imagen `ghcr.io/kc9wwh/app-launcher:latest` e instrucciones directas para **Unraid** y Docker Compose). Autentica por OIDC contra Pocket ID, consulta su API para mostrar dinámicamente solo las apps a las que cada usuario tiene permiso —muy cómodo para familia o casa— y además permite enganchar el estado de **Uptime Kuma** en la cabecera y enviar avisos a Discord.

*Fuentes originales*: [pocket-id.org](https://pocket-id.org/), [atareao.es](https://atareao.es/tutorial/seguridad-esencial-en-self-hosted/pocket-id-autenticacion-sin-contrasenas/) y [kc9wwh/app-launcher](https://github.com/kc9wwh/app-launcher)
