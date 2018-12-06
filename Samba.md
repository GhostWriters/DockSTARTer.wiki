**This application is awaiting implementation [acceptance test](https://github.com/GhostWriters/DockSTARTer/pull/419)**

Samba is using the `SMB` protocol to share Linux mounts, which are accessible and mountable on a Windows host.

By default, Samba will share all media directories over SMB on the host. These shares are protected with username `DockSTARTer` and password `DockSTARTer`. 

### Access Shares
Replace `host` with your DNS or IP-address of your Docker host.
* `\\host\Downloads`
* `\\host\Comics`
* `\\host\Books`
* `\\host\Movies`
* `\\host\Music`
* `\\host\TV`

#### Mounting Windows share in Linux
See [SMB Mounting](https://github.com/GhostWriters/DockSTARTer/wiki/SMB-Mounting).