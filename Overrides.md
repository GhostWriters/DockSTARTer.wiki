# Overrides
The YML files included with DockSTARTer are NOT meant to be modified and will be updated by the repo from time to time. If you would like to make some adjustments the best way is to use an override file.

The DockSTARTer generator will look in your `~/.docker/compose/.apps/APPNAME/` folders for files called `APPNAME.override.yml` (ex: `~/.docker/compose/.apps/sonarr/sonarr.override.yml`). Anything you set in an `APPNAME.override.yml` file will be merged in and take priority over the regular configurations.

* **Your override YML must include ALL the volumes in the default YML.** If you want to change Sonarr's TV folder, you must still list the Download folder as well. Otherwise, Compose will interpret that as you not wanting the volume at all.
* If you want the container to be able to look in two different locations, for the same share, you can mount it twice in the override, but one of them must be the same as in the default. This can be useful if for instance, you want to use a container that refuses to mount in a default location, for instance, `ecko/utorrent` insists that downloads be in `/utorrent/data`. So if you were to map `/utorrent/data` to `/downloads` in Sonarr as
 well, Sonarr would be able to retrieve files from both `utorrent` and `NZBGet`. Otherwise, path mapping in Sonarr would be necessary.
You can create an override from scratch, but the ~~easiest~~ **best** way to get started will be to copy the `APPNAME.yml` file to `APPNAME.override.yml`. Ex:

```
cd ~/.docker/compose/.apps/sonarr/
cp sonarr.yml sonarr.override.yml
nano sonarr.override.yml
```

Then edit the file to include your tweaks. Anything that is already in the original file that you wish to keep does not need to be included in your override file, but you MUST keep the nesting/indentation!

***

### Good Example:
```
services:
  sonarr:
    image:           binhex/arch-sonarr
    volumes:
      - /etc/localtime:/etc/localtime:ro
      - ${DOWNLOADSDIR}:/data
      - ${MEDIADIR_TV}:/media
      - ${MEDIADIR_TV}:/tv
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
      - ${MEDIADIR_TV}:/media
      - ${MEDIADIR_TV}:/tv
```
Notice that some values are overwritten while others are combined.
[Compose](https://docs.docker.com/compose/) has read only one `${DOWNLOADSDIR}` and so overridden the default path of `/downloads` with `/data`.

However, it has seen _two_ listings for ${MEDIADIR_TV} so mapped them both.

***

### Bad Example
```
image:           binhex/arch-sonarr
volumes:
  - /etc/localtime:/etc/localtime:ro
  - ${DOWNLOADSDIR}:/data
  - ${MEDIADIR_TV}:/media
```

In this example the main problem is simply that the YaML snippet isn't formatted correctly. It reads indentation similarly to Python, it won't assume indenting. The `volumes` line (and everything below) should be indented out another two spaces.