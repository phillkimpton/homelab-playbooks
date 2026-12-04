# Proxmox lab · images and refresh

You have the base lab from [proxmox-lab-setup](../proxmox-lab-setup/): one tooled Kali box and a clean snapshot. This guide makes that box repeatable. You keep one **master** you update, and freeze it into a read-only **gold template** you clone fresh boxes from. Rebuild the template when the master changes; never edit it in place.

This is the step between "I have a lab box" and "I can stand up a clean box without rebuilding from the ISO each time".

## What you end up with

- A tooled master VM you keep patched and snapshotted.
- A read-only gold template: a frozen, known-good copy of the master.
- A repeatable rebuild you run whenever the master changes, that a dropped shell cannot kill.

## What you need

- The base lab already built (the initial-setup guide).
- Root on the Proxmox host.
- Enough free space in your storage pool for a full copy of the Kali disk.

## Set these first

Everything in the guide uses these names. Set them to match your setup once, and the commands work as written.

```
MASTER_VMID=200        # the tooled Kali operator VM, built in the initial-setup guide
TEMPLATE_VMID=9000     # the gold template's VM id
```

## The build

Four steps, in order, in [guide.md](guide.md). Each ends with a check before the next one.

1. Get the master current and recoverable.
2. Snapshot the master as a known-good baseline.
3. Make sure nothing depends on the current template.
4. Rebuild the gold template.

A companion PDF of the full guide builds next to it on push.

## Boundaries

- The template is read-only. Rebuild it, never edit it.
- Full clones only, so the template stays independent and disposable.
- Keep the template clean: no exercise data and no secrets, ever.
