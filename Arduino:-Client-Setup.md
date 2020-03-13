This section explains how to setup and use our supplied Arduino Code.

After setup you can look at 
[[how to connect peripherals to the client|Arduino:-Connect-peripherals-to-the-Clients]] 
or [[how to add a client yourself using our code|Arduino:-Add-A-Client]].

## Add the Wifi Credentials

Add a file named `WifiCredentials.h` inside the folder `Arduino`. Put these contents inside it:
```C++
const char * ssid = "WIFISSID";
const char * password = "WIFIPASSWORD";
const char * serverhostname = "SERVERHOSTNAMEORIPADDRESS";
```
You need to replace `WIFISSID` with the SSID of your wifi network. 
Then replace `WIFIPASSWORD` with the according password.
You also need to replace `SERVERHOSTNAMEORIPADDRESS` with the server hostname or the IP Address of the server, 
if the Router is not capable of forwarding such requests. 
Most of the time the hostname will work just fine. 
If you do not know what to enter here, use `SpyderHub`, as this is the default hostname of the server.

## Adjusting the code

You can adapt the code to your use in a few lines:

### General Adjusments

1. `const String type = "TYPE";` in line 5 of `Arduino.ino`  
   Here you must enter the type of your client. Replace for that `TYPE` with the name of your type. E.g. `const String type = "button";` for a Button.
2. `#define debugmode` in line 7 of `Arduino.ino`  
   Here you can enable the debugmode for some more debug information at the Serial Monitor of the Arduino IDE. If you want to enable it make sure that line 7 says `#define debugmode`, if you want it disabled `//#define debugmode`.
3. `#define reset_authcode` in line 8 of `Arduino.ino`  
   This line must say `//#define reset_authcode`.  
   If you need to remove the authcode for some reason (e.g. you want to use ESP32 for another project) this line must say "#define reset_authcode". Warning: If you have activated the reset function the program only resets the authcode.

### Client Specific Adjustments

#### Button

System internal Name: `button`
1. `#define buttonPin 4` in line 2 of `button.ino`  
   Here you need to enter the pin to which your button is connected.

#### LED

System internal Name: `led`
1. `#define led_pin 5` in line 2 of `led.ino`  
   Here you need to enter the pin to which your led is connected.

#### RGB-LED

System internal Name: `rgbled`
1. `const int pins[] = {19, 18, 5};` in line 2 of `rgbled.ino`  
   Here you need to enter the pins to which your led is connected.  
   The first digit of the Array contains the pin of the red channel,  
   the second digit the pin of the green channel,  
   and the third digit the pin of the blue channel.

#### Addressable RGB-LED Strip

System internal Name: `addressablergbledstrip`
1. `#define datapin 5` in line 3 of `addressablergbledstrip.ino`  
   Here you need to enter the pin which transmits the data to your led-strip.
2. `#define ledcount 60*5` in line 4 of `addressablergbledstrip.ino`  
   Here you need to enter the number of your leds at the led-strip.

#### Color Sensor

System internal Name: `rgbdetect`
1. `#define detectledpin 23` in line 15 of `rgbdetect.ino`  
   Here you need to enter the pin to which your sensor led is connected.

#### Rotation Sensor

System internal Name: `rotation`

You do not need to make any adjustments here.

#### Temperature Sensor

System internal Name: `temperature`
1. `#define datapin 5` in line 3 of `temperature.ino`  
   Here you need to enter the pin which transmits the data to your sensor.

#### Digital Output

System internal Name: `digitaloutput`
1. `#define output_pin 5` in line 2 of `digitaloutput.ino`  
   Here you need to enter the pin which you want to control.

---
There are already ideas for more clients, we will see what the future brings.