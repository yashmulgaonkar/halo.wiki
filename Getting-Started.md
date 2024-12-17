
![warning-48](https://github.com/user-attachments/assets/2b5af454-b2fc-4179-8f90-90524629caef) This is not a replacement for NBIC, NFPA, or IFC certified gas safety monitoring.



Welcome to the Halo AQI Monitor project! This guide will help you get started with building your own air quality monitor. It outlines the necessary components, tools, and steps required to bring the project to life.

## **Overview**
The Halo AQI Monitor is a custom-built air quality monitoring device designed to measure and display air quality metrics such as particulate matter, ambient gases, temperature, pressure and humidity. To assemble the Halo, you'll need:

1. Two custom PCBs
2. 3D-printed housing and components
3. Electrical components listed in the electronic components BOM
4. A various set of fasteners for assembly listed in the Mechanical components BOM

---

## **What You'll Need**

### **1. Custom PCBs**
The project requires two custom PCBs:
- **Halo MainBoard**: Hosts the RGB LED Halo, power distribution, and sensor interfaces
- **Halo Breakout**: Sits on the back of the display and breaks out the GPIO and power

#### **How to Get the PCBs**
- **Download the Gerber files**: Available in the project repository.
- **Order from a PCB manufacturer**: Upload the Gerber files to a manufacturer of your choice (e.g., JLCPCB, OSHPark).

***Please note that the RGB LEDs on the MainBoard are extremely small and require advanced SMT soldering skills.***

---

### **2. 3D-Printed Components**
The Halo's housing and support structures are made using 3D-printed parts.

#### **Required Parts**
- **Main Shell**: Houses the PCBs and wiring
- **Ventilation Grills**: Allows airflow for accurate air quality measurement
- **Halo Base**: Holds the PCBs and components securely in place
- **Halo Light Diffuser**: Translucent light pipe for the RGB LED Halo
- **CO2 Spacer**: Helps raise the CO2 sensor away from the main PCB and bring it closer to the top ventilation grill

#### **Getting the Prints**
- **Download STL files**: Available in the project repository
- **3D Printing Settings**:
  - Material: PLA/ABS/PETG
  - Layer height: 0.2mm recommended
  - Infill: 20-30% (for durability)
  - Color: Any color of your choice. Make sure to select a translucent material for the light diffuser 

For convenience, I have also uploaded these to [MakerWorld ](https://makerworld.com/en/models/868005#profileId-819423)and [Printables](https://www.printables.com/model/1104248-halo-the-air-quality-sensor-that-smells-trouble-be).

---

## **Next Steps**
1. **Prepare the Materials**: Ensure you have all the PCBs, printed parts, electronic components, and fasteners ready.
2. **Populate the PCBs**: Solder the components onto the custom PCBs as per the schematic and layout.
3. **Integrate Components**: Secure the PCBs and sensors in the housing using the specified fasteners.
4. **Assemble the Housing**: Follow the assembly instructions to put together the 3D-printed parts.
5. **Test and Calibrate**: Power up the system, upload the firmware, and calibrate the sensors.

---

For detailed assembly instructions, firmware setup, and troubleshooting, refer to the project documentation on subsequent pages.

Happy building!