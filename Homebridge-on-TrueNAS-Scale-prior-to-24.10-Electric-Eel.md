> [!WARNING]
> This guide is old. It only applies to TrueNAS Scale versions before 24.10, which used Kubernetes for apps. If you are running 24.10 or later (including TrueNAS Community Edition 25.04 and later), please follow [this guide](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-TrueNAS-Scale-24.10-or-later). If you can, update TrueNAS and use the new guide.

This guide provides step-by-step instructions to show you how to install Homebridge on TrueNAS Scale using Docker.

- [Prerequisites](#prerequisites)
- [Installing Homebridge](#installing-homebridge)
  * [Step 1: Create Dataset for Homebridge](#step-1-create-dataset-for-homebridge)
  * [Step 2: Create Homebridge Docker Container](#step-2-create-homebridge-docker-container)
  * [Step 3: Configure Homebridge Network Settings](#step-3-configure-homebridge-network-settings)
  * [Complete: Login to the Homebridge UI](#complete-login-to-the-homebridge-ui)
- [Configuration Reference](#configuration-reference)

# Prerequisites

* TrueNAS Scale before 24.10

# Installing Homebridge

## Step 1: Create Dataset for Homebridge

From the **Storage** section of the TrueNAS application, create a new dataset that will be used to store your Homebridge config and plugins.

## Step 2: Create Homebridge Docker Container

From the **Apps** section, select **Launch Docker Image**. Enter the details as follows:

1. Application Name: `homebridge`
2. Container Image:
    - Image repository: `homebridge/homebridge`
    - Image tag: `latest`
3. Container Entrypoint: _no changes_
4. Container Environment Variables: _no changes_
5. Networking:
    - Add external Interfaces
        - Select the interface on which your TrueNAS is connected to your home network
        - Use DHCP
6. Port Forwarding: _no changes_
7. Storage:
    - Configure Host Path Volumes
        * Host Path: `path to the dataset created in step 1`
        * Mount Path: `/homebridge`
8. Workload Details: _no changes_
9. Scaling/Upgrade Policy:
    - Update Strategy: `Kill existing pods before creating new ones`
10. Resource Reservation: _no changes_
11. Resource Limits: _no changes_
12. Portal Configuration: _no changes_
13. Confirm Options: `Save`

## Step 3: Configure Homebridge Network Settings

The container is now setup and almost ready for use and can be accessed on port `8581`.
However, there are two network interfaces in the container: an internal one for the kubernetes cluster and an external one on your home network.
We need to tell homebridge which interface to use for communicating with HomeKit.

You can access the Homebridge UI using `http://IP_ADDRESS:8581`.
Once you log in, select `Settings` from the side menu.
Under the `Network` section, click the gear icon by `Network Interfaces`. Here you can choose which interface homebridge should listen on. We need to pick the interface that is exposed to our home network, and make sure the interface that is attached to kubernetes is not selected. (Usually this will mean removing the check from `eth0` and leaving `net1` checked, but you can see the IP addresses for each interface to make sure you are picking the correct one).
We also need to change the `mDNS Advertiser` to something other than `bonjour HAP` (Avahi will work fine). Unfortunately `bonjour HAP` which is selected by default, does not support choosing a single interface, but defaults to whatever interface is the first on the list (which is usually the wrong one).

## Complete: Login to the Homebridge UI

Homebridge should now be able to communicate with HomeKit on your home network.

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


