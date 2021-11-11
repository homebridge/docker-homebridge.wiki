## How to setup Homebridge & Docker on a Synology NAS

This guide will show you how to run the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) docker image on a Synology NAS running DSM 6.

- [Requirements](#requirements)
- [Limitations](#limitations)
- [Installing Docker on Synology DSM](#installing-docker-on-synology-dsm)
- [Homebridge Package For Synology DSM](#homebridge-package-for-synology-dsm)
- [Step 1: Download Docker Image](#1-download-docker-image)
- [Step 2: Create Container](#2-create-container)
- [Complete: Login to the Homebridge UI](#complete-login-to-the-homebridge-ui)
- [Viewing Homebridge Logs](#Viewing-Homebridge-Logs)
- [Opening Ports / Synology](#opening-ports--synology)
- [Connect iOS / HomeKit](#connect-ios--homekit)
- [Scheduled Reboot / Synology](#scheduled-reboot)
- [Updating Homebridge on Synology](#updating-homebridge-on-synology)
- [Major Node.js Version Updates](#major-nodejs-version-updates)

## Requirements 

* A [Docker compatible Synology NAS](https://www.synology.com/en-global/dsm/packages/Docker)
* Disk Station Manager 6+

## Limitations 

* The Docker container does not have access to the hardware video encoder.

## Installing Docker on Synology DSM

You can install the Docker app using the Synology DSM [Package Center](https://www.synology.com/en-global/dsm/packages/Docker).

## Homebridge Package For Synology DSM

This method only works on DSM 6.x.x. If you are running DSM 7.x.x, skip this step and manually configure the container.

The easiest way to get Homebridge running on your Synology NAS is to use the [Synology Homebridge Package](https://github.com/oznu/homebridge-syno-spk).

1. Download the latest `.spk` from here: https://github.com/oznu/homebridge-syno-spk/releases/latest
1. Open Package Center in DSM and select the `Manual Install` option.
1. Click `Yes` when warned about using a package from an unknown publisher.
1. Create Homebridge File Share: Enter the path where you want Homebridge to store it's config, defaults to "/volume1/docker/homebridge".
1. Select Image Type: Select `Latest` (todo add info on what implications on selecting Alpine vs Debian)
1. Homebridge Config UI X: Select `Yes`.
1. Confirm Settings: Select `Run after installation`. Click `Apply`. 
1. `Installing...` will be shown - the first time you install may take some time as the latest [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) image is downloaded from Docker Hub.
1. Use the Homebridge app icon in the main menu or if there is no icon then go to Homebridge in Package Manager and click the URL to access the [Homebridge UI](https://github.com/oznu/homebridge-config-ui-x) where you can manage your setup.

## 1. Download Docker Image

Open the Docker app on your Synology DSM, go to the `Registry` section and then search for and download the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) image.

![Download oznu/homebridge docker image](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-100-synology-dl-image.png?small)

Make sure you select the `latest` tag:

![Select latest tag](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-110-synology-select-tag.png?test=var)

## 2. Create Container

Launch a new container using the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) image.

![Create container](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-120-synology-launch-image.png)

Name your container appropriately and then click ```Advanced Settings```:

![General settings](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-130-synology-general-settings.png)

Check the box to ```Enable auto-restart```. This is recommended if you want your container to automatically restart after your Synology DSM reboots or if Homebridge crashes.

![Advanced Settings](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-140-synology-advanced-settings.png)

Click the ```Volume``` tab and then ```Add Folder```.

![Volumes](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-150-synology-volume.png)

Create a new empty folder to store your Homebridge configuration in. This will allow you to update, delete and recreate the Homebridge container without loosing any plugins or configuration. 

In case you need to reset your configuration, just empty the contents of this folder and restart the container.

![Create folder](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-160-synology-create-folder.png)

Set the **Mount path** to be ```/homebridge```.

![Volume mount](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-170-synology-volume-mount.png)

Click the ```Network``` tab and check the box to ```Use the same network as Docker host```. This will allow the Homebridge to be discoverable by iOS and HomeKit on your local network. 

![Network settings](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-180-synology-network.png)

Click the ```Environment``` tab and add a new environment variable named `DSM_HOSTNAME`. The value of the `DSM_HOSTNAME` environment variable should exactly match the server name as shown under `Synology DSM Control Panel` -> `Info Center` -> `Network` -> Server name`, it should contain no spaces or special characters.

![Environment variables](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-185-synology-network.png)

Click ```OK``` to save your advanced settings and then click ```Apply``` to start the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) container.

![Summary](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-190-synology-summary.png)

## Complete: Login to the Homebridge UI

The container is now setup and ready for use.

You can access the Homebridge UI using `http://IP_ADDRESS:8581`, replacing IP_ADDRESS with the IP of your Synology server.

The default user is `admin` with password `admin`.

The [Homebridge UI](https://github.com/oznu/homebridge-config-ui-x) web interface will allow you to install, remove and update plugins, and modify the Homebridge config.json and manage other aspects of your Homebridge service.

<p align="center">
  <img width="600px" src="https://user-images.githubusercontent.com/3979615/71886653-b16d3f80-3190-11ea-9ff8-49dc4ae4fff0.png">
</p>

## Viewing Homebridge Logs		

You can view the Homebridge logs using the ```Log``` tab. You may need these to see what is going on and it is helpful when filing a bug about homebridge.

![view logs](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-210-synology-log.png)

You can export the logs in html or csv format from Synology.

## Opening Ports / Synology
If you have a firewall set up on your Synology you must open the following ports to devices on your LAN using TCP or homebridge won’t be able to work properly with HomeKit:
|Port|Description|
|---|---|
|53036|Homebridge|
|8581|Homebridge interface|
|51827|Homekit Protocol (allows pairing homebridge to HomeKit)|
|5353|mDNS (without it, you get “No Response” from devices when lookups fail.)|

See `Control Panel > Security > Firewall > Edit Rules`. 

## Connect iOS / HomeKit

You should now be able to see the ```Homebridge``` as a new HomeKit accessory in the Apple iOS Home App. You can pair the device using the default pin. You can change the pin by editing the `config.json` file.

### Default Pairing Pin: `031-45-154`

When using iOS 11 you will need to select `Don't have a Code or Can't Scan` and then under the **Manual Code** heading select the `Enter code...` link.

![Home app add accessory](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-1-home-app-add-accessory.png)

## Scheduled Reboot
Optionally, you can schedule Synology to reboot homebridge at a convenient time such as the middle of the night. There are two methods for doing this. 

### Method 1
1. Login to your Synology and open the Control Panel. 
1. Choose `Task Scheduler`. 
1. Choose `Create` and then `Scheduled Task` and `User-defined Script`.
1. Under `Task` give it a name like, `Reboot homebridge` or whatever you like. 
1. Leave `User` set to `root`. 
1. Open the `Schedule` Tab and set whatever time you would like to run the reboot. Daily, weekly, etc. Note, Reboot takes about 40 seconds max. 
1. Open the `Task Settings` tab and enter the following. Note the part before `&&` (all of line 2) will log all reboots to a file in your homebridge directory before the reboot occurs. You can skip that if you prefer. If you include it, make sure that permissions are set correctly for that file.

```
/bin/echo "$(date) rebooting homebridge..." >> 
/volume1/docker/homebridge/update.log && \
sudo /usr/local/bin/docker container restart homebridge
```

![Task Scheduler](https://i.ibb.co/Jc6DfQL/IMG-3204.png)

### Method 2
Use [this script](https://gist.github.com/mbierman/dd45821b53d5d22147cef217f0c0fe95) instead of directly rebooting. This allows you to do other things such as automatically update plugins and randomize your login wallpaper. 


## Updating Homebridge on Synology

To update to the latest version of Homebridge and the oznu/homebridge container using the Synology docker client, go to the Docker app in Synology. 

1. On the `Container` tab stop the existing Homebridge container (Select the container, then Action > Stop).
1. Edit the existing container and change it's name to `homebridge-old`. 
1. Go to the `Image` tab. Note the tag of the docker image you have been using. Probably `latest`. You will need to know this for the following steps. 
1. Delete that image. (Note Synology Docker may not let you delete the image if it is associated with a container. If that's the case, continue on to the next step.)
1. Go to the `Registry` tab and find `oznu/Homebridge` by searching for `oznu homebridge`. Choose the same tag that you saw in the step above.
1. [Download the new Image](#1-download-docker-image)
1. When the image download is complete, go to the `Container` tab and select `homebridge-old` then click `Settings` then `Duplicate settings`. 
1. Rename the container `homebridge`.
1. Start the `homebridge` container.
1. Delete the `homebridge-old` container once you have confirmed everything is working. 


**Or - Use this process to update in place**

(Make sure to have mapped the `/homebridge` folder to store your local configuration, as per the instructions above).

1. On the `Container` tab, stop the existing Homebridge container (Select the container, then Action > Stop).
1. Then `Clear` the image (Select the container, then Action > Clear).  This will clear the image, your local configuration will still be in the `/homebridge` folder you mapped above.
1. Login to your Synology DSM as execute this command to download the latest image: `sudo /usr/local/bin/docker pull "oznu/homebridge"`
1. When the image download is complete, go to the `Container` tab and start the `homebridge` container.

**Or - Use this process to update via terminal**

```
sudo docker stop homebridge
sudo docker pull oznu/homebridge:latest
sudo docker start homebridge
```

Note, once you verify that your new homebridge container is running, you may want to run docker's [`prune` command](https://docs.docker.com/config/pruning/) to get rid of code no longer in use.

```
sudo docker system prune
```

# Major Node.js Version Updates

You should not try to upgrade the version of node.js in your local install. To upgrade Node.js you will need to download the latest version of the Docker image when it is ready. This can be done using the following commands in the section, [Updating Homebridge on Synology](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-Synology#updating-homebridge-on-synology).