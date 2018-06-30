# Advanced Settings

* _Please note that much of the documentation below will not be necessary once the planned GUI is implemented_

### How Does DockSTARTer Work?

DockSTARTer works by generating the configuration that **[Compose](https://docs.docker.com/compose/)** uses.
> Compose is a tool for defining and running multi-container Docker applications. To learn more about Compose refer to the following [documentation](https://docs.docker.com/compose/).

_Compose_ works by reading [YAML (*.yml)](https://en.wikipedia.org/wiki/YAML#Example) configuration files with the paths, ports and paramters each Container should run with.

## YML Files
* **DO NOT EDIT THESE FILES DIRECTLY.** _Overriding_ these settings is easy but you must create a new file first. See the section, _Overrides_, below.

YML files are akin to XML files and below is an example:
```
version:             "3.6"
services:
  sonarr:
    image:           containers_author/sonarr
    container_name:  sonarr
    restart:         always
    environment:
      - PGID=${PGID} 
      - PUID=${PUID}
      - TZ=${TZ}
    volumes:
      - ${DOCKERCONFDIR}/sonarr:/config
      - ${DOWNLOADSDIR}:/downloads
      - ${MEDIADIR_TV}:/tv
```
### Volumes
In the example above,

* **image** is the Container that you're using but also the quasi URL Docker will attempt to pull it from. 
* **container_name** is the human readable name Docker will use to describe it.

During the Getting Started section, you set **volumes** for your configuration, download and media etc in the`GLOBAL` section. 

The path to Sonarr's config in the above example, broken up, is `${DOCKERCONFDIR}/sonarr` then the deliminator `:` followed by `/config`

`${DOCKERCONFDIR}/sonarr` is the path on your computer that Sonarr will see when it looks in `/config`. In this way, all your Containers will have there own private folder in your global config mount.

The `${DOWNLOADSDIR}` location is by default public to all apps that need it. For Sonarr, it's passed untouched as the absolute download for _sonarr_ to browse because all your download clients will also use that as well. Sonarr and (for instance) Transmission need to refer to the same paths unless you want to create path maps in your apps that support it.

A downside to this is that your root downloads location will start to look very messy if you have a lot of downloaders, with multiple complete and incomplete folders, some even being used by different download clients.

**Again**, do not edit the default YML files, instead, see the section on _Overrides_, below. There is a reason I have not mentioned their location yet ;)
### Ports
The ports for access to (and from) your apps are manipulated in your `.env`ironment settings. 

`SONARR_PORT_8989=6969` (hehe)

If you were to edit the `.env` for sonarr to the above, and run the generator again, you would then access Sonarr at `http://app.address:6969/calendar` instead of the default port, 8989. 

 * _Do not change your apps internal ports unless you know what you are doing._ And unless you want to run Transmission and RuTorrent side by side, I can't think of a good reason to change them in `.env` either. 



# Overrides
The yml files included with DockSTARTer are NOT meant to be modified and will be updated by the repo from time to time. If you would like to make some adjustments the best way is to use an override file.

The DockSTARTer generator will look in your `~/.docker/compose/.apps/APPNAME/` folders for files called `APPNAME.override.yml` (ex: `~/.docker/compose/.apps/sonarr/sonarr.override.yml`). Anything you set in an `APPNAME.override.yml` file will be merged in and take priority over the regular configurations.

You can create an override from scratch, but the easiest way to get started will be to copy the `APPNAME.yml` file to `APPNAME.override.yml`. Ex:

cd ~/.docker/compose/.apps/sonarr/
cp sonarr.yml sonarr.override.yml
nano sonarr.override.yml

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