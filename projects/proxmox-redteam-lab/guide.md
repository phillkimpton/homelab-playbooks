# Proxmox red-team lab · build guide

This builds the lab one piece at a time, and every step ends with a check so you know whether to carry on or stop and fix. Work top to bottom.

One idea shapes the whole build. The lab must not be able to reach anything you care about, and the surest way to guarantee that is to not wire the path in the first place. You will see that choice twice: an isolated network with no uplink, and a firewall rule enforced where the lab box cannot switch it off.

Set the config block from the project README before you start. The commands below use those names.

```
LAB_SUBNET=10.20.30.0/24     # the VLAN your lab sits on
GATEWAY=10.20.30.1           # the router on that VLAN, which is also your DNS
PVE_IP=10.20.30.10           # the Proxmox host's address on that VLAN
KALI_IP=10.20.30.20          # the address you reserve for the Kali box
VMID=200                     # the Proxmox VM id for the Kali box
```

## Step 1. Decide the shape before you touch anything

The Kali box gets two network cards. One sits on an isolated virtual switch with no way out, where any target machines will live. The other sits on your normal LAN, only so Kali can pull tool updates, and you fence that one in step 5.

Keeping the two jobs on two cards means the dangerous path and the useful path are never the same cable. You can reason about each on its own, which matters when you later decide what Kali is allowed to reach.

**Check:** you can state, for your own network, which VLAN is `LAB_SUBNET`, and what `GATEWAY` and `PVE_IP` are. Fill in the config block before moving on.

## Step 2. Add an isolated bridge on the host

Create a Linux bridge with no physical port attached. Machines on it reach each other and nothing else, because there is no uplink for traffic to leave by.

On the Proxmox host, add this to `/etc/network/interfaces`:

```
auto vmbr1
iface vmbr1 inet manual
    bridge-ports none      # no uplink. this is what makes it isolated.
    bridge-stp off
    bridge-fd 0
```

Apply it:

```
ifreload -a                # parses the whole file first, so a typo fails loudly instead of dropping the host
ip -br link show vmbr1
```

This is the first place I removed a path instead of guarding one. A firewall rule between the lab and the rest of the network can be written wrong. A bridge with no uplink has nothing to get wrong. I would rather delete the route than trust a rule to block it.

**Check:** `ip -br link show vmbr1` lists `vmbr1` as `UP`. It has no carrier yet, which is correct. Nothing is plugged into it.

## Step 3. Build the Kali operator VM

First get the Kali installer ISO onto the host and check it, so the box boots a clean image. Run this in the host's ISO directory, usually `/var/lib/vz/template/iso/`:

```
wget https://cdimage.kali.org/current/kali-linux-<version>-installer-amd64.iso
wget https://cdimage.kali.org/current/SHA256SUMS
sha256sum -c SHA256SUMS 2>/dev/null | grep installer-amd64   # expect: OK
```

Now create the VM in one command. `net0` faces your LAN for egress, `net1` faces the isolated bridge from step 2:

```
qm create $VMID \
  --name kali-operator \
  --ostype l26 \
  --cpu host --cores 4 --sockets 1 \
  --memory 8192 \
  --scsihw virtio-scsi-single \
  --scsi0 local-lvm:80 \
  --net0 virtio,bridge=vmbr0 \
  --net1 virtio,bridge=vmbr1 \
  --ide2 local:iso/kali-linux-<version>-installer-amd64.iso,media=cdrom \
  --boot order='scsi0;ide2' \
  --vga std \
  --onboot 0
```

`--boot order='scsi0;ide2'` puts the empty disk first, so the first boot falls through to the installer and you never have to reconfigure it afterwards.

**Check:** `qm config $VMID | grep net` shows `net0` on your LAN bridge and `net1` on `vmbr1`. Note the MAC on `net0`. You need it in step 5.

## Step 4. Install Kali and make its networking stick

Start the VM and open its console from the Proxmox web interface. Run the graphical installer. When it finds two network cards, pick the one on your LAN as primary. The isolated card gets no address and the installer may complain, which is correct. That card has nowhere to get an address from.

```
qm start $VMID
```

After install, the LAN card often comes up with no lease, or gets one that does not survive a reboot. A one-time command brings it up once, but the fix that sticks is a NetworkManager profile. Inside Kali:

```
sudo nmcli con add con-name eth0 ifname eth0 type ethernet   # defaults to DHCP + autoconnect
sudo nmcli con up eth0
ip -br a
```

Then reserve the box's address on your router by its MAC, so `KALI_IP` never drifts and the commands in later steps keep pointing at the right host.

**Check:** reboot the VM. It comes back up on `KALI_IP` every time, with no hand-holding.

## Step 5. Lock the egress at the host, not the router

Here is the catch most designs miss. Kali shares `LAB_SUBNET` with the host and anything else on that VLAN. Traffic between them never reaches your router, so the router can never filter it. The only place that can is the Proxmox firewall on Kali's LAN card, where Kali itself cannot turn the rule off.

Turn the firewall framework on, but leave the host's own policy open so you do not lock yourself out:

```
pvesh set /cluster/firewall/options --enable 1 --policy_in ACCEPT --policy_out ACCEPT
```

Turn the firewall flag on for Kali's LAN card. Use the `net0` MAC you noted in step 3:

```
qm set $VMID --net0 virtio=<net0-MAC>,bridge=vmbr0,firewall=1
```

Write the VM's rules to `/etc/pve/firewall/$VMID.fw`, substituting your `GATEWAY` and `LAB_SUBNET`:

```
[OPTIONS]
enable: 1
policy_in: ACCEPT
policy_out: ACCEPT
dhcp: 1

[RULES]
OUT ACCEPT -dest <GATEWAY>          # internet and DNS go via the gateway
OUT DROP   -dest <LAB_SUBNET>       # the host and every other box on the VLAN
# the wider internet does not match the drop, so it falls through and is allowed
```

Reload and confirm:

```
pve-firewall restart
pve-firewall status                 # expect: enabled/running
```

The logic is small on purpose. Allow the gateway, drop the rest of the local subnet, let the internet through. One drop line covers the host and every other machine on the VLAN, now and any you add later.

**Check:** from inside Kali, run these. The first three work, the last one times out.

```
ping -c2 1.1.1.1                    # internet: works
ping -c2 <GATEWAY>-or-a-name        # DNS and gateway: works
ping -c2 -W2 <PVE_IP>               # the host: blocked
```

That last line going from instant to silent is the proof the lab can no longer reach your infrastructure.

## Step 6. Get in without opening a door

You do not need to expose Kali on your LAN to work on it. Reach it inbound, through the host you already reach privately, so no new path is opened. This also survives step 5, because the firewall only blocks what Kali starts outbound, not connections that come in through the host.

Install an SSH server in Kali:

```
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

From your workstation, hop through the host to reach Kali:

```
ssh -J root@<PVE_IP> <user>@<KALI_IP>
```

Make it one word by adding this to your workstation's `~/.ssh/config`:

```
Host kali
    HostName <KALI_IP>
    User <user>
    ProxyJump root@<PVE_IP>
```

For a full desktop, install xrdp in Kali and tunnel RDP over the same jump. First, stop the console from holding the one graphics session, which is what black-screens RDP:

```
sudo apt install -y xrdp
sudo systemctl enable --now xrdp
sudo systemctl set-default multi-user.target   # console becomes text-only; RDP owns the desktop
```

Add a second workstation `~/.ssh/config` entry that forwards the RDP port:

```
Host kali-gui
    HostName <KALI_IP>
    User <user>
    ProxyJump root@<PVE_IP>
    LocalForward 13389 localhost:3389
```

Then run `ssh kali-gui`, leave it open, and point Microsoft Remote Desktop at `localhost:13389`.

**Check:** `ssh kali` logs you straight in with your workstation's own clipboard. `ssh kali-gui` plus an RDP connection to `localhost:13389` brings up the Kali desktop with copy and paste working both ways.

## Step 7. Snapshot the clean baseline

With the box clean, networked, reachable and fenced, freeze it. That powered-off snapshot is the state every exercise rolls back to.

```
qm shutdown $VMID
qm snapshot $VMID clean-baseline -description "Clean Kali: networking, SSH/RDP access, egress firewall"
qm listsnapshot $VMID              # expect to see: clean-baseline
```

**Check:** `qm listsnapshot $VMID` shows `clean-baseline`. From here you can wreck the box in an exercise and be back to known-good in seconds.

## What bit me

The honest part. Each of these cost real time, and the lesson is sharper than the step it blocked.

1. **The guest clipboard agent did nothing in the browser console.** It only works through a real remote-desktop client, not the web console. The guest side was right, the way in was wrong. That is why step 6 uses SSH and RDP.
2. **"Connection refused" was not a blocked network.** It was a service that was not running yet. Refused, timed out and denied each point at a different problem. Read which one you got before you touch the firewall.
3. **A one-time network fix vanished on reboot.** Bringing the card up by hand lasts until the next boot. Persistence needs a saved profile, which is why step 4 creates one instead of running a live command.
4. **RDP connected, then went black.** Two logins were fighting over one graphics session. Driving the box through the console and RDP at the same time causes it. Step 6 sets the box to text-only console so it cannot happen.
5. **RDP would not connect after a reboot.** The SSH tunnel died with the reboot that was meant to fix things. Reopen `ssh kali-gui` first, every session. The tunnel is not persistent.

## Boundaries

- The isolated bridge has no uplink. Keep it that way.
- The egress rule is the only thing letting Kali reach out. Do not widen it to the local subnet.
- Management reaches Kali inbound, through the host only. Do not expose the box on your LAN.
- Replace every placeholder with your own values. Do not run this with addresses that are not yours.
