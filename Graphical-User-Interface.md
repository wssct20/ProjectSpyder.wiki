This page explains the functionality of the GUI.

## Login
You will only need to login, if you have [created a user](#create-a-user) beforehand.

If you have to login, enter your username and password.

# Main page

On your main page you will see the navigation bar above
and tiles containing information of the connected clients.

## Devices

On the navigation bar, select `Devices`.

You will now see a list of connected devices.

### Connect a device

You will not need to connect clients manually 
as clients in the same network will automatically find the server 
and pair themselves up.

You will only need to [configure the device](#Device-Configuration).

### Device Configuration

On the device you want to configure, select `Manage`.

You now are able to configure your client.

If the client has provided his configuration properly, you can overwrite his data and settings here.

You can also give him a name.

#### Remove a client

Lastly you can click `Delete` to disassociate the client from the system.

You should disconnect the client from the power beforehand, 
else it will pair up automatically again.

## Conditions

In every smart home configuration you will want to have actors act upon sensor input.

At the moment, conditions aren't very complex
and will only allow for simple if-then actions.

On the navigation bar, select `Conditions`.

You will now see all currently active conditions.

### Create a condition

Below the conditions list, 
you can see a form for creating conditions.

Conditions are as simple as: 
If this devices variable is this,
let this devices variable be set to this.

With the form you can fill in all `IF` parameters 
and all `THEN` parameters to create a condition.

### Edit conditions

Next to an existing condition, press `Edit`.

You now will be able to edit the condition in the same form 
which is used to (create conditions)[#Create-a-condition]

#### Delete conditions

Next to an existing condition, hit `Delete`.

Your condition is now in Android Hell.

## Usermanagement

On the navigation bar, select `Usermanagement`.

You now see all users.

At the moment all created users are admins
and have the same privileges.

If there are no users setup,
the GUI is available without login.

### Create a user

To create a user just fill out the details in the `Create User` section.

### Delete a user

Next to the user you want deleted, press the `Delete` button.

## Additional Information

On the navigation bar, you will also find a link to our [[GitHub Repository|https://github.com/wssct20/ProjectSpyder]], 
as well as the logout button