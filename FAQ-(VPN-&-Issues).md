# FAQ / Frequently Asked Questions

## What Is DockSTARTer ?
DockSTARTer is a program that starts a bunch of different containers within a common framework to make it easy to install all your favorite apps and tools.

## Why does my LetsEncrypt proxy configuration for (insert app here) say one port, but I have to access it with another port?
Generally speaking, your configuration _does_ point to the port you specify, which is correct. DockSTARTer sets your app to 8080 on your internal network, but docker has a docker network as well. On _that_ network your app runs on the default port for the app! That is how containers like LetsEncrypt and Organizr (For example) communicate.


## VPNs
At the moment VPN is only available where we have found a easily configured container that runs as its own self contained unit. TransmissionVPN, SabNzbDVPN, DelugeVPN & rTorrentVPN are currently available.

The VPN containers require an adjustment to your host system:
```
echo "iptable_mangle" | sudo tee /etc/modules-load.d/iptable_mangle.conf
echo "tun" | sudo tee /etc/modules-load.d/tun.conf
sudo reboot
```

To check that you have been properly connected to your VPN when torrenting, you can use one of the below tools

* https://torguard.net/checkmytorrentipaddress.php
* http://www.doileak.com/
* http://ipmagnet.services.cbcdn.com/

### Using a VPN for Everything ?
If you require VPN on all connections it is recommended to install OpenVPN as you normally would ( in /etc/openvpn etc etc) and then having the Docker service started and stopped by the up / down scripts.

You can disable auto starting of the containers by disabling the docker service. On Ubuntu, I used 

`sudo systemctl disable docker`

My vpnup.sh consists of

```
#!/bin/bash
if [[ -L "/sbin/init" ]]; then
    systemctl start docker
else
    /etc/init.d/docker start
fi
```
and Down - 
```
#!/bin/bash
if [[ -L "/sbin/init" ]]; then
    systemctl stop docker
else
    /etc/init.d/docker stop
fi
```


* If you make changes to the `.env`ironment file, you will need to run the generator again. If you stop the OpenVPN service, thereby stopping Docker, the generation might not work. Start your OpenVPN service and run the generation again if it didn't work.
```
cd ~/.docker/compose
sudo ds -g

```

## System Requirements
### Supported Operating Systems
We imagine DockSTARTer will behave nicely on any of the systems mentioned in the "support map" section near the top [here](https://get.docker.com/). Your experiences with individual containers may vary though based primarily on the availability of the container for your hardware architecture.

A user reported issues installing on HypriotOS, a Debian based distro for ARM devices that has Docker included. It's installation of Docker was non standard and did not play nice. It was resolved [here](https://github.com/GhostWriters/DockSTARTer/wiki/FAQ-(VPN-&-Issues)#chmod-cannot-access-usrlocalbindocker-compose-no-such-file-or-directory) but personally I would recommend using a more vanilla distro.

In Raspbian, it may be necessary to set the absolute path for your configuration in the `.env`. If you don't know what that means, don't worry, it's covered in Getting Started, in this Wiki.

### Supported Hardware
Raspberry Pi or better? ARM architecture will be limited compared to x86_64 as far as app selection.
### Windows Support?
Have you considered a Virtual Machine? Windows 8.1 has VM support built in. This has some benefits over running the same programs on windows, it allows you to essentially "sandbox" all your apps and best of all, you'll have a reason to still be here!

[Read this guide here](https://www.windowscentral.com/how-run-linux-distros-windows-10-using-hyper-v) to get up and running with Linux essentially running as a app within Windows. Just remember to get the server ISO, Linux is generally pretty lean but an idle fresh install of Ubuntu (server) uses less than 200mb of memory and about 5gb minimum storage.

## WatchTower and Portainer: I didn't select them but they installed anyway?
They are installed by default and the below blurbs from their official documentation should explain why but you can disable either or both of them if you want. 

> [Watchtower](https://hub.docker.com/r/v2tec/watchtower/) is an application that will monitor your running Docker containers and watch for changes to the images that those containers were originally started from. If watchtower detects that an image has changed, it will automatically restart the container using the new image.

> [Portainer](https://hub.docker.com/r/portainer/portainer/) allows you to manage your Docker stacks, containers, images, volumes, networks and more! It is compatible with the standalone Docker engine and with Docker Swarm.

In short, Watchtower keeps your Containers up to date (at 4am) and Portainer gives you a WebGUI for starting and stopping Containers. Have a look, at `www.appropriateaddress.com:9000` .

## Reported Issues (incomplete :( )
### "chmod: cannot access '/usr/local/bin/docker-compose': No such file or directory"
A user of [HypriotOS](https://blog.hypriot.com/about/#hypriotos:6083a88ee3411b0d17ce02d738f69d47) on a Armv7 system reported the above error. Hypriot has Docker pre-installed and the standard install script doesn't work.

The immediate fix is the following 
```
sudo apt-get remove docker-compose
sudo apt-get install python-pip
sudo pip install docker-compose
```
After that try the generator again
```
sudo ds -g
```
And then launch with fingers crossed.

`sudo docker-compose up -d`

### Creating network "compose_default" with the default driver ERROR: could not find an available, non-overlapping IPv4 address pool among the defaults to assign to the network

This error can occur if your connected to a VPN while setting up the containers. Simply temporarily disconnect your VPN connection until the containers have been created and then reconnect again.

### Plex is telling me to login and then not directing me to the server I just set up, why?
Upon starting up Plex for the first time, it may be needed to follow these steps:
> **NOTE - You have 5 minutes from the time you generate your Claim Token to get Plex back up and running, so you may need to work fast!)**
1. Grab your Plex Claim Token from here: https://www.plex.tv/claim 
2. Edit ~/.docker/compose/.env
3. Set PLEX_CLAIM=    to use the claim token you generated from the link.
4. Kill the Plex container
5. Run `sudo ds -g`
6. Go back to http://x.x.x.x:32400/web (x.x.x.x being the IP of your Plex server) and you should be able to complete FTS.

### Deluge Reverse Proxy Info
If you too are running into issues with creating a reverse proxy config for Deluge, this should work. Put this in deluge.subfolder.conf: 
```
location /deluge {
	#auth_request /auth-admin;
	        proxy_pass http://deluge:8112/; # IP address of the VM host docker is running on
	        proxy_set_header X-Deluge-Base "/deluge/"; # Make SURE to include trailing slash here
	        add_header X-Frame-Options SAMEORIGIN;
	}
```
Then restart your LetsEncrypt Container, and in this case you should be able to access it via https://subdomain.appropriateaddress.com/deluge.

Also to note with Deluge (And other nginx configurations): If you are serving up your environment on a port OTHER than 80, you can use $http_host instead.
Example:
```
location /deluge {
	#auth_request /auth-admin;
	        proxy_pass http://deluge:8112/; # IP address of the VM host docker is running on
	        proxy_set_header X-Deluge-Base "/deluge/"; # Make SURE to include trailing slash here
                proxy_set_header X-Forwarded-Host $http_host;
	}
```

## Netdata
### Notifications
Add [health_alarm_notify.conf](https://github.com/netdata/netdata/blob/master/conf.d/health_alarm_notify.conf) to your netdata config directory. Populate the notification service(s) you want with login, tokens or similar that is applicable. Instructions found in [health_alarm_notify.conf](https://github.com/netdata/netdata/blob/master/conf.d/health_alarm_notify.conf).

Create health.d directory in netdata config directory. Add conf files from [health.d](https://github.com/netdata/netdata/tree/master/conf.d/health.d) for which modules you want alarms. Also note that one can remove specific alarms by commenting them in .conf files.

### Get CPU temp from raspberry pi
Netdata will not pick up cpu temp per default for raspberry pi. To activate chart for pi cpu temp add a file with name charts.d.conf in netdata config directory and add the following line.
>  sensors=force

### Get data for home assistant
To identify the correct data group and element to input in netdata home assistant component use http://yournetdataip:19999/api/v1/allmetrics?format=json

### Monitor services with netdata
Create python.d directory in netdata config directory. Add [httpcheck.conf](https://github.com/netdata/netdata/blob/39385d786d0f2fd1b1aa05b571150f988d895f93/conf.d/python.d/httpcheck.conf) to your python.d directory. Edit according to instructions in file, suggestion is to add after last line in conf file. See example below.
```
# This plugin is intended for simple cases. Currently, the accuracy of the response time is low and should be used as reference only.

Hydra:
    url: 'http://192.168.86.60:5076/nzbhydra/'
    timeout: 1
    redirect: no
    status_accepted:
        - 200
    regex: '.*hydra.*'

Ombi:
    url: 'http://192.168.86.60:3579/ombi/landingpage'
    timeout: 1
    redirect: yes
    status_accepted:
        - 200
    regex: '.*ombi.*'
```
You will now get charts in netdata for ombi and hydra. Please add your ip and ports accordingly.

To get alarms add [httpcheck.conf](https://github.com/netdata/netdata/blob/master/conf.d/health.d/httpcheck.conf) to your health.d directory. Dont forget to comment the unwanted alarms. Slow response alarm can be quite annoying.

### Netdata badges
Coming soon.

### PiHole
If you receive error messages about port conflicts with PiHole and port 53 you may need to edit `/etc/systemd/resolved.conf` and set `DNSStubListener=no` and then run `sudo systemctl restart systemd-resolved`