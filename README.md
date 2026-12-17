# home-infrastructure

The infrastructure my house runs on, the counterpart to my
[homelab](https://github.com/mruettgers/homelab): VLANs and firewall zones on OpenWrt, UniFi
switches and APs, a handful of servers with self-hosted services, a few microcontrollers on
the DIN rail, and a WireGuard hub in the cloud for everything that has to be reachable from
outside. The homelab is where I build and break things; this is what has to keep working. This
repo is an overview of what I've built, not a config dump.

**Stack:** OpenWrt · UniFi · WireGuard · OPNsense · mwan3 · dnsmasq · Proxmox VE · Docker ·
ESP32

## Overview

```mermaid
flowchart TB
    internet((Internet))
    client["Laptop / phone<br/>on the road"]
    cloud["Cloud hub · 2 environments<br/>OPNsense, WireGuard"]
    lte["LTE router<br/>failover"]

    subgraph upstream["Upstream site"]
        edge["router-e1 · OpenWrt<br/>IPv4 NAT, IPv6 /56 from the ISP"]
    end

    subgraph house["House"]
        router["net-router-01 · OpenWrt<br/>firewall zones, DHCP, DNS, mwan3"]
        mgmt["management<br/>VLAN 1"]
        home["home<br/>VLAN 4"]
        guest["guest<br/>VLAN 8"]
        services["services<br/>VLAN 32"]
        iot["iot<br/>VLAN 36"]
        cctv["cctv<br/>VLAN 44"]
        mm["multimedia<br/>VLAN 48"]
        lab["lab<br/>VLAN 52"]
        ff["freifunk<br/>VLAN 96, L2 only"]
    end

    internet --- edge
    edge ---|"transit VLAN 132<br/>IPv4 NAT, IPv6 /58 delegated"| router
    lte -.->|failover| router
    router --- mgmt & home & guest & services & iot & cctv & mm & lab
    guest -.-|"Freifunk offloader"| ff
    router <-.->|"WireGuard, dials out"| cloud
    client -.-> cloud
    cloud --- internet
```

- My network sits behind a router at an upstream site, connected by its own fiber link
  between the two buildings. That router does the first NAT and hands me an IPv6 prefix.
- `net-router-01` routes and filters all my zones. Each zone is its own VLAN and its own
  firewall zone.
- Nothing at home listens on the internet. Remote access, full-tunnel VPN on the road and the
  few public endpoints all go through OPNsense in the cloud, and `net-router-01` dials out to
  it.
- The lab VLAN belongs to my [homelab](https://github.com/mruettgers/homelab) (Proxmox,
  Terraform, Ansible, k3s, OpenBao). Its isolation is described in
  [ADR 0002](https://github.com/mruettgers/homelab/blob/main/docs/adr/0002-lab-network.md)
  there.

Details:

- [Network](docs/network.md): physical layout, VLANs and trunks, routing, IPv6, zones,
  DNS/DHCP, VPN
- [Services](docs/services.md): hosts and what runs on them

## How it's run

- **Routers and the OpenWrt AP:** configured by hand with uci and LuCI.
- **UniFi switches and APs:** port profiles and WLANs in the UniFi controller, which runs on
  one of my own servers.
- **Services:** Docker Compose per host. The multiroom audio stack is public as
  [multiroom-audio-setup](https://github.com/mruettgers/multiroom-audio-setup).

## Not as code yet

- OpenWrt configuration on both routers and the AP: hand-made with uci, not in Git.
- UniFi configuration lives only in the controller.
- The homelab is the part that is fully built from code. The network underneath it isn't,
  yet.

## What's redacted and why

The private address ranges (`10.4.0.0/16` and the transit network) are real. They aren't
secret, can't be routed from the internet, and using them keeps these docs consistent with
the code in my homelab repo.

Left out on purpose:

- Public IP addresses, the ISP and access details, VPN endpoints, and which services are
  published to the internet and on which ports
- WiFi names and keys, and any other credentials
- MAC addresses and serial numbers
- Names of people, rooms and anything else that points to a location
- Firewall rules in detail. The zones are described, the rule set isn't.
- The upstream site's own network, and networks I run for work or for other people
