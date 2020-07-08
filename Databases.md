## List of databases within the  MySQL server:

### Overview
Purpose|MySQL table name
---|---
Paired devices|devices
conditions|conditions
general settings|settings
state history for charts and diagrams|history
generic GUI settings|guisettings
GUI user login data and user settings|guiusers


### devices
Name | Type | Description | Particularities | SQL specific
--- | --- | --- | --- | ---
id | int | makes client unique | automatic increment | NOT NULL AUTO_INCREMENT PRIMARY_KEY
name | text | device name | to be set by user | 
type | text | device type |  | NOT NULL
ipaddress | text | IP Address | gets updated on every interaction with the system | NOT NULL
lastact | bigint | last activity timestamp | gets updated on every interaction with the system | NOT NULL
pairtime | bigint | pair timestamp | never gets changed after pairing | NOT NULL
authcode | text | authentication code of the device | never gets changed | NOT NULL
data | text | A json encoded string containing all information about the client. |  | 

### history
Name | Type | Description | Particularities | SQL specific
--- | --- | --- | --- | ---
id | int | unique client id | same id as in table devices | NOT NULL
timestamp | bigint | timestamp of capture |  | NOT NULL
data | text | data as in table device field data |  | 

this table should be activated only if needed and should have some sort of control to not overflow storage

### conditions
Name | Type | Description | Particularities | SQL specific
--- | --- | --- | --- | ---
id | int | makes condition unique | automatic increment | NOT NULL AUTO_INCREMENT PRIMARY KEY
name | text | user choosable name for this condition |  | 
ifid | int | client id for condition | same id as in table devices | NOT NULL
ifvar | text | condition variable name |  | NOT NULL
ifvalue | text | condition variable value |  | NOT NULL
thenid | int | client id of following action device | same id as in table devices | NOT NULL
thenvar | text | condition variable name |  | NOT NULL
thenvalue | text | condition variable value |  | NOT NULL

### guiusers

Name | Type | Description | Particularities | SQL specific
--- | --- | --- | --- | ---
id | int | user id | automatic increment | NOT NULL AUTO_INCREMENT PRIMARY KEY
name | text | user name |  | NOT NULL
pass | text | password, hashed |  | NOT NULL
role | text | role of user, can be admin, user or guest |  | NOT NULL
color | text | user chosen gui color |  | 
