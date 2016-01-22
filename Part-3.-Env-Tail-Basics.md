The Env Tail is basically made of 3 sensors - temperature + humidity, light, and pressure. So there are 3 libraries you need to include and 3 hardware connections you need to initialize.

If you look at **envTailDevice.nut** in this Github repo ([https://github.com/InitialState/electric-imp-streaming/blob/master/envTailDevice.nut](https://github.com/InitialState/electric-imp-streaming/blob/master/envTailDevice.nut), you'll notice the required libraries on lines 3-5:
```
#require "Si702x.class.nut:1.0.0"
#require "APDS9007.class.nut:1.0.0"
#require "LPS25H.class.nut:1.0.0"
```
The actual initialization of these sensors occurs on lines 15-30. These lines tell the libraries which pin or i2c connector the sensor is attached to and are specific to the Env Tail's layout.

They are separated by temperature/humidity sensor:
```
hardware.i2c89.configure(CLOCK_SPEED_400_KHZ);
local tempHumidSensor = Si702x(hardware.i2c89);
```
Pressure sensor:
```
local pressureSensor = LPS25H(hardware.i2c89);
pressureSensor.enable(true);
```
And light sensor:
```
local lightOutputPin = hardware.pin5;
lightOutputPin.configure(ANALOG_IN);

local lightEnablePin = hardware.pin7;
lightEnablePin.configure(DIGITAL_OUT, 1);

local lightSensor = APDS9007(lightOutputPin, 47000, lightEnablePin);
```
Lastly, on lines 33 and 34, we are initializing the built-in LED on the Env Tail so that we can flash it every time a reading is taken from the sensors:
```
local led = hardware.pin2;
led.configure(DIGITAL_OUT, 0);
```
We can read from the sensors using the read() method seen inside the function **getReadings()** starting on line 39.

It's time to send the device data to the Agent so we can access it from the web!

[<< Part 3: The Tail](Part-3.-The-Tail) - [Part 4: Putting it All Together >>](Part-4.-Putting-it-All-Together)