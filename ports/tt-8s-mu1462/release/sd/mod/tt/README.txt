TT cockpit CarPlay @@VERSION@@ - Apple/Google Maps on the Audi TT 8S Virtual Cockpit
Head unit @@FW_NAME@@ only. Free software (GPL-3.0); if you paid for
this, you were scammed. Full guide: https://github.com/Tristar10/audi-tt-8s-altscreen

You need: the M.I.B. (More Incredible Bash) SD card, a computer with Python 3.8+ and
Java 11+, a parked car with the engine running or a charger on the battery.

Copy this card's mod/ and Custom/ folders to the root of your SD card (slot 1).

How to run a step:
  - M.I.B.: write the step's name into mod/tt/action.txt, put the card in the car,
    M.I.B. -> Advanced Settings -> Run Custom Script.
  - MIB2 Toolbox (green engineering menu): once, import the screen with
    MQBCoding -> Customization -> GreenMenu, then restart the green menu. After that
    MQBCoding -> Customization -> TTCarPlay has one button per step (card in slot 1).
The output of every step is saved in mod/tt/last-run.txt on the card. Nothing restarts
by itself.

 1. check     Is your car supported? Read-only.
 2. export    Copies two files from your head unit to mod/tt/export/ (read-only).
 3. On your computer:  python3 mod/tt/pc/build.py   (Windows: py mod\tt\pc\build.py)
              Builds mod/tt/build/ from those files and checks it matches the tested build.
 4. (automatic) The builder also fetches chefranov's route-guidance hook for the turn panel
              from his official v1.1.10 release (--no-rgd: map only).
 5. install   Unplug the phone first. Backs up every file it changes, on the car and on this card,
              checks both copies, and only then installs. Before you restart, look for
              'OK    backup: ...' and 'Installed and verified'. Then restart the MMI (hold the knob).
              Keep mod/tt/backups/ and mod/tt/export/ on the card: with them everything can be
              put back by hand, even if restore fails.
 6. restore   Puts every changed file back, then restart the MMI.
    logs      Saves logs to mod/tt/logs/ for a bug report.
    recoff    Route recorder off for good (recon: on again).

Route recorder: while a route runs, everything the phone sends for it is kept in the head
unit's RAM (last 3 routes) until the MMI restarts; the 'logs' action copies it to this card.
After a fault, run 'logs' BEFORE restarting the MMI. A recording includes street names and the
destination; it never leaves the car or card unless you send it. Off for good: action 'recoff'
(back on: 'recon'), then restart the MMI.
