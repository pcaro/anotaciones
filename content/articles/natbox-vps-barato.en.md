Title: natbox.io: NAT VPS from $1/month
Date: 2026-12-21 11:45
Category: Linux
Tags: vps, linux, nat, hosting, ipv6, incus
Slug: natbox-vps-barato
Lang: en
featured_image: /images/natbox.png
Summary: natbox.io offers Linux VPS on Incus containers from $1/month with shared IPv4 (forwarded ports), a routed /80 of IPv6, and $0.25 24-hour burner servers.

[natbox.io](https://natbox.io/#plans) offers Linux VPS (Incus/LXC containers in the EU, with root over SSH) at dirt-cheap prices: starting at **$1/month** ($9/year) for 512 MB RAM and 5 GB SSD, or **$1.25/month** ($12/year) to bump it to 1 GB RAM and 10 GB SSD. They also have a **$0.25** 24-hour burner server for quick one-off tests.

![natbox.io plans and pricing](/images/natbox.png)

The catch behind the price is that these are **NAT VPS**:

- **Shared IPv4**: no dedicated public IPv4 address — you get a block of forwarded TCP/UDP ports (10 on Nano, 20 on Box). The first port is SSH, and 80/443 are routed by hostname/SNI.
- **Dedicated IPv6**: every server gets a full routed `/80` with no NAT.
- **No outbound mail**: port 25 is blocked to keep the IPs clean.

For bots, a personal WireGuard VPN, Uptime Kuma, or general Linux tinkering now that [Raspberry Pi and SBC prices have gone through the roof](https://pablocaro.es/en/muerte-cacharritos), it makes more sense than buying hardware at home. And if you want to expose a service without messing with port forwarding, Cloudflare Tunnel or Tailscale solves it in two minutes.

*Original source*: [natbox.io](https://natbox.io/#plans)
