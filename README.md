# Home Lab: Segmented Network on Proxmox and OPNsense

A home lab I built to learn networking and security. One Proxmox desktop runs a virtual OPNsense firewall that splits devices into separate VLANs, hosts Docker services, and is reachable remotely over Tailscale.

## What it does

- Separates Trusted, IoT and Guest devices into their own VLANs
- Uses firewall rules to keep IoT and Guest devices away from everything else on the network
- Blocks ads with Pi-hole, at home and over Tailscale
- Gives me remote access from college without opening any ports on the home router

## Network layout

```mermaid
graph TD
    Internet --> Router[Home router]
    Router -->|uplink| Switch[TP-Link TL-SG108E]
    Switch <-->|port 1: VLAN trunk| Proxmox[Proxmox host]
    Proxmox --- OPNsense[OPNsense VM: firewall, routing, DHCP]
    Proxmox --- Docker[Debian VM: Docker, VLAN 10]
    Docker --- Portainer
    Docker --- Pihole[Pi-hole]
    Switch -->|port 2| Trusted[Trusted: VLAN 10]
    Switch -->|port 3| IoT[IoT: VLAN 20]
    Switch -->|port 4| Guest[Guest: VLAN 30]
```

The Proxmox host has one working Ethernet port, so this is a "router on a stick": all VLANs share one cable to the switch, and OPNsense routes between them. The lab sits behind the home router instead of replacing it, so devices on the home Wi-Fi are not part of these VLANs.

| Network | VLAN tag | Subnet | Switch port | Access |
|---|---|---|---|---|
| Trusted | 10 | 192.168.10.0/24 | 2 | Internet and lab services |
| IoT | 20 | 192.168.21.0/24 | 3 | DNS and internet only |
| Guest | 30 | 192.168.30.0/24 | 4 | DNS and internet only |

## Hardware

| Part | Details |
|---|---|
| CPU | AMD Ryzen 5 3600 (6 cores, 12 threads) |
| RAM | 32 GB |
| Internal storage | 1 TB NVMe SSD and 500 GB WD SATA SSD |
| External storage | 2 TB USB drive |
| Switch | TP-Link TL-SG108E (8-port gigabit, managed) |

## Built with

| Tool | Role |
|---|---|
| Proxmox VE | Hypervisor that runs all the VMs |
| OPNsense | Firewall, VLAN routing, and DHCP (Kea) |
| TP-Link TL-SG108E | Managed switch for 802.1Q VLANs |
| Tailscale | Remote access to Proxmox and the Trusted VLAN |
| Debian, Docker, Portainer | Runs and manages containers |
| Pi-hole | DNS-based ad blocking |

## Firewall rules

IoT and Guest use the same three rules. OPNsense applies the first one that matches, so the order matters:

1. **Allow** DNS to OPNsense
2. **Block** everything in `192.168.0.0/16`
3. **Allow** everything else (internet)

I tested each VLAN by plugging in a laptop and checking that it got the right address, could load a website, and could not ping the home router or the Trusted gateway.

## Problems I solved

### DHCP requests got no reply

- **Symptom:** Devices on the VLANs never got an IP address, even though Kea DHCP was enabled. A packet capture showed the requests were reaching OPNsense.
- **Cause:** The Kea log said port 67 was already in use. Dnsmasq, another DHCP server on OPNsense, had the port, so Kea never received the requests.
- **Fix:** Disabled Dnsmasq and restarted Kea. The laptop then got its address automatically, so I dropped my static IP workaround.
- **Lesson:** A service can look enabled and still not be working. Check its log.

### Home network traffic leaked into the VLANs

- **Symptom:** My laptop on the Trusted port also had an IPv6 address from the home router.
- **Cause:** All eight switch ports were still untagged members of VLAN 1, so the home router's broadcasts reached the VLAN ports.
- **Fix:** Removed ports 2, 3 and 4 from VLAN 1. The extra address disappeared.
- **Lesson:** Setting a port's PVID isn't enough. It also has to be removed from the VLANs it shouldn't be in.

### IoT could reach the home network

- **Symptom:** From the IoT port, I could ping the home router.
- **Cause:** The VLAN had an "allow to any" rule, and "any" includes the home network on OPNsense's WAN side.
- **Fix:** Added the DNS and block rules above it, then did the same for Guest.
- **Lesson:** VLANs separate traffic, but the firewall rules decide what can cross between them.

### Proxmox network change failed

- **Symptom:** Making the main bridge VLAN aware returned an error.
- **Cause:** An unused bridge pointed to a network port that no longer existed, which made the whole reload fail.
- **Fix:** Cleared the missing port from that bridge, applied the change again, and then rebooted.
- **Lesson:** Read the full error before rebooting, especially on a machine you reach over the network.

### Firewall was running from a USB drive

- **Risk:** The OPNsense virtual disk was on an external USB drive, so unplugging it would have taken down the firewall.
- **Fix:** Moved the disk to the internal SSD.

## Pi-hole

Pi-hole runs from the [`docker-compose.yml`](docker-compose.yml) in this repo. The password is passed in as an environment variable and is not stored here.

Trusted devices use Pi-hole for DNS. It is also the DNS server for my Tailscale network, so ad blocking works on my laptop away from home. To test it, I ran `nslookup doubleclick.net`, which returned `0.0.0.0` (blocked), while normal sites still resolved.

## What's next

- [ ] Set up a honeypot on an isolated network and attack it from Kali Linux
- [ ] Build isolated VMs to practice identifying and handling malware
- [ ] Add Jellyfin
- [ ] Get alerts when a service goes down
