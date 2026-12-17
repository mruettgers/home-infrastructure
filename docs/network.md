# Network

Current state of the network. Everything here is configured by hand (see
[Not as code yet](../README.md#not-as-code-yet)).

## Physical layout

Two buildings, connected by their own fiber link. The internet uplink arrives at the upstream
site. Everything of mine starts at the core switch in a 19-inch rack in my house.

```mermaid
flowchart TB
    isp((ISP))

    subgraph upstream["Upstream site"]
        edge["router-e1<br/>EdgeRouter X SFP · OpenWrt"]
    end

    subgraph rack["19-inch rack"]
        core["net-switch-01<br/>UniFi Switch 24 · core"]
        poe["net-switch-02<br/>UniFi Switch 16 PoE"]
        router["net-router-01<br/>EdgeRouter X · OpenWrt"]
        pve2["svc-pve-02<br/>mini PC · Proxmox VE"]
        srv2["svc-srv-02<br/>mini PC · Docker"]
    end

    subgraph desk["Desk"]
        ap5["net-ap-05<br/>OpenWrt AP · DSA VLAN filtering"]
        pve1["svc-pve-01<br/>Proxmox VE · homelab"]
        desksw["UniFi Switch 8 PoE"]
        nas["svc-nas-01<br/>Synology NAS · UPS"]
    end

    cb1["svc-cb-01<br/>DIN-rail server · KNX"]
    sw4["net-switch-04<br/>TP-Link TL-SG108PE"]
    ap6["net-ap-06<br/>MikroTik wAP LoRa8<br/>LoRa gateway, 2.4 GHz AP"]
    uap["net-ap-01, net-ap-02<br/>UniFi AC Mesh"]
    poedev["cameras, door station,<br/>wall panels"]
    wall["wall ports: building tech,<br/>printers, TV"]
    sw4dev["DECT base, outdoor camera"]

    isp --- edge
    edge ===|"fiber between the buildings<br/>SFP to SFP, VLAN trunk"| core
    core ---|"SFP"| poe
    core --- router
    core --- pve2 & srv2
    core --- cb1
    core --- ap5
    ap5 --- pve1
    ap5 --- desksw --- nas
    core --- sw4 --- sw4dev
    core --- ap6
    core --- wall
    poe ---|"PoE"| uap & poedev
```

- **Routers:** two Ubiquiti EdgeRouter X (one of them the SFP model), both running OpenWrt. I
  picked them because they've been stable for me for years and OpenWrt runs well on them, and
  because OpenWrt is my router OS of choice. I've built it from source many times. Hardware
  flow offloading is on for both, so NAT doesn't depend on the small CPU.
- **Switching:** a UniFi Switch 24 as the core and a UniFi Switch 16 PoE for APs, cameras and
  panels, connected over SFP. Two smaller switches: a UniFi Switch 8 PoE behind the AP at my
  desk, and a TP-Link TL-SG108PE on the core switch in another part of the house.
- **WiFi:** two UniFi AC Mesh APs, one OpenWrt AP (`net-ap-05`) and a MikroTik wAP LoRa8 that
  is both a LoRa gateway and a 2.4 GHz AP.
- **Servers:** see [services](services.md).

## VLANs and trunks

The VLAN ID matches the third octet of the zone's /22: VLAN 36 is `10.4.36.0/22`.

| VLAN | Name | Notes |
|---|---|---|
| 1 | management | Untagged on infrastructure trunks, tagged towards the router |
| 4 | home | |
| 8 | guest | Also the uplink of the Freifunk offloader |
| 32 | services | |
| 36 | iot | |
| 44 | cctv | |
| 48 | multimedia | |
| 52 | lab | [homelab](https://github.com/mruettgers/homelab) |
| 96 | freifunk | L2 only: no interface on any of my routers |
| 128 | lte | Failover uplink from the LTE router |
| 132 | transit | `router-e1` ↔ `net-router-01` |

```mermaid
flowchart LR
    edge["router-e1"]
    core["net-switch-01<br/>core"]
    router["net-router-01"]
    poe["net-switch-02"]
    uap["UniFi APs"]
    ap6["net-ap-06"]
    ap5["net-ap-05"]
    pve1["svc-pve-01"]
    srv["svc-pve-02<br/>svc-cb-01"]
    srv2["svc-srv-02"]
    access["wall ports,<br/>cameras"]

    edge ---|"tagged: 1, 4, 32, 36, 96, 132"| core
    core ---|"all VLANs tagged"| router
    core ---|"1 untagged, all tagged"| poe
    poe ---|"1 untagged<br/>tagged: 4, 8, 36, 96"| uap
    core ---|"1 untagged<br/>tagged: 4, 8, 36, 96"| ap6
    core ---|"1 untagged<br/>tagged: 4, 8, 32, 36, 52, 96"| ap5
    ap5 ---|"1 untagged<br/>tagged: 36, 52"| pve1
    core ---|"32 untagged<br/>other VLANs tagged"| srv
    core ---|"32 untagged<br/>tagged: 36, 44"| srv2
    core ---|"one VLAN untagged"| access
```

- **Router on a stick:** `net-router-01` has a single trunk to the core switch and a VLAN
  interface per zone. All routing and filtering between zones happens there.
- **Trunk between the buildings:** carries the transit network, management (so I can manage
  `router-e1` from my side), and home, services, iot and freifunk. In those last four,
  `router-e1` is only a bridge with no address of its own, so devices at the upstream site can
  sit in my zones and are routed and filtered by `net-router-01` like everything else. The upstream site's own VLANs travel on the same
  fiber, but stay out of my network.
- **APs:** management untagged, one VLAN per WLAN tagged: home, guest, iot and freifunk.
  `net-ap-05` also carries services and lab, because the lab host and the desk switch sit
  behind it.
- **Servers:** services untagged, plus the VLANs their containers and VMs need, for example
  iot and cctv for the video server, and guest and freifunk for the Freifunk offloader.
- **Access ports:** one untagged VLAN each: building tech in services, panels in iot, the TV in
  multimedia, cameras in cctv.
- **Freifunk:** VLAN 96 exists only at layer 2. It connects the Freifunk WLAN on the APs to
  the offloader VM on `svc-pve-02`, which tunnels it to the Freifunk community network over
  the guest zone. Freifunk clients never get an address in one of my zones.

## Routing and WAN

```mermaid
flowchart LR
    isp((ISP))
    edge["router-e1<br/>NAT · /56 from the ISP"]
    router["net-router-01<br/>NAT · mwan3"]
    lte["LTE router"]
    zones["my zones<br/>10.4.0.0/18"]

    isp --- edge
    edge ---|"transit 10.132.0.0/24<br/>DHCPv6-PD: /58"| router
    lte -.-|"failover"| router
    router ---|"/22 per zone<br/>/64 per zone"| zones
```

- **Router cascade:** `router-e1` at the upstream site gets the uplink, NATs IPv4 and hands
  `net-router-01` a transit network (`10.132.0.0/24`). `net-router-01` NATs a second time, so
  IPv4 runs through double NAT. `router-e1` routes `10.4.0.0/18` back to `net-router-01`, so
  it can reach my management network for administration.
- **IPv6 without NAT:** I wanted real global IPv6 addresses at home, not only ULAs. The ISP
  delegates a /56 to `router-e1`, which delegates a /58 to `net-router-01` over the transit
  network. `net-router-01` assigns a /64 per zone. The prefix hint is the VLAN ID in hex, so
  each zone's /64 is predictable (VLAN 32 → `::20`). Right now management, home, guest and
  services have IPv6. iot, cctv, multimedia and lab are IPv4 only.
- **LTE failover:** mwan3 on `net-router-01` uses the path through `router-e1` and fails over
  to an LTE router when that path stops answering.
- **Watchdog:** `router-e1` reboots itself if `net-router-01` stops answering on the transit
  network for 15 minutes.
- **Multicast:** igmpproxy forwards multicast from home, iot and multimedia into services.

## Zones

Every VLAN is its own firewall zone on `net-router-01`. Forwarding between zones is rejected
unless I allowed it explicitly. Router at `.254` of the last /24 in every zone.

| Zone | VLAN | IPv4 | IPv6 | Internet | What lives there |
|---|---|---|---|---|---|
| management | 1 | `10.4.0.0/22` | yes | yes | Routers, switches, APs, hypervisor management |
| home | 4 | `10.4.4.0/22` | yes | yes | Laptops and phones |
| guest | 8 | `10.4.8.0/22` | yes | yes | Guest WiFi, the Freifunk offloader's uplink |
| services | 32 | `10.4.32.0/22` | yes | yes | Servers, NAS, building tech gateways (heating, ventilation, KNX, DALI, wallbox), door station, DECT base |
| iot | 36 | `10.4.36.0/22` | no | yes | Sensors, wall panels, speakers, smart home devices |
| cctv | 44 | `10.4.44.0/22` | no | **no** | Cameras. The video server has a leg here; time comes from the NTP server in services. |
| multimedia | 48 | `10.4.48.0/22` | no | yes | TV and AV receivers |
| lab | 52 | `10.4.52.0/22` | no | yes | Homelab VMs. They can reach the internet and nothing else of mine ([ADR 0002](https://github.com/mruettgers/homelab/blob/main/docs/adr/0002-lab-network.md)) |
| vpn_cloud | – | `10.64.32.0/24` | ULA | yes, via the home WAN | WireGuard tunnel to the cloud hub |

The rule set itself isn't published (see [what's redacted](../README.md#whats-redacted-and-why)).

## DNS and DHCP

- dnsmasq on `net-router-01` serves DHCP and DNS for every zone, under the domain `home`. Lab
  names live under `homelab.home`. It forwards upstream to `router-e1`.
- Infrastructure zones (management, services, iot, cctv, multimedia, lab) hand out only `.1–.30`
  by DHCP. Everything that should stay put has a static address outside that pool, either
  configured on the host or as a static lease. home and guest have larger pools.
- Services get DNS names on the router that point at the reverse proxy of the host they run on.
- `router-e1` runs its own dnsmasq for the upstream site.

## VPN and remote access

```mermaid
flowchart LR
    client["Laptop / phone<br/>WireGuard"]
    users((Internet users))

    subgraph cloud["Cloud · 2 environments"]
        opn["OPNsense<br/>VPN concentrator"]
        pub["Public endpoints"]
    end

    router["net-router-01"]
    zones["home · services · iot<br/>lab · management"]
    wan["Home WAN<br/>via router-e1"]

    client -->|"WireGuard"| opn
    users --> pub --> opn
    router -->|"WireGuard, dials out<br/>keepalive"| opn
    router --> zones
    router -->|"full tunnel egress"| wan
```

Behind double NAT there's no clean way to accept connections at home, and I don't want any
inbound port there anyway. So the hub sits in the cloud:

- `net-router-01` keeps a WireGuard tunnel to OPNsense in the cloud. It dials out, so it
  works behind double NAT and nothing at home listens on the internet.
- **Remote access:** my devices connect to OPNsense and are routed through the tunnel into my
  zones at home.
- **Full tunnel on the road:** all traffic can leave through my home WAN. VPN clients use ULA
  addresses for IPv6, which `net-router-01` NATs to its own address on the way out.
- **Public endpoints:** a few services at home are published from the cloud and reach the
  service through the tunnel. Which ones isn't documented here.
