# Changing an Environment Variable in `docker-compose.yml`
## Adding or Editing Environment Variables
1. Do not change the `docker-compose.yml`
    * `sudo ds -g` overwrites docker-compose.yml and any time you run `sudo ds -u` it overwrites all yml files in the .apps folder unless it's *.override.yml
2. Copy `docker-compose.yml` to `docker-compose.override.yml`
    * Copy only the services you need or adding to `docker-compose.override.yml`
4. Change environment variables that fit your needs

## Updating 
1. Make a list of your changes and append the new environments that `docker-compose.yml` has

## Examples
This example shows that we are changing only the `volume` mounts on **airsonic**:

`docker-compose.yml`:
```
...
  airsonic:
    container_name: airsonic
    environment:
    - CONTEXT_PATH=${AIRSONIC_CONTEXT_PATH}
    - JAVA_OPTS=${AIRSONIC_JAVA_OPTS}
    - PGID=${PGID}
    - PUID=${PUID}
    - TZ=${TZ}
    image: lsioarmhf/airsonic
    ports:
    - ${AIRSONIC_PORT_4040}:4040
    restart: always
    volumes:
    - /etc/localtime:/etc/localtime:ro
    - ${DOCKERCONFDIR}/airsonic:/config
    - ${DOCKERSHAREDDIR}:/shared
    - ${MEDIADIR_MUSIC}:/music
    - ${MEDIADIR_MUSIC}/playlists:/playlists
    - ${MEDIADIR_MUSIC}/podcasts:/podcasts
...
```

`docker-compose.override.yml`:
```
version: "3.4"  # change "3.4" to match the version in docker-compose.yml
services:
 airsonic:
   volumes:
   - /etc/localtime:/etc/localtime:ro
   - ${DOCKERCONFDIR}/airsonic:/config
   - ${DOCKERSHAREDDIR}:/shared
   - ${NEWENV_MUSIC}:/music
   - ${NEWENV_MUSIC}/playlists:/playlists
   - ${NEWENV_MUSIC}/podcasts:/podcasts
```
_**NOTE**: `docker-compose.yml` `version` rarely changes, but this could a source of overriding problems if it gets updated and your override doesn't._