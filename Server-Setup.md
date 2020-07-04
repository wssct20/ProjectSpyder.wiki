## Server Setup
The software uses the Apache2 webserver with PHP enabled and a MySQL Server.
This software is intended to be run on a dedicated server, 
for example a Raspberry Pi.

The webserver should only run this software.
If you want to run several applications through that webserver, 
please ensure yourself that all of them work alongside each other.

First of, install the required programs:
```
sudo apt install apache2 mysql php php-mysql git
sudo a2enmod php*
```

It runs on Apache2 in the root web folder using a symlink to a git clone of the project.
You may need to run the following commands as root or change the permissions of affected folders.

The following shell commands will create a script file named `updatefromgit.sh`, 
which should be run every once in a while to update to the current version.
You need to run the created script at least once to get the latest files.
```sh
cd /var/www
ln -s -T /var/www/ProjectSpyder html
echo '#!/bin/sh' > updatefromgit.sh
echo "cd /var/www" >> updatefromgit.sh
echo "git clone https://github.com/wssct20/ProjectSpyder.git tmp" >> updatefromgit.sh
echo "cp -rv tmp/. ProjectSpyder/" >> updatefromgit.sh
echo "rm -rfv tmp" >> updatefromgit.sh
chmod +x updatefromgit.sh
./updatefromgit.sh
```

To set up apache2 run these commands as root:
```sh
echo '<VirtualHost *:80>' > /etc/apache2/sites-available/ProjectSpyder.conf
echo ' ServerAdmin webmaster@localhost' >> /etc/apache2/sites-available/ProjectSpyder.conf
echo ' DocumentRoot /var/www/html' >> /etc/apache2/sites-available/ProjectSpyder.conf #will be changed soon
echo ' DirectoryIndex index.php index.html' >> /etc/apache2/sites-available/ProjectSpyder.conf
echo ' <Directory /var/www/>' >> /etc/apache2/sites-available/ProjectSpyder.conf
echo '  Options Indexes FollowSymLinks' >> /etc/apache2/sites-available/ProjectSpyder.conf
echo '  AllowOverride All' >> /etc/apache2/sites-available/ProjectSpyder.conf
echo '  Require all granted' >> /etc/apache2/sites-available/ProjectSpyder.conf
echo ' </Directory>' >> /etc/apache2/sites-available/ProjectSpyder.conf
echo ' #ErrorLog ${APACHE_LOG_DIR}/error.log' >> /etc/apache2/sites-available/ProjectSpyder.conf
echo ' #CustomLog ${APACHE_LOG_DIR}/access.log combined' >> /etc/apache2/sites-available/ProjectSpyder.conf
echo '</VirtualHost>' >> /etc/apache2/sites-available/ProjectSpyder.conf
a2dissite * # only if needed, ensure to disable default, will change soon to be working alongside other systems
a2ensite ProjectSpyder
systemctl reload apache2
```

crontab makes it easy to keep up to date:
```
@reboot sleep 15 && sh /var/www/updatefromgit.sh
# sleeping 15s to ensure network is up
```

To ensure the Server is reachable, we use NETBIOS and/or DNS of the router.
For this you will need to configure your router and set the machines hostname to the correct one.
```sh
sudo hostname SpyderHub
```
If you are using Raspbian, you might need to run `raspi-config` and change the hostname in there.

After that you need to setup the MySQL Server. This will not be explained here.
The MySQL Server needs an user and a database, which the user has full access to.

You will need to configure ProjectSpyder to use the MySQL Server.
To do this you need to place a file named `credentials.php` into the webroot. Don't worry, its not accessible from outside.
It needs to contain these lines:
```php
<?php
$sqluser = "username";
$sqlpass = "password";
$sqldbname = "ProjectSpyder";
$sqlhost = "localhost";
?>
```
You need to replace `sqluser` with the username of the MySQL Server. Then do the same for the password.
The `sqldbname` parameter defines the name of the Database in the MySQL Server.
Please ensure its possible for the user to log in and modify everything within the database.

__IMPORTANT:__ Remember to change your machines default password!

Please restart your machine and ensure everything is started correctly.

Your SpyderHub should be all setup and ready now.
Head over to [spyderhub.local](http://spyderhub.local/) to manage your smart home server.