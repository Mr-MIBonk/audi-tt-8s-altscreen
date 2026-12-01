# Recovery

How to undo an install when the normal way does not work. Try the steps in order and stop at the
first one that works. Everything here puts the stock files back from the backup that **install**
made (`/mnt/app/root/tt-backups/<name>/` on the car, `mod/tt/backups/<name>/` on the SD card).

## 1. The green menu opens: restore

Park, phone unplugged. In the green menu: Customization → **TTCarPlay** → **logs** (saves what is
needed for a bug report), then **restore**. Restart the MMI (hold the knob). The output is in
`mod/tt/last-run.txt` and should end with "Restored and verified".

The green menu is opened with its button combination, not from the main menu, so it can still work
when the main menu does not.

## 2. The green menu does not open: restore from software update mode (M.I.B. card)

Used on the first EU car, whose MMI menus stopped working after an install through M.I.B. It needs
the M.I.B. SD card (the card that has M.I.B.'s `Launcher/` folder) with this project's `mod/` folder
and the install's `mod/tt/backups/` on it. Untested on any other car.

How it works: M.I.B.'s update package runs `Launcher/stuff.sh` from the card at the end of a
software update run (its own comment says the file is there to run your own commands), and a file
named `Swdlautorun.txt` in the card's root starts that update run without any menu. The
replacement `stuff.sh` below saves logs and then runs this project's **restore**.

On a computer:
1. Rename the card's `Launcher/stuff.sh` to `Launcher/stuff.sh.orig` (M.I.B.'s file, keep it).
2. Save the script below as `Launcher/stuff.sh` on the card (Unix line endings).
3. Rename `_Swdlautorun.txt` in the card's root to `Swdlautorun.txt` (an empty file; only the name
   matters; check that it did not become `Swdlautorun.txt.txt`).

In the car, parked, engine running or a charger on the battery, phone unplugged:
4. **Disconnect the battery for about 5 minutes first.** On the EU car the update run did not start until
   the unit had been through a cold start.
5. Start the car, wait until the MMI has started (about a minute), then put the card in slot SD1.
   The unit restarts into software update mode. Do not remove the card or switch off until it has
   finished; at "Start diagnostic tester" press CANCEL.
6. After the restart, take the card out. The menus and stock CarPlay should work again.

Afterwards: `mod/tt/rescue-run.txt` and `mod/tt/last-run.txt` hold the output, `mod/tt/rescue-logs.txt`,
`mod/tt/rescue-slog.txt` and `mod/tt/logs/` the logs. Put `stuff.sh.orig` back as `Launcher/stuff.sh` and
leave the flag file named `_Swdlautorun.txt`, otherwise the update run starts every time the card
goes in.

```sh
#!/bin/ksh
# TT cockpit CarPlay rescue - replaces M.I.B.'s Launcher/stuff.sh on this card for ONE run.
# M.I.B.'s firmware-update final script (Launcher/final/finalScript.sh) runs this file as
#   ksh stuff.sh <hardware> <card path>
# It saves logs, then runs the TT 'restore' step (mod/custom.sh) without the green menu.
# Output on this card: mod/tt/rescue-run.txt, mod/tt/rescue-logs.txt, mod/tt/rescue-slog.txt,
# mod/tt/logs/<date>/ and mod/tt/last-run.txt (the restore output).
M=$2
mount -uw "$M" 2>/dev/null
T=$M/mod/tt
R=$T/rescue-run.txt
{
    echo "rescue: hw '$1' card '$2' node '$(uname -n 2>/dev/null)'"
    if test -f "$M/mod/custom.sh" && test -f "$T/tt-setup.sh"; then
        # 1. logs (read-only): whatever this boot left in /tmp, plus the system log
        echo logs > "$T/action.txt"
        /bin/ksh "$M/mod/custom.sh" > "$T/rescue-logs.txt" 2>&1
        { on -f mmx sloginfo 2>/dev/null || sloginfo; } > "$T/rescue-slog.txt" 2>&1
        echo "rescue: logs saved"
        # 2. restore (writes flash): puts back every file the install changed
        echo restore > "$T/action.txt"
        /bin/ksh "$M/mod/custom.sh"
        echo "rescue: restore finished, exit code $?"
        echo check > "$T/action.txt"
    else
        echo "rescue: mod/custom.sh or mod/tt/tt-setup.sh not found on the card - nothing done"
    fi
} > "$R" 2>&1
sync
exit 0
```

## 3. No green menu, no update mode: telnet

M.I.B.'s guide describes a wired connection: a USB-Ethernet adapter (D-Link DUB-E100 rev. D1),
head unit at `172.16.250.248`, port 23 for the main processor (MMX). It needs the root password for
the unit's firmware train. Once logged in on the MMX, with the install's SD card in slot SD1:

```sh
mount -uw /fs/sda0
echo restore > /fs/sda0/mod/tt/action.txt
sh /fs/sda0/mod/custom.sh
```

## 4. Firmware reflash

A full reflash of the unit's own firmware removes everything this project installs: the app
partition is flashed as one complete image (`MMX2\app\...\app.img`, which holds the HMI jar,
`dio_manager`, the hook, the renderer and `mm-ipod`), and the firewall files are in the system image
(`efs-system.img`). Reinstalling the same version needs the over-install option of the red
engineering menu's software update, or an Audi dealer.

## The first EU car (December 2026)

v1.0.1-eu installed through M.I.B. finished and verified every file and both backups. After the MMI
restart the menus scrolled but nothing opened except the CAR menu, and the green menu could not be
opened. Step 2 restored it after a battery disconnect. The same zip installed through the MIB2
Toolbox works on another EU car, so the route is the suspect, not the EU build: see
[EU firmware](TT-differences.md#eu-firmware-mu1339). Until the cause is fixed, install with the
MIB2 Toolbox only.
