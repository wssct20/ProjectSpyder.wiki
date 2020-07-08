## List of databases within the  MySQL server:

Purpose|MySQL table name
---|---
Paired devices|devices
conditions|conditions
general settings|settings
state history for charts and diagrams|history
generic GUI settings|guisettings
GUI user login data and user settings|guiusers


table devices:
Name|id|name|type|ipaddress|lastact|pairtime|authcode|data
---|---|---|---|---|---|---|---|---
Type|int|text|text|text|bigint|bigint|text|text
Description|makes client unique|device name|device type|IP Address|last activity timestamp|pair timestamp|authentication code of the device|A json encoded string containing all information about the client.
Particularities|automatic increment|to be set by user||gets updated on every interaction with the system|gets updated on every interaction with the system|never gets changed after pairing|never gets changed|
SQL specific|NOT NULL||NOT NULL|NOT NULL|NOT NULL|NOT NULL|NOT NULL||AUTO_INCREMENT|PRIMARY KEY

table history:
Name|id|timestamp|data
---|---|---|---
Type|int|bigint|text
Description|unique client id|timestamp of capture|data as in table device field data
Particularities|same id as in table devices||
SQL specific|NOT NULL|NOT NULL|

table conditions:
Name|id|name|ifid|ifvar|ifvalue|thenid|thenvar|thenvalue
---|---|---|---|---|---|---|---|---
Type|int|text|int|text|text|int|text|text
Description|condition id|user choosable name for this condition|client id for condition|condition variable name|condition variable value|client id of following action device|condition variable name|condition variable value|makes condition unique
Particularities|automatic increment||same id as in table devices|||same id as in table devices||
SQL specific|NOT NULL AUTO_INCREMENT PRIMARY KEY||NOT NULL|NOT NULL|NOT NULL|NOT NULL|NOT NULL|NOT NULL


table guiusers:
Name|id|name|pass|role|color
---|---|---|---|---|---
Type|int|text|text|text|text
Description|user id|user name|password, hashed|role of user, can be admin, user or guest|user chosen gui color
Particularities|automatic increment||||
SQL specific|NOT NULL AUTO_INCREMENT PRIMARY KEY|NOT NULL|NOT NULL|NOT NULL|
