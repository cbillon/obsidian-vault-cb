---
link: https://njorddeploy.com/components/technitium-dns/
byline: Henk van Hoek
site: NjordDeploy
excerpt: Production-ready Docker Compose & Podman setup for Technitium DNS Server. Copy-paste YAML config, verified port mappings, volumes, and 1-click install via NjordDeploy.
tags:
slurped: 2026-12-03T07:29
title: Technitium DNS Server Docker Compose & Podman Guide
---

## Why this Configuration?

- **True Data Sovereignty:** 100% GDPR-compliant on-premises deployment. You own your configuration and data without vendor lock-in.
- **Hardware Agnostic:** Optimized and verified across low-power ARM64 SBCs (Raspberry Pi 5) and x86_64 hypervisors (Proxmox VE LXC & VM).
- **Engine Freedom:** Tested and supported under standard Docker Engine and unprivileged rootless Podman.
- **Platform Verification:** Tested on Proxmox LXC: docker (15.6.2, 2026-10-18), podman (24.04, 2026-09-14); Proxmox VM: docker (24.04, 2026-09-14), podman (24.04, 2026-09-14).

## Quick Start (Standalone Docker Compose)

The snippet below is immediately ready to run in any standard Docker or Podman environment:

```
services:
  technitium-dns:
    container_name: njorddeploy-technitium-dns
    hostname: dns-server
    image: "technitium/dns-server:latest"
    ports:
      - "5380:5380/tcp"
      - "53:53/udp"
      - "53:53/tcp"
      - "853:853/tcp"
      - "443:443/tcp"
      - "853:853/udp"
    environment:
      - "DNS_SERVER_DOMAIN=dns-server.local"
      - "DNS_SERVER_ADMIN_PASSWORD=AdminPassword123!"
      - "DNS_SERVER_WEB_SERVICE_HTTP_PORT=5380"
      - "DNS_SERVER_LOG_FOLDER_PATH=/var/log/technitium/dns"
      - "DNS_SERVER_ENABLE_BLOCKING=true"
      - "DNS_SERVER_BLOCK_LIST_URLS=https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts"
      - "DNS_SERVER_FORWARDERS=9.9.9.9, 149.112.112.112"
      - "DNS_SERVER_FORWARDER_PROTOCOL=Https"
      - "DNS_SERVER_RECURSION=AllowOnlyForPrivateNetworks"
      - "DNS_SERVER_RECURSION_NETWORK_ACL=172.16.0.0/12, 192.168.0.0/16, 172.16.0.1/8"
      - "DNS_SERVER_LOG_USING_LOCAL_TIME=true"
      - "DNS_SERVER_LOG_MAX_LOG_FILE_DAYS=30"
      - "DNS_SERVER_PREFER_IPV6=false"
    volumes:
      - "./data/technitium-dns/config:/etc/dns"
      - "./data/technitium-dns/logs:/var/log/technitium/dns"
    user: "0:0"
    restart: unless-stopped
    networks:
      - njorddeploy_net

networks:
  njorddeploy_net:
```

Start the service directly via the command line:

**Docker Engine**

`docker compose up -d`

**Rootless Podman**

`podman compose up -d`

## Configuration & Environment Variables

Key configuration parameters and defaults derived from the NjordDeploy component template:

|Variable|Default Value|Description|
|---|---|---|
|`DNS_WEB_CONSOLE_PORT`|`5380`|The host port for accessing the Technitium DNS Server web console via HTTP.|
|`DNS_UDP_PORT`|`53`|The host port for the standard DNS service over UDP. Typically port 53.|
|`DNS_TCP_PORT`|`53`|The host port for the standard DNS service over TCP. Typically port 53.|
|`DNS_DOT_PORT`|`853`|The host port for the DNS-over-TLS (DoT) service. Typically port 853.|
|`DNS_DOH_PORT`|`443`|The host port for the DNS-over-HTTPS (DoH) service. Typically port 443.|
|`DNS_DOQ_PORT`|`853`|The host port for the DNS-over-QUIC (DoQ) service. Typically port 853.|
|`DNS_SERVER_DOMAIN`|`dns-server.local`|The primary fully qualified domain name used by this DNS Server to identify itself.|
|`DNS_ADMIN_PASSWORD`|`AdminPassword123!`|The password for the DNS web console admin user. This is set on first run.|
|`DNS_ENABLE_BLOCKING`|`true`|Set to 'true' to enable blocking of domain names using Blocked Zone and Block List Zone features.|
|`DNS_BLOCK_LIST_URLS`|`https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts`|A comma-separated list of URLs for block lists (e.g., hosts files) to be used for ad and malware blocking.|
|`DNS_FORWARDERS`|`9.9.9.9, 149.112.112.112`|A comma-separated list of IP addresses for upstream DNS forwarders (e.g., Quad9 sovereign DNS).|
|`DNS_FORWARDER_PROTOCOL`|`Https`|The protocol to use for upstream DNS forwarders. Options: Udp, Tcp, Tls, Https, HttpsJson.|
|`DNS_RECURSION_MODE`|`AllowOnlyForPrivateNetworks`|Defines who can use the DNS server for recursive queries. Options: Allow, Deny, AllowOnlyForPrivateNetworks, UseSpecifiedNetworkACL.|
|`DNS_RECURSION_ACL`|`172.16.0.0/12, 192.168.0.0/16, 172.16.0.1/8`|Comma-separated list of IP addresses or network addresses (CIDR) to allow/deny recursion. Only valid for 'UseSpecifiedNetworkACL' recursion mode. Prefix with '!' to deny.|
|`DNS_LOG_MAX_DAYS`|`30`|Maximum number of days to keep log files. Log files older than this will be deleted automatically. Set to 0 to disable auto-delete.|
|`DNS_PREFER_IPV6`|`false`|Set to 'true' to make the DNS Server prefer IPv6 for querying whenever possible.|

## Ecosystem & Enterprise Integration

- **Reverse Proxy Ingress Ready:** Pre-configured for Caddy, Traefik, or Nginx Proxy Manager with automatic Let's Encrypt TLS certificates.
- **Zero-Trust Mesh VPN:** Seamless integration with WireGuard or Tailscale/Headscale mesh networks for secure remote administration.
- **Transactional State Backups:** Ready for point-in-time database dumps and container-safe persistent volume freezing.

### Effortless Management with NjordDeploy

Deploy, monitor, and update this service with a single click on your own hardware via the NjordDeploy Configurator.