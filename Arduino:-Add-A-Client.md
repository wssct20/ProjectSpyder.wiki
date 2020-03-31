## Add the new client to our Arduino Code

1. Insert your type in line 17 of `Arduino.ino` at the last position in the String `typesstring`. Each type name must be 25 characters long and may only consist of lower case letters.

2. In `void setup()` you also need to insert your new type at the last position in the type switch:  
   ```C++
   case n:
     TYPEsetup();
     break;
   ```
   You need to replace `n` with the next number. Then replace `TYPE` with the name of your new type.

3. In `void loop()` you also need to insert your new type at the last position in the type switch:  
   ```C++
   case n:
     TYPEloop();
     break;
   ```
   You need to replace `n` with the next number. Then replace `TYPE` with the name of your new type.

## Integrating the client into the system
1. Make sure that the file name of the new client matches the structure:  
   ```
   TYPE.ino
   ```
   You need to replace `TYPE` with the name of the new type.  
   Also make sure that the file is located in the folder `Arduino`.

2. In the file of the type you must call the function `TYPEsetup()` and `TYPEloop()`. In `TYPEsetup()` you need to set the client specific json structure:  
   ```C++
   jsonstructure = "YOURJSONSTRUCTURE";
   ```
   You must replace `YOURJSONSTRUCTURE` with your own basic structure. See [ProjectSpyder Interface Specification](../wiki/Server-Interface) for more information.

## Functions you have to / can interact with

### `getdata()`
#### Description
Returns all data the server has from this client. Actuators must use this function to get the current data.

#### Syntax
`serverdata = getdata()`

#### Parameters
None

#### Returns
All data that the server has from this client. Data type: `String`.

### `putdata()`
#### Description
Sends data to the server. The server will overwrite all its known data with the newly sent data. Make sure that the data is sent in JSON format. See [ProjectSpyder Interface Specification](../wiki/Server-Interface) for more information.

#### Syntax
`putdata(data)`

#### Parameters
`data`: JSON formatted data to be sent to the server. Allowed data types: `String`.

#### Returns
Nothing

### `updatedata()`
#### Description
Sends data to the server. The server only overwrites the newly sent data. Make sure that the data is sent in JSON format. See [ProjectSpyder Interface Specification](../wiki/Server-Interface) for more information. Sensors must use this function to send the current data.

#### Syntax
`updatedata(data)`

#### Parameters
`data`: JSON formatted data to be sent to the server. Allowed data types: `String`.

#### Returns
Nothing

### `lightsleep()`
#### Description
Pauses the program for the amount of time (in seconds) specified as parameter. If the pause is longer than 10 seconds the ESP32 will go to light sleep. Use this function instead of `delay()`.

#### Syntax
`lightsleep(s)`

#### Parameters
`s`: The number of seconds to go to lightsleep. Allowed data types: `int`.

#### Returns
Nothing

### `lightsleepgpio()`
#### Description
Pauses the program for the amount of time (in seconds) specified as parameter. If the pause is longer than 10 seconds the ESP32 will go to light sleep. The delay is also stopped when a GPIO specified as a parameter is triggered.

#### Syntax
`lightsleepgpio(s, p, t)`

#### Parameters
`s`: The number of seconds to go to lightsleep. Allowed data types: `int`.
`p`: The number of the pin which enables the wakeup. Allowed data types: `int`.
`t`: The triggerlevel of the pin for wakeup. Allowed data types: `bool`.

#### Returns
Nothing

### `lightsleeptouch()`
_This funktion maybe will be there soon._

### `hibernate()`
#### Description
Go to hibernation for the amount of time (in seconds) specified as parameter. When the ESP32 wakes up, it resets.

#### Syntax
`hibernate(s)`

#### Parameters
`s`: The number of seconds to go to hibernation. Allowed data types: `int`.

#### Returns
Nothing

## Global variables you have to / can use

### `requesttimeout`
#### Description
The server returns a requesttimeout with every request. The functions `getdata()` and `updatedata()` and `updatedata()` store this in the variable `requesttimeout`.

#### Data type
`int`

#### Use
At the end of `TYPEloop()` you should start the function `lightsleep` with the number of seconds stored in `requesttimeout`.

### `jsonstructure`
#### Description
The server requires a basic structure of the client-specific JSON format when connecting. The function `pair()`, which is called if the client does not have a valid authcode, sends the basic structure stored in the variable `jsonstructure` to the server.

#### Data type
`String`

#### Use
In `TYPEsetup()` you have to write the client-specific JSON structure into the variable `jsonstructure`.


---
To get more information about the server communication look at [ProjectSpyder Interface Specification](../wiki/Server-Interface).