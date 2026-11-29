# Proxmox lab (initial setup)

Build the isolated base lab on a Proxmox host. The result is a Kali operator box that reaches the internet for tool updates but cannot touch your hypervisor, your other machines, or anything else on your network. The isolation is built into the wiring, not bolted on with a rule you hope holds. This is the groundwork the red-team practice runs on, not the practice itself.

I built this to practise for an offensive-security exam. The host is dedicated to the lab, but it shares the home network, so the lab had to be useful and unable to reach anything else on it. That constraint shaped every decision below.

The nudge to actually start came from Miguel Llamazares and his write-up, [Passing the OSAI cert in just 1h 22min](https://mll.sh/passing-osai/). If you are weighing up OffSec's OSAI+, read it first.

## What you end up with

- An internal-only virtual network with no path off the host.
- A Kali VM with two network cards: one on the isolated network, one for internet only.
- A firewall rule, enforced on the host, that lets Kali reach the internet and the gateway and nothing else on your LAN.
- SSH and a full remote desktop into Kali, both with working clipboard, both riding one jump through the host.
- A clean snapshot you roll back to in seconds between exercises.

## What you need

- A Proxmox VE host. I used a small Dell micro PC with 32 GB RAM and a single SSD. The Kali box takes 4 vCPU, 8 GB RAM and 80 GB of disk, so size to that.
- A router that does VLANs and DHCP reservations. Any VLAN-capable router works. Mine happens to be a GL.iNet Flint 2.
- A private way to reach the Proxmox host. I use Tailscale to the host. Plain SSH to it works just as well.
- A Mac or Linux workstation to drive it from, with an RDP client for the desktop. Microsoft Remote Desktop is free and fine.
- Kali Linux. The guide uses the current installer ISO.

## The kit, and why

None of this is required. Any VLAN-capable router and any machine that runs Proxmox will do. Here is what I used and why it earned its place, in case you are buying.

- **Host: a Dell 3050 Micro (used office PC), dedicated to the lab.** Silent, low power, runs all day without a fan screaming. A second-hand micro is a lot of Proxmox for very little money.
- **RAM: upgraded from 16 GB to 32 GB.** The Kali box alone takes 8 GB. Add a target or two plus Proxmox's own overhead and 16 GB runs out fast. 32 GB lets the operator and a couple of victims run at once, and the upgrade is a cheap SODIMM.
- **Router: a GL.iNet Flint 2.** I needed real VLAN segmentation and a box that can still route symmetric gigabit fibre while doing it. It runs OpenWrt underneath, so the firewall and VLAN control are proper, not a consumer toy.

## Set these first

Everything in the guide uses these names. Set them to match your network once, and the commands work as written. None of these are real values from my setup. Put in your own.

```
LAB_SUBNET=10.20.30.0/24     # the VLAN your lab sits on
GATEWAY=10.20.30.1           # the router on that VLAN, which is also your DNS
PVE_IP=10.20.30.10           # the Proxmox host's address on that VLAN
KALI_IP=10.20.30.20          # the address you reserve for the Kali box
VMID=200                     # the Proxmox VM id for the Kali box
```

## The build

Seven steps, in order, in [guide.md](guide.md). Each ends with a check before the next one.

1. Decide the shape before you touch anything.
2. Add an isolated bridge on the host.
3. Build the Kali operator VM.
4. Install Kali and make its networking stick.
5. Lock the egress at the host, not the router.
6. Get in without opening a door.
7. Snapshot the clean baseline.

A companion PDF of the full guide sits next to it: [proxmox-lab-setup.pdf](proxmox-lab-setup.pdf).

## Boundaries

Read these before you run any of it on a network that also does real work.

- The isolated bridge has no uplink. That is the whole point. Keep it that way.
- The egress rule is the only thing letting Kali reach out. Do not widen it to cover the local subnet.
- Management reaches Kali inbound, through the host only. Do not expose the Kali box directly on your LAN.
- Replace every placeholder with your own values. Do not run this with addresses that are not yours.
