# WLED Build For SP530E

Unmodified [WLED](https://github.com/wled/WLED) built for the SP530E controller (ESP32-C3, 4MB flash), with the audioreactive usermod for the on-board mic.

A GitHub Actions workflow checks for new upstream WLED releases daily and automatically builds and publishes a matching release here (tagged `v<wled version>`, e.g. `v16.1.0`). It can also be run by hand from the Actions tab to build a specific version.

## Release Files

| File | Purpose |
|------|---------|
| `WLED_<version>_SP530E_FULL.bin` | Initial flash (includes bootloader + partition table), flash via esptool |
| `WLED_<version>_SP530E.bin` | OTA wireless update, via the WLED web interface |
| `SHA256SUMS.txt` | Checksums |

---

## Initial Flash (FULL)

Prepare a UART Converter  
Download `WLED_<version>_SP530E_FULL.bin` from the Releases page  
Download ESPtool [Here](https://github.com/espressif/esptool/releases)

> The FULL binary already includes bootloader and partition table.  
> No need to download them separately.

### Connect UART Cable to board reverse side

### Backup original firmware
```
esptool read_flash 0 0x400000 sp530e-encrypted.bin
```

### Flash custom firmware
Replace `16.x.x` with the version you downloaded (e.g. `16.1.0`)
```
esptool write_flash --encrypt 0x0 WLED_16.x.x_SP530E_FULL.bin
```

---

## OTA Wireless Update

These builds set `WLED_REPO` to this repository, so the device can update itself:

1. Open the WLED web interface
2. Go to **Config** → **Security & Updates**
3. Use the update-from-GitHub button (pulls `WLED_<version>_SP530E.bin` from the latest release here), **or** download that file yourself and upload it under **Manual OTA Update**

> **Note:** The FULL binary must be flashed at least once before OTA updates can be used.

> **Coming from an older build of this firmware** (files named `*_C3_Custom_*`): those were built with the release name `Custom`, these use `SP530E`. WLED refuses OTA between different release names, so tick **Ignore firmware validation** for that first manual OTA upload. After that, normal updates work.

---

## I/O Pins

| Function | GPIO |
|----------|------|
| On Board Button | GPIO 8 |
| On Board Mic | GPIO 3 |
| On Board Blue LED | GPIO 0 (Inverted) |
| On Board Green LED | GPIO 1 (Inverted) |
| LED DAT Output | GPIO 19 |

### Analog Pins

| Channel | GPIO |
|---------|------|
| R | GPIO 10 |
| G | GPIO 7 |
| B | GPIO 6 |
| WW | GPIO 5 |
| CW | GPIO 4 |

---

## Building locally

```
git clone --branch v16.1.0 https://github.com/wled/WLED.git && cd WLED
cp ../platformio_override.ini .
WLED_REPO=justadri/SP530E-WLED-Custom pio run -e sp530e
```
