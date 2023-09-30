This guide provides step-by-step instructions to show you how to install Homebridge on TrueNAS Scale as a using Docker.

- [Prerequisites](#prerequisites)
- [Installing Homebridge](#installing-homebridge)
  * [Step 1: Create Dataset for Homebridge](#step-1-create-dataset-for-homebridge)
  * [Step 2: Disable mDNS on TrueNAS Scale Host](#step-2-disable-mdns-on-truenas-scale-host)
  * [Step 3: Create Homebridge Docker Container](#step-3-create-homebridge-docker-container)
  * [Complete: Login to the Homebridge UI](#complete-login-to-the-homebridge-ui)
- [Configuration Reference](#configuration-reference)

# Prerequisites

* TrueNAS Scale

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
    - Set DNS settings
        - Set DNS policy to "Ignore DNS setting from the Kubernetes cluster"
        - Add a nameserver (your router's IP should work here, but `8.8.8.8` works in a pinch)
6. Port Forwarding: _no changes_
7. Storage:
    - Configure Host Path Volumes
        * Host Path: `path to the dataset created in step 1`
        * Mount Path: `/homebridge`
8. Workload Details:
    - Add Capability `CAP_NET_ADMIN`
9. Scaling/Upgrade Policy:
    - Update Strategy: `Kill existing pods before creating new ones`
10. Resource Reservation: _no changes_
11. Resource Limits: _no changes_
12. Portal Configuration: _no changes_
13. Confirm Options: `Save`

## Step 3: Container Startup Configuration

The container is now setup and almost ready for use and can be accessed on port `8581`.
However, there are two network interfaces in the container: an internal one for the kubernetes cluster and an external one on your home network.
The former interface will keep homebridge from properly communicating with HomeKit.
We must remove that interface on container startup, through Homebridge's startup script configuration (this is why we need the `CAP_NET_ADMIN` capability).

You can access the Homebridge UI using `http://IP_ADDRESS:8581`.
Once you log in, click on the elipses in the top right and select `Startup Script`
To the bottom of the startup script, add the following (replace `YOUR_ROUTER_IP` with the actual IP of your router):

```
ifconfig eth0 down
route add default gw YOUR_ROUTER_IP
```

Now `Stop` and `Start` Homebridge _from the TrueNAS Scale UI_.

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
| **Update Node CMD**   | `hb-service update-node`                     |


