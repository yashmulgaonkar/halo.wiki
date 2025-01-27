## Electrical BOM:

| **Part**                     | **Quantity** | **Cost**     | **URL**  | **Description**                                                 | **Notes** |
|------------------------------|--------------|--------------|----------|-----------------------------------------------------------------|-----------|
| **Halo_Breakout_V1.0**       | 1            | Custom Build |          |                                                                 |           |
| **Halo_V1.0**                | 1            | Custom Build |          |                                                                 |           |
| **T-Display S3 Long (H721)** | 1            | $32.13       | [LILYGO   ](https://www.lilygo.cc/fh0em8)| With Shell [H721]                                               |           |
| **SEN54-SDN-T**              | 1            | $19.02       | [Octopart](https://octopart.com/sen54-sdn-t-sensirion-125438959)  | Sensirion Humidity, Particulate Matter, Temperature, VOC Sensor |           |
| **BME280**                   | 1            | $14.95       | [Octopart](https://octopart.com/2652-adafruit+industries-65638811)| Humidity, Pressure, Temperature Sensor Evaluation Board         |           |
| **MiCS-4514<br>**            | 1            | $39.90       | [Octopart](https://octopart.com/sen0377-dfrobot-122717708)| MiCS-4514 Gas Sensor Gravity Evaluation Board                   |           |
| **SCD41**                    | 1            | $29.49       | [Amazon](https://www.amazon.com/HiLetgo-Temperature-Humidity-Communication-Monitoring/dp/B0CDWXWCS5)| Carbon Dioxide Sensor                                           |           |
| **Qwiic Cable (50mm)**       | 2            | $2.10        | [Octopart ](https://octopart.com/prt-17260-sparkfun-115856493)| 50mm QWIIC / STEMMA cable                                       |           |
| **JST GHR-06V-S**            | 2            | $0.30        | [Octopart](https://octopart.com/ghr-06v-s-jst-279276)| 6POS JST-GH Receptacle                                          |           |
| **JST GHR-07V-S**            | 2            | $0.30        | [Octopart](https://octopart.com/ghr-07v-s-jst-279277)| 7POS JST-GH Receptacle                                          |           |
| **JST PHR-4**                | 2            | $0.20        | [Octopart](https://octopart.com/phr-4-jst-279167)| 4POS JST-PH Receptacle                                          |           |
| **Amphenol 68604-804HLF**    | 1            | $0.53        | [Octopart](https://octopart.com/68604-804hlf-amphenol+communications+solutions-126518403)| 4POS 0.1" Pin Header (15.24mm)                                  |           |
| **JST ASPHSPH24K51**         | 4            | $1.68        | [Octopart](https://octopart.com/asphsph24k51-jst-73790654)| Black 24 AWG Jumper Lead Socket to Socket Tin 2.00" (50.80mm)   |           |
| **JST AGHGH28K51**           | 12            | $4.68        | [Octopart](https://octopart.com/aghgh28k51-jst-73790636)| Black 28 AWG Jumper Lead Socket to Socket Tin 2.00" (50.80mm)   |           |
|                          | Total Cost   | $142.55      |          |                                                                 |           |

## Custom PCBs
The Halo V1.0 requires 2x custom PCBs:
1. Halo_Breakout: A breakout board for the connector on the back of the Lilygo T-Display Long

![Halo_Breakout](https://github.com/yashmulgaonkar/halo/blob/main/assets/Halo_Breakout_V1.0.jpg)

2. Halo_MainBoard: Main PCB for the Halo LEDs and to act as the I2C and power distribution hub
![Halo_MainBoard](https://github.com/yashmulgaonkar/halo/blob/main/assets/Halo_MainBoard_V1.0_1.png)

These can be ordered from a PCB fab house of your choosing. [JLCPCB](https://jlcpcb.com/?from=yash) and [OSHPark ](https://oshpark.com/) are two options.

_**EBOMs for each PCB are in their respective directories.**_

## Internal Harnesses

### HALO Breakout Board <> HALO MainBoard
- **I2C Cable:** Qwiic Cable - 50mm
- **Power/HALO Cable:**

### HALO MainBoard <> SEN5x

### HALO MainBoard <> BME280
- **I2C Cable**: Qwiic Cable - 50mm

### HALO MainBoard <> SEN5x

                