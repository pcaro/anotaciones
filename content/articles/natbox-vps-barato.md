Title: natbox.io: VPS NAT desde 1 $/mes
Date: 2026-12-21 11:45
Category: Linux
Tags: vps, linux, nat, hosting, ipv6, incus
Slug: natbox-vps-barato
Lang: es
featured_image: /images/natbox.png
Summary: natbox.io ofrece VPS Linux en contenedores Incus desde 1 $/mes con IPv4 compartida (puertos reenviados), /80 de IPv6 y servidores desechables de 24 horas por 0,25 $.

[natbox.io](https://natbox.io/#plans) ofrece VPS Linux (contenedores Incus/LXC en la UE, con acceso root por SSH) a precios ridículos: desde **1 $/mes** (9 $/año) con 512 MB de RAM y 5 GB SSD, o **1,25 $/mes** (12 $/año) para subir a 1 GB de RAM y 10 GB SSD. También tienen un plan desechable de 24 horas por **0,25 $** para pruebas puntuales.

![Planes y precios de natbox.io](/images/natbox.png)

El truco del precio es que son **NAT VPS**:

- **IPv4 compartida**: no tienes IPv4 pública dedicada, sino un bloque de puertos TCP/UDP reenviados (10 en el plan Nano, 20 en el Box). El primer puerto es SSH y el 80/443 se enrutan por dominio/SNI.
- **IPv6 propio**: cada servidor trae un `/80` enrutado entero, sin NAT.
- **Sin correo saliente**: el puerto 25 está bloqueado para mantener limpia la IP.

Para bots, un WireGuard personal, Uptime Kuma o cacharrear con Linux ahora que [las placas tipo Raspberry Pi se han disparado de precio](https://pablocaro.es/muerte-cacharritos), sale más a cuenta que comprar hardware para casa. Y si necesitas exponer un servicio sin pelearte con los puertos, Cloudflare Tunnel o Tailscale lo resuelven en dos minutos.

*Fuente original*: [natbox.io](https://natbox.io/#plans)
