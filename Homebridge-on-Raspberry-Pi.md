## How to setup Homebridge & Docker on a Raspberry Pi

This guide will show you how to run the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) docker image on a Raspberry Pi.

- [Requirements](#requirements)
- [Initial Raspberry Pi Setup](#initial-raspberry-pi-setup)
- [Step 1: Install Docker](#1-install-docker)
- [Step 2: Install Docker Compose](#2-install-docker-compose)
- [Step 3: Create Docker Compose Manifest](#3-create-docker-compose-manifest)
- [Step 4: Start Homebridge](#4-start-homebridge)
- [Step 5: Installing Plugins](#5-installing-plugins)
  - [Method 1: Using Yarn](#method-1-using-yarn)
  - [Method 2: Using the package.json file](#method-2-using-the-packagejson-file)
- [Step 6: Customising config.json](#6-customising-configjson)
- [Connect iOS / HomeKit](#connect-ios--homekit)
- [Updating Homebridge](#updating-homebridge)
- [Shell Access](#shell-access)

## Requirements 

* A Raspberry Pi 1 Model B or later (including Raspberry Pi Zero W)
* An SD Card

## Initial Raspberry Pi Setup

### Download and Install Raspbian Stretch

Get the latest copy of **Raspbian Stretch** from the official [Raspberry Pi website](https://www.raspberrypi.org/downloads/raspbian/) and image this to your SD card.

* **Raspbian Stretch Lite** is prefered as there is no need to run a GUI desktop.
* [How to install Raspberry Pi Operating System Images](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)

### Configure Raspbian for Headless Boot

By default SSH access and WiFi are disabled in Raspbian. You can enable both these services before we boot from the SD card for the first time - this will avoid the need to ever connect a screen to the Pi.

*The following changes to the freshly imaged SD card should be made on your computer before you plug the card into the Raspberry Pi for the first time.*

#### Enable SSH

To enable remote SSH access on first boot create an empty file called `ssh` in the root of the SD card.

#### Enable WiFi (Optional)

If you have a Raspberry Pi with built in WiFi (Pi 3 or Zero W), you can configure WiFi on first boot. To do this create a file named `wpa_supplicant.conf` in the root of the SD card that contains the following (replace the [YOUR_COUNTRY_CODE](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), YOUR_SSID and YOUR_PASSWORD values):

```
country=YOUR_COUNTRY_CODE
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="YOUR_SSID"
    scan_ssid=1
    psk="YOUR_PASSWORD"
    key_mgmt=WPA-PSK
}
```

### Login

Power on your Raspberry Pi and connect to the console using SSH. 

If you're running macOS or have Bonjour for Windows (part of iTunes) installed, you should be able to connect using `raspberrypi.local` as the hostname. If not then you'll need to find out what IP address the Raspberry Pi was assigned and connect using that instead.

```shell
ssh pi@raspberrypi.local
```

The default username is ```pi``` and password ```raspberry```. You should change the default password now using the `passwd` command.

## 1. Install Docker

Install Docker using the official [convenience script](https://docs.docker.com/engine/installation/linux/docker-ce/debian/#install-using-the-convenience-script):

```shell
curl -fsSL https://get.docker.com | sudo sh
```

> There is currently [an issue with the latest release of Docker](https://github.com/moby/moby/issues/35587) that will prevent any Docker containers running on Raspbian. Until this is fixed you will need to downgrade Docker to 17.10.0 by running this command: 
> ```
> sudo apt-get install -y docker-ce=17.10.0~ce-0~raspbian --allow-downgrades
> ```

Add the ```pi``` user to the docker group:

```shell
sudo usermod -aG docker pi && logout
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

### Method 1: Using Yarn

Installing plugins using `docker-compose exec` and `yarn` is the easiest method:

```
docker-compose exec homebridge yarn add homebridge-platform-wemo
```

Remove a plugin:

```
docker-compose exec homebridge yarn remove homebridge-platform-wemo
```

Restart the container to apply the changes:

```
docker-compose restart homebridge
```

### Method 2: Using the ```package.json``` file

You can also install and remove plugins by editing your ```package.json```  file. To do this open the file in nano:

```
nano config/package.json
```

Example:

```
{
  "dependencies": {
    "homebridge-dummy": "^0.2.0",
    "homebridge-platform-wemo": "*"
  }
}
```

*If you choose to use this method make sure the `package.json` contains valid JSON, an extra or missing comma will cause Homebridge to crash. You can use [jsonlint.com](http://jsonlint.com/) to verify the ```package.json``` is syntactically correct.*

Restart the container to apply the changes:

```
docker-compose restart homebridge
```

## 6. Customising ```config.json```

Many plugins will require additional configuration after they are installed. The ```config.json``` file can be found in the newly created ```config``` directory which you can edit using ```nano```:

```
nano config/config.json
```

*Make sure the `config.json` contains valid JSON, an extra or missing comma will cause Homebridge to crash. You can use [jsonlint.com](http://jsonlint.com/) to verify the ```config.json``` is syntactically correct.*

You should restart Homebridge after installing any plugins or changing the ```config.json``` file:

```
docker-compose restart homebridge
```

## Connect iOS / HomeKit

You should now be able to see the ```Homebridge``` as a new HomeKit accessory in the Apple iOS Home App. You can pair the device using the QR code displayed in the logs (see above).

### Default Pairing Pin: `031-45-154`

If the QR code is not displaying correctly and you're using using iOS 11 you will need to select `Don't have a Code or Can't Scan` and then under the **Manual Code** heading select the `Enter code...` link.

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