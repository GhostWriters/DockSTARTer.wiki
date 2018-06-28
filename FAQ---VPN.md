# FAQ / Frequently Asked Questions

## What Is DockSTARTer ?
DockSTARTer is a program that starts a bunch of different containers within a common framework to make it easy to configure all your favorite apps and tools. 

## VPNs
At the moment VPN is only available where we have found a easily configured container that runs as its own self contained unit. Transmissionvpn, SabNzbDVPN, DelugeVPN & rTorrentVPN are currently available in the VPN branch but please beware that whilst the whole project is in pre-release, some branches are more beta than others.

### Using a VPN for Everything ?
In my humble opinion, and I am not the author of this software, but at this stage I recommend installing OpenVPN as you normally would ( in /etc/openvpn etc etc) and then having the Docker service started and stopped by the up / down scripts.

You can disable auto starting of the containers by disabling the docker service. On Ubuntu, I used 

`sudo systemctl disable docker`

My vpnup.sh consists of

`#!/bin/bash`

& one of the two following lines

`systemctl start docker`

`/etc/init.d/docker start`

and Down - 

`#!/bin/bash`

`systemctl stop docker`

or

`/etc/init.d/docker stop`

## System Requirements
### Supported Operating Systems
Linux! I'm running it on Ubuntu Server 18.04 LTS. We assume it will work on most flavors of Linux that are reasonably recent but especially anything Ubuntu or Debian related.
### Supported Hardware
Anything Ubuntu runs on? Two gigs of RAM is nicer than one?
### Windows Support?
Have you considered a Virtual Machine? Windows 8.1 has VM support built in. This has some benefits over running the same programs on windows, it allows you to essentially "sandbox" all your apps and best of all, you'll have a reason to still be here!

[Read this guide here](http://www.dereferer.org/?https://www.windowscentral.com/how-run-linux-distros-windows-10-using-hyper-v) to get up and running with Linux essentially running as a app within Windows. Just remember to get the server ISO, Linux is generally pretty lean but an idle fresh install of Ubuntu (server) uses less than 200mb of memory and about 5gb minimum storage.
