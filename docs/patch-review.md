# Source & Build Status

## Pinned Revisions

| Source | Revision |
| --- | --- |
| `nixpkgs-unstable` (flake & npins) | `aa994752b26810444f71141fd14eb427c0748824` |
| `deploy-rs` | `56ceacc7431bf090cfdb7ac397b95bc0c5d47f9a` |
| [meta-asteroid](https://github.com/AsteroidOS/meta-asteroid) | `d26e010d35cd31adb8444cbd93aaac8a01ed29ce` |
| [meta-smartwatch](https://github.com/AsteroidOS/meta-smartwatch) | `e599ef3aadd06d9b4faeea71182fbff5c8598dcf` |
| [asteroid-alarmclock](https://github.com/AsteroidOS/asteroid-alarmclock) | `3247c71bd1ed1ac09ff0051353d93add53e3e248` |
| Launcher (with rotation and [Find Phone PR #315](https://github.com/AsteroidOS/asteroid-launcher/pull/315)) | `afa1afce66ff4927c85c2e37a063a34ca0a6824e` |
| Settings (with wrist rotation and [Find Phone PR #155](https://github.com/AsteroidOS/asteroid-settings/pull/155)) | `54a6760b405b5266066e99c2bfdef12bf5116c20` |
| [msm-fb-refresher](https://github.com/AsteroidOS/msm-fb-refresher) | `8a8378ab0108357908d51ecd5d92d22c7d549018` |
| `qml-asteroid` | `63bf89d77c8ab05a5296a32885f520256df65614` |
| `asteroid-btsyncd` (with [Find Phone PR #46](https://github.com/AsteroidOS/asteroid-btsyncd/pull/46)) | `e14fbcd9a157f0988204e874b03f6f800f89d645` |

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
