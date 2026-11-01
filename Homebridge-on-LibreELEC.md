This guide will show you how to run the homebridge/homebridge docker image on a LibreELEC device.

## 1. Enable SSH Access

From the Kodi Confluence main menu, navigate to `SYSTEM` -> `LibreELEC` -> `Services` -> `Enable SSH`

## 2. Install Docker Add-on

From the Kodi Confluence main menu navigate to `Add-ons` -> `Download` -> `Services` -> `Docker`

## 3. Connect Over SSH

We should now be able to log in to LibreELEC via an SSH session on another machine on the local network. From this remote machine, enter the following:

```shell
ssh root@<IP address of the LibreELEC device> 
```

Provide the default password of `libreelec` or `openelec`.

## 4. Disable LibreELEC's Avahi Service

LibreELEC's `avahi-daemon` service conflicts with the Homebridge process, so you need to disable it first:

```shell
systemctl stop avahi-daemon
systemctl disable avahi-daemon
```

## 5. Create Homebridge Storage Directory

This is where your Homebridge `config.json` and other important files will be stored.

```shell
mkdir /storage/homebridge
```

## 6. Start Homebridge

Run this command to start Homebridge.

```shell
docker run -d --restart=always --net=host \
  --name=homebridge \
  -v /storage/homebridge:/homebridge \
  -e TZ=Australia/Sydney \
  homebridge/homebridge:latest
```

* Change `TZ` to your own time zone - [see the list of time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
* The Homebridge UI is always turned on in this image, on port `8581`.

> [!IMPORTANT]
> Homebridge Docker images are moving to Ubuntu 26.04, which drops 32-bit ARM (`arm32v7`). To check what your device uses, run `docker version` and look at the `OS/Arch` line under `Server`. If it says `linux/arm` (not `linux/arm64`), your LibreELEC build is 32-bit and will stop getting Homebridge updates. Install a 64-bit LibreELEC build if one is available for your device.

## 7. Ensure Homebridge Starts On Boot

Some users have reported Homebridge is not starting on boot despite the container being start with `--restart=always`. Use this workaround if you're experiencing this problem:

Open `/storage/.config/autostart.sh` for editing in nano:

```shell
nano /storage/.config/autostart.sh
```

Add this line to the bottom of the file:

```
docker restart homebridge
```

## 8. Managing Homebridge

To manage Homebridge go to `http://<IP address of the LibreELEC device>:8581` in your browser. For example, `http://192.168.1.20:8581`. From here you can install, remove and update plugins, modify the Homebridge `config.json` and restart Homebridge.

![Homebridge UI](https://github.com/homebridge/homebridge-config-ui-x/blob/latest/screenshots/homebridge-config-ui-x-darkmode-plugins.png)

## Useful Docker Commands

#### Viewing Logs

```shell
docker logs -f homebridge
```

####  Restarting Homebridge

```shell
docker restart homebridge
```

#### Removing Homebridge Container

```shell
docker rm -f homebridge
```

#### Download Latest Image

```shell
docker pull homebridge/homebridge:latest
```

After downloading a new version of the image, remove the existing container and recreate it using the command shown in Step 6. You won't lose any config or settings since this is stored in `/storage/homebridge`.