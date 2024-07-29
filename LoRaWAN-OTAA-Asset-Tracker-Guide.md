Before uploading "lorawan-otaa-asset-tracker.ino" sketch file to your device, you should check following parameters and update if necessary.

For example if you live in US, you might want to change:
* Tracker is Airborne? (default is false)
* Measurement System (default is Metric)
* LoRaWAN Region (default is for Europe - EU868)
![image](https://user-images.githubusercontent.com/48382675/136653224-b8281998-7df6-424d-a92b-2d12939e4283.png)

You should update device keys copying from Helium Console using following guides:

* **[Adding Device on Helium Console](https://github.com/lightaprs/LightTracker-1.0/wiki/Adding-Device-on-Helium-Console)**
* **[Cayenne myDevices Integration with Helium Console](https://github.com/lightaprs/LightTracker-1.0/wiki/Cayenne-myDevices-Integration-with-Helium-Console)**
* **[Adding Helium Device on Cayenne myDevices](https://github.com/lightaprs/LightTracker-1.0/wiki/Adding-Helium-Device-on-Cayenne-myDevices)**
* **[How to Customize Cayenne Dashboard](https://github.com/lightaprs/LightTracker-1.0/wiki/How-to-Customize-Cayenne-Dashboard)**

Also if you attach an OLED display to your module, you can display data as follows: 

![image](https://user-images.githubusercontent.com/48382675/135902503-6077d1e4-2c8f-4144-ab18-1e46850085b2.png)

This sketch file is optimized for Adafruit_SSD1306 compatible 0.96 (128x64) Inch OLED Display Modules. So if you attach another Arduino compatible displays, you should install their libraries and modify the code accordingly.

Also check out the I2C pin order of the 0.96" Oled Display Modules before purchasing. Pin should be in VCC, GND, SCL and SDA order as follows. Should no start with GND.

![image](https://user-images.githubusercontent.com/48382675/135905307-4e3dacfc-2f86-4bcd-92db-b83c027ece9c.png) 