# Proxmox lab · images and refresh

The initial-setup guide leaves you with one tooled Kali box and a clean snapshot. This guide turns that box into a repeatable image: a tooled master you keep current, and a read-only gold template you clone fresh boxes from. Work top to bottom; every step ends with a check.

The idea here is that the box you practise from and the box you keep are not the same box. The master is where you install and update tools. The template is a frozen, disposable copy of the master in a known-good state. You rebuild the template rather than edit it, so it can never drift and never carry anything you did not put there on purpose.

Set this config block before you start. The commands below use these names.

```
MASTER_VMID=200        # the tooled Kali operator VM, built in the initial-setup guide
TEMPLATE_VMID=9000     # the gold template's VM id
```

## Step 1. Get the master current and recoverable

Before you freeze anything, bring the master fully up to date and make sure you can still get in if its networking or display breaks.

On the master, run a full system upgrade. On Kali this is `full-upgrade`, not a plain `upgrade`:

```
sudo apt update && sudo apt full-upgrade -y
```

If you install tools outside the package manager, update those in their own step. Tools installed with pipx are not touched by a system upgrade:

```
pipx upgrade-all    # only if you use pipx. apt will not do this for you.
```

On the host, add a serial console, so a broken network or display still leaves you a way in:

```
qm set $MASTER_VMID --serial0 socket
```

**Check:** the master boots, reaches the internet, and `qm terminal $MASTER_VMID` gives you a login prompt over serial.

## Step 2. Snapshot the master as a known-good baseline

Take a snapshot you can roll back to, so an upgrade that breaks something later does not cost you the box.

```
qm snapshot $MASTER_VMID tooled-baseline --description "tooled and fully upgraded"
```

**Check:** `qm listsnapshot $MASTER_VMID` lists `tooled-baseline`.

## Step 3. Make sure nothing depends on the current template

You are about to destroy the old template and build a new one. That is only safe if no VM was made as a *linked* clone of it: a linked clone shares the template's disk and breaks when the template goes.

```
qm list                                      # note any VMs that might be clones
lvs -o lv_name,origin | grep $TEMPLATE_VMID
```

The only line should be the template's own disk, with no other volume listing it as an origin.

**Check:** no volume shows `base-$TEMPLATE_VMID-...` as its origin. If one does, it is a linked clone; do not destroy the template until you have dealt with it.

## Step 4. Rebuild the gold template

Templates are read-only, so you refresh by rebuilding, not editing. Shut the master down first, so the copy is taken from a quiet disk.

Run the whole chain detached with `nohup`, or over a plain SSH session. Do not run it in the Proxmox web shell: if that shell closes, it takes the clone with it and leaves a locked, half-built VM.

```
nohup bash -c "
  qm shutdown $MASTER_VMID &&
  qm destroy $TEMPLATE_VMID &&
  qm clone $MASTER_VMID $TEMPLATE_VMID --name kali-gold --full &&
  qm set $TEMPLATE_VMID --delete ide2 &&   # drop the installer ISO if one is attached
  qm template $TEMPLATE_VMID &&
  qm start $MASTER_VMID
" > rebuild-template.log 2>&1 &
```

Watch it run to the end:

```
tail -f rebuild-template.log      # Ctrl-C only stops watching, not the rebuild
```

**Check:** `qm config $TEMPLATE_VMID` shows `template: 1`, no `ide2` line, and the same networking as the master. The master is running again.

## What bit me

The honest part. Each of these cost real time.

1. **The web shell killed the clone.** I ran the rebuild chain in the Proxmox web shell. The shell closed partway, the clone died with it, and it left a locked half-VM to clean up. Run long `qm` jobs under `nohup` or over SSH, and tail the log.
2. **The system upgrade left my tools behind.** `apt full-upgrade` updates the distro, not tools installed with pipx. The first template I cut shipped stale tooling because of it. Upgrade those in their own step before you snapshot.
3. **I templated too early.** An earlier template was cut before the master had its serial console and latest patches, so every clone inherited the gap. Get the master finished and snapshotted first, then freeze it.

## Boundaries

- The template is read-only on purpose. Rebuild it, never edit it.
- Only ever make full clones (`--full`), so the template stays independent and disposable.
- Only destroy a template when nothing links to it.
- Keep the template clean. Nothing from a real exercise, and no secrets, ever go into the image you clone from.

## What's next

Spinning a throwaway box off this template for each exercise, giving it its own identity and re-applying the egress rule, is the next chapter. It goes in once I have run and verified it end to end.
