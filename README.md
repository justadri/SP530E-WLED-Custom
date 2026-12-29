# WLED Build For SP530E

> Fork of [patrick3399/SP530E-WLED-Custom](https://github.com/patrick3399/SP530E-WLED-Custom). The original build workflow, pin map and flashing approach are patrick3399's work; this fork adds automated builds of every upstream WLED release.

Unmodified [WLED](https://github.com/wled/WLED) built for the SP530E controller (ESP32-C3, 4MB flash), with the audioreactive usermod for the on-board mic.

A GitHub Actions workflow checks for new upstream WLED releases daily and automatically builds and publishes a matching release here (tagged `v<wled version>`, e.g. `v16.1.0`). It can also be run by hand from the Actions tab to build a specific version.

## Release Files

| File | Purpose |
|------|---------|
| `WLED_<version>_SP530E_FULL.bin` | Initial flash (includes bootloader + partition table), flash via esptool |
| `WLED_<version>_SP530E.bin` | OTA wireless update, via the WLED web interface |
| `SHA256SUMS.txt` | Checksums |

Use the FULL image for a first install, or to recover a device that won't boot or won't OTA. Use the OTA image when the device is already running WLED.

---

## Initial Flash (FULL)

You need a 3.3V USB-UART adapter (FTDI or similar) and [esptool](https://github.com/espressif/esptool/releases) v5+.

### Install esptool

In a bash shell, create a Python virtual environment and install esptool into it:
```bash
python3 -m venv ~/.venvs/esptool
source ~/.venvs/esptool/bin/activate
pip install --upgrade esptool
esptool version
```
Run the `source` line again in each new shell before using `esptool`.

The `-p PORT` argument in the commands below is optional: without it, esptool scans the serial ports and uses the first one that answers. Pass it if you have more than one serial device connected. `PORT` is usually `/dev/ttyUSB0` on Linux or `/dev/cu.usbserial-*` on macOS.

### Wiring

Solder wires to the pads on the back of the board (photos in [johnvoipguy's SP530E guide](https://github.com/johnvoipguy/wled-custom-builds/blob/main/targets/sp530e/README.md#uart-wiring-for-sp530e)):

| SP530E | UART adapter |
|--------|--------------|
| TX | RX |
| RX | TX |
| GND | GND |
| 3.3V | VCC (3.3V) |
| GPIO9 | GND (only while powering up) |

- **Do not connect the device to AC** while flashing. Power it from the UART adapter's 3.3V.
- To enter download mode, hold **GPIO9 to GND while applying power**, then release it. If the front LEDs stay off, it's in download mode.

### Test the connection
```
esptool --chip esp32c3 -p PORT chip-id
```
If that fails, try another baud rate with `-b 460800` or `-b 115200`.

### Back up the original firmware
```
esptool --chip esp32c3 -p PORT read-flash 0 ALL sp530e-encrypted.bin
```

### Flash custom firmware
Replace `16.x.x` with the version you downloaded (e.g. `16.1.0`)
```
esptool --chip esp32c3 -p PORT write-flash --flash-mode dio --encrypt 0x0 WLED_16.x.x_SP530E_FULL.bin
```

> The FULL binary already includes bootloader and partition table. No need to download them separately.

> **Why `--encrypt` and `--flash-mode dio`:** the SP530E ships with flash encryption enabled in eFuse. Without `--encrypt`, the image is written unencrypted, the bootloader can't read it, and the device boot-loops with `invalid header` on the serial console. Its 4MB XMC flash also needs DIO mode; QIO produces the same symptom. If you hit `invalid header`, re-flash with both flags.

---

## OTA Wireless Update

These builds set `WLED_REPO` to this repository, so the device can update itself:

1. Open the WLED web interface
2. Go to **Config** → **Security & Updates**
3. Click **Auto update** (pulls `WLED_<version>_SP530E.bin` from the latest release here), **or** download that file yourself and upload it under **Manual OTA Update**

> **Note:** The FULL binary must be flashed at least once before OTA updates can be used. If the device doesn't boot after an OTA update, flash the FULL image over UART.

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

---

## License

- **This repository** (build workflow, `platformio_override.ini`, docs): [EUPL-1.2](LICENSE), the same licence as WLED.
- **Release binaries** are compiled, unmodified [WLED](https://github.com/wled/WLED), licensed under the [EUPL v1.2 or later](https://github.com/wled/WLED/blob/main/LICENSE). Each release's notes link the exact upstream tag the binaries were built from, which is their corresponding source.
- Portions derived from [patrick3399/SP530E-WLED-Custom](https://github.com/patrick3399/SP530E-WLED-Custom) remain © patrick3399; that repository does not state a licence.

---

## Credits

- [patrick3399](https://github.com/patrick3399/SP530E-WLED-Custom): original SP530E build workflow, pin map and flashing instructions this fork is based on.
- [mik-laj](https://github.com/mik-laj/wled-custom-builds): the `platformio_override.ini` approach and setting `WLED_REPO`/`WLED_RELEASE_NAME` so the device's built-in updater can find these releases.
- [johnvoipguy](https://github.com/johnvoipguy/wled-custom-builds/blob/main/targets/sp530e/README.md): UART wiring, download-mode, and `--encrypt`/DIO troubleshooting notes adapted into the flashing section above. See their guide for wiring photos.
- [WLED](https://github.com/wled/WLED) and its contributors.
