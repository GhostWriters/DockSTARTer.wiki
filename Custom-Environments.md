# Changing an Environment Variable in _docker-compose.yml_
## Adding or Editing Environment Variables
1. Do not change the _docker-compose.yml_
    * `sudo ds -g` overwrites _docker-compose.yml_ and any time you run `sudo ds -u` it overwrites all yml files in the .apps folder unless it's _*.override.yml_
2. Copy _docker-compose.yml_ to _docker-compose.override.yml_
    * Copy only the services you need or adding to _docker-compose.override.yml_
4. Change environment variables that fit your needs

## Updating 
If the _docker-compose.yml_ happens to update a service, make sure that your overridden changes also include those updated changes

## Examples
This example shows that we are changing only the _volume_ mounts on **airsonic**:

_docker-compose.yml_:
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

_docker-compose.override.yml_:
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
_**NOTE**: docker-compose.yml `version` rarely changes, but this could a source of overriding problems if it gets updated and your override doesn't._