# Source & Build Status

## Pinned Revisions

| Source | Revision |
| --- | --- |
| `nixpkgs-unstable` (flake & npins) | `1e69be93f90631933f1b6cb823bc985c152d2575` |
| `deploy-rs` | `0dda8bf218e333833cb7490fab343f86c5e26237` |
| [meta-asteroid](https://github.com/AsteroidOS/meta-asteroid) | `33762c9a68306a9e421b42979b28a5fa5379e49b` |
| [meta-smartwatch](https://github.com/AsteroidOS/meta-smartwatch) | `db797c528e6ba70e58ea2fd950f3a2c9f8e02cb9` |
| [meta-smartwatch PR #378](https://github.com/AsteroidOS/meta-smartwatch/pull/378) (google-luna) | `e1ae4320bc3949eda4c90e89053433e733fe136b` |
| [asteroid-alarmclock](https://github.com/AsteroidOS/asteroid-alarmclock) | `3247c71bd1ed1ac09ff0051353d93add53e3e248` |
| [asteroid-compass](https://github.com/AsteroidOS/asteroid-compass) | `6a5d229d3ffc960ab5369dd692b2b8e73e993d52` |
| [asteroid-diamonds](https://github.com/AsteroidOS/asteroid-diamonds) | `857f870dfaccb90c8c0fb4176788bf294b2e1ca8` |
| [asteroid-flashlight](https://github.com/AsteroidOS/asteroid-flashlight) | `d8a01a6a38ff9d95411643f1a388af99a3f0c77d` |
| [asteroid-hrm](https://github.com/AsteroidOS/asteroid-hrm) | `cbf8d8c5316d819b46a03804a5c63c0fdfd2b2b0` |
| Launcher (with rotation and [Find Phone PR #315](https://github.com/AsteroidOS/asteroid-launcher/pull/315)) | `7333a98e267aed22d341d62f7338e351a4d09b2c` |
| Settings (with wrist rotation and [Find Phone PR #155](https://github.com/AsteroidOS/asteroid-settings/pull/155)) | `20fd1bf46d0a35329b800b969fa638a11a2e15bc` |
| [msm-fb-refresher](https://github.com/AsteroidOS/msm-fb-refresher) | `8a8378ab0108357908d51ecd5d92d22c7d549018` |
| `qml-asteroid` | `63bf89d77c8ab05a5296a32885f520256df65614` |
| `asteroid-btsyncd` (with [Find Phone PR #46](https://github.com/AsteroidOS/asteroid-btsyncd/pull/46)) | `e14fbcd9a157f0988204e874b03f6f800f89d645` |
| [unofficial-watchfaces](https://github.com/AsteroidOS/unofficial-watchfaces) | `9e3098a12e8e1c9d3a75d1d69ecf7bf154b680ca` |

## Build

```sh
nix build .#nixosConfigurations.fossil-hoki.config.system.build.toplevel --no-link --print-out-paths
```

## Health Implementation

Watch-side health tracking lives in base patch `0055`:
- Sleep/wake detection: on-watch C++ port of van Hees et al. (2015, 2018) / GGIR, synced via AppBridge to Gadgetbridge & Health Connect.
- Menstrual cycle tracking: on-watch C++ port of `gitlab.com/bloodyhealth/drip` (`cycle.js`, `cycle-length.js`).
- Details and scientific comparison: [health-methods.md](health-methods.md).

## Open Limitations

- See [hoki-display.md](hoki-display.md) for display/suspend/MCU notes and [hoki-health-sensors.md](hoki-health-sensors.md) for Hoki sensor gaps.
- Fscrypt encrypted home provisioning is unimplemented.
- Non-Hoki mainline device targets remain unvalidated on hardware.
