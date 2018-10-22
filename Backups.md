DockSTARTer menu has an option for `Backup Config`, or you can use `sudo ds -b <min/med/max>` to create backups.

> Min: Backs up your .env file

> Med: Backs up your .env file and the config folder for any enabled app

> Max: Backs up your .env file and any config folder found in your DOCKERCONFDIR. Apps will be stopped before running a backup and started after completing a backup.

Med and Max also support pre/post commands in between each app (so you could disable uptime monitors for example)
Min, Med, and Max support pre/post commands for the entire run. These commands can be set in `.env`

It is recommended to setup a cron job using `sudo crontab -e` and adding a line like
```
0 2 * * * /home/<USER>/.docker/main.sh -b <min/med/max>
```
Which would make a daily backup at 2 AM.

The backup function is strongly borrowed from [http://www.pointsoftware.ch/en/howto-local-and-remote-snapshot-backup-using-rsync-with-hard-links/](http://www.pointsoftware.ch/en/howto-local-and-remote-snapshot-backup-using-rsync-with-hard-links/) which has sections explaining how the `rsync` process works, including information about hard links (backups don't take up as much space as you think!)