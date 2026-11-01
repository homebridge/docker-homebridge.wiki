> [!WARNING]
> This guide does only apply for TrueNAS Scale 24.10 or later versions. If you are running an earlier version, please follow [this guide](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-TrueNAS-Scale-prior-to-24.10-Electric-Eel).

This guide provides step-by-step instructions to show you how to install Homebridge on TrueNAS Scale using Docker.

- [Prerequisites](#prerequisites)
- [Installing Homebridge](#installing-homebridge)
  * [Step 1: Create Dataset for Homebridge](#step-1-create-dataset-for-homebridge)
  * [Step 2: Be aware of your environment](#step-2-be-aware-of-your-environment)
  * [Step 3: Create Homebridge Docker Container](#step-3-create-homebridge-docker-container)
  * [Complete: Login to the Homebridge UI](#complete-login-to-the-homebridge-ui)
- [Configuration Reference](#configuration-reference)

# Prerequisites

* TrueNAS Scale &ge; 24.10. From version 25.04, TrueNAS Scale is called **TrueNAS Community Edition**. This guide applies to it too.

# Installing Homebridge

## Step 1: Create Dataset for Homebridge

From the **Storage** section of the TrueNAS application, create a new dataset that will be used to store your Homebridge config and plugins.

## Step 2: Be aware of your environment

There are a few technical details that you must collect before configuring homebridge.

1. What is your **subnet** (CIDR notation)? In this guide, we will use `10.42.42.0/24` as our subnet.
2. What is your **gateway**? In this guide, we will use `10.42.42.1` as our gateway.
3. The path of your homebridge **dataset**. In this guide, we will use `/mnt/apps/homebridge` as our dataset path.
4. Pick an **IPv4 address** in your subnet that you want to use for homebridge. The address should not be occupied by another tenant in the network. In this guide, we will use `10.42.42.10` as our IPv4 address.
5. The ID of the **NIC** your TrueNAS is using. Navigate to the network section. In the interface block, you will find the names of the used interfaces. In this guide, we will use `enp3s0` as our NIC.

## Step 3: Create Homebridge Docker Container

1. Navigate to the **"Apps"** section.
2. Click on **"Discover Apps"**.
3. Click on the **three dots** next to the "Custom App" button. Then click on **"Install via YAML"**.
4. Specify a name, e.g. "homebridge"
5. In the custom config field, paste the config from below. Adjust lines 5, 8, 9, 21, 24 and 26 according to your environment.
6. If required, you can modify the resource limits as well. However, the default ones below should work just fine for most setups.
7. Click **"Save"**

```yaml
networks:
  homebridge_net:
    driver: macvlan
    driver_opts:
      parent: enp3s0 # your NIC
    ipam:
      config:
        - gateway: 10.42.42.1 # gateway of your LAN
          subnet: 10.42.42.0/24 # subnet of your LAN
services:
  homebridge:
    container_name: homebridge
    deploy:
      resources:
        limits:
          cpus: '2.5'
          memory: 3072M
    image: homebridge/homebridge:latest
    networks:
      homebridge_net:
        ipv4_address: 10.42.42.10 # homebridge IPv4
    restart: unless-stopped
    volumes:
      - /mnt/apps/homebridge:/homebridge # homebridge dataset
    environment:
      - TZ=Europe/London # your time zone
```

Change `TZ` to your own time zone - [see the list of time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

## Complete: Login to the Homebridge UI

Homebridge should now be able to communicate with HomeKit on your home network. You can access the Homebridge UI using `http://IP_ADDRESS:8581`, where `IP_ADDRESS` is the IPv4 address you picked for Homebridge (in this guide, `http://10.42.42.10:8581`).

This setup uses a `macvlan` network, so Homebridge gets its own IP address on your home network. With `macvlan`, the TrueNAS server itself cannot reach the container. Open the Homebridge UI from another device, such as your computer or phone.

The [Homebridge UI](https://github.com/homebridge/homebridge-config-ui-x) web interface will allow you to install, remove and update plugins, and modify the Homebridge config.json and manage other aspects of your Homebridge service.

<p align="center">
  <img width="600px" src="https://user-images.githubusercontent.com/3979615/71886653-b16d3f80-3190-11ea-9ff8-49dc4ae4fff0.png">
</p>

# Configuration Reference

This table contains important information about your setup. You can use the information provided here as a reference when configuring or troubleshooting your environment after setting up Homebridge using the instructions below.

|                       | File Location / Command                      |
|-----------------------|----------------------------------------------|
| **Config File Path**  | `/homebridge/config.json` (inside container) |
| **Storage Path**      | `/homebridge` (inside container)             |
| **Plugin Path**       | `/homebridge/node_modules` (inside container)|
| **Update Node.js**    | Update the container image. Do not update Node.js inside the container, because the next image update replaces it. |


