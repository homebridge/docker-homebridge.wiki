## How to setup Homebridge & Docker on a Raspberry Pi

This guide will show you how to run the [homebridge/homebridge](https://hub.docker.com/r/homebridge/homebridge/) docker image on a Raspberry Pi.

- [Requirements](#requirements)
- [Quick Install](#quick-install)
- [Manual Install](#manual-install)
  - [Step 1: Install Docker](#1-install-docker)
  - [Step 2: Create Docker Compose Manifest](#2-create-docker-compose-manifest)
  - [Step 3: Start Homebridge](#3-start-homebridge)
- [Managing Homebridge](#managing-homebridge)
- [Connect iOS / HomeKit](#connect-ios--homekit)
- [Updating Homebridge / Node.js](#updating-homebridge--nodejs)
- [Shell Access](#shell-access)

## Requirements

> :bulb: Homebridge also provides a [Raspberry Pi Image](https://github.com/homebridge/homebridge-raspbian-image#readme) built on Raspberry Pi OS Lite. If you're just starting out, this is the best option.

> If you are going to use plugins that require access to the Raspberry Pi's GPIO or Bluetooth radio, or require hardware video decoding, you should be aware using Docker to run Homebridge may add an additional layer of complexity to your setup. If this is the case you may wish to consider [setting up Homebridge natively](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Debian-or-Ubuntu-Linux) instead.

* Raspberry Pi Zero 2 W
* Raspberry Pi 3
* Raspberry Pi 4
* Raspberry Pi 5

You need the **64-bit** version of Raspberry Pi OS. Homebridge Docker images are moving to Ubuntu 26.04, which drops 32-bit ARM (`arm32v7`). If you use the 32-bit version of Raspberry Pi OS, or an older board that can only run a 32-bit OS (such as most Raspberry Pi 2 models), Homebridge will stop getting updates.

To check, run `dpkg --print-architecture`. If it says `arm64`, you have the 64-bit OS. If it says `armhf`, you have the 32-bit OS.

# Quick Install

The quick install script installs Docker and the Docker Compose plugin, creates the `docker-compose.yml` file and starts Homebridge for you. It needs a fresh install of the **64-bit** version of Raspberry Pi OS Lite, based on Debian 12 or 13 ([script source](https://github.com/homebridge/docker-homebridge/blob/latest/raspbian-installer.sh)).

To run the quick install script:

```shell
curl -fsSL https://raw.githubusercontent.com/homebridge/docker-homebridge/latest/raspbian-installer.sh -o get-homebridge.sh
chmod u+x get-homebridge.sh
./get-homebridge.sh
```

Once installed, see [Managing Homebridge](#managing-homebridge). If you would rather set things up yourself, follow the [Manual Install](#manual-install) steps below.

# Manual Install

## 1. Install Docker

Install Docker and the Docker Compose plugin using Docker's own guide: [Install Docker Engine on Debian](https://docs.docker.com/engine/install/debian/). The 64-bit version of Raspberry Pi OS is based on Debian, so use the Debian steps.

Then allow your user to run Docker commands without `sudo`:

```
sudo usermod -aG docker $USER
```

Log out and log back in for this to take effect.

Check Docker Compose is working:

```
docker compose version
```

## 2. Create Docker Compose Manifest

Create a new directory to store your homebridge docker-compose manifest and config data in. In this example we will install Homebridge in your user's home directory.

Create a new directory and change into it:

```
mkdir ~/homebridge
cd ~/homebridge
```

Create a new file called ```docker-compose.yml``` using ```nano```:

```
nano docker-compose.yml
```

The contents of this file should be:

```yml
services:
  homebridge:
    image: homebridge/homebridge:latest
    restart: always
    network_mode: host
    environment:
      - TZ=Europe/London
    volumes:
      - ./volumes/homebridge:/homebridge
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "1"
```
* The ```restart: always``` line instructs docker to setup the container so that it will automatically start again if the Raspberry Pi is rebooted, or if the container unexpectedly quits or crashes.
* The ```network_mode: host``` line instructs docker to share the Raspberry Pi's network with the container, allowing your iOS device to find the Homebridge accessory.
* The ```TZ``` line sets your time zone. Change it to your own - [see the list of time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
* The ```./volumes/homebridge:/homebridge``` line instructs docker to share the local folder ```volumes/homebridge``` with the container. This will allow you to recreate or update the docker container without losing any HomeKit settings or Homebridge plugins.

Save and close the file by pressing ```CTRL+X```, then ```Y```, then ```Enter```.

## 3. Start Homebridge

Start the Homebridge Docker container by running:

```
docker compose up -d
```

* It might take some time to download and start the initial image.
* Docker will now download the latest [homebridge/homebridge](https://hub.docker.com/r/homebridge/homebridge/) docker image. 
* The ```-d``` flag tells ```docker compose``` to run the container as a background process.

You'll probably want to view the Homebridge logs to check everything is working

```
docker compose logs -f
```

Your Homebridge ```config.json```, plugins and all HomeKit data will be stored in the newly created ```volumes/homebridge``` directory.

# Managing Homebridge

To manage Homebridge go to `http://<ip of raspberry pi>:8581` in your browser. For example, `http://192.168.1.20:8581`. From here you can install, remove and update plugins, modify the Homebridge `config.json` and restart Homebridge.

To find the IP address of your Raspberry Pi you can run:

```
hostname -I
```

![Homebridge UI](https://github.com/homebridge/homebridge-config-ui-x/blob/latest/screenshots/homebridge-config-ui-x-plugins.png)

You can restart the container by running:

```
docker compose restart homebridge
```

## Connect iOS / HomeKit

You should now be able to see the ```Homebridge``` as a new HomeKit accessory in the Apple iOS Home App. You can pair the device using the QR code displayed in the Homebridge UI.

1. Open the Home <img src="https://user-images.githubusercontent.com/3979615/78010622-4ea1d380-738e-11ea-8a17-e6a465eeec35.png" height="16.42px"> app on your device.
2. Tap the Home tab, then tap <img src="https://user-images.githubusercontent.com/3979615/78010869-9aed1380-738e-11ea-9644-9f46b3633026.png" height="16.42px">.
3. Tap *Add Accessory*, then scan the QR code shown in the Homebridge UI.

If you cannot scan the QR code, follow these steps:

1. Open the Home <img src="https://user-images.githubusercontent.com/3979615/78010622-4ea1d380-738e-11ea-8a17-e6a465eeec35.png" height="16.42px"> app on your device.
2. Tap the Home tab, then tap <img src="https://user-images.githubusercontent.com/3979615/78010869-9aed1380-738e-11ea-9644-9f46b3633026.png" height="16.42px">.
3. Tap *Add Accessory*, and select *I Don't Have a Code or Cannot Scan*.
4. Enter the Homebridge PIN, this can be found under the QR code in the Homebridge UI.

See [Connecting Homebridge To HomeKit](https://github.com/homebridge/homebridge/wiki/Connecting-Homebridge-To-HomeKit) for more help.

## Updating Homebridge / Node.js

To update Homebridge or Node.js to the latest version you just need to pull the latest version of [homebridge/homebridge](https://hub.docker.com/r/homebridge/homebridge/). If you update Homebridge or Node.js from inside the container, those updates are replaced the next time you update the image.

Go to the directory containing your `docker-compose.yml` file:

```
cd ~/homebridge
```

Download the latest [homebridge/homebridge](https://hub.docker.com/r/homebridge/homebridge/) image:

```
docker compose pull homebridge
```

If a newer version of the image was downloaded, upgrade the container using the new image by running the ```up``` command again:

```
docker compose up -d
```

See [How To Update Docker Homebridge](https://github.com/homebridge/docker-homebridge/wiki/How-To-Update-Docker-Homebridge) for more details.

## Shell Access

If you require shell access to the container you can run:

```
docker compose exec homebridge sh
```
