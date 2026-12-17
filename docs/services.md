# Services

What runs on my servers. Everything here is in the services zone (VLAN 32) unless noted.
This page will grow as I document more of it.

## Hosts

| Host | Hardware | Zones | Runs |
|---|---|---|---|
| `svc-cb-01` | DIN-rail server on a Raspberry Pi Compute Module, with a KNX interface | services | Smart home bridges and automation, NTP |
| `svc-srv-02` | Mini PC | services, iot, cctv | Video, network controller, EV charging, smart home backend |
| `svc-pve-02` | Mini PC, Proxmox VE | services, guest, freifunk | Multiroom audio, TV, Freifunk offloader VM |
| `svc-nas-01` | Synology NAS on a UPS | services | Monitoring, documents |
| doorbell chime | ESP32 (WT32-ETH01) on a DIN rail, wired Ethernet | services | Doorbell chime |
| DoorGuard | ESP32-S3 relay board on a DIN rail, WiFi | iot | Access control for the door: fingerprint and NFC cards |
| `svc-pve-01` | Proxmox VE | management, lab | My [homelab](https://github.com/mruettgers/homelab) |

```mermaid
flowchart LR
    subgraph field["Building tech"]
        knx["KNX"]
        modbus["Modbus devices"]
        ow["1-Wire sensors"]
        vent["Ventilation unit"]
    end

    subgraph cb1["svc-cb-01"]
        bridges["knxd, knx2mqtt,<br/>modbus4mqtt, owfs,<br/>vallox2mqtt"]
        mqtt["Mosquitto"]
        nodered["Node-RED"]
        lens["homelens<br/>web frontends"]
    end

    subgraph srv2["svc-srv-02"]
        core["homecore<br/>Elixir backend"]
    end

    knx & modbus & ow & vent --> bridges --> mqtt
    mqtt <--> nodered
    mqtt <--> core
    core --> lens
```

### svc-cb-01: smart home bridge

Sits in the electrical distribution board, directly on the KNX bus.

- **Bus bridges:** knxd, knx2mqtt, modbus4mqtt, owfs (1-Wire server and web view),
  vallox2mqtt for the ventilation unit. All of them run from my own images.
- **Automation:** Mosquitto as the MQTT broker, Node-RED.
- **Visualisation:** homelens, the web frontends of my smart home visualisation.
- **Infrastructure:** NTP server for management and cctv (cctv has no internet access),
  Traefik, borgmatic, Zabbix agent.

### svc-srv-02: video and controllers

- **Frigate** for the cameras. It has an interface in cctv and talks to the cameras directly.
- **UniFi Network controller** for the switches and APs.
- **evcc** for EV charging at the wallbox.
- **homecore:** the backend of my smart home visualisation, written in Elixir.
- **FreeRADIUS:** a test RADIUS server. I use it to test WPA-Enterprise (802.1X) on a
  Yocto-based device of a side project, which has a Flutter UI and an Elixir backend talking
  to iwd.
- CUPS and a small Android wake-up helper (both my own images), Traefik, borgmatic.

### svc-pve-02: audio and TV

- **Multiroom audio:** Snapcast, PipeWire, AirPlay and Spotify Connect receivers, a doorbell
  sound service and line inputs. Public as
  [multiroom-audio-setup](https://github.com/mruettgers/multiroom-audio-setup). Docker runs
  directly on the Proxmox host here, not in a VM.
- **TV:** Tvheadend, MiniDLNA.
- **Freifunk offloader:** a VM with guest (VLAN 8) as its uplink and the Freifunk VLAN (96) on
  the client side.
- borgmatic.

### svc-nas-01: monitoring and documents

- **Monitoring:** VictoriaMetrics, VictoriaLogs, Grafana, Telegraf.
- **Documents:** paperless-ngx with PostgreSQL and Valkey.
- **heizsim:** a heating simulation of mine, with its own VictoriaMetrics instance.
- Traefik.

### Doorbell chime

An ESP32 that listens for the door station's encrypted UDP broadcasts in the services VLAN,
decrypts them and plays a chime. Its analogue output is mixed into the ceiling speaker amp at
line level, so the doorbell works without any server. It replaced a chain of Node-RED, a web
service and PipeWire across two machines. Code and write-up:
[doorbird-chime](https://github.com/mruettgers/doorbird-chime).

### DoorGuard: access control

An ESP32-S3 relay board on a DIN rail that opens the door. It recognizes people in two ways
and switches the same relays for both:

- ekey fingerprint sensors over the board's isolated RS485 interface
- MIFARE DESFire EV1 cards through a PN532 reader on SPI

People, fingers and cards are managed in a web interface on the board. Every credential
belongs to a person, so locking a person disables all of their fingers and cards in one step.
The code isn't public.

## How the hosts are set up

- **Docker Compose per host,** one stack per purpose (smart home, audio, backup, proxy, …).
- **Own IP per service:** containers that need to be visible on the network (mDNS for AirPlay
  and Spotify Connect, MQTT, NTP) get an address in the services VLAN via macvlan. Each host
  has its own range.
- **Traefik on every host** as the reverse proxy for web UIs. The DNS names on the router
  point at it.
- **Backups:** borgmatic on `svc-cb-01`, `svc-srv-02` and `svc-pve-02`.

## Monitoring

```mermaid
flowchart LR
    telegraf["Telegraf"]
    subgraph nas["svc-nas-01"]
        vm["VictoriaMetrics"]
        vl["VictoriaLogs"]
        graf["Grafana"]
    end
    lab["homelab<br/>k3s, OpenBao"]

    telegraf --> vm --> graf
    vl --> graf
    lab -.->|"push (planned)"| vm & vl
```

The lab will push its metrics and logs to the NAS. That needs a narrow firewall rule from the
lab zone to the services zone (see the
[homelab roadmap](https://github.com/mruettgers/homelab#roadmap)).

## Planned

- Move critical services, starting with audio, onto UPS-backed hardware.
- Push metrics and logs from the lab to VictoriaMetrics and VictoriaLogs.
