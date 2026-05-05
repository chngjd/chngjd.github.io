---
layout: post
title: "Connecting Two Ubuntu PCs With a Single Ethernet Cable"
date: 2026-05-04 12:00:00 +0800
categories: [networking, linux]
tags: [ubuntu, ethernet, networking, nat, ssh]
author: chngjd
---

Sometimes you just need two machines to talk to each other and there is
no router around — you want to copy a dataset between two laptops, share
a Wi-Fi connection from one machine to a headless box, or quickly bring
up a private subnet for testing. A single Ethernet cable will do the
job.

This post records how I wire two Ubuntu boxes together with one cable,
give them static addresses, optionally let one share its internet with
the other (NAT), and verify everything with `ping` and `ssh`. The
commands are written for **Ubuntu 22.04 / 24.04** (using `ip` and either
NetworkManager or netplan); legacy `ifconfig` / `route` notes are
included for older systems.

## Topology

```
   ┌──────────────┐                       ┌──────────────┐
   │   PC-A       │                       │   PC-B       │
   │ Wi-Fi/upstream│                      │              │
   │  wlp2s0  ────┼── (internet) ─────    │              │
   │              │                       │              │
   │  enp1s0 ─────┼─── single ethernet ───┼──── enp2s0   │
   │ 192.168.50.1 │       cable           │ 192.168.50.2 │
   └──────────────┘                       └──────────────┘
```

- **PC-A** has two interfaces: an upstream one (Wi-Fi here, but it
  could equally be another wired NIC) and the Ethernet port that goes
  straight to PC-B.
- **PC-B** has one Ethernet port, connected directly to PC-A.
- The link `192.168.50.0/24` is private to these two machines.

> **Cable note.** Modern NICs auto-MDI-X negotiate, so a normal straight
> patch cable is fine. The old "you need a crossover cable for
> PC-to-PC" rule has not applied to gigabit hardware in years.

## 1. Find your interface names

On both machines:

```bash
ip -br link show
```

Look for the Ethernet ports (often `enpXsY` or `enoX`) and, on PC-A,
your upstream interface (`wlpXsY` for Wi-Fi). I'll use `enp1s0` /
`wlp2s0` on PC-A and `enp2s0` on PC-B in the rest of this post —
substitute your own.

## 2. Assign static IPs to the link

The simplest path is the imperative one — quick to try, gone after
reboot.

**On PC-A:**

```bash
sudo ip addr add 192.168.50.1/24 dev enp1s0
sudo ip link set enp1s0 up
```

**On PC-B:**

```bash
sudo ip addr add 192.168.50.2/24 dev enp2s0
sudo ip link set enp2s0 up
```

Verify:

```bash
ip -br addr show
ping -c 3 192.168.50.1   # from PC-B
ping -c 3 192.168.50.2   # from PC-A
```

If the pings work, you have an L3 link. You're done if all you wanted
was a private subnet between the two boxes.

### Making it persistent

Pick whichever your distro uses by default.

**netplan (Ubuntu Server, 18.04+).** Edit
`/etc/netplan/01-direct-link.yaml` on PC-B:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp2s0:
      addresses: [192.168.50.2/24]
      routes:
        - to: default
          via: 192.168.50.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
```

Then `sudo netplan apply`. On PC-A, drop the `routes:` and
`nameservers:` blocks — its default route should keep going through
Wi-Fi.

**NetworkManager (Ubuntu Desktop).** A one-liner:

```bash
nmcli con add type ethernet ifname enp1s0 con-name direct-link \
  ipv4.method manual ipv4.addresses 192.168.50.1/24
nmcli con up direct-link
```

On PC-B, add `ipv4.gateway 192.168.50.1` and `ipv4.dns "1.1.1.1
8.8.8.8"` if you want PC-A to act as its uplink.

## 3. Share PC-A's internet with PC-B (optional NAT)

If PC-B has no upstream of its own, turn PC-A into a tiny router.

**On PC-A:**

```bash
# 1. Enable IPv4 forwarding (runtime + persistent)
sudo sysctl -w net.ipv4.ip_forward=1
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-forward.conf

# 2. Masquerade traffic leaving the upstream interface
sudo iptables -t nat -A POSTROUTING -o wlp2s0 -j MASQUERADE
sudo iptables -A FORWARD -i enp1s0 -o wlp2s0 -j ACCEPT
sudo iptables -A FORWARD -i wlp2s0 -o enp1s0 \
  -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```

**On PC-B,** make sure the default route points at PC-A and DNS is
set:

```bash
sudo ip route add default via 192.168.50.1
echo "nameserver 1.1.1.1" | sudo tee /etc/resolv.conf
```

(If `systemd-resolved` is managing `/etc/resolv.conf`, prefer the
netplan / nmcli `nameservers` field instead of overwriting the file.)

Test from PC-B:

```bash
ping -c 3 1.1.1.1            # raw connectivity
ping -c 3 example.com        # DNS works too
```

To make `iptables` rules survive a reboot, install
`iptables-persistent` on PC-A:

```bash
sudo apt install iptables-persistent   # answers "yes" to save current rules
```

## 4. Verify with `ssh` (and use it for file copy)

Once the link is up, SSH "just works":

```bash
# from PC-A
ssh chngjd@192.168.50.2

# copy a file PC-A → PC-B
scp ./dataset.tar.gz chngjd@192.168.50.2:/home/chngjd/

# or sync a directory both ways
rsync -avh --progress ./project/ chngjd@192.168.50.2:~/project/
```

If `ssh` is refused, install the server on PC-B:

```bash
sudo apt install openssh-server
sudo systemctl enable --now ssh
```

## 5. (Optional) Expose a port from PC-B to PC-A's outside world

If PC-A has a public address `198.51.100.10` and you want to reach
PC-B's SSH from outside, add a DNAT rule on PC-A:

```bash
sudo iptables -t nat -A PREROUTING -p tcp -d 198.51.100.10 \
  --dport 3022 -j DNAT --to-destination 192.168.50.2:22
```

Now `ssh -p 3022 chngjd@198.51.100.10` from anywhere on the public
internet reaches PC-B's SSH daemon (assuming PC-A's own firewall and
your ISP allow it).

## Troubleshooting checklist

- `ip -br link show` — is the interface `UP` and showing carrier? No
  carrier usually means a bad cable or a powered-off NIC.
- `ip -br addr show` — does each side actually have the address you
  set?
- `ip route` — on PC-B, is the default route via `192.168.50.1`?
- `sudo sysctl net.ipv4.ip_forward` — is it `1` on PC-A?
- `sudo iptables -t nat -L -n -v` — are your NAT rules listed and
  showing packet counts climbing?
- Try `ping` before you blame DNS; try DNS before you blame the NAT.

## Legacy notes (Ubuntu ≤ 16.04)

The original Chinese write-up I read used the older toolset, which
still works on legacy systems:

```bash
sudo ifconfig enp1s0 192.168.50.1/24            # in place of `ip addr`
sudo route add -net 0.0.0.0/0 gw 192.168.50.1   # in place of `ip route`
echo 1 > /proc/sys/net/ipv4/ip_forward          # in place of sysctl
```

If you're on a modern Ubuntu these commands either don't exist by
default or are wrappers around `ip`. Use the `ip` versions above.

---

That's it — one cable, two static addresses, optional NAT, working
SSH. A short post, but a setup I keep needing, so it earns a place in
the records.
