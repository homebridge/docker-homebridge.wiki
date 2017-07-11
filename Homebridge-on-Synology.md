## How to setup Homebridge & Docker on a Synology NAS

This guide will show you how to run the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) docker image on a Synology NAS running DSM 6. 

## Requirements 

* A [Docker compatible Synology NAS](https://www.synology.com/en-global/dsm/app_packages/Docker)
* Disk Station Manager 6+

## Installing Docker on Synology DSM

You can install the Docker app using the Synology DSM [Package Center](https://www.synology.com/en-global/dsm/app_packages/Docker).

## Setup Homebridge Docker

### 1. Download Docker Image

Open the Docker app on your Synology DSM, go to the `Registry` section and then search for and download the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) image.

![Download oznu/homebridge docker image](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-100-synology-dl-image.png?small)

Make sure you select the `latest` tag:

![Select latest tag](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-110-synology-select-tag.png?test=var)

### 2. Create Container

Launch a new container using the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) image.

![Create container](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-120-synology-launch-image.png)

Name your container appropriately and then click ```Advanced Settings```:

![Create container](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-130-synology-general-settings.png)

Check the box to ```Enable auto-restart```. This is recommended if you want your container to automatically restart after your Synology DSM reboots or if Homebridge crashes.

![Create container](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-140-synology-advanced-settings.png)

Click the ```Volume``` tab and then ```Add Folder```.

![Create container](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-150-synology-volume.png)

Create a new empty folder to store your Homebridge configuration in. This will allow you to update, delete and recreate the Homebridge container without loosing any plugins or configuration. 

In case you need to reset your configuration, just empty the contents of this folder and restart the container.

![Create container](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-160-synology-create-folder.png)

Set the **Mount path** to be ```/homebridge```.

![Create container](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-170-synology-volume-mount.png)

Click the ```Network``` tab and check the box to ```Use the same network as Docker host```. This will allow the Homebridge to be discoverable by iOS and HomeKit on your local network. 

![Create container](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-180-synology-network.png)

Click ```OK``` to save your advanced settings and then click ```Apply``` to start the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) container.

![Create container](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-190-synology-summary.png)