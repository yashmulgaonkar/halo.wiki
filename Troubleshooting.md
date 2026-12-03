Fixes for common problems with the HALO LVGL firmware (new UI). For Home Assistant and MQTT problems, see the troubleshooting table in [Connect HALO to Home Assistant](Connect-HALO-to-Home-Assistant#troubleshooting).

---

## HALO is stuck in a boot loop after a USB install

**What you see:** the screen stays dark or flickers, and the USB port keeps disappearing and coming back every couple of seconds. The installer may say *"Failed to initialize. Try resetting your device or holding the BOOT button while clicking INSTALL."*

**Why it happens:** USB installs of LVGL releases published before **2026.12.2.1** wrote the wrong flash setting into the bootloader. Some boards can't start with that setting, so the chip restarts over and over. Wi-Fi updates were not affected. The same loop also appears if the chip was erased and the install did not finish.

**The fix:** install **2026.12.2.1 or later** over USB. All LVGL releases on GitHub, and the installer site, now have the corrected file. The normal installer can't connect to a board that keeps restarting. Start with Option 1, which needs no buttons and no extra software.

> 📷 **Image placeholder:** the installer's "Failed to initialize" message (`assets/screenshots/installer-failed.png`)

### Option 1: Recover HALO (easiest, no buttons)

1. Open [Recover HALO](https://yashmulgaonkar.github.io/halo/recover.html) in Chrome or Edge on a computer, with HALO plugged in.
2. Click **Recover HALO** and pick HALO's port (it may be called *USB JTAG/serial debug unit*). The port comes and goes while HALO restarts, so if it isn't listed, wait a second.
3. The page keeps trying until it catches HALO between restarts, then installs the latest firmware. Leave the cable in and the tab open until it says **Done**.
4. Unplug and plug the cable back in.

> 📷 **Image placeholder:** the Recover HALO page after a successful recovery (`assets/screenshots/recover-done.png`)

### Option 2: you can reach the BOOT button

1. Unplug the USB cable.
2. Hold the **BOOT** button and plug the cable back in. Release BOOT after a second.
3. HALO is now in download mode. It stops restarting and the screen stays dark.
4. Open the [HALO installer](https://yashmulgaonkar.github.io/halo/) in Chrome or Edge and click **Install HALO LVGL firmware (new UI)**.
5. When it finishes, unplug and plug the cable back in.

You do not need the RST button. Plugging the cable in does the same thing.

### Option 3: command line (if Option 1 doesn't work)

Use **esptool**, Espressif's command-line flasher. Like the Recover page, it catches the chip between restarts, so no buttons are needed.

1. Install Python 3 if you don't have it, then install esptool:
   ```
   pip install esptool
   ```
2. Download **`firmware.factory.bin`** from the [latest release](https://github.com/yashmulgaonkar/halo/releases/latest). Use the latest one; an older download may still have the bad setting.
3. Find HALO's port:
   - **Windows:** Device Manager > Ports (COM & LPT). It's a `COM` number, for example `COM5`.
   - **macOS:** run `ls /dev/cu.usbmodem*`.
   - **Linux:** usually `/dev/ttyACM0`.
4. From the folder with the file, run (replace `COM5` with your port):
   ```
   python -m esptool --chip esp32s3 --port COM5 write_flash 0x0 firmware.factory.bin
   ```
   Wait for `Hash of data verified.`
5. Unplug and plug the cable back in.

> 📷 **Image placeholder:** a terminal showing a successful esptool flash (`assets/screenshots/esptool-success.png`)

### After the fix

HALO starts with no saved settings. Join the **Halo Hotspot** Wi-Fi network, open `http://192.168.4.1`, and enter your Wi-Fi and MQTT details again (see [Connect HALO to Home Assistant](Connect-HALO-to-Home-Assistant#2-connect-halo-to-wi-fi-and-the-broker)). Home Assistant keeps the same device, because its id comes from the chip.

### Still stuck?

Ask in [Discord](https://discord.gg/wjqgUjv8Re) or open a [GitHub issue](https://github.com/yashmulgaonkar/halo/issues). It helps to include the serial log. With esptool installed, you can capture it with:

```
python -m serial.tools.miniterm COM5 115200
```

Press `Ctrl+]` to exit. Lines starting with `rst:`, `invalid header` or `ets_loader` show what the chip is doing.

---

## The installer cannot find HALO

- Use **Chrome or Edge** on a computer. Firefox and Safari can't talk to USB serial devices.
- Use a **data** USB-C cable. Some cables only charge.
- Close anything else that might be using the port, such as Arduino IDE, PlatformIO or another browser tab with the installer.
- If HALO is in a boot loop, use [Recover HALO](https://yashmulgaonkar.github.io/halo/recover.html) or see [above](#halo-is-stuck-in-a-boot-loop-after-a-usb-install).

---

## The web portal or `halo-xxxxxx.local` won't open

- Use the IP address instead. It's on HALO's **Device** page and in your router.
- Some networks block `.local` names, especially on Android and some mesh routers.
- Check that your phone or computer is on the same network as HALO, not a guest network.
- The device name, `halo-xxxxxx`, is shown on HALO's **Device** page.

---

## HALO keeps rebooting while running

If HALO starts normally but reboots every so often, power is the most common cause. Use a good USB-C power supply rather than a computer port or a cheap charger. Recent firmware also configures the board's power chip to prevent brownouts, so update if you are on an old release.
