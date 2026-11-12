This guide connects a HALO running the **LVGL firmware (new UI)** to Home Assistant over MQTT. HALO and Home Assistant never talk to each other directly. Both talk to an **MQTT broker**, and Home Assistant discovers HALO automatically.

```
HALO  --MQTT-->  Broker (Mosquitto)  <--MQTT--  Home Assistant
```

> If you flashed the older **ESPHome** firmware, this guide does not apply. Follow [Software Setup](Software-Setup) instead.

> 📷 **Image placeholder:** simple diagram of HALO, the broker and Home Assistant (`assets/screenshots/ha-diagram.png`)

---

## What you need

- A HALO with the LVGL firmware installed (see [Getting Started](Getting-Started))
- Home Assistant on the same network as HALO
- An MQTT broker. The easiest is the **Mosquitto broker** add-on in Home Assistant.

---

## 1. Set up the MQTT broker in Home Assistant

Skip this if you already run a broker and have added the MQTT integration.

1. Go to **Settings > Add-ons > Add-on Store**, install **Mosquitto broker**, and click **Start**. Turn on **Start on boot**.
2. Create a login for HALO. Go to **Settings > People > Users > Add user**, name it something like `halo`, and give it a password. A separate user keeps HALO's login apart from your own.
3. Go to **Settings > Devices & Services**. Home Assistant should offer an **MQTT** integration. Click **Configure** and **Submit**.

Write down the broker's **IP address** (the IP of your Home Assistant machine) and the username and password from step 2. The default port is **1883**.

> 📷 **Image placeholder:** the Mosquitto add-on, the new user, and the MQTT integration prompt (`assets/screenshots/ha-mosquitto.png`)

---

## 2. Connect HALO to Wi-Fi and the broker

1. Power HALO. With no Wi-Fi saved, it opens a hotspot named **Halo Hotspot**.
2. Join that hotspot from a phone or computer and open `http://192.168.4.1`.
3. Fill in the form:

| Field | What to enter |
|---|---|
| Wi-Fi name / password | Your home network |
| MQTT host | The IP address of your Home Assistant machine (or the broker) |
| MQTT port | `1883` unless you changed it |
| MQTT user / password | The login from step 1 |
| Timezone | A POSIX timezone string. The default is US Pacific, `PST8PDT,M3.2.0,M11.1.0`. |

4. Click **Save and restart**.

A blank password field keeps the saved password. HALO restarts and joins your Wi-Fi.

> 📷 **Image placeholder:** the Settings page with Wi-Fi and MQTT filled in (`assets/screenshots/portal-setup.png`)

---

## 3. Check that it connected

1. Open `http://halo-xxxxxx.local/` (or HALO's IP address). The **Wi-Fi** and **MQTT** pills at the top should both be green. You can also check the Device page on HALO's screen.
2. In Home Assistant, go to **Settings > Devices & Services > MQTT > devices**. A device named like `halo_a1b2c3` should appear with its sensors and controls.
3. Give it an area if you like (kitchen, bedroom, anywhere).

Entities appear within a few seconds of HALO connecting. If Home Assistant restarts, HALO resends its data automatically, so sensors should not stay at *unknown*.

> 📷 **Image placeholder:** the HALO device page in Home Assistant, showing sensors and controls (`assets/screenshots/home-assistant.png`)

---

## 4. Use it

- Add sensors to a dashboard, or build automations on them. For example, notify when CO₂ goes above 1200 ppm.
- The **Halo** light entity controls the ring: color, brightness and effect.
- Switches and numbers change settings on the device, such as Auto Night Mode, page rotation, offsets and calibration.
- Firmware updates can be installed from the **update** entity in Home Assistant.

---

## Troubleshooting

| Problem | What to check |
|---|---|
| MQTT pill is red | Check the broker IP, port and login on HALO's Settings page. The broker must be reachable from HALO's network. |
| Cannot reach `halo-xxxxxx.local` | Use HALO's IP address from your router or the Device page. Some networks block `.local` names. |
| HALO connects but no device appears | In **Settings > Devices & Services > MQTT**, open **Configure** and click **Listen to a topic**. Enter `homeassistant/#` and restart HALO to see its discovery messages. Make sure MQTT discovery is enabled and uses the default `homeassistant` prefix. |
| Sensors show *unknown* after a broker restart | HALO resends when Home Assistant sends its birth message on `homeassistant/status`. Check that the MQTT integration's birth message is enabled (it is by default). |
| Wrong location or temperature unit | Use the portal's **Location** section and the **Display Temperature Unit** select. |
| Need to start over | Hold the BOOT button for 5 seconds to forget Wi-Fi and return to the hotspot. |

### Topics, for the curious

Everything lives under `halo/<device id>/`, for example `halo/halo_a1b2c3/`. The device id is `halo_` plus the last three bytes of the MAC address.

- `halo/<id>/status` is `online` while HALO is connected and `offline` if it drops (it is HALO's last-will message)
- `halo/<id>/sensor/<name>` holds sensor values
- `halo/<id>/cmd/...` is where Home Assistant sends commands
- `halo/<id>/history` carries buffered readings after an outage
