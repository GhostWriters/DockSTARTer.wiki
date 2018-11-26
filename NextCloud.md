If you are running the DockSTARTer Nextcloud container behind a LetsEncrypt Reverse gateway, you may need to add a extra line to the Nextcloud config.php file so it can find it.

you will be able to access the web page all OK, but any apps may timeout or return an invalid Password

add run the command and add the line to the the config.php file and before the );

```
nano /config/www/nextcloud/config/config.php

'overwritehost' => 'hostname', 
```
where your 'hostname' is the URL you use to access your nextcloud web interface, make sure you include the comma at the end 

this will allow the apps to pass the username/password through to the application