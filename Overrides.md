> **This page has been merged with the [Getting Technical](https://github.com/GhostWriters/DockSTARTer/wiki/Getting-Technical) page in the [Overrides](https://github.com/GhostWriters/DockSTARTer/wiki/Getting-Technical#overrides) section of the Wiki. This page is incomplete and out of date and sometimes just wrong.**

The yml files included with DockSTARTer are NOT meant to be modified and will be updated by the repo from time to time. If you would like to make some adjustments the best way is to use an override file.

The DockSTARTer generator will look in your `~/.docker/compose/.apps/APPNAME/` folders for files called `APPNAME.override.yml` (ex: `~/.docker/compose/.apps/sonarr/sonarr.override.yml`). Anything you set in an `APPNAME.override.yml` file will be merged in and take priority over the regular configurations.

You can create an override from scratch, but the easiest way to get started will be to copy the `APPNAME.yml` file to `APPNAME.override.yml`. Ex:
```
cd ~/.docker/compose/.apps/sonarr/
cp sonarr.yml sonarr.override.yml
nano sonarr.override.yml
```
Then edit the file to include your tweaks. Anything that is already in the original file that you wish to keep does not need to be included in your override file, but you MUST keep the nesting/indentation!

***

Good Example:
```
services:
  sonarr:
    image:           binhex/arch-sonarr
    volumes:
      - /etc/localtime:/etc/localtime:ro
      - ${DOWNLOADSDIR}:/data
      - ${MEDIADIR_TV}:/media
```
When merged with the included files this will result in:
```
version:             "3.6"
services:
  sonarr:
    image:           binhex/arch-sonarr
    container_name:  sonarr
    restart:         always
    network_mode:    ${SONARR_NETWORK_MODE}
    environment:
      - PGID=${PGID}
      - PUID=${PUID}
      - TZ=${TZ}
    volumes:
      - /etc/localtime:/etc/localtime:ro
      - ${DOCKERCONFDIR}/sonarr:/config
      - ${DOWNLOADSDIR}:/data
      - ${DOWNLOADSDIR}:/downloads
      - ${MEDIADIR_TV}:/media
      - ${MEDIADIR_TV}:/tv
```
Notice that some values are overwritten while others are combined.

***

Bad Example: (not properly nested inside `services:` and `sonarr:`)
```
image:           binhex/arch-sonarr
volumes:
  - /etc/localtime:/etc/localtime:ro
  - ${DOWNLOADSDIR}:/data
  - ${MEDIADIR_TV}:/media
```