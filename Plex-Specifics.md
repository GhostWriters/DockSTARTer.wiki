### Plex is telling me to login and then not directing me to the server I just set up, why?
Upon starting up Plex for the first time, it's very likely you'll need to follow these steps:
> **NOTE - You have 5 minutes from the time you generate your Claim Token to get Plex back up and running, so you may need to work fast!)**
1. Grab your Plex Claim Token from here: https://www.plex.tv/claim 
2. Edit ~/.docker/compose/.env
3. Set PLEX_CLAIM=    to use the claim token you generated from the link.
4. Kill the Plex container
5. Run `sudo ds -g`
6. Go back to http://x.x.x.x:32400/web (x.x.x.x being the IP of your Plex server) and you should be able to complete FTS.