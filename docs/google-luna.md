# Google Pixel Watch 3 (45 mm LTE)

The `google-luna` target uses an arm64 Google 5.15.148 kernel with an armv7 userspace. It packages the kernel and vendor modules from the sources pinned in the Pixel Watch 3 Wi-Fi port. The target is for boot bring-up. Display and sensors through the Wear OS vendor container, Wi-Fi, Bluetooth and LTE still need Luna-specific integration and hardware testing. [AsteroidOS PR #378](https://github.com/AsteroidOS/meta-smartwatch/pull/378)

Build the kernel and its vendor modules with:

```sh
nix build .#nixosConfigurations.google-luna.config.mobile.boot.stage-1.kernel.package
```

The Android header-v4 images need a base DTB from the stock Luna `vendor_kernel_boot.img`. The build fetches the official Pixel Watch 3 (LTE) factory image and unpacks that DTB automatically. The assembly checks the vendor modules against the kernel's module-layout CRC and produces `boot.img`, `vendor_kernel_boot.img`, `init_boot.img` and `userdata.img`. It uses the stock DTBO from the device. The initial module list comes from the Wi-Fi port and can be overridden with `mobile.hardware.pixelWatch3.earlyModules`.

```sh
nix build .#nixosConfigurations.google-luna.config.mobile.outputs.android.android-fastboot-images
```

To replace the default DTB, override `mobile.hardware.pixelWatch3.vendorDtb` with `builtins.path` from a local file.
