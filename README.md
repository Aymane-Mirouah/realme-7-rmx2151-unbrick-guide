# Realme 7 (RMX2151): unbrick with MTKClient and fix a dead proximity sensor and magnetometer

A write-up of how I recovered a hard-bricked Realme 7 (MediaTek Helio G90, UFS) back to stock Android 11, and how I fixed the proximity sensor and magnetometer that stayed dead after the restore.

## Disclaimer

This guide is for educational purposes. Follow it at your own risk. Flashing firmware can permanently damage your device if done incorrectly. I take no responsibility for damage, data loss or a voided warranty. This worked on my device (RMX2151); results may differ on other variants or firmware versions. Back up your data before you start.

## My device

| | |
|---|---|
| Phone | Realme 7, RMX2151 (codename `salaa`) |
| SoC | MediaTek MT6785 (Helio G90) |
| Storage | UFS (H9HQ53AECMMDAR) |
| Build before bricking | RMX2151_11_F.12 |
| Firmware used to restore | RMX2151export_11_C.19 (stock Android 11, global) |
| Build after restore | RMX2151_11_F.11 |
| PC | Windows, PowerShell as Administrator |

## Tools

- [MTKClient](https://github.com/bkerler/mtkclient) for talking to the phone in BROM mode
- [oppo_decrypt](https://github.com/bkerler/oppo_decrypt) to decrypt the `.ofp` firmware
- [UsbDk](https://github.com/daynix/UsbDk/releases) driver (needed by MTKClient on Windows; reboot the PC after installing)

## Entering BROM mode

Power the phone fully off, hold **Vol Up + Vol Down together**, then plug in the USB cable while still holding both buttons. MTKClient should print `Device detected`.

## 1. Back up first (if the phone still works)

Take a copy of `nvram`, `nvdata` and `proinfo`. They hold your IMEIs and calibration data.

```
python mtk.py r nvram nvram.bin
python mtk.py r nvdata nvdata.bin
python mtk.py r proinfo proinfo.bin
```

**Never upload these files anywhere public. They contain your IMEIs.**

## 2. Decrypt the stock firmware

Extract the `.ofp` from the firmware zip, then:

```
git clone https://github.com/bkerler/oppo_decrypt.git
cd oppo_decrypt
pip install -r requirements.txt
python ofp_mtk_decrypt.py path\to\firmware.ofp path\to\ofp_output
```

## 3. Flash the partitions

```
python mtk.py wl path\to\ofp_output
```

`wl` skips some partitions because of name mismatches (`super`, `tee`, `scp`, `sspm`, `gz`). Flash those by hand with `python mtk.py w <partition> <file>`. Check the exact partition names with `python mtk.py printgpt`. On this phone they are `tee1`/`tee2`, `scp1`/`scp2`, `sspm_1`/`sspm_2` and `gz1`/`gz2`.

### The `super` partition

Realme ships `super` as three sparse image pieces (`super.0...`, `super.1...`, `super.2...`). MTKClient writes raw data only, so flashing a piece directly or the pieces one by one causes a bootloop. Convert all pieces into one raw image first (for example with `simg2img`, or a small script that decodes the sparse chunks), then flash that single raw image to `super`.

## 4. Boot problems I hit

| Symptom | What fixed it |
|---|---|
| Frozen on the orange-state warning | `python mtk.py da seccfg lock` |
| Stuck on the Realme logo or bootlooping after flashing | Flash `super` as one raw image (see above), then in stock recovery choose **Format data** |

## 5. Dead proximity sensor and magnetometer

After the restore, both sensors were dead. Camera, Wi-Fi and IMEIs were fine. `scp` and `sspm` had been skipped by `wl`, so the sensor and power firmware was still the old one. Flashing them from the stock firmware fixed both sensors:

```
python mtk.py w scp1 scp.img
python mtk.py w scp2 scp.img
python mtk.py w sspm_1 sspm.img
python mtk.py w sspm_2 sspm.img
```

After the next boot both sensors worked and needed no calibration. I checked them with a sensor test app.

## Final state

- Both IMEIs present
- Wi-Fi working
- Camera working
- Proximity sensor working
- Magnetometer working

No newer OTA was offered after the restore, so the phone stays on F.11.

## Credits

Thanks to [bkerler](https://github.com/bkerler) for MTKClient and oppo_decrypt.
