# ESP32-S3 2.4 GHz waterfall in the browser

This guide sets up an ESP32-S3 dev board (tested on an ESP32-S3-N16R8) as a receive-only 2.4 GHz spectrum
monitor. It flashes the prebuilt esp-sdr image from the command line, then shows a colour waterfall in the
[browser viewer](https://espargos.net/espsdr/app/). You don't build or write anything.

On the S3, the viewer's **On-Chip Spectrum** mode captures continuously, but the chip only runs FFTs on some
of the samples ([spectrum.md](spectrum.md)). Spectra are sent **only over native USB**, never over the
UART bridge.

## The two USB ports

Most S3 dev boards have two USB-C connectors. This setup uses both:

| Port label | What it connects to | Linux device | Use it for |
| --- | --- | --- | --- |
| **UART** / **COM** | USB-to-UART bridge (e.g. FTDI FT232 `0403:6001`, CH340, CP210x) | `/dev/ttyUSB0` | **Flashing** |
| **USB** | The S3's native USB Serial/JTAG (GPIO19/20, `303a:1001`) | `/dev/ttyACM0` | **Running**: smoke test and browser viewer |

Flashing through native USB writes the image correctly too. Afterwards, though, every reset triggered over USB
(including the one from simply opening the port) can boot the chip into `DOWNLOAD(USB/UART0)`
instead of the firmware, and it stays there until you press **RESET**. Flashing through the UART bridge avoids
this: its auto-reset circuit drives EN and GPIO0 properly, so the chip boots from flash afterwards.

## 1. Prepare the host (Linux)

```sh
sudo usermod -aG dialout $USER     # serial access; log out and back in
sudo systemctl stop ModemManager   # it probes and resets Espressif USB devices
sudo systemctl disable ModemManager
cd esp-sdr                         # repository root
python3 -m venv venv               # venv/ is in .gitignore
venv/bin/pip install esptool pyserial
```

Tested with esptool 5.7.0 and pyserial 3.5. esptool 4.x spells the commands `erase_flash` and `write_flash`.

## 2. Download and verify the firmware

The published firmware is listed in
[manifest.json](https://espargos.net/espsdr/app/firmware/manifest.json). The `esp32s3` variant needs DIO
flash at 80 MHz, at least 2 MB, and three parts. This guide downloads them to `artifacts/`, which git ignores.
Don't use `build/`, because `idf.py fullclean` deletes it.

```sh
VENV=$PWD/venv
FW=$PWD/artifacts/esp32s3-fw
mkdir -p $FW && cd $FW
BASE=https://espargos.net/espsdr/app/firmware
curl -fsSO $BASE/manifest.json
for f in 0-bootloader.bin 1-partition-table.bin 2-esp_sdr.bin; do curl -fsSO $BASE/esp32s3/$f; done
$VENV/bin/python - <<'EOF'
import json, hashlib
v = json.load(open('manifest.json'))['variants']['esp32s3']
print('version', v['version'])
for p in v['parts']:
    d = open(p['name'], 'rb').read()
    ok = len(d) == p['size'] and hashlib.sha256(d).hexdigest() == p['sha256']
    print(hex(p['offset']), p['name'], 'OK' if ok else 'MISMATCH')
EOF
```

All three parts should print `OK`. If you'd rather not use the command line, the
[browser installer](https://espargos.net/espsdr/app/flash.html) (Chrome or Edge, choose "ESP32-S3") works too.

## 3. Flash through the UART/COM port

Plug the cable into the **UART/COM** port. Check that the bridge appears with `lsusb` (for example "FT232 Serial
(UART) IC") and `ls /dev/ttyUSB*`. Then:

```sh
cd $FW
$VENV/bin/esptool --chip esp32s3 -p /dev/ttyUSB0 flash-id      # expect ESP32-S3 and the flash size
$VENV/bin/esptool --chip esp32s3 -p /dev/ttyUSB0 erase-flash
$VENV/bin/esptool --chip esp32s3 -p /dev/ttyUSB0 -b 460800 \
  --before default-reset --after hard-reset write-flash \
  --flash-mode dio --flash-freq 80m --flash-size 2MB \
  0x0 0-bootloader.bin 0x8000 1-partition-table.bin 0x10000 2-esp_sdr.bin
```

Each part should report "Hash of data verified". If esptool can't connect, hold **BOOT**, tap **RESET**, release
**BOOT**, and retry.

When it boots, the log on this port shows `boot:0x8 (SPI_FAST_FLASH_BOOT)` and stops after
`entry 0x…`. This is expected: the firmware sends its console to native USB.

## 4. Swap to the USB port and check the firmware

Move the cable to the **USB** port. The board appears as `303a:1001 Espressif USB JTAG/serial debug unit` on
`/dev/ttyACM0`. **Press RESET once** before you open the port.

On Linux, opening `/dev/ttyACM0` always triggers a USB reset. Clear DTR/RTS before opening, and do the whole
check in one session, as `tools/check_spectrum.py` does. Opening the port with pyserial's defaults (DTR/RTS
asserted) can leave the chip in download mode.

```sh
cd esp-sdr
venv/bin/python - <<'EOF'
import serial, time
s = serial.Serial(port=None, baudrate=2000000, timeout=1); s.dtr = s.rts = False
s.port = '/dev/ttyACM0'; s.open(); time.sleep(1)
print([l for l in s.read(s.in_waiting or 1).decode(errors='replace').splitlines() if 'boot:' in l])
s.reset_input_buffer(); s.write(b'\nRELEASE\n'); time.sleep(0.3); s.reset_input_buffer()
for c in ('INFO', 'TRANSPORT?', 'SPECINFO?'):
    s.write((c + '\n').encode()); print(c, '->', s.readline().decode(errors='replace').strip())
s.write(b'RELEASE\n'); s.readline(); s.close()
EOF
venv/bin/python tools/check_spectrum.py --port /dev/ttyACM0 --milliseconds 2000 --stats
```

Expected output:

- `boot:0x8` or `boot:0xb (SPI_FAST_FLASH_BOOT)`
- `INFO -> S3SDR 6 burst 16380`
- `TRANSPORT? -> TRANSPORT USB 0`
- `SPECINFO? -> SPECINFO {"continuous":true,"transports":["USB"],"profiles":[…12 profiles…]}`
- `check_spectrum.py` completes every profile (16/40/80 MS/s × 256–2048 bins, both detectors).
  Throughput ranges from about 85k FFTs per 2 s at 16 MS/s and 256 bins to about 6k at 80 MS/s and 2048 bins.

If the replies are empty and the boot line shows `boot:0x0 (DOWNLOAD(USB/UART0))`, press **RESET** with the
port closed, then run the check again. The board's LEDs don't change when it resets, which is normal.

## 5. Run the waterfall

1. Close every program that is using `/dev/ttyACM0`. Only one client can hold the radio at a time.
2. Open <https://espargos.net/espsdr/app/> in Chrome or Edge (Web Serial), click **Connect**, and choose
   "USB JTAG/serial debug unit".
3. Starting settings for the whole band:
   - Capture mode: **On-Chip Spectrum**
   - Centre **2442 MHz**, rate **80 MS/s** (about 2402–2482 MHz), analog filter **Open**
   - FFT bins **1024**, waterfall row **50 ms**
   - Detector **max-hold** to catch bursts, or **average** to watch the noise floor
   - LO offset **offset LO** or **fill DC bins**, to hide the DC spike
   - RX gain **AGC**. For stable comparisons over time, use **Manual** (index ≈ 40)
   - Adjust **Floor** and **Range** (or **Auto scale**) until the noise floor shows as a dark background
4. To look at one Wi-Fi channel, use centre 2412, 2437 or 2462 MHz at 20 or 40 MS/s.

If the viewer connects but shows no data, close the tab, press **RESET**, then reopen the viewer and connect again.

## Notes

- Gain isn't calibrated in dB, so treat dBFS readings as relative. AGC doesn't protect against strong
  continuous signals. Use manual gain if a nearby source clips.
- PHY calibration can transmit briefly at startup.
- The firmware doesn't use PSRAM. Boards with larger flash (such as 16 MB) work with the 2 MB image.
