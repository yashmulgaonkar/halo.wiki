This page covers what the HALO LVGL firmware (the new UI) can do. For the installer, see [Getting Started](Getting-Started). To hook it up to Home Assistant, see [Connect HALO to Home Assistant](Connect-HALO-to-Home-Assistant).

> 📷 **Image placeholder:** hero photo of HALO with the ring lit (`assets/screenshots/hero.jpg`)

---

## Touchscreen

The 3.4" 180 × 640 touchscreen has four pages. Swipe to move between them. If page rotation is on, HALO switches between **Air** and **Gases** on its own; the Weather and Device pages stay out of the rotation.

| Page | What it shows |
|---|---|
| **Weather** | Five-day forecast for your chosen city, from Open-Meteo. No account or key needed. |
| **Air** | AQI and category, CO₂, temperature, humidity, pressure, PM1 / PM2.5 / PM4 / PM10, VOC index with a quality label. Colors follow the air quality bands. |
| **Gases** | CO, NO₂, H₂, methane, ethanol, ammonia and NOx, each with a color band. |
| **Device** | Firmware version, Wi-Fi and MQTT state, and which sensors answered on the bus. |

> 📷 **Image placeholder:** the four pages, one per image (`assets/screenshots/page-weather.jpg`, `page-air.jpg`, `page-gases.jpg`, `page-device.jpg`)

**Offsets from the screen.** Hold a temperature, humidity or gas row to adjust its offset, then tap outside the panel to close it.

---

## Ring light

An 11-LED ring. By default its color follows the worse of the air quality index and CO₂. From Home Assistant you can also choose your own color, brightness and an effect: None, Pulse, Rainbow, Scan, Twinkle or Color Wipe. The web portal has a brightness slider and a **Turn ring off** button.

> 📷 **Image placeholder:** the ring in green, yellow and red air quality states (`assets/screenshots/ring-states.jpg`)

---

## Night mode

Night mode dims the ring and the screen when it gets dark. Pick one of three options on the web portal:

| Option | Behavior |
|---|---|
| **Off** | No dimming. |
| **Auto** | Dims between sunset and sunrise for your location. |
| **Custom** | Dims between a start and end time that you choose. |

Off and Auto save as soon as you pick them. For Custom, fill in both times and press **Save night mode**. Night mode only ever dims. A ring or screen that is already below the night level is left alone, and when night mode ends it restores only the levels it changed.

Sunset and sunrise use the **Location** section of the portal. Type a city and state, or enter latitude and longitude. If you set neither, HALO estimates your location from the timezone.

> 📷 **Image placeholder:** the Night mode section of the portal, and the screen at night (`assets/screenshots/night-mode.png`)

---

## Web portal

Open `http://halo-xxxxxx.local/` on your network, where `xxxxxx` is the last three bytes of the device's MAC address. You can also use the IP address.

- **Live readings** for air quality, gases and device status. They refresh on their own without reloading the page, so nothing you are typing is lost.
- **HALO** (ring brightness), **Night mode**, **Location**, and **Device actions** (restart, forget Wi-Fi), each as its own section with its own save button.
- **Settings** page for Wi-Fi, MQTT, timezone and battery.
- **Update firmware**: checks the installer site and updates over Wi-Fi.

> 📷 **Image placeholder:** the portal on a phone, and on a desktop (`assets/screenshots/portal-phone.png`, `portal-desktop.png`)

---

## Home Assistant

HALO publishes MQTT discovery messages, so it appears in Home Assistant as one device with:

- Sensors: CO₂, MiCS-4514 gases, BME280, SEN55 particles / temperature / humidity / VOC / NOx, AQI, NowCast AQI, uptime and Wi-Fi signal
- A **Halo** light for the ring and a **Display Backlight** light
- Switches for startup blink, 24-hour clock, CO₂ automatic calibration, history buffering, page rotation and Auto Night Mode
- Numbers for sensor offsets, the history interval and the page interval
- A **Display Temperature Unit** select (Fahrenheit, Celsius, Kelvin)
- Buttons to reboot, calibrate the CO₂ sensor to 420 ppm and run the SEN55 fan clean
- A firmware **update** entity

If Home Assistant restarts, HALO notices and resends everything. While the broker is unreachable, readings are buffered on the device and sent when it reconnects.

Setup steps are in [Connect HALO to Home Assistant](Connect-HALO-to-Home-Assistant).

> 📷 **Image placeholder:** the HALO device page in Home Assistant (`assets/screenshots/home-assistant.png`)

---

## Calibration

- **CO₂:** automatic self-calibration can be switched on or off, and a button calibrates to 420 ppm. Take HALO outside for fresh air first.
- **SEN55:** temperature and humidity offsets compensate for self-heating. There is also a fan-clean button.
- **Gases and temperature:** per-gas biases and a temperature display unit.

The MiCS-4514 gas values are estimates with a 3-minute warm-up. They are not a safety alarm.
