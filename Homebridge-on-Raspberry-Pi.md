## How to setup Homebridge & Docker on a Raspberry Pi

This guide will show you how to run the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) docker image on a Raspberry Pi.

- [Requirements](#requirements)
- [Initial Raspberry Pi Setup](#initial-raspberry-pi-setup)
- [Step 1: Install Docker](#1-install-docker)
- [Step 2: Install Docker Compose](#2-install-docker-compose)
- [Step 3: Create Docker Compose Manifest](#3-create-docker-compose-manifest)
- [Step 4: Start Homebridge](#4-start-homebridge)
- [Step 5: Installing Plugins](#5-installing-plugins)
- [Step 6: Customising config.json](#6-customising-configjson)
- [Connect iOS / HomeKit](#connect-ios--homekit)
- [Updating Homebridge](#updating-homebridge)
- [Shell Access](#shell-access)

## Requirements 

* A Raspberry Pi 1 Model B or later (including Raspberry Pi Zero W)
* An SD Card

## Initial Raspberry Pi Setup

### Download and Install Raspbian

Get the latest copy of **Raspbian Jessie** from the official Raspberry Pi website and image this to your SD card.

https://www.raspberrypi.org/downloads/raspbian/

**Raspbian Jessie Lite** is prefered as there is no need to run a GUI desktop.

### Login

Power on your Raspberry Pi and connect to the console using SSH.

```
ssh pi@raspberry-pi.local
```

The default username is ```pi``` and password ```raspberry```.

## 1. Install Docker

To install Docker run:

```
curl -sSL https://get.docker.com/ | sh
```

Add the ```pi``` user to the docker user group:

```
sudo usermod -aG docker pi
```
_You will need to logout of the Raspberry Pi and login again in order for your user to pick up the docker group membership._

## 2. Install Docker Compose

[Docker Compose](https://docs.docker.com/compose/overview/) allows you to easily create a manifest for your Docker containers. Since Docker Compose does not provide an official binary for ARM, you need to install it using Python:

```
sudo apt-get -y install python-setuptools && sudo easy_install pip  && sudo pip install docker-compose
```

## 3. Create Docker Compose Manifest

Create a new directory to store your homebridge docker-compose manifest and config data in. In this example we will install Homebridge in the ```pi``` user's home directory.

Create a new directory and change into it:

```
mkdir /home/pi/homebridge
cd /home/pi/homebridge
```

Create a new file called ```docker-compose.yml``` using ```nano```:

```
nano docker-compose.yml
```

The contents of this file should be:

```yml
version: '2'
services:
  homebridge:
    image: oznu/homebridge:raspberry-pi
    restart: always
    network_mode: host
    volumes:
      - ./config:/homebridge
    environment:
      - PGID=1000
      - PUID=1000
```
* The ```restart: always``` line instructs docker to setup the container so that it that will automatically start again if the Raspberry Pi is rebooted, or if the container unexpectedly quits or crashes.
* The ```network_mode: host``` line instructs docker to share the Raspberry Pi's network with the container, allowing your iOS device to find the Homebridge accessory.
* The ```./config:/homebridge``` instructs docker to share the local folder ```config``` with the container. This will allow you to recreate or update the docker container without losing any Homekit settings or Homebridge plugins.
* For an explanation of the `PGID` and `PUID` environment variables please see [User & Group Identifiers](https://github.com/oznu/docker-homebridge#user--group-identifiers).

Save and close the file by pressing ```CTRL+X```.

## 4. Start Homebridge

Start the Homebridge Docker container by running:

```
docker-compose up -d
```

* It might take some time to download the initial image which is about 125 MB compressed.
* Docker will now download the latest [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) docker image. 
* The ```-d``` flag tells ```docker-compose``` to run the container as a background process.

You'll probably want to view the Homebridge logs to check everything is working and to get the iOS pairing code:

```
docker-compose logs -f
```

![View oznu/homebridge logs](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-1100-raspberry-pi-logs.png)

Your Homebridge ```config.json```, plugins and all HomeKit data will be stored in the newly created ```config``` directory.

## 5. Installing Plugins

You can install a plugin using ```yarn```:

```
docker-compose exec homebridge yarn add homebridge-hue
```

Remove a plugin:

```
docker-compose exec homebridge yarn remove homebridge-hue
```

## 6. Customising ```config.json```

Many plugins will require additional configuration after they are installed. The ```config.json``` file can be found in the newly created ```config``` directory which you can edit using ```nano```:

```
nano config/config.json
```

You should restart Homebridge after installing any plugins or changing the ```config.json``` file:

```
docker-compose restart homebridge
```

## Connect iOS / HomeKit

You should now be able to see the ```Homebridge``` as a new HomeKit accessory in the Apple iOS Home App. You can pair the device using the code displayed in the logs (see above) or the ```config/config.json``` file.

![Home app add accessory](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-1-home-app-add-accessory.png?test=test)

## Updating Homebridge

To update Homebridge to the latest version you just need to pull the latest version of [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/).

Download the latest [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) image:

```
docker-compose pull homebridge
```

If a newer version of the image was downloaded, recreate the container using the new image by running the ```up``` command again:

```
docker-compose up -d
```

## Shell Access

If you require shell access to the container you can run:

```
docker-compose exec homebridge sh
```