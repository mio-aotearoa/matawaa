# Source & Build Status

## Pinned Revisions

| Source | Revision |
| --- | --- |
| `nixpkgs-unstable` (flake & npins) | `478c8314389ef60a6286b825d8ab363ab62f73bd` |
| [meta-asteroid](https://github.com/AsteroidOS/meta-asteroid) | `9b927254ab232be1a1b1198a563cf22346f7f414` |
| [meta-asteroid-community](https://github.com/AsteroidOS/meta-asteroid-community) | `5f4ed05c61ced9e48cec1e1c3aacf13607338dea` |
| [meta-smartwatch](https://github.com/AsteroidOS/meta-smartwatch) | `20527f32b89271eaf3a99ad98b2cd6d9ed3c5cb0` |
| Launcher (with PR 314/299 rotation patches) | `30c4f3b0661464d485159ffe2757a7604ce1b488` |
| Settings (with wrist rotation patch) | `04c6841b45bdd0778a60f89c2932e925cf31265b` |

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
