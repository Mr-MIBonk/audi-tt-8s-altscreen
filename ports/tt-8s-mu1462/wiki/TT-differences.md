# How the TT differs from the MU1438 cars

[Home](Home.md)

| Item | MU1438 (upstream project) | TT MU1462 |
|---|---|---|
| Displays | Centre screen and cluster | One: display 0, terminal `main`, 1440x540 (1440x542 in places) |
| Stock map context | 72-77 on terminal 1 | 10 on terminal 0 (both view sizes) |
| CarPlay full screen | Separate screen | Context 78 |
| Cluster type | Not checked | Contexts up to 157, so type 4 (`+79` KDK remap) |
| NvSS video output | 1 | 0 (`NVSS_VIDEO_OUTPUT_DEVICE=0`) |
| TCP 6031 on `carplay0` | Open | Blocked by the stock firewall |

## One display

The TT has no centre screen. The cockpit is the head unit's own picture, but the
cluster shows that picture only through fixed windows: the map area, and the
guidance banner spot. See [Cockpit drawing](Cockpit-drawing.md#what-the-cockpit-lets-through).

## MMI-Kombi variant

`Util.isClusterMMI()` is true (`getScreenRes() == 4`), and much of the navigation
code takes MMI-Kombi branches:

- `FunctionListNaviEvo.initVariantMMIKombi` switches off BAP NavSD functions 23
  (ManeuverDescriptor), 24 (LaneGuidance), 39 (ActiveRGType) and 49 (ExitView).
  The cockpit cannot get a turn arrow or lanes over BAP the way MHI2Q cluster
  cars do.
- `ClusterViewMode.refreshViewMode` returns early; map-tab switching is decided
  in the HMI screens.

## Offline checks on the hook

All 47 symbols the hook resolves exist in the MU1462 `libairplay.so`, and all 5
hooked function prologues match what it expects.

## EU firmware (MU1339)

MHI2_ER_AU43x_P5098 / MU1339 (EU and RoW, built March 2018; the US MU1462 is from February
2020) was compared file by file with MU1462, offline, December 2026. Hardware 50 and 70
images hold the same files.

| Part | EU result |
|---|---|
| `libairplay.so` | Same code, moved by 8 bytes. All 47 hook symbols present, all 5 hooked prologues match |
| `dio_manager` | Different build, same layout: the hook-first patch works with other offsets (dynamic table 682312, string table 22644, RPATH string 13813) |
| HMI (`lsd.jxe`) | 97.8% of classes identical, including all 11 stock classes `tt-zoom.jar` patches: the jar is byte-identical (v62 and v64) |
| `mm-ipod`, iAP2 driver, `libnvss_video.so`, `lsd.sh`, `libKD.so` | Identical |
| Firewall | Same rules (TCP 6031 blocked on `carplay0`) |

**Car tests (December 2026).** v1.0.1-eu installed through the MIB2 Toolbox works on an EU car.
On another EU car it was installed through M.I.B. ("Run Custom Script"): the install finished and
verified every file, but after the MMI restart the menus scrolled and nothing opened except the
CAR menu, and the green menu could not be opened. It was undone with the procedure on
[Recovery](Recovery.md). The difference between the two routes: the Toolbox runs the installer on
the main processor (MMX); M.I.B. starts it on the second processor (RCC) and our `custom.sh` hands
it over with `on -f mmx`, so the installer runs with the RCC's environment. `date` could not run in
it (the backup folder was named `-1`), which shows the environment was not the MMX's. Whether that
environment also left the folders the install creates unreadable for the services that use them is
not confirmed.
| `displaymanager`, `dmdt` | Same framework (I202); the differences are rear-camera handling |

The renderer only needs `libc` and `libsocket`. The EU release (`--firmware eu` in
`make-release.py`) differs from the US one only in the stock checksums and the
`dio_manager` offsets. Other EU firmware versions need the same check first.
