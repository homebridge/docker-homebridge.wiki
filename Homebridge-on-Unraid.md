# WIP
## How to setup Homebridge & Docker on an Unraid Server

This guide will show you how to run the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) docker image on an Unraid Server.

- [Requirements](#requirements)
- [Installing Docker on an Unraid Server](#installing-docker-on-an-unraid-server)
- [Step 1: Download Docker Image](#1-download-docker-image)
- [Step 2: Create Container](#2-create-container)
- [Step 3: Installing Plugins](#3-installing-plugins)
  - [Method 1: Using the command line](#method-1-command-line)
  - [Method 2: Manually edit the package.json file](#method-2-manually-edit-the-packagejson-file)
- [Step 4: Customising config.json](#4-customising-configjson)
- [Viewing Homebridge Logs](#viewing-homebridge-logs)
- [Connect iOS / HomeKit](#connect-ios--homekit)
- [Updating Homebridge](#updating-homebridge)

## Requirements 

* A [Docker compatible Synology NAS](https://www.synology.com/en-global/dsm/packages/Docker)
* Disk Station Manager 6+

## Installing Docker on an Unraid Server

You can install the Docker app using the Synology DSM [Package Center](https://www.synology.com/en-global/dsm/packages/Docker).

## 1. Download Docker Image

- From the Unraid Dashboard, go to the `Apps` section and then search for and download the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) image.
- Click "Click Here To Get More Results From DockerHub", so that it pulls in [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/). 

<span align="center">

<a href=""><img width="355" alt="oznu/homebridge" src="https://user-images.githubusercontent.com/9875439/79282627-4c09a880-7e7b-11ea-971c-6805c3e7fb23.png?small" width="500px"></a>


</span>