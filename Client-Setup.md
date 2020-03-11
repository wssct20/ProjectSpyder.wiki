## Client Setup

Add a file named `WifiCredentials.h` inside the folder `Arduino`. Put these contents inside it:
```
const char * ssid = "WIFISSID";
const char * password = "WIFIPASSWORD";
const char * serverhostname = "SERVERHOSTNAMEORIPADDRESS";
```
You need to replace `WIFISSID` with the SSID of your wifi network. 
Then replace `WIFIPASSWORD` with the according password.
You also need to replace `SERVERHOSTNAMEORIPADDRESS` with the server hostname or the IP Address of the server, 
if the Router is not capable of forwarding such requests. 
Most of the time the hostname will work just fine.
If you are using an IP address though, please ensure it is static.
