# Mullvad WireGuard Setup + Portmaster

**Purpose**: Self‑hosted WireGuard VPN with outbound traffic control, plus Portmaster for application‑level firewall and DNS filtering.

## Components
- WireGuard server (on VPS or home server)
- Portmaster (client‑side) – block applications, enforce DNS

## Repository contents
- `wireguard/server.conf` – example server config
- `wireguard/client.conf` – client template
- `portmaster/` – recommended settings (JSON export)

## Example WireGuard client config
```ini
[Interface]
PrivateKey = <client-private-key>
Address = 10.0.0.2/24
DNS = 10.0.0.1

[Peer]
PublicKey = <server-public-key>
Endpoint = vpn.example.com:51820
AllowedIPs = 0.0.0.0/0