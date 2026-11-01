This guide provides step-by-step instructions to show you how to install Homebridge on Docker using Portainer.

- [Prerequisites](#prerequisites)
- [Installing Homebridge](#installing-homebridge)
  * [Step 1: Create New Stack](#step-1-create-new-stack)
  * [Step 2: Wait For Image To Download](#step-2-wait-for-image-to-download)
  * [Complete: Login to the Homebridge UI](#complete-login-to-the-homebridge-ui)
- [Configuration Reference](#configuration-reference)

# Prerequisites

* A [Portainer](https://docs.portainer.io/start/install) setup on a **Linux host** on the same network as your HomeKit clients

Homebridge **does not work** in Docker Desktop for Mac or Windows, because it cannot use host networking there ([details](https://github.com/homebridge/docker-homebridge/issues/570)).

# Installing Homebridge

## Step 1: Create New Stack

In Portainer, go to the **Stacks** tab, then click **Add Stack**:

<p align="center">
<img width="600px" alt="Homebridge Portainer Add Stack" src="https://user-images.githubusercontent.com/3979615/97512108-cf848480-19dc-11eb-9cac-54ce783eb678.png">
</p>

Give your new stack a name, then paste the following into the **Web Editor** section:

```yml
services:
  homebridge:
    image: homebridge/homebridge:latest
    container_name: homebridge
    restart: always
    network_mode: host
    environment:
      - TZ=Australia/Sydney
      - HOMEBRIDGE_CONFIG_UI_PORT=8581
    volumes:
      - homebridge:/homebridge
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "1"
volumes:
  homebridge:
```

Note: 

* Change `TZ` to your own time zone - [see the list of time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
* You can change `HOMEBRIDGE_CONFIG_UI_PORT` to another port if you are already running something on port `8581`. This setting is only used the first time Homebridge starts. After that, change the port in the Homebridge UI settings.
* Do not add a `version:` line. It is no longer needed and Docker Compose ignores it.

Click **Deploy the stack**.

<p align="center">
<img width="600px" alt="Homebridge Portainer Add Stack Edit" src="https://user-images.githubusercontent.com/3979615/97512116-d3180b80-19dc-11eb-84ce-23b052bad976.png">
</p>

## Step 2: Wait For Image To Download

The image will now download and the container will be created. This may take several minutes, please be patient.


## Complete: Login to the Homebridge UI

The container is now setup and ready for use.

You can access the Homebridge UI using `http://IP_ADDRESS:8581`, replacing IP_ADDRESS with the IP of your Portainer server.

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
| **Restart Command**   | `docker restart homebridge`                  |
| **Stop Command**      | `docker stop homebridge`                     |
| **Start Command**     | `docker start homebridge`                    |
| **View Logs Command** | `docker logs -f homebridge`                  |


