# Changing an Environment Variable in `docker-compose.yml`
## Adding or Editing Environment Variables
1. Do not change the `docker-compose.yml`
    * `sudo ds -g` overwrites docker-compose.yml and any time you run `sudo ds -u` it overwrites all yml files in the .apps folder unless it's *.override.yml
2. Copy `docker-compose.yml` to `docker-compose.override.yml`
3. Change environment variables that fit your needs
## Updating 
1. Make a list of your changes and append the new environments that `docker-compose.yml` has