## Guides

* [How to setup Homebridge & Docker on a Raspberry Pi](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-Raspberry-Pi)
* [How to setup Homebridge & Docker on a Synology NAS](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-Synology)
* [How to setup Homebridge on a Synology NAS using DSM Package Center](https://github.com/oznu/homebridge-syno-spk#how-to-install)
* [How to setup Homebridge on LibreELEC](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-LibreELEC)
* [How to setup Homebridge on Unraid Server](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-Unraid)


## Image Variants

| Image Tag             | Architectures           | OS            | Size   |
| :-------------------- | :-----------------------| :------------ | :----  |
| latest                | amd64, arm32v6, arm64v8 | Alpine Linux 3.11  | [![](https://images.microbadger.com/badges/image/oznu/homebridge:latest.svg)](https://microbadger.com/images/oznu/homebridge:latest) |
| ubuntu                | amd64, arm32v7, arm64v8 | Ubuntu 18.04  | [![](https://images.microbadger.com/badges/image/oznu/homebridge:ubuntu.svg)](https://microbadger.com/images/oznu/homebridge:ubuntu) |
| ubuntu-no-avahi       | amd64, arm32v7, arm64v8 | Ubuntu 18.04  | [![](https://images.microbadger.com/badges/image/oznu/homebridge:ubuntu-no-avahi.svg)](https://microbadger.com/images/oznu/homebridge:ubuntu-no-avahi) |

*Note: Avahi is now disabled by default in all Alpine builds as Homebridge no longer requires it. If you have a plugin that requires avahi, it can enabled by setting the environment variable `ENABLE_AVAHI=1`.*