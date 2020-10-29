## Guides

* [How to setup Homebridge & Docker on a Raspberry Pi](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-Raspberry-Pi)
* [How to setup Homebridge & Docker on a Synology NAS](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-Synology)
* [How to setup Homebridge on a Synology NAS using DSM Package Center](https://github.com/oznu/homebridge-syno-spk#how-to-install)
* [How to setup Homebridge on LibreELEC](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-LibreELEC)
* [How to setup Homebridge on Unraid Server](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-Unraid)
* [How to setup Homebridge on Firewalla Gold Router](https://github.com/oznu/docker-homebridge/wiki/Running-Homebridge-on-Firewalla-Gold)
* [How to setup Homebridge using Portainer](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-Portainer)


## Image Variants

| Image Tag             | Architectures           | OS            | 
| :-------------------- | :-----------------------| :------------ | 
| latest                | amd64, arm32v6, arm64v8 | Alpine Linux 3.11  |
| ubuntu                | amd64, arm32v7, arm64v8 | Ubuntu 18.04  | 
| ubuntu-no-avahi       | amd64, arm32v7, arm64v8 | Ubuntu 18.04  | 

*Note: Avahi is now disabled by default in all Alpine builds as Homebridge no longer requires it. If you have a plugin that requires avahi, it can enabled by setting the environment variable `ENABLE_AVAHI=1`.*