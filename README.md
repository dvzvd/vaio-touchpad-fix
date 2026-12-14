# VAIO / AMD FCH touchpad fix for Linux

Re-enables the I2C-HID touchpad on AMD laptops whose BIOS disables the AMD FCH
I2C controllers at the ACPI level. Developed and verified on a **VAIO
VJFE69F11X-B0321H** (AMD APU) running Ubuntu 26.04, kernel 7.0.

The touchpad typically dies "overnight" — after a BIOS or firmware update — and
no driver, module reload, or `libinput` reinstall brings it back, because the
hardware is switched off *below* the driver layer.

## Symptoms

- Touchpad completely dead; external USB mouse works fine.
- `xinput list` / `/proc/bus/input/devices` show no touchpad.
- `dmesg` shows no `i2c_designware` / `i2c_hid` activity for the touchpad.

## Confirm you have *this* problem

```sh
for i in 00 01 02 03 04 05; do
  echo "AMDI0010:$i = $(cat /sys/bus/acpi/devices/AMDI0010:$i/status 2>/dev/null)"
done
```

If every controller reports `status = 0`, the BIOS has disabled all AMD FCH I2C
controllers via ACPI — this fix applies. (`15` means enabled.)

## Install

```sh
git clone https://github.com/dsvi-b/vaio-touchpad-fix
cd vaio-touchpad-fix
sudo ./install.sh
sudo reboot
```

The installer detects the host instead of assuming Ubuntu. It supports:

| Family | Package manager | Persistent kernel arguments |
|---|---|---|
| Debian / Ubuntu | `apt-get` | `update-grub` |
| Fedora / RHEL family | `dnf` | `grubby` |
| openSUSE | `zypper` | GRUB tooling |
| Arch family | `pacman` | GRUB or `kernel-install` |
| Void | `xbps-install` | GRUB or `kernel-install` |
| Alpine | `apk` | GRUB or `kernel-install` |
| Gentoo | `emerge` | GRUB or `kernel-install` |

On an unlisted distribution, install DKMS, a C compiler, `make`, and the
headers matching the running kernel, then use `sudo ./install.sh
--no-install-deps`. The installer refuses to proceed if it cannot identify a
safe persistent kernel-argument mechanism. Inspect the exact plan first with:

```sh
./install.sh --dry-run
```

Immutable/image-based systems need their own kernel-module packaging workflow.
The installer recognizes `rpm-ostree kargs`, but it deliberately stops if the
DKMS toolchain is not already available in the deployment. Secure Boot also
requires the locally built module to be signed with an enrolled key.
The installer aborts before changing the system when it detects Secure Boot or
an active, different `acpi_osi` value; those cases require an explicit review.

After reboot:

```sh
grep -i touchpad /proc/bus/input/devices   # should list the touchpad
```

## Secure Boot recovery on Fedora (verified)

Verified on 2026-12-14 with the VAIO VJFE69F11X-B0321H, board VJFE69B,
AMD Ryzen 7 5825U, AMI BIOS V1.24.X (2025-06-19), Fedora 45 KDE,
and stock Fedora kernel `7.3.8-300.fc45.x86_64`.

An existing DKMS installation of `amd-i2c-enable/1.0` stopped loading
after Secure Boot was enabled. The module was already signed by the local
DKMS key, but the certificate was not enrolled. The error was:

```text
modprobe: ERROR: could not insert 'amd_i2c_enable': Key was rejected by service
Loading of module with unavailable key is rejected
```

This is a recovery procedure for an **already installed and signed module**,
not a fresh-install procedure. The current installer still intentionally
refuses to run with Secure Boot enabled.

### 1. Diagnose and verify the signing certificate

```sh
uname -r
mokutil --sb-state
dkms status
modinfo -F signer amd_i2c_enable
modinfo -F sig_key amd_i2c_enable
sudo openssl x509 -inform DER -in /var/lib/dkms/mok.pub -noout -subject -serial
sudo mokutil --test-key /var/lib/dkms/mok.pub
```

On the tested Fedora installation, the local DKMS public certificate was
`/var/lib/dkms/mok.pub`. Other installations may use different paths.
Confirm that the certificate corresponds to the module's signing key.
If the module is missing, unsigned, or signed by another key, this procedure
alone is not sufficient.

### 2. Enroll the trusted local DKMS certificate

Only proceed if you trust the module source and the local signing key.
Enrolling a MOK establishes trust in that key, not exclusively in this module.

```sh
sudo mokutil --import /var/lib/dkms/mok.pub
sudo reboot
```

Choose a temporary password when prompted. During boot, press a key before
the MOK Manager countdown expires, then select **Enroll MOK → Continue → Yes**,
enter the temporary password, and select **Reboot**. Do not disable Secure Boot.

If you miss the countdown, check `sudo mokutil --list-new` before rebooting
again. Repeat the import only if the request is no longer pending and the
key is not enrolled.

### 3. Verify the result

```sh
mokutil --sb-state
uname -r
sudo mokutil --test-key /var/lib/dkms/mok.pub
sudo modprobe -v amd_i2c_enable
lsmod | grep amd_i2c
cat /sys/kernel/security/lockdown
grep -i touchpad /proc/bus/input/devices
```

Physically test cursor movement. The following were confirmed on the tested
machine:

- Secure Boot: `enabled`.
- Kernel: `7.3.8-300.fc45.x86_64` (stock Fedora).
- DKMS certificate: `is already enrolled`.
- `amd_i2c_enable`: loaded.
- Kernel lockdown: `none [integrity] confidentiality`.
- Touchpad cursor movement: working.

The existing kernel command line also contained
`acpi_osi="Windows 2015"`, as required by this workaround.

Suspend/resume, future kernel updates, fresh installation with Secure Boot
enabled, and Windows game/anti-cheat compatibility were not validated by
this test. Do not assume compatibility on other hardware or BIOS versions.

### Maintenance and recovery

DKMS is intended to rebuild the module on kernel updates; verify the build
and signature if the touchpad stops working. A fresh OS installation may
generate a new signing key that must be enrolled separately. Keep a copy
of the module source and this documentation; never commit the private DKMS
signing key (such as `/var/lib/dkms/mok.key`) or enrollment passwords.

This remains a workaround for a firmware issue, not a permanent firmware
or upstream kernel fix. See [Fedora Bugzilla #2597506](https://bugzilla.redhat.com/show_bug.cgi?id=2597506).
An upstream RFC titled `[RFC PATCH] ACPI: x86: Override I2CD status on VAIO VJFE69F11X-B0321H`
was sent on 2026-12-12; archival and acceptance are not confirmed.

## Uninstall

```sh
sudo ./uninstall.sh
sudo reboot
```

## Root cause

The BIOS DSDT (ACPI firmware table) gates the AMD FCH I2C controllers behind two
checks in their `_STA` (status) method:

1. **Hardware enable bits `IC0E`–`IC5E`** in an FCH register. That register
   lives in firmware-reserved RAM at `FRTB + 4`, where `FRTB` is a 32-bit
   pointer read from the Embedded Controller (EC offset `0x08`, via I/O ports
   `0x72`/`0x73`). A buggy BIOS leaves these bits at `0` → every controller's
   `_STA` returns `0` → no I2C bus → no touchpad.
2. The touchpad device's own `_STA` also checks **`TPOS >= 0x60`**. `TPOS` is
   set by the BIOS from `_OSI("Windows ...")`. Linux does not claim a Windows
   OSI string by default, so `TPOS` stays `0` and the touchpad stays gated even
   if its controller is enabled.

Patching the DSDT directly does not work here:

- **initramfs DSDT override** — the kernel refuses it; the Embedded Controller
  has already initialised against the BIOS DSDT.
- **GRUB `acpi` table replace** — on UEFI the kernel takes ACPI tables from the
  EFI System Table, which GRUB's legacy RSDP patch does not touch.

So instead of patching the *table*, this fix patches the hardware register the
table *reads*.

## How the fix works

Two parts, both applied by `install.sh`:

1. **`acpi_osi="Windows 2015"`** kernel parameter (added to
   `/etc/default/grub`) → Linux now answers `_OSI("Windows 2015")` → the BIOS
   sets `TPOS = 0x70` → opens gate #2.

2. **`amd_i2c_enable` kernel module** → reads `FRTB` from the EC, sets bits
   `IC0E`–`IC5E` in the FCH register → opens gate #1 → then calls
   `acpi_bus_scan()` so the kernel enumerates the now-present controllers and
   their child HID devices. A `syscore` resume hook re-applies the bits after
   suspend/hibernate.

The module is packaged with **DKMS**, so it rebuilds automatically on kernel
updates, and `/etc/modules-load.d/` loads it on every boot.

## Caveats

- **The FCH register resets to 0 on every cold boot** (the BIOS rewrites that
  RAM). That is why the module must run at every boot — this is expected.
- **A BIOS update can break it again** by changing the `FRTB` layout. If the
  touchpad dies after a BIOS update, dump the current DSDT
  (`sudo cp /sys/firmware/acpi/tables/DSDT dsdt.aml && iasl -d dsdt.aml`) and
  re-check the `_STA` methods and the `FRTP`/`FRTB` field offsets.
- **Secure Boot**: DKMS modules may be signed with a local key. With Secure
  Boot enabled, the signing certificate must be trusted by the kernel.
  Recovery of an existing signed installation was verified on Fedora 45;
  see [Secure Boot recovery on Fedora (verified)](#secure-boot-recovery-on-fedora-verified).
  Fresh installation under Secure Boot remains unverified.
- Enabling all six controllers can log harmless `i2c_designware ... controller
  timed out` / `Unknown Synopsys component type` lines for controllers that
  have no device — cosmetic only.

## Adapting to a different model

This was reverse-engineered from one specific VAIO. On another AMD laptop the
EC offset of `FRTB`, the register bit layout, or the `_OSI` string the BIOS
expects may differ. Decompile your own DSDT and check:

- the `_STA` method of the `AMDI0010` devices — what bits it tests;
- the `OperationRegion`/`Field` that defines `FRTB` and `IC0E`–`IC5E`;
- which `_OSI("Windows ...")` string sets `TPOS >= 0x60`.

Then adjust `FRTB_OFF`, `ICxE_MASK` in `amd_i2c_enable.c` and the `acpi_osi`
value in `install.sh` accordingly.

## License

GPL-2.0-only. The kernel module is `MODULE_LICENSE("GPL")`.
