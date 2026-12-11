# Source & Build Status

## Pinned Revisions

| Source | Revision |
| --- | --- |
| `nixpkgs-unstable` (flake & npins) | `9215894a320ddc5c43b6bae70a5aee66b7fe061a` |
| `deploy-rs` | `56ceacc7431bf090cfdb7ac397b95bc0c5d47f9a` |
| [meta-asteroid](https://github.com/AsteroidOS/meta-asteroid) | `b1d57b6cd3c7f1158dde34915db98dce1d994830` |
| [meta-smartwatch](https://github.com/AsteroidOS/meta-smartwatch) | `e599ef3aadd06d9b4faeea71182fbff5c8598dcf` |
| Launcher (with rotation and [Find Phone PR #315](https://github.com/AsteroidOS/asteroid-launcher/pull/315)) | `09d275c8889baf72556e98822cd8074d15dc029b` |
| Settings (with wrist rotation and [Find Phone PR #155](https://github.com/AsteroidOS/asteroid-settings/pull/155)) | `97d80bf14793f7d0565ec03cc0e7831beae81565` |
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
