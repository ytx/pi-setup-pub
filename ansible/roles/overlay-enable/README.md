# overlay-enable

[日本語](README.ja.md)

Prepares the device to run on a read-only root with the overlay filesystem,
turns the overlay on and reboots. Put it **last**, in `post_tasks`, after
[overlay-disable](../overlay-disable/README.md) at the start:

```yaml
  post_tasks:
    - name: Enable the overlay filesystem
      ansible.builtin.include_role:
        name: overlay-enable
```

What it does:

- Swap off. On Debian 13 and newer (`rpi-swap`) a drop-in,
  `/etc/rpi/swap.conf.d/90-overlay.conf`, says `Mechanism=none`; the
  generated units themselves are left alone (and unmasked, if an earlier
  version of this role masked them), and `/var/swap` from the first boot's
  default `zram+file` is removed. With `overlay_keep_zram: true` the
  drop-in says `Mechanism=zram` instead: a compressed swap device in RAM,
  which writes nothing to the card (never `zram+file`, which writes idle
  pages back to a file). Older releases: dphys-swapfile is stopped and the
  zram units of systemd-zram-generator are masked, because the generator
  creates them again at every boot.
- Loads the `overlay` module in the initramfs. On some Pi kernels the
  overlayroot hook cannot load it by itself and the device boots without the
  overlay.
- Keeps `/etc/overlayroot.conf` at `overlayroot=""`, so that the kernel
  command line alone - what `raspi-config` changes - decides (see
  [overlay-disable](../overlay-disable/README.md) for what happens otherwise).
- Rate-limits rsyslog, so that logs do not fill the RAM.
- Lets `systemd-remount-fs.service` run only when `/` is read-only. On the
  overlay the kernel refuses to remount `/`, the unit fails, and NetworkManager
  is not started (no network). Masking it instead would break boots without
  the overlay.
- Turns the overlay on (`raspi-config nonint do_overlayfs 0`) and keeps
  `/boot/firmware` writable, for [config-persistence](../config-persistence/README.md).
- Reboots.

## Variables

| Variable | Default | |
|---|---|---|
| `overlay_enabled` | `true` | `false` skips all of the above and only reboots: for a development board you keep changing |
| `overlay_keep_zram` | `false` | Debian 13 and newer: keep a zram swap device on the overlay instead of no swap at all. Useful on a board short of RAM |
| `overlay_zram_ratio` | `0.5` | Size of that device as a fraction of RAM (`RamMultiplier` in rpi-swap) |

## Tested on

Raspberry Pi OS based on Debian 13 (trixie); Pi Zero W, 3B, 4B and 5.
