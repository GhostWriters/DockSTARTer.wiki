**This application is awaiting implementation [acceptance test](https://github.com/GhostWriters/DockSTARTer/pull/419)**
### Description
Samba is using the `SMB` protocol to share Linux mounts, which then are accessible and mountable on e.g. a Windows computer.

By default, Samba will share all media directories and Docker config directory over SMB on the host. These shares are protected with username `DockSTARTer` and password `DockSTARTer`. 

### Access Shares
Replace `host` with your DNS or IP-address of your Docker host.
* `\\host\Docker Config`
* `\\host\Downloads`
* `\\host\Comics`
* `\\host\Books`
* `\\host\Movies`
* `\\host\Music`
* `\\host\TV`

### Manually run
In case you need to run this manually.
```sh
#/!/bin/sh

SAMBA_USERNAME=DockSTARTer
SAMBA_PASSWORD=DockSTARTer

DOCKERCONFDIR=/home/ops/.docker/config
DOWNLOADSDIR=/media/disk1/Media/Downloads
MEDIADIR_BOOKS=/media/disk1/Media/Books
MEDIADIR_COMICS=/media/disk1/Media/Comics
MEDIADIR_MOVIES=/media/disk1/Media/Movies
MEDIADIR_MUSIC=/media/disk1/Media/Music
MEDIADIR_TV=/media/disk1/Media/TV

sudo docker run -it --name smb -p 139:139 -p 445:445 \
    -v ${DOCKERCONFDIR}:/data/docker/config \
    -v ${DOWNLOADSDIR}:/data/downloads \
    -v ${MEDIADIR_COMICS}:/data/comics \
    -v ${MEDIADIR_BOOKS}:/data/books \
    -v ${MEDIADIR_MOVIES}:/data/movies \
    -v ${MEDIADIR_MUSIC}:/data/music \
    -v ${MEDIADIR_TV}:/data/tv \
    -d dperson/samba \
    -u "${SAMBA_USERNAME};${SAMBA_PASSWORD}" \
    -s "Books;/data/books;yes;no;no;${SAMBA_USERNAME}" \
    -s "Comics;/data/comics;yes;no;no;${SAMBA_USERNAME}" \
    -s "Docker Config;/data/docker/config;yes;no;no;${SAMBA_USERNAME}" \
    -s "Downloads;/data/downloads;yes;no;no;${SAMBA_USERNAME}" \
    -s "Movies;/data/movies;yes;no;no;${SAMBA_USERNAME}" \
    -s "Music;/data/music;yes;no;no;${SAMBA_USERNAME}" \
    -s "TV;/data/tv;yes;no;no;${SAMBA_USERNAME}"
```

### Related
#### Mounting Windows share in Linux
See [[SMB Mounting]].