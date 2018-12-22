## What Is DockSTARTer ?
DockSTARTer is a program that starts a bunch of different containers within a common framework to make it easy to install all your favorite apps and tools.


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


## General troubleshooting help
You can see the (quite helpful) logs of each container with a Quick action in Portainer:
![Portainer log quick action](https://gist.github.com/juligreen/aaf72244b8b4a9c09fc80112ba25e79d/raw/05b94051569fa4fc3c73593069de6293af5dfa50/Portainer%2520quick.PNG)


## Reported Issues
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
sudo ds -c
```

### Creating network "compose_default" with the default driver ERROR: could not find an available, non-overlapping IPv4 address pool among the defaults to assign to the network

This error can occur if your connected to a VPN while setting up the containers. Simply temporarily disconnect your VPN connection until the containers have been created and then reconnect again.


### Starting containers and getting the following or a similar error message: "listen udp 0.0.0.0:5353: bind: address already in use"
As you could probably guess this means an application (most likely plex) is trying to use a port that is already in use.
You can check which application it is with:
```
sudo lsof -i :<myport>
```
So in this example it would be:
```
sudo lsof -i :5353
```
which will show you that Google Chrome is using the port you need. In this case you could just close Chrome, but there may be applications you need to uninstall for this to work properly.