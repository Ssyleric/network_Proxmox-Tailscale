# Tailscale configuration with IP Forwarding and NAT on Proxmox (PVE)

This file documents the configuration applied on the Proxmox node `pve` to enable routing through Tailscale and ensure network security.

---

## 1. Enabling IP Forwarding

Two files were configured to enable IPv4 forwarding:

```bash
echo 'net.ipv4.ip_forward = 1' | tee -a /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv4.ip_forward = 1' | tee -a /etc/sysctl.conf
sysctl -p /etc/sysctl.conf
sysctl -p /etc/sysctl.d/99-tailscale.conf
```

---

## 2. Configuration of the iptables rules

### Allow the Tailscale traffic

```bash
iptables -I FORWARD -i tailscale0 -j ACCEPT
iptables -I FORWARD -o tailscale0 -j ACCEPT
```

### Enable NAT to the LAN (vmbr0)

```bash
iptables -t nat -I POSTROUTING -o vmbr0 -j MASQUERADE
```

---

## 3. Backup of the rules

The iptables rules are saved in `/etc/iptables/rules.v4`:

```bash
iptables-save > /etc/iptables/rules.v4
```

---

## 4. Check of the network state

To check that everything is in place:

```bash
sysctl net.ipv4.ip_forward
iptables -L FORWARD -n -v
ss -tulwn | grep LISTEN
```

---

## 5. Security

- The **PVE firewall** is active and blocks all unauthorized traffic
- NAT only on the Tailscale network (`100.64.0.0/10`)
- DROP rules on unnecessary multicast/broadcast packets
- Administration port 8006 only reachable from authorized IPs

---

## 6. Expected result

- Access to the LAN machines through the Tailscale IP (`100.x.x.x`)
- Correct routing through the PVE node
- Unsolicited traffic blocked
