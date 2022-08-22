Welcome to the mwpa wiki!


# for Admins:

## Install with 'docker compose'

Login to the system with ssh and create a working folder:

`mkdir /opt/mwpa`

`cd /opt/mwpa`

create the 'docker-compose.yml' with nano

`nano docker-compose.yml`

Copy the content of the [docker-compose.yml](https://github.com/M-E-E-R-e-V/mwpa/blob/main/docker-compose.yml) from the repository into the file and adjust the settings.

Now create the [config.json](https://github.com/M-E-E-R-e-V/mwpa/blob/main/config.json) file and set up the environment variables

`nano config.json`

Finally, we start the application as a service so that it always starts with the system:

`docker compose up -d`

# for Devs:

## Own test system
With these steps you can test your current developer version on your system. I created this scenario so that I can test/develop the mobile app. For this I started a container in a Proxmox and imported my image with Docker.

### 1. Create Docker Image
After the git clone of the repository, start the docker-compose file that is carried along. This will build the image for MWPA on your own computer:

`docker compose up`

After the process is done, export the image to a tar file:

`cd /your/dir-for-file-save`

`docker save -o mwpa_1.0.tar mwpa/mwpa:1.0`

### 2. Upload image to dev-machine
The file can now be uploaded via SSH with SCP:

`scp -P 22 mwpa_1.0.tar user@<ip>:/opt/mwpa`

Now the image is imported into docker:

`docker load -i mwpa_1.0.tar`