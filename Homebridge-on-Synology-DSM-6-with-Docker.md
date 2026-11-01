> [!NOTE]
> This guide was written for DSM 6, which is old. On DSM 7, the easiest option is the [Homebridge package for Synology DSM](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Synology-DSM). If you want to use Docker on DSM 7.2 or later, the Docker app is now called **Container Manager**, so the menus will look different from the pictures below.

## How to setup Homebridge & Docker on a Synology NAS

This guide will show you how to run the [homebridge/homebridge](https://hub.docker.com/r/homebridge/homebridge/) docker image on a Synology NAS running DSM 6.

- [Requirements](#requirements)
- [Limitations](#limitations)
- [Installing Docker on Synology DSM](#installing-docker-on-synology-dsm)
- [Step 1: Download Docker Image](#1-download-docker-image)
- [Step 2: Create Container](#2-create-container)
- [Complete: Login to the Homebridge UI](#complete-login-to-the-homebridge-ui)
- [Viewing Homebridge Logs](#Viewing-Homebridge-Logs)
- [Opening Ports / Synology](#opening-ports--synology)
- [Connect iOS / HomeKit](#connect-ios--homekit)
- [Scheduled Reboot / Synology](#scheduled-reboot)
- [Updating Homebridge on Synology](#updating-homebridge-on-synology)
- [Major Node.js Version Updates](#major-nodejs-version-updates)

## Homebridge Package For Synology DSM

Homebridge provides a Synology DSM package that can be installed via Package Center:

* [Install Homebridge on Synology DSM 7](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Synology-DSM)

## Requirements 

* A [Docker compatible Synology NAS](https://www.synology.com/en-global/dsm/packages/Docker)
* Disk Station Manager 6+

## Limitations 

* The Docker container does not have access to the hardware video encoder.

## Installing Docker on Synology DSM

You can install the Docker app using the Synology DSM [Package Center](https://www.synology.com/en-global/dsm/packages/Docker).

### Docker container Image Tag

We have multiple Docker container images available, please see [Available Images](https://github.com/homebridge/docker-homebridge#-available-images), and chose the appropriate tag for your environment and requirements.  The `synology` tag is recommended if issues are encountered with the `latest` tag.

## 1. Download Docker Image

Open the Docker app on your Synology DSM, go to the `Registry` section and then search for and download the [homebridge/homebridge](https://hub.docker.com/r/homebridge/homebridge/) image.

![Download homebridge/homebridge docker image](https://github.com/homebridge/docker-homebridge/wiki/images/oznu-homebridge-docker-100-synology-dl-image.png)

Make sure you select the appropriate tag ie `synology` or `latest`:

![Select synology tag](https://github.com/homebridge/docker-homebridge/wiki/images/oznu-homebridge-docker-110-synology-select-tag.png)

## 2. Create Container

Launch a new container using the [homebridge/homebridge](https://hub.docker.com/r/homebridge/homebridge/) image.

![Create container](https://github.com/homebridge/docker-homebridge/wiki/images/oznu-homebridge-docker-120-synology-launch-image.png)

Name your container appropriately and then click ```Advanced Settings```:

![General settings](https://github.com/homebridge/docker-homebridge/wiki/images/oznu-homebridge-docker-130-synology-general-settings.png)

Check the box to ```Enable auto-restart```. This is recommended if you want your container to automatically restart after your Synology DSM reboots or if Homebridge crashes.

![Advanced Settings](https://github.com/homebridge/docker-homebridge/wiki/images/oznu-homebridge-docker-140-synology-advanced-settings.png)

Click the ```Volume``` tab and then ```Add Folder```.

![Volumes](https://github.com/homebridge/docker-homebridge/wiki/images/oznu-homebridge-docker-150-synology-volume.png)

Create a new empty folder to store your Homebridge configuration in. This will allow you to update, delete and recreate the Homebridge container without losing any plugins or configuration.

In case you need to reset your configuration, just empty the contents of this folder and restart the container.

![Create folder](https://github.com/homebridge/docker-homebridge/wiki/images/oznu-homebridge-docker-160-synology-create-folder.png)

Set the **Mount path** to be ```/homebridge```.

![Volume mount](https://github.com/homebridge/docker-homebridge/wiki/images/oznu-homebridge-docker-170-synology-volume-mount.png)

Click the ```Network``` tab and check the box to ```Use the same network as Docker host```. This will allow the Homebridge to be discoverable by iOS and HomeKit on your local network. 

![Network settings](https://github.com/homebridge/docker-homebridge/wiki/images/oznu-homebridge-docker-180-synology-network.png)

Click the ```Environment``` tab and set the variable named `ENABLE_AVAHI` to `0`. 

![set-enable-avahi-to-0](https://user-images.githubusercontent.com/3979615/175224011-d57aa59a-fe0e-40cb-893e-fa3c06c47d75.png)

Click ```OK``` to save your advanced settings and then click ```Apply``` to start the [homebridge/homebridge](https://hub.docker.com/r/homebridge/homebridge/) container.

![Summary](https://github.com/homebridge/docker-homebridge/wiki/images/oznu-homebridge-docker-190-synology-summary.png)

## Complete: Login to the Homebridge UI

The container is now setup and ready for use.

You can access the Homebridge UI using `http://IP_ADDRESS:8581`, replacing IP_ADDRESS with the IP of your Synology server.

The [Homebridge UI](https://github.com/homebridge/homebridge-config-ui-x) web interface will allow you to install, remove and update plugins, and modify the Homebridge config.json and manage other aspects of your Homebridge service.

<p align="center">
  <img width="600px" src="https://github.com/user-attachments/assets/5bf20298-26b3-4df4-9031-471e488d2109">
</p>

## Viewing Homebridge Logs		

You can view the Homebridge logs using the ```Log``` tab. You may need these to see what is going on and it is helpful when filing a bug about homebridge.

![view logs](https://github.com/homebridge/docker-homebridge/wiki/images/oznu-homebridge-docker-210-synology-log.png)

You can export the logs in html or csv format from Synology.

## Opening Ports / Synology

If you have a firewall set up on your Synology you must open the following ports to devices on your LAN using TCP or homebridge won’t be able to work properly with HomeKit:

|Port|Description|
|---|---|
|8581 (TCP)|Homebridge interface|
|51222 (TCP)|Homebridge (without it, you get “No Response” from devices when lookups fail.)|
|5353 (UDP)|mDNS (without it, you get “No Response” from devices when lookups fail.)|

You must also open up the ports Homebridge has been assigned. See the `config.json` file.

See `Control Panel > Security > Firewall > Edit Rules`. 

## Connect iOS / HomeKit

You should now be able to see the ```Homebridge``` as a new HomeKit accessory in the Apple iOS Home App. You can pair it by scanning the QR code shown in the Homebridge UI.

### Pairing PIN

Homebridge makes a random pairing PIN the first time it starts. You can see it under the QR code in the Homebridge UI. If you cannot scan the QR code, select `I Don't Have a Code or Cannot Scan` in the Home app and enter the PIN.

![Home app add accessory](https://github.com/homebridge/docker-homebridge/wiki/images/oznu-homebridge-docker-1-home-app-add-accessory.png)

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

To update to the latest version of Homebridge and the homebridge/homebridge container using the Synology docker client, go to the Docker app in Synology. 

1. On the `Container` tab stop the existing Homebridge container (Select the container, then Action > Stop).
1. Edit the existing container and change it's name to `homebridge-old`. 
1. Go to the `Image` tab. Note the tag of the docker image you have been using. Probably `latest`. You will need to know this for the following steps. 
1. Delete that image. (Note Synology Docker may not let you delete the image if it is associated with a container. If that's the case, continue on to the next step.)
1. Go to the `Registry` tab and find `homebridge/homebridge` by searching for `homebridge homebridge`. Choose the same tag that you saw in the step above.
1. [Download the new Image](#1-download-docker-image)
1. When the image download is complete, go to the `Container` tab and select `homebridge-old` then click `Settings` then `Duplicate settings`. 
1. Rename the container `homebridge`.
1. Start the `homebridge` container.
1. Delete the `homebridge-old` container once you have confirmed everything is working. 


**Or - Use this process to update in place**

(Make sure to have mapped the `/homebridge` folder to store your local configuration, as per the instructions above).

1. On the `Container` tab, stop the existing Homebridge container (Select the container, then Action > Stop).
1. Then `Clear` the image (Select the container, then Action > Clear).  This will clear the image, your local configuration will still be in the `/homebridge` folder you mapped above.
1. Log in to your Synology DSM over SSH and run this command to download the latest image (use the same tag you used before, for example `latest` or `synology`): `sudo /usr/local/bin/docker pull homebridge/homebridge:latest`
1. When the image download is complete, go to the `Container` tab and start the `homebridge` container.

**Or - Use this process to update via terminal**

Starting the old container again will not use the new image. You need to remove the container and create it again. Your settings are safe, because they are stored in the folder you mapped to `/homebridge`.

Replace `/volume1/docker/homebridge` with the folder you created above, and `latest` with the tag you use:

```
sudo docker pull homebridge/homebridge:latest
sudo docker stop homebridge
sudo docker rm homebridge
sudo docker run -d --name=homebridge --net=host --restart=always \
  -e ENABLE_AVAHI=0 \
  -v /volume1/docker/homebridge:/homebridge \
  homebridge/homebridge:latest
```

Note, once you verify that your new homebridge container is running, you may want to run docker's [`prune` command](https://docs.docker.com/engine/manage-resources/pruning/) to get rid of code no longer in use.

```
sudo docker system prune
```

# Major Node.js Version Updates

You should not try to upgrade the version of Node.js in your local install. To upgrade Node.js you will need to download the latest version of the Docker image when it is ready. This can be done using the following commands in the section, [Updating Homebridge on Synology](#updating-homebridge-on-synology).