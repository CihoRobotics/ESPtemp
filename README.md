This is my open source, super easy 3 in 1 esp32 temperature, humidity and pressure sensor. All these work with Home Assistant via wifi.



Here are the ingredients for ESPtemp:

- ESP32 C3 supermini
- mini breadboard
- AHT20+BMP280 i2c sensor
- some breadboard wires

and of course:
- the 3d printed parts 😉



---------------------------------------------------------------------------------------------------
# Step-by-step guide to build your ESPtemp:

1.
Connect your AHT20+BMP280 sensor and esp32 C3 supermini with the breadboard wires onto the breadboard.

The default pins are these:
- VCC: 3V3
- GND: GND
- SDA: GPIO 4
- SCL: GPIO 5
(but feel free to choose another pins if you'd like 😄)



2.
1.Put the code from my repo to the ESPHome Builder on Home Assistant
2.Change the wifi and password to your routers wifi and password
3.If you would like: change the password or name of the fallback Accesspoint
(4.And if you have different GPIO pins for the sensor, go ahead and change them too)
- Finally, compile it and flash it to your esp32 with  https://web.esphome.io/.



3.
If all these steps work and your device shows up on the discovery page in home assistant (and set up and can read the real infos), 
then you are ready to make it more aesthetically pleasing and 3d print the parts here on makerworld or printables:
- Makerworld: https://makerworld.com/en/models/3991863-esp-temp#profileId-4663267 
- Printables: https://www.printables.com/model/1993313-esptemp-v1 

- And that's it, enjoy your new 3 in 1 fully local ESPtemp 🎉
- Also, star this repo to support my work, pleaseeeeee🥺
