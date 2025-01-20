Follow these instructions step-by-step to get  started with Halo in Home Assistant

---

### **1. Download Install ESPHome Device Compiler in Home Assistant**
- Navigate to Settings > Add-ons > Add-on Store and download ESPHome Device Compiler..

![image](https://github.com/user-attachments/assets/242c4409-0d19-45dc-aeaa-3efa44ca699f)

---

### **2. Add your WiFi credentials to the "Secrets" yaml file**
- Navigate to the ESPHome Device Compiler in Home Assistant and edit the "Secrets" file.
Add your Wi-Fi SSID and password, and click Save.

![image](https://github.com/user-attachments/assets/d9bc680f-b1bf-4403-a39d-4011d91d6d15)

![image](https://github.com/user-attachments/assets/e0f09eb5-ae7b-4e32-8f75-e8f99338b21b)

---

### **4. Connect your Halo to your computer and click "+ New Device"**
- Within the ESPHome addon, click "+ New Device"

![image](https://github.com/user-attachments/assets/354ff6ae-f261-49dc-bdc8-699ec8801975)

- Add a friendly name for your Halo and click Next

![image](https://github.com/user-attachments/assets/e59be852-10aa-4f00-9914-90a1c1d8a5af)

- Click Connect and in the next window, select your COM port.

![image](https://github.com/user-attachments/assets/fe79b714-b347-45dc-9f73-fb8f046b3bc8)

![image](https://github.com/user-attachments/assets/bce30547-5d31-4d30-83df-cc30741009a2)


---

### **5. Wait while ESPHome configures the Halo for first use**
- This step will take a few minutes as ESPHome erases the factory firmware on the MCU and prepares it for first use with ESPHome.

Once you see the below dialog, click Close.

![image](https://github.com/user-attachments/assets/ca48a608-c63a-48df-9035-82d848ddb891)


---

### **6. Your Halo should now be ready to flash new firmware.**
- Click Edit and copy-paste the contents of the [Halo-v1.yaml](https://github.com/yashmulgaonkar/halo/blob/main/TFT_LCD/T-Display-Long/V1/Firmware/ESPHome/Halo-v1.yaml) file and finally Click Install.

![image](https://github.com/user-attachments/assets/9b652b3d-d873-4704-9342-2ca9c58a2e57)

---

### **7. Install the new firmware**
- Click Install.

![image](https://github.com/user-attachments/assets/96c32bac-ca89-466b-9623-819501f62c88)

- Select "Plug into this computer," then select the appropriate COM Port and Click Connect.

Wait for the new Halo firmware to be installed. This step will also take a few minutes to complete.

![image](https://github.com/user-attachments/assets/ec0ca489-f5ed-4a1b-9441-5e39eabbef46)

- When the installation is complete, you will see a popup similar to this.

![image](https://github.com/user-attachments/assets/d483a490-5dc1-43c6-8ba2-8a05ca8f8a14)

### **9. Access the Halo in Home Assistant**
- Navigate to "ESPHome" within the "Devices and Services" section of your HA instance.
The Halo should now show up as a new device
![image](https://github.com/user-attachments/assets/abb96748-660a-4142-9e68-193bca5ff3cb)

You can now add the sensors to your dashboards and automate to your heart's content!

The RGB Halo can also be accessed as an entity and can be controlled via the Automations tab in HA.

![image](https://github.com/user-attachments/assets/f3d11a62-0a15-448a-8efd-8befdf0f5bfe)
