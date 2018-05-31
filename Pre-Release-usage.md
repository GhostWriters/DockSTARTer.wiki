`sudo apt-get install git`

`sudo git clone https://github.com/GhostWriters/DockSTARTer /opt/DockSTARTer`

`cd /opt/DockSTARTer`

`sudo bash docker-install.sh`

Wait for it to return to a prompt saying you will need to logout and back in for groups to take effect.

`sudo reboot`

Once rebooted

`cd /opt/DockSTARTer/compose`

`cp .env.example .env`

``cp mypc.conf.example `hostname`.conf``

You need to edit both of those new created files.

``sudo nano `hostname`.conf``

`sudo nano .env`

You will need to fill out all the blanks for the relevant apps you'll be using, and pretty much everything up top (except the email server stuff if you don't turn on email notifications with watchtower)