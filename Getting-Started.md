### Update and reboot your system
```
sudo apt-get update
sudo apt-get dist-upgrade
sudo reboot
```
These commands may need to be run separately. Please complete all of these steps before attempting to use DockSTARTer for the first time.

### Clone the repo
```
sudo apt-get install git
git clone https://github.com/GhostWriters/DockSTARTer ~/.docker
```
This downloads DockSTARTer to your machine.

### Run DockSTARTer
```
sudo bash ~/.docker/main.sh
```
From here you have a few options. The first one you should choose is `Install Dependencies`. At the end of this you will be prompted to reboot (required). When you return from the reboot run DockSTARTer again and select `Configure Applications`. You will be guided through selecting apps and starting the app containers.

### Updating DockSTARTer
Run DockSTARTer as instructed above and select the `Update DockSTARTer` option. After completing this it is a good idea to also rerun `Install Dependencies` separately.

### Coming Soon
Additional options will be added to the menu in the future. Some things already in the works are `Prune Docker System` and potentially separating `Configure Apps` into two parts.

### Advanced Usage (command line)
Please see our [Getting Started (Pre-UI)](https://github.com/GhostWriters/DockSTARTer/wiki/Getting-Started-(Pre-UI)) and [Getting Technical](https://github.com/GhostWriters/DockSTARTer/wiki/Getting-Technical) pages.