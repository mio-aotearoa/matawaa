# Fossil Hoki Boot Log Audit & Fix Tracker (2026-11-28)

Captured from `root@192.168.8.187` (`fossil-hoki`, Linux `4.14.216`) across `boot 0` (34,789 lines), `boot -1` (57,884 lines), `dmesg`, and `/home/ceres/launcher.log`.

## Summary & Fix Status

- [x] **1. `firewall.service` fails on boot (`nf_tables` backend unsupported on Linux 4.14)**
- [x] **2. Root filesystem `/`, `/var`, `/var/lib`, `/nix` owned by `ceres` (`uid=1000`) instead of `root:root`**
- [x] **3. Hoki audio modules fail to load (`vermagic` mismatch `4.14.206` vs `4.14.216`, stale `/sbin/modprobe` & `/lib/modules`, bogus `vendor.audio-hal-2-0`)**
- [x] **4. Kernel `module_alloc` / `vmalloc` 3 MB allocation stacktraces during boot (udev coldplug race)**
- [x] **5. `/home/ceres/launcher.log` unbounded growth (`qt.qpa.wayland.backingstore` frame spam)**
- [x] **6. Invalid / duplicate systemd & journald configuration keys (`dsme.service`, `asteroid-seconddisplay-sync-time.timer`, `journald.conf`)**
- [x] **7. `systemd257` on Linux 4.14 unit sandboxing errors (`bpf-firewall` `E2BIG`, `hidepid=invisible`, `dbus` `systemd-timesync` user)**
- [x] **8. `invoker` booster failure (`mapplauncherd-qt` `booster-qt6.service` not registered in user systemd)**
- [x] **9. `sensorfwd` `proximityadaptor` startup errors on Hoki (no proximity HAL sensor)**
- [x] **10. `bluebinder.service` first-start race with `android.hardware.bluetooth@1.0-service-qti`**
- [x] **11. `sensorlogd` midnight `failed to open file` warning & 60s MCE `cpu-keepalive` chatter**
- [x] **12. Clock / NTP fallback after low-battery shutdown & `qrtr-ns` `del_client` warning**
- [ ] **Verify cold-boot time recovery and off-charger battery life**
- [x] **13. Post-Gen-50 Regression: `/dev/block/bootdevice/by-name -> /dev/disk/by-partlabel` + `ln_force` `ELOOP` self-symlinks causing Modem/ADSP/WCNSS/BG-wear SSR storm (45% battery drain, dead Wi-Fi & Bluetooth)**
- [x] **14. Post-Gen-50 / Gen-49 Regression: Orphan `/run/psplash_fifo` blocking `asteroid-launcher.service` `ExecStartPost` and rebooting the UI every 180s**

---

## Detailed Findings & Root Causes

### 1. `firewall.service` fails on boot (`status=4/NOPERMISSION`) — and blocks `usb-moded` DHCP when enabled
- **Log signature**:
  ```
  firewall-start[568]: iptables v1.8.13 (nf_tables): RULE_APPEND failed (No such file or directory): rule in chain nixos-fw-accept
  systemd[1]: firewall.service: Main process exited, code=exited, status=4/NOPERMISSION
  ```
- **Root cause**: Pinned `nixpkgs-unstable` defaults `pkgs.iptables` to `xtables-nft-multi` (`nf_tables`), while Hoki's `4.14.216` kernel only builds legacy `ip_tables` / `xtables`. Simply switching `firewall.service` to `iptables-legacy` while leaving `networking.firewall.enable = true` (because `debugNetwork` is `false` on Hoki) activates `nixos-fw` and drops inbound DHCP (`UDP 67`) and developer traffic on `usb-moded`'s dynamic `usb0` gadget (`usb0 {RX} 277 packets / {TX} 15 packets`), breaking USB-net! Upstream AsteroidOS runs no host `iptables` firewall.
- **Fix**: Set `networking.firewall.enable = lib.mkDefault false;` in `devices/families/asteroidos.nix`, while also setting `networking.nftables.enable = lib.mkDefault false;`, `networking.firewall.package = lib.mkDefault pkgs.iptables-legacy;`, and `networking.firewall.trustedInterfaces = [ "usb0" "rndis0" ];` in case a user explicitly enables the firewall.

### 2. Root filesystem `/`, `/var`, `/var/lib`, `/nix` owned by `ceres` (`uid=1000`)
- **Log signature**: ~55 `systemd-tmpfiles` errors per boot:
  ```
  systemd-tmpfiles[503]: Detected unsafe path transition / (owned by ceres) → /dev (owned by root) during canonicalization of dev/fb0.
  systemd-tmpfiles[594]: Detected unsafe path transition / (owned by ceres) → /sbin (owned by root) during canonicalization of sbin.
  systemd-tmpfiles[594]: Detected unsafe path transition /var (owned by ceres) → /var/log (owned by root) during canonicalization of var/log/journal.
  ```
- **Root cause**: `overlay/image-builder/filesystem-image/filesystem/btrfs.nix` invokes `mkfs.btrfs -r .` directly as the build user. Unlike Android's `make_ext4fs` (which hardcodes `0:0`), `mkfs.btrfs -r .` preserves the Nix build sandbox user's UID (`1000`), which maps to `ceres` on the watch. Consequently `systemd-tmpfiles` refuses to apply permissions or update symlinks (`L+ /sbin/modprobe`, `L+ /lib/modules`, `/dev/fb0`, `/dev/input/event*`, `/var/lib/*`, Notifications DB).
- **Fix**:
  1. Run `mkfs.btrfs` under `unshare -r` in `btrfs.nix` so new images record build-user files as owned by root.
  2. Add a non-recursive `chown 0:0` healing snippet in `system.activationScripts` in `devices/families/asteroidos.nix` for top-level system directories (`/`, `/nix`, `/nix/var`, `/var`, `/var/lib`, `/var/log`, `/sbin`, `/data`, `/mnt`, `/home`) so OTA-upgraded watches heal automatically before `systemd` and `systemd-tmpfiles` run.

### 3. Hoki audio stack fails to register sound card (`snd_soc_register_card failed (-517)`)
- **Log signature** (80x in `boot 0`, 1,038x in `boot -1`):
  ```
  msm8952-asoc-wcd c051000.sound: ASoC: CODEC DAI msm-stub-rx not registered
  msm8952-asoc-wcd c051000.sound: snd_soc_register_card failed (-517)
  init: Command 'start vendor.audio-hal-2-0' action=init (/init.rc:57) took 0ms and failed: service vendor.audio-hal-2-0 not found
  systemd[1]: dev-snd-controlC0.device: Job dev-snd-controlC0.device/start failed with result 'timeout'.
  ngfd[2004]: WARNING: gst: error: Could not open audio device for playback.
  ```
- **Root cause**:
  1. `devices/fossil-hoki/audio-modules.nix` did not run `${kernel.postPatch}` during `configurePhase` (unlike `wlan.nix`), leaving `SUBLEVEL = 206` in `kernel-src/Makefile` and stamping `vermagic: 4.14.206` onto all 19 `audio_*.ko` modules on a `4.14.216` kernel.
  2. `android-init.service` runs with `DefaultDependencies = false` before `systemd-tmpfiles-setup.service`, and `systemd-tmpfiles` also failed to update `/sbin/modprobe` and `/lib/modules` (Issue #2), so `init.rc`'s `exec -- /sbin/modprobe -a ... audio_stub ...` could fail after garbage collection of old `kmod` store paths.
  3. `devices/fossil-hoki/android-init.nix` injected `start vendor.audio-hal-2-0` into `init.rc`, which does not exist in Hoki's `init.rc` / `hal-droid` tree (AsteroidOS uses ALSA directly on Hoki).
- **Fix**: Run `${kernel.postPatch}` (and version assertion matching `wlan.nix`) in `audio-modules.nix`, ensure `/sbin/modprobe` and `/lib/modules` symlinks are refreshed in `android-init-pre` before `init` starts, and remove the nonexistent `start vendor.audio-hal-2-0` line from `android-init.nix`.

### 4. Kernel `module_alloc` / `vmalloc` allocation failures (`3.0 MB`) at boot
- **Log signature** (10 stacktraces during coldplug):
  ```
  vmap allocation for size 3018752 failed: use vmalloc=<size> to increase size
  (udev-worker): vmalloc: allocation failure: 3014656 bytes, mode:0x14000c0(GFP_KERNEL)
  (__vmalloc_node_range) from (module_alloc+0x3c/0x50)
  ```
- **Root cause**: On 32-bit ARM (`ARCH=arm`), `module_alloc` is confined to the **14 MB** `MODULES_VADDR..MODULES_END` region (`0xbf000000 - 0xbfe00000`) unless `CONFIG_ARM_MODULE_PLTS=y` is enabled (which lets `module_alloc` fall back into the 296 MB `vmalloc` region). With `wlan.ko` at 3.0 MB (`SHF_ALLOC`) and `audio_platform.ko` at 2.6 MB (`SHF_ALLOC`), parallel `udev-worker` module loads exhaust the 14 MB window simultaneously.
- **Mitigation**: Strip debug symbols from the out-of-tree modules to reduce their store footprint. Blacklist the WLAN and audio modules for udev coldplug so the firmware service and Android init can load them explicitly.

### 5. `/home/ceres/launcher.log` unbounded growth (`1.59 MB`)
- **Log signature**: Continuous `qt.qpa.wayland.backingstore: requestUpdate / deliverUpdateRequest / handleUpdate` (3 lines per client frame) + `hwc: ambient update in power mode 2`.
- **Root cause**: `devices/fossil-hoki/default.nix` sets `stage2-save-logs.enable = true`, activating `debugBuild` in `examples/asteroid/asteroid-desktop.nix`, which sets `QT_LOGGING_RULES = "...;qt.qpa.*=true;qt.waylandcompositor.*=true;..."`, `QPA_HWC_DEBUG = "1"`, and redirects launcher stdout/stderr to `/home/ceres/launcher.log`. Wayland client apps inherit `QT_LOGGING_RULES` and stderr.
- **Fix**: Suppress noisy per-frame categories (`qt.qpa.wayland.backingstore=false;qt.qpa.wayland.input=false`) in `QT_LOGGING_RULES` and gate `QPA_HWC_DEBUG` and the Hybris tracing variables behind `stage1-pause-debug` rather than everyday `stage2-save-logs`.

### 6. Invalid / duplicate systemd & journald keys
- **Log signatures**:
  - `/etc/systemd/system/dsme.service:19: Unknown key 'StartLimitIntervalSec' in section [Service], ignoring.`
  - `.../asteroid-seconddisplay-sync-time.timer.d/overrides.conf:8: Multiple units to trigger specified, ignoring: asteroid-seconddisplay-sync-time.service`
  - `systemd-journald[499]: /etc/systemd/journald.conf:2: Failed to parse Audit=keep, ignoring: Invalid argument`
- **Fix**:
  - Move `StartLimitIntervalSec`, `StartLimitBurst`, and `StartLimitAction` from `serviceConfig` to `unitConfig` on `systemd.services.dsme` in `asteroid-desktop.nix`.
  - Drop redundant `Unit = "asteroid-seconddisplay-sync-time.service"` from `systemd.user.timers.asteroid-seconddisplay-sync-time.timerConfig` in `devices/fossil-hoki/timepiece.nix`.
  - Override `services.journald.settings.Journal.Audit = false` when `kernelMode == "legacy-systemd257"` in `devices/families/asteroidos.nix` (and set `+C` NOCOW tmpfiles rule `h /var/log/journal - - - - +C` on btrfs to address journald's btrfs CoW slowdown warning).

### 7. `systemd257` on Linux 4.14 sandboxing & D-Bus errors
- **Log signatures**:
  - `systemd[1]: <unit>.service: bpf-firewall: Attaching egress BPF program to cgroup ... failed: Argument list too long` (on `systemd-journald`, `systemd-oomd`, `systemd-udevd`, `systemd-logind`, `wpa_supplicant`, `systemd-hostnamed`, `systemd-timedated`)
  - `kernel: proc: unrecognized mount option "hidepid=invisible" or missing value`
  - `dbus-daemon[683]: Unknown username "systemd-timesync" in message bus configuration file`
- **Root cause**: Upstream NixOS units explicitly set `IPAddressDeny=any` (triggering cgroup BPF firewall `E2BIG` on 4.14) and `ProtectProc=invisible` (`hidepid=invisible` requires Linux >= 5.8; 4.14 only accepts `hidepid=2` or `default`). Meanwhile `systemd257` installs `org.freedesktop.timesync1.conf` into D-Bus even when `services.timesyncd.enable = false`.
- **Fix**: On legacy kernels (`kernelMode != "modern"`), clear `IPAddressDeny` / `IPAddressAllow` and relax `ProtectProc = "default"` on those upstream system services via drop-ins in `devices/families/asteroidos.nix`, and strip `org.freedesktop.timesync1.conf` from `systemd257` when `timesyncd` is unused (or declare `users.users.systemd-timesync` / suppress the unused D-Bus file).

### 8. `invoker` booster failure (`booster-qt6.service` missing from user session)
- **Log signature**:
  ```
  invoker[5160]: warning: Connection with launcher process is broken.
  invoker[5160]: warning: Also fallback boosters failed, launch without boosting.
  invoker[5160]: error: Start application .../lib/asteroid-settings.so as a binary executable without launcher...
  ```
- **Root cause**: `pkgs.asteroid.mapplauncherd-qt` builds `qtbooster` and `lib/systemd/user/booster-qt6.service`, and `0003-invoker-fallback-dlopen-so.patch` rescues the `.so` launch after `invoker` logs the error above — but `mapplauncherd-qt` was never added to `systemd.packages` / enabled in `asteroid-desktop.nix`, so `booster-qt6.service` never ran!
- **Fix**: Install `mapplauncherd-booster-asteroid` and start its `booster-asteroid-qt6.service` after the launcher in the user session.

### 9. `sensorfwd` `proximityadaptor` errors on Hoki
- **Log signature**:
  ```
  sensorfwd[2518]: HYBRIS CTL invalid sensor type: 8
  sensorfwd[2518]: SensorManagerError: "adaptor 'proximityadaptor' can not be started"
  sensorfwd[2518]: "proximitysensor instantiation failed"
  ```
- **Root cause**: Fossil Gen 6 has no hardware proximity sensor, yet `/etc/sensorfw/primaryuse.conf` unconditionally maps `proximityadaptor = hybrisproximityadaptor`.
- **Fix**: Filter `proximityadaptor` out of `/etc/sensorfw/primaryuse.conf` on `fossil-hoki` in `asteroid-desktop.nix`.

### 10. `bluebinder.service` first-start race at boot
- **Log signature**:
  ```
  bluebinder_wait.sh[2305]: Bluetooth service running
  init: Could not find service hosting interface android.hardware.bluetooth@1.0::IBluetoothHci/default
  bluebinder[2419]: Failed to connect to bluetooth binder service
  systemd[1]: bluebinder.service: Failed with result 'protocol'.
  ```
- **Root cause**: `bluebinder_wait.sh` only checks `getprop init.svc.vendor.bluetooth-1-0` (`running`), returning as soon as `init` forks `android.hardware.bluetooth@1.0-service-qti` — ~1s before the daemon registers `IBluetoothHci/default` with `hwservicemanager`. `bluebinder` crashes with glib assertions and restarts 2s later (`Restart=always` wasn't even set explicitly — upstream unit or NixOS config restarted or `bluetooth` retried!).
- **Mitigation**: Wait two seconds after the vendor service reports that it is running to allow it to register the HCI interface.

### 11. `sensorlogd` midnight `failed to open file` & 60s MCE `cpu-keepalive` chatter
- **Log signature**:
  - `sensorlogd[2547]: "/home/ceres/.asteroid-sensorlogd/stepCounter/2026-11-27.log"` followed by `failed to open file` at `00:14:39` (first interval after midnight).
  - `mce[704]: modules/cpu-keepalive.c: cka_dbus_handle_start_cb(): got keepalive start from ... asteroid-sensorlogd` every 60 seconds during the `22:00–10:00` sleep window.
- **Root cause**:
  - On date rollover, `StepCounterPlugin::triggerRecording()` writes `23:59:59` to yesterday's file (`QDate::currentDate().addDays(-1)`) and resets `m_stepsOffset`, or calls `fileGetPrevRecord` before today's file exists (`common.cpp` logs `failed to open file` when reading a non-existent daily file).
  - During the sleep window (`22:00–10:00`), `SleepMonitorPlugin` uses `BackgroundActivity` (`libkeepalive`) at 60s cadence while `mce` runs with `--verbose` (because `debugBuild = true`). Disabling `--verbose` on `mce` outside explicit `stage1-pause-debug` eliminates 1,200+ MCE debug lines per night.
- **Fix**: Guard `daemon/logger.cpp` against logging `failed to open file` when today's log file simply hasn't been created yet, and only pass `--verbose` to `mce` when `stage1-pause-debug.enable` is true.

### 12. Clock / NTP fallback, `qrtr-ns` `del_client` warning & Hoki reboot hang
- **Clock / NTP**: When `boot -1` powers off from low battery without running `swclock-offset-shutdown`, `boot 0` starts at systemd's epoch (`Mar 14 2026`) and stays un-synced on Wi-Fi unless BLE companion sync occurs. Configure `FallbackTimeservers` in ConnMan (`services.connman.extraConfig`) and periodic `swclock-offset-shutdown` timer snapshots so reboots/brownouts don't jump back 8 months, while keeping `services.timesyncd.enable = false` so BLE `timedated` `SetTime` still works.
- **`qrtr-ns` `del_client propagation failed: No space left on device`**: Triggered when QMI/IPC clients close sockets and `qrtr-ns` attempts `DEL_CLIENT` broadcast to endpoints returning `-ENOSPC` / `-ENODEV` on Qualcomm's downstream 4.14 `af_qrtr` driver; downgrade/suppress benign `-ENOSPC` log spam in `overlay/qrtr/qrtr.nix`.
- **Hoki reboot hang ([TODO.md](../TODO.md#15-fossil-hoki-reboot-hang-kernel-recursive-fault))**: A kernel fault can stall shutdown during sysfs and cgroup teardown. The deployment script continues to use the normal systemd reboot path.

### 13. `/dev/block/bootdevice/by-name -> /dev/disk/by-partlabel` + `ln_force` `ELOOP` SSR Storm (Battery, Wi-Fi, Bluetooth, Crown, Sidekick)
- **Log signature** (on both Gen 50 and Gen 49 once `/` and `/var` ownership was healed so `systemd-tmpfiles-setup.service` ran to completion):
  ```
  rmt_storage:ERR:parse_gpt_partition: Failed to open partition /dev/block/bootdevice/by-name/modemst1 err 40 (Too many symbolic links encountered)
  modem subsystem failure reason: dog.c:1522:Watchdog detects stalled initialization.
  adsp subsystem failure reason: err_qdi.c:444:PID 1 : SNS_RC_SUCCESS == r .
  wcnss subsystem failure reason: dog.c:1569:Watchdog startup timeout.
  wlan-firmware-hoki: modprobe: ERROR: could not insert 'wlan': No such device
  bluebinder_wait.sh: Waiting for bluetooth service (17,693 lines)
  ```
- **Root cause**: Previously `systemd-tmpfiles-setup.service` aborted early on `/var` ownership before reaching `"L+ /dev/block/bootdevice/by-name - - - - /dev/disk/by-partlabel"` in `devices/fossil-hoki/default.nix` (and `oppo-beluga/default.nix`). Once rootfs ownership was healed, `systemd-tmpfiles` replaced `/dev/block/bootdevice/by-name` with a symlink to `/dev/disk/by-partlabel`. Then `android-init-pre` looped over `/dev/disk/by-partlabel/*` and called `ln_force "$p" /dev/block/bootdevice/by-name/"$name"`, following the directory symlink and overwriting `/dev/disk/by-partlabel/<part>` with a self-referential `ELOOP` symlink (`/dev/disk/by-partlabel/modem -> /dev/disk/by-partlabel/modem`). That prevented `/persist` and firmware mounts, caused `rmt_storage` to fail every 5s, and put Modem, ADSP (`adsprpcd` SIGSEGV), BG-wear (crown + Sidekick), WCNSS (`wlan.ko` `-ENODEV`), and Bluetooth into a continuous 8-second SSR loop draining 45% battery in 6 hours. Additionally, `C+` rules in `asteroid-desktop.nix` overwrote `/var/lib/connman/settings` and user notifications on every boot once `systemd-tmpfiles` succeeded.
- **Fix**: Replace the `L+ .../by-name -> /dev/disk/by-partlabel` tmpfiles symlinks with real `d .../by-name` directories on Hoki and Beluga, harden `android-init-pre` to strip any stale directory symlink and link resolved `readlink -f` block nodes (`[ -b "$real_dev" ]`), order `android-init.service` after `persist.mount` / `vendor-firmware_mnt.mount` / `vendor-bt_firmware.mount`, and change `C+` to `C` on `/var/lib/connman/settings`, `/var/lib/dsme/alarm_queue_status`, and `notifications.db*`.

### 14. Orphan `/run/psplash_fifo` Blocking `asteroid-launcher.service` `ExecStartPost` and Rebooting the UI Every 180s
- **Log signature**:
  ```
  asteroid-launcher.service: start-post operation timed out. Terminating.
  asteroid-launcher.service: Failed with result 'timeout'.
  Control PID: bash -c "(echo QUIT > /run/psplash_fifo) 2>/dev/null || true"
  ```
- **Root cause**: `devices/fossil-hoki/default.nix` and `oppo-beluga/default.nix` declared `"p+ /run/psplash_fifo 0666 root root -"` in `systemd.tmpfiles.rules`, and `asteroid-bootsplash` also left `/run/psplash_fifo` behind after exiting at 120s. Opening a FIFO with `O_WRONLY` (`> /run/psplash_fifo`) when no reader has it open blocks indefinitely in the kernel, causing `asteroid-launcher.service` to hang in `activating (start-post)` and get killed/restarted by systemd every `TimeoutStartSec` (`180s`) — including right when tapping Enable Wi-Fi on Gen 49.
- **Fix**: Remove `"p+ /run/psplash_fifo ..."` from device tmpfiles rules, `unlink("/run/psplash_fifo")` on exit in `asteroid-bootsplash.c`, and change `asteroid-launcher.service`'s `ExecStartPost` to write with `dd of=/run/psplash_fifo status=none oflag=nonblock` (`O_WRONLY | O_NONBLOCK`) so it returns immediately even if no reader is attached.

## Generation 51 verification

The watch booted the new system profile. Deployment skipped flashing the boot
partition because activation could not find the active boot block device. The
USB SSH connection returned after reboot, ConnMan disconnected and reconnected
Wi-Fi while the launcher PID stayed unchanged, and the second-display timer
successfully ran its initial time sync. The watch clock matched the host on
follow-up, while automatic NTP convergence and long-term battery life still
need verification.

## Clock and shutdown follow-up

On generation 51, ConnMan had fallback servers configured but reported
`TimeUpdates=manual` through its clock API. Setting that property to `auto`
made ConnMan report `TimeserverSynced=true` on the active Wi-Fi connection.
New installations now seed automatic time updates. Existing settings are
preserved, and this watch's clock mode was changed through ConnMan's API.

The old shutdown offset service conflicted with the same target that wanted
it. The new unit runs before shutdown and filesystem unmount, with a bounded
run time and the same date guard as the periodic save.

The generation 50 shutdown journal reached systemd's final reboot phase. The
older recursive kernel fault in TODO item 1.5 did not appear in that journal.
The watch was docked during the follow-up, when the configured Hoki policy
intentionally inhibits autosuspend. Off-charger battery life still needs an
undocked observation.

Generation 52 booted with the same boot image as generation 51 and was
confirmed over Wi-Fi at `192.168.8.188`. The boot offset service exited
successfully. The new shutdown unit also exited successfully when started
manually and updated the offset file. Its execution during an actual shutdown
still needs verification.

ConnMan came up in manual mode after the restart. Setting it to automatic
again produced a logged NTP adjustment and `TimeserverSynced=true`. The
on-disk `TimeUpdates=auto` setting was flushed to storage. Persistence on a
subsequent boot remains unverified. The last shutdown journal reached
systemd's final reboot phase and contained no recursive fault.

## Generation 52 current boot findings (2026-11-29)

Collected over Wi-Fi at about 21:52 AEDT after two hours of uptime. Wi-Fi
and Bluetooth services were active with zero restarts. ConnMan reported
`TimeserverSynced=true`, and systemd listed no failed system units.

- [ ] **Suspend and battery.** `suspend_stats` recorded 88 successful
  suspends and nine failures, including three freeze failures and six
  device suspend failures. The journal names WCNSS Wi-Fi three times
  (error `-1`) and `alarmtimer` three times (error `-16`). Several
  deep-suspend cycles ended in wakes roughly one minute apart. Capture
  wake sources and battery discharge during an undocked idle interval
  to determine the impact.
- [ ] **Audio DSP errors.** ALSA registered `sdm429w-snd-card` after
  initial deferred probes. The journal recorded 26 `ADSP_EFAILED`
  responses to Q6ASM opcode `0x10bcd`, including after boot. Test
  speaker playback and notification sounds to identify any affected
  audio path.
- [ ] **Wi-Fi Settings navigation.** QML rejected `depth` and `pop`
  during creation of `WiFiPage` and `WiFiConnectionDialog`. The watch
  remained reachable over Wi-Fi. Verify page navigation and connection
  dialog dismissal in Settings.
- [ ] **Heart-rate samples.** SensorFW repeatedly logged
  `No initial data for heart rate monitor`. The watch was docked
  when inspected. Check whether an on-wrist reading produces samples.

The current boot showed no recurrence of the partition symlink loop,
launcher startup timeout, or kernel module allocation failures. The prior
reboot hang remains open.

## Generation 53 overnight drain and charger Wi-Fi (December 1–2)

The recorder acquired an MCE `BlockSuspend` lock at 00:22:56 on
December 1 and held it until the shutdown at 09:07:24. The journal
contains no deep-suspend entries in that boot. DSME began battery-empty
shutdown at 09:06, restarted repeatedly, and hit its reboot limit.
The watch retained 51 heart-rate records (21 distinct readings), 17
step-counter records, and 53 records in each barometer log during that
boot. Their timestamps were in order. No December 1 sleep result was
saved. The current sleep status file describes the following night's
session, so it cannot establish accelerometer coverage for this boot.

The recorder now leaves the watch free to suspend and measures the
no-sample timeout in awake time. Analysis still accounts for missing
samples. Overnight coverage depends on which samples the Hoki sensor
backend delivers across suspend.

On the subsequent charging boot, Wi-Fi was unblocked at 11:44 on
December 1, but the first logged association attempt came after an
off/on radio transition at 14:14 the next day. The charger policy now
requests one delayed ConnMan scan when Wi-Fi is powered and disconnected.
This gives ConnMan another opportunity to discover and auto-connect to
a saved network without cycling the radio or retrying indefinitely.

## Generation 55 sleep, activity, and battery audit (December 4–5)

Collected over SSH (`ceres@127.0.0.1:2222`, `system-55`, built December 3)
across three journal boots (`-2`: Dec 4 05:58 → Dec 5 02:58; `-1`: Dec 5
02:59 → 03:00; `0`: Dec 5 10:50 → 23:11) plus `~/.asteroid-sensorlogd`,
`/sys/power/suspend_stats`, `/sys/kernel/debug/wakeup_sources`, `mcetool`,
`dconf`, `connmanctl`, and `/proc/interrupts`.

### Sleep monitoring
- `BlockSuspend` is no longer held overnight: at both Dec 4 `22:00:01` and
  Dec 5 `22:00:03`, `asteroid-sensorlogd` held `BlockSuspend` for only 2–3 ms
  and deep suspend continued normally.
- No sleep `.log` file was written after November 26 (`2026-11-21.log` and
  `2026-11-26.log` only). On December 4–5 (boot `-2`), capture started at
  `22:00:01` at 39% battery and the watch hit empty-battery shutdown at
  `02:57:01` before the 22:00–10:00 window ended.
- On December 5 (boot `0`), `sleepMonitor/status.json` proved that Hoki's
  accelerometer HAL does not deliver samples across deep suspend:
  - Off-charger `22:00:03 → 22:21:58` (22 min, 60 s deep-suspend cycles):
    accumulated **23 gaps** and only ~140 s of coverage (~11%).
  - On-charger `22:36:36 → 23:06:36` (30 min awake, suspend inhibited):
    `coveredSeconds` rose from `1010` to `2810` (**+1,800 s, +0 gaps**, 100%
    coverage).
- `sensorlogd` also logged `Could not connect "local.AccelerometerSensor" to
  "dataAvailable" :` at `22:00:03` (non-fatal; samples arrive while awake).

### Activity, sports, and heart-rate monitoring
- No dedicated sports/workout app is installed; activity tracking runs through
  `asteroid-sensorlogd`, `asteroid-health`, and `asteroid-btsyncd`
  (`/summary/today` in `datalayer.json`). `vendor.gnss_service` and `geoclue`
  started cleanly.
- On December 4 (worn off-charger `12:36 → 02:57`), `stepCounter` logged 28
  records climbing `0 → 4,812` steps (`12:42 → 23:59`) and `heartrateMonitor`
  logged 36 readings (`57–122 bpm`, `12:59 → 23:59`, including multi-sample
  bursts in the same second).
- On December 5 (mostly off-wrist/desk), `stepCounter` logged 2 records
  (`0 → 14` steps at `02:21–02:51`) and `heartrateMonitor` logged 5 readings
  (`72–82 bpm`). When off-wrist or at accuracy `2`, `sensorlogd` repeatedly
  logged `hrm sensor accuracy insufficient. waiting.` (including 66–89 bpm
  samples at accuracy `2`) before timing out after 60 s.
- Barometer logging (`barometer-raw` / `barometer-compensated`) recorded
  50–139 entries/day reliably.

### Battery discharge and power findings
- **Boot `-2` (Dec 4–5 full off-charger run):** 100% at `12:36:43` → 2% at
  `02:57:01` (**14h 20m total, avg 6.84%/hr**):
  - Daytime (`12:36 → 21:56`): 100% → 39% (**6.54%/hr**).
  - Overnight during sleep capture (`22:00 → 02:57`): 39% → 2% (**7.47%/hr**,
    higher than daytime despite 2,462 deep-suspend exits).
- **Boot `0` (Dec 5):**
  - Charge `10:51 → 11:46`: 2% → 100% in 55 min (`full` at `12:16`).
  - Off-charger `16:09:48 → 22:19:40`: 100% → 67% in 6h 10m (**5.35%/hr**,
    ~18.7h projected).
  - Recharge `22:21:58 → 22:41:03`: 67% → 98% in 19 min (battery health
    `Good`, 5 cycles; `mce` logs `unknown charger type: USB_FLOAT` on every
    update).
  - `suspend_stats`: 473 successes, 16 failures (`11 failed_freeze`,
    `5 failed_suspend`, last failed `alarmtimer` errno `-16`).
- **Open issues identified:**
  - [x] **DSME empty-battery shutdown broken:** At 2% (`02:57`) and 0%
    (`02:59`), `dsme` invoked hardcoded `/usr/sbin/poweroff` (`No such file or
    directory`; NixOS provides `/run/current-system/sw/bin/poweroff`), looping
    retries until rebooting into boot `-1` and dying at `03:00:32`. Fixed in
    `overlay/asteroidos/dsme/default.nix` by resolving
    `/run/current-system/sw/bin/systemctl` and `${systemd}/bin/systemctl`
    (with widened `command[256]`) plus NixOS `poweroff`/`reboot` fallbacks.
  - [ ] **Sleep capture drops samples during deep suspend:** Hoki's accel HAL
    stops delivering samples in deep suspend (~11% coverage, 23 gaps in 22 min
    vs. 100% awake); hardware FIFO batching (`maxReportLatencyNs`) or another
    suspend-compatible capture strategy is needed.
  - [x] **Always-On Display 60 s wakeups:** `always-on-display=true` / MCE LPM
    triggered 378 `qpnp_rtc_alarm` IRQs / 373 `pm660_rtc` wakeups (1/min
    off-charger), toggling `FB_BLANK_UNBLANK` / `FB_BLANK_VSYNC_SUSPEND` twice
    per wake (`[timerfd]` 186 s `prevent_suspend_time`; `asteroid-launcher`
    5m 29s + `composer@2.1-service` 28 s CPU time). MCE now starts with
    `use_low_power_mode=false` on every device and the launcher keeps LPM in
    sync with the Always-On Display policy: **On charger** (default; LPM only
    while docked), **Always**, or **Off**, selected in Settings → Display.
    Tilt-to-wake has its own policy — **Daytime** (default, `07:00–22:00`),
    **Always**, or **Off** — applied at boot, on clock/timezone changes, and by
    `asteroid-tilt-to-wake-policy.{service,timer}` at the 07:00/22:00
    transitions. MCE emits tilt-to-wake gestures only for real sensor reports;
    meta-asteroid's patch also woke the display on sensor enable/disable/reset
    callbacks (seen at boot as `gesture(5)`), which the policy transitions would
    otherwise trigger. Existing installs keep explicit dconf values (the live
    watch still has `always-on-display=true`) until changed in Settings.
  - [ ] **Disconnected Bluetooth wakelocks:** Even with Bluetooth
    disconnected (`connmanctl`: `Powered = True, Connected = False`; `mcetool`:
    `Bluetooth: disabled`), `bluebinder_rx` (312 active, 100.3 s
    `prevent_suspend_time`) and `hal_bluetooth_lock` (321 active, 104.6 s
    `prevent_suspend_time`) repeatedly block suspend.
  - [ ] **Wi-Fi interrupt & CPU overhead:** `wcnss_wlan` recorded 662,096 IRQs
    and `connmand` (1m 34s) + `VosRXThread`/`VosTXThread` (52s) were the #2
    CPU consumers.
  - [ ] **Timezone / UTC offset mismatch:** `/etc/localtime` pointed to
    `Atlantic/Azores` (`-01`) with UTC 12 hours fast (`23:42 UTC` instead of
    `11:42 UTC`).
  - [x] **User journal rotation:** `SystemMaxUse=64M` with verbose kernel
    suspend/touch chatter rotated `user-1000.journal` out after 16 MB
    (removing all boot `-2` `sensorlogd` / `asteroid-launcher` logs). Raised to
    `SystemMaxUse=128M` with `SystemMaxFileSize=8M` in
    `devices/families/asteroidos.nix`.
  - [ ] **Minor runtime warnings:** `booster-asteroid-qt6` missing
    `/usr/bin/single-instance` (fixed in
    `overlay/asteroidos/mapplauncherd/default.nix`) and `mce`
    `unknown charger type: USB_FLOAT` (fixed in
    `overlay/asteroidos/mce/default.nix`); remaining benign/minor items:
    `000-default-digital.qml:176` `ReferenceError: burnInProtectionManager is
    not defined` (offscreen preview renderer) and `ngfd`
    `sink 'gst' failed request 'battery_low'`.
