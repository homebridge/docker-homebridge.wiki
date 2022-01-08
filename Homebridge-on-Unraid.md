This guide provides step-by-step instructions to show you how to install Homebridge on Unraid as a using Docker.

- [Prerequisites](#prerequisites)
- [Installing Homebridge](#installing-homebridge)
  * [Step 1: Add Template Repository](#step-1-add-template-repository)
  * [Step 2: Add Container](#step-2-add-container)
  * [Step 3: Wait For Image To Download](#step-3-wait-for-image-to-download)
  * [Complete: Login to the Homebridge UI](#complete-login-to-the-homebridge-ui)
- [Configuration Reference](#configuration-reference)

# Prerequisites

* An [Unraid Server](https://unraid.net) setup with `Unraid Server OS 6.x` or above with Docker.
* Docker is built in to Unraid server 6, with a built in [Docker Manager](https://wiki.unraid.net/UnRAID_6/Docker_Management).

# Installing Homebridge

## Step 1: Add Template Repository

### For Unraid versions `>= 6.10`

In Unraid `6.10.0-rc1`, the ability to edit custom Docker template repo's [was removed](https://forums.unraid.net/bug-reports/prereleases/unraid-os-version-6100-rc1-available-r1514/?do=findComment&comment=15110), instead you have to now do this [manually](https://forums.unraid.net/topic/112170-allow-template-repositories-to-be-hosted-from-other-sources/?do=findComment&comment=1021630).

1. SSH onto your Unraid instance, e.g.

```sh
$ ssh root@my-unraid-box-ip
```

2. Run the following command to download this repo's template into your custom Docker templates directory:

```sh
$ curl -o /boot/config/plugins/dockerMan/templates-user/my-homebridge.xml \
    https://raw.githubusercontent.com/oznu/docker-homebridge/master/homebridge.xml
```

3. Verify that the file has downloaded, ensuring that the file format is correct and matches the one in this repo:

```sh
$ head -n 5 /boot/config/plugins/dockerMan/templates-user/my-homebridge.xml

<?xml version="1.0" encoding="utf-8"?>
<Containers>
  <TemplateURL>https://raw.githubusercontent.com/oznu/docker-homebridge/master/homebridge.xml</TemplateURL>
  <Beta>False</Beta>
  <Category>HomeAutomation Tools</Category>
```

As long as you've verified that the file formats match, you are good to continue with [Step 2: Add Container](#step-2-add-container).

### For Unraid versions `< 6.10`

Add the following Template Repository and click **Save**:

```
https://github.com/oznu/docker-homebridge
```

![Homebridge Unraid Add Template Repository](https://user-images.githubusercontent.com/3979615/96552010-ec46fb00-12fe-11eb-9720-bf8f7dc7f50e.png)

## Step 2: Add Container

1. Click **Add Container**, then choose `homebridge` from the template dropdown.
2. Review the defaults, then click **Apply**.

![Homebridge Unraid Add Container](https://user-images.githubusercontent.com/3979615/96552024-efda8200-12fe-11eb-8fe8-3b8da4ad07d3.png)

## Step 3: Wait For Image To Download

The image will now download the container will be created.

Click **Done** once complete.

![Homebridge Unraid Download](https://user-images.githubusercontent.com/3979615/96552030-f1a44580-12fe-11eb-8e4c-1174e4733a6d.png)

## Complete: Login to the Homebridge UI

The container is now setup and ready for use.

You can access the Homebridge UI using `http://IP_ADDRESS:8581`, or by selecting the **WebUI** option from the container in Unraid.

The default user is `admin` with password `admin`.

<p align="center">
<img src="https://user-images.githubusercontent.com/3979615/96552037-f49f3600-12fe-11eb-9aac-841bc31b558a.png" width="600px" alt="Homebridge Unraid WebUI">
</p>

The [Homebridge UI](https://github.com/oznu/homebridge-config-ui-x) web interface will allow you to install, remove and update plugins, and modify the Homebridge config.json and manage other aspects of your Homebridge service.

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
