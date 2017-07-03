## How to setup Homebridge & Docker on a Raspberry Pi

This guide will show you how to run the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) docker image on a Raspberry Pi. 

## Requirements 

* A Raspberry Pi 1 Model B or later (including Raspberry Pi Zero w)
* An SD Card

## Download and Install Raspbian

Get the latest copy of **Raspbian Jessie** from the official Raspberry Pi website and image this to your SD card.

https://www.raspberrypi.org/downloads/raspbian/

Raspbian Jessie Lite is prefered as there is no need to run a GUI desktop.

## Login

Power on your Raspberry Pi and connect to the console using SSH.

```
ssh pi@raspberry-pi.local
```

The default username is **pi** and password **raspberry**.

## Install Docker

To install Docker run:

```
curl -sSL https://get.docker.com/ | sh
```