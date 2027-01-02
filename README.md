# WLED Build For SP530E

> Fork of [patrick3399/SP530E-WLED-Custom](https://github.com/patrick3399/SP530E-WLED-Custom). The original build workflow, pin map and flashing approach are patrick3399's work; this fork adds automated builds of every upstream WLED release.

Unmodified [WLED](https://github.com/wled/WLED) built for the SP530E controller (ESP32-C3, 4MB flash), with the audioreactive usermod.

> **The on-board microphone doesn't work with WLED.** It's an analog mic, and WLED's audioreactive usermod only supports analog mics on the original ESP32 (not the C3, S2 or S3, which need a digital I2S/PDM mic). The usermod is still included because it can receive sound data over the network from another WLED device that has a working mic, which drives the sound-reactive effects. To use it, set the AudioReactive usermod's sync mode to **Receive** in **Config** → **Usermods**.

A GitHub Actions workflow checks for new upstream WLED releases daily and automatically builds and publishes a matching release here (tagged `v<wled version>`, e.g. `v16.1.0`). It can also be run by hand from the Actions tab to build a specific version.

## What's different from upstream WLED

This is stock WLED; only build flags change. Compared with upstream's `ESP32-C3` release:

- **GPIO19 is usable.** Upstream builds the C3 with `ARDUINO_USB_CDC_ON_BOOT=1` (serial over the chip's native USB), and WLED then refuses GPIO 18 and 19 because they're the USB pins. The SP530E's LED data output is on GPIO19, so upstream firmware can't drive it. This build sets `ARDUINO_USB_CDC_ON_BOOT=0`, which frees both pins and moves the serial console to the UART pads used for flashing.
- **Button on GPIO8** by default (`BTNPIN=8`). Upstream defaults to GPIO0, which is the SP530E's blue LED.
- **Release name `SP530E`, with `WLED_REPO` pointing here,** so **Auto update** installs these releases. WLED's OTA check also rejects upstream's `ESP32-C3` image on these units, which is intended: installing it would lock GPIO19 again.
- **A merged FULL image** for UART flashing. Upstream only publishes app images.

Everything else (audioreactive usermod, DIO flash mode, partition layout, remaining flags) matches upstream's `esp32c3dev` build.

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

### Save the factory firmware
Dump the whole flash first so you can go back to the stock firmware later. The dump is encrypted, so it's only useful for restoring this same unit.
```
esptool --chip esp32c3 -p PORT read-flash 0 ALL sp530e-factory-backup.bin
```

### Write WLED
Use the filename of the release you downloaded, e.g. `WLED_16.1.0_SP530E_FULL.bin`:
```
esptool --chip esp32c3 -p PORT write-flash --flash-mode dio --encrypt 0x0 WLED_<version>_SP530E_FULL.bin
```

> `*_FULL.bin` is a complete 4MB image (bootloader, partition table, OTA data and app), so it's the only file you need to write.

> **Why `--encrypt` and `--flash-mode dio`:** the SP530E ships with flash encryption enabled in eFuse. Without `--encrypt`, the image is written unencrypted, the bootloader can't read it, and the device boot-loops with `invalid header` on the serial console. Its 4MB XMC flash also needs DIO mode; QIO produces the same symptom. If you hit `invalid header`, re-flash with both flags.

---

## OTA Wireless Update

These builds set `WLED_REPO` to this repository, so the device can update itself:

1. Open the WLED web interface
2. Go to **Config** → **Security & Updates**
3. Click **Auto update** (pulls `WLED_<version>_SP530E.bin` from the latest release here), **or** download that file yourself and upload it under **Manual OTA Update**

> **Note:** OTA only works on a device that's already running a WLED build with this partition layout, so do the UART flash first. If a unit won't boot after an OTA update, recover it by writing `*_FULL.bin` over UART.

> **Coming from an older build of this firmware** (files named `*_C3_Custom_*`): those were built with the release name `Custom`, these use `SP530E`. WLED refuses OTA between different release names, so tick **Ignore firmware validation** for that first manual OTA upload. After that, normal updates work.

---

## GPIO map

| GPIO | Connected to |
|------|--------------|
| 0 | Blue status LED (active low) |
| 1 | Green status LED (active low) |
| 3 | On-board analog microphone (not usable by WLED on the ESP32-C3) |
| 4 | PWM channel: cool white |
| 5 | PWM channel: warm white |
| 6 | PWM channel: blue |
| 7 | PWM channel: green |
| 8 | Push button |
| 10 | PWM channel: red |
| 19 | Addressable LED data out |

---

## Building locally

```
git clone --branch v16.1.0 https://github.com/wled/WLED.git && cd WLED
cp ../platformio_override.ini .
WLED_REPO=justadri/SP530E-WLED-Custom pio run -e sp530e
```

---

## Optional UI skin

[`skins/grid-ui.css`](skins/grid-ui.css) is a custom CSS skin for the WLED web UI's PC mode (kept down to 768px wide; WLED itself switches to the swipe layout below 1024px), based on [Grid UI for WLED](https://gist.github.com/JokerGTS/eafdbd50586b341602d5943ee72f0719) by JokerGTS. It lays the effects and palettes out as rows of buttons sized to fit each name (and an effect's icons), floats the selected effect, and turns Segments and Presets into side panels that slide out from the right edge.

![Grid UI Custom CSS](skins/wled-grid-ui.png)

To install: **Config** → **User Interface** → tick **Enable custom CSS**, then upload the file under **Custom CSS**. WLED stores it as `/skin.css`.

To customize, edit the **SETTINGS** block at the top of the file before uploading:
- `--accent`: the primary colour (default purple `#823CB4`; the original skin used orange `#B4703C`).
- `--bg`: the background. `inherit` (default) lets WLED's own background (theme colour or background image) show through, `var(--bg-theme)` is the skin's navy, and `var(--bg-dark)` is near-black.
- `--panel-bg`: background of the Segments and Presets panels (default 85% near-black), so an open panel hides the buttons under it. With a solid `--bg` you can set it to the same value.
- `--pin-segments` / `--pin-presets`: `0` collapses the panel to an edge strip that slides out on hover and stays out while you're typing in it; `1` pins it open as its own column.
- `--slider-cols`: effect sliders per row, `3` (default) or `2`. Sliders keep their normal order and sit at the bottom of the screen; an effect's unused sliders leave no gaps, and a partly filled row goes at the top, centred.

---

## License

- **This repository** (build workflow, `platformio_override.ini`, skin changes, docs): [EUPL-1.2](LICENSE), the same licence as WLED. The one exception is the original Grid UI CSS, below.
- **Release binaries** are compiled, unmodified [WLED](https://github.com/wled/WLED), licensed under the [EUPL v1.2 or later](https://github.com/wled/WLED/blob/main/LICENSE). Each release's notes link the exact upstream tag the binaries were built from, which is their corresponding source.
- The build workflow is derived from [patrick3399/SP530E-WLED-Custom](https://github.com/patrick3399/SP530E-WLED-Custom), used and released here under the EUPL-1.2 with [patrick3399's permission](https://github.com/patrick3399/SP530E-WLED-Custom/issues/8#issuecomment-8216425913).
- `skins/grid-ui.css` is derived from JokerGTS's [Grid UI for WLED](https://gist.github.com/JokerGTS/eafdbd50586b341602d5943ee72f0719) gist, which does not state a licence. JokerGTS's original portions remain © JokerGTS and are not covered by the EUPL; the changes made in this repository are EUPL-1.2.

---

## Credits

- [patrick3399](https://github.com/patrick3399/SP530E-WLED-Custom): the original SP530E build workflow this fork is based on, the SP530E pin map, and the original encrypted-flash approach.
- [mik-laj](https://github.com/mik-laj/wled-custom-builds): the `platformio_override.ini` approach and setting `WLED_REPO`/`WLED_RELEASE_NAME` so the device's built-in updater can find these releases.
- [JokerGTS](https://gist.github.com/JokerGTS/eafdbd50586b341602d5943ee72f0719): the original Grid UI custom CSS that `skins/grid-ui.css` is based on.
- [johnvoipguy](https://github.com/johnvoipguy/wled-custom-builds/blob/main/targets/sp530e/README.md): UART wiring, download-mode, and `--encrypt`/DIO troubleshooting notes adapted into the flashing section above. See their guide for wiring photos.
- [WLED](https://github.com/wled/WLED) and its contributors.
