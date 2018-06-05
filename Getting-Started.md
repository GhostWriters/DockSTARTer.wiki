> As of 6/1/2018 these instructions are for use with the pre-release of DockSTARTer.

> NOTICE: ARM should be working now, please test and let us know via gitter or by opening an issue if it doesn't work for you.

```
sudo apt-get install curl git
git clone https://github.com/GhostWriters/DockSTARTer ~/.docker
cd ~/.docker
sudo bash docker-install.sh
```

Wait for it to return to a prompt saying you will need reboot.

`sudo reboot`

Once rebooted

```
cd ~/.docker/compose
cp .env.example .env
```

You need to edit the new file.

`nano .env`

You will need to fill out all the blanks for the relevant apps you'll be using, and pretty much everything in the Universal section (the EMAIL_SERVER_ lines are currently only used if you enable notifications from Watchtower)

The last step is to run
 
`bash generate-yml.sh`
 
which will start all your containers.

If you make any changes to your env file you need to return `bash generate-yml.sh` which will rebuild only the affected containers.

To update DockSTARTer
```
cd ~/.docker
git pull
sudo bash docker-install.sh
```

Special Note: If you were using DockSTARTer before 6/5/2018 you will need to view the new `.env.example` file and make sure your `.env` file has all the new lines (easiest thing is probably to copy your changes into the new example and overwrite your original `.env` file).