# ESP8266 GPS speedometer

A GPS speedometer for RC cars built with a Wemos D1 mini, a 64 x 48 OLED
shield and a GPS module. The sketch displays current speed in km/h, maximum
speed, satellite count and a configurable acceleration target.

![GPS speedometer](Resources/IMG_3372.JPG)

## Hardware

- Wemos D1 mini (ESP8266) and its 64 x 48 OLED shield
- GPS module; the original setup used a u-blox NEO-6M GY-GPS6MV2
- Momentary push button

The original wiring is:

| D1 mini | Connection |
| --- | --- |
| D1, D2, 3.3 V, GND | OLED shield |
| D6 (GPIO12) | GPS TX |
| D7 (GPIO13) | GPS RX |
| 5 V, GND | GPS power and ground |
| D3 (GPIO0), GND | Push button |

The button uses the ESP8266's internal pull-up. Check the power and logic
voltage requirements of your particular GPS module before connecting it.
GPIO0 is also a boot-mode pin, so leave the button released while powering
on or uploading the sketch.

## Software setup

1. Install the [Arduino IDE](https://www.arduino.cc/en/software/) and the
   [ESP8266 board package](https://github.com/esp8266/Arduino#installing-with-boards-manager).
2. Install [Adafruit GFX](https://github.com/adafruit/Adafruit-GFX-Library)
   and [TinyGPS++](https://github.com/mikalhart/TinyGPSPlus). The sketch also
   uses `SoftwareSerial` for the ESP8266.
3. Extract the font headers from `Fonts resource/GFX_fonts-master.zip` into
   the `Fonts` directory of your installed Adafruit GFX library, as described
   in `Fonts resource/install.txt`. In particular, the sketch requires
   `Fonts/Font5x7Fixed.h`.
4. Open `ESP8266-GPS-Digital-Speedo.ino` in the Arduino IDE. If the IDE asks
   to put it in a matching sketch folder, make sure the repository's
   `Adafruit_SSD1306.cpp` and `Adafruit_SSD1306.h` are in that same folder.
   The sketch uses this local, modified SSD1306 driver configured for the
   64 x 48 display, not the standard Adafruit SSD1306 library.
5. Select the appropriate D1 mini board and serial port, then verify and
   upload the sketch. The repository does not specify tested IDE or library
   versions, so compatibility with current releases is not established.

The sketch uses OLED I2C address `0x3C` and GPS serial speed `9600` baud.
These settings and the default target speed are in the sketch if your
hardware requires changes.

## Use

Power the device and give the GPS a view of the sky to acquire a fix. The
screen shows current speed, maximum speed since reset, satellite count and
the selected acceleration target, initially 30 km/h.

- **Short press, less than 2 seconds:** reset the maximum speed and re-arm
  the acceleration timer.
- **Long press, more than 3 seconds:** increase the target by 10 km/h,
  wrapping from 90 back to 10 km/h.
- A press between these thresholds has no action.

The timer starts when the integer GPS speed exceeds 1 km/h and stops when it
reaches the target. A dot to the left of the target indicates timing is in
progress; a dot to the right indicates it has stopped. **The displayed
acceleration time is not reliable in the current sketch:** its calculation
assigns `1` rather than the elapsed time. Resetting also does not clear the
displayed time. Speed readings depend on the GPS signal and update rate.

## References

- [Modified SSD1306 library for the 64 x 48 OLED](https://github.com/mcauser/Adafruit_SSD1306)
- [Additional GFX fonts](https://github.com/robjen/GFX_fonts)
- [Adafruit guide to using fonts](https://learn.adafruit.com/adafruit-gfx-graphics-library/using-fonts)
- Project inspiration: [ESP8266 and DS18B20](http://theelectromania.blogspot.it/2016/03/esp8266-esp-12e-nodemcu-and-ds18b20.html)
  and [ESP8266 GPS OLED sketch](https://github.com/mkconer/ESP8266_GPS/blob/master/ESP8266_GPS_OLED_Youtube.ino)
