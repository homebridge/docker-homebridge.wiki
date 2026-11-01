## Guides

* [How to setup Homebridge with Docker on Linux](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Docker)
* [How to setup Homebridge & Docker on a Raspberry Pi](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-Raspberry-Pi)
* [How to setup Homebridge & Docker on a Synology NAS](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-Synology)
* [How to setup Homebridge on a Synology NAS using DSM Package Center](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Synology-DSM)
* [How to setup Homebridge on QNAP Container Station](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-QNAP)
* [How to setup Homebridge on LibreELEC](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-LibreELEC)
* [How to setup Homebridge on Unraid Server](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-Unraid)
* [How to setup Homebridge on Firewalla Gold Router](https://github.com/homebridge/docker-homebridge/wiki/Running-Homebridge-on-Firewalla-Gold)
* [How to setup Homebridge on TrueNAS Scale](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-TrueNAS-Scale-24.10-or-later)
* [How to setup Homebridge using Portainer](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-Portainer)
* [How to update Docker Homebridge](https://github.com/homebridge/docker-homebridge/wiki/How-To-Update-Docker-Homebridge)
* [How to run more than one Homebridge container](https://github.com/homebridge/docker-homebridge/wiki/Multiple-Instances-Example)

Homebridge **does not work** in Docker Desktop for Mac or Windows, because it cannot use host networking there ([details](https://github.com/homebridge/docker-homebridge/issues/570)).

## Image Variants

| Image Tag      | Architectures             | OS            | Release Type |
| :------------- | :------------------------ | :------------ | :----------- |
| latest, ubuntu | amd64, arm32v7*, arm64v8  | Ubuntu 24.04  | Stable       |
| synology       | amd64, arm32v7, arm64v8   | Ubuntu 22.04  | Stable       |
| beta           | amd64, arm32v7*, arm64v8  | Ubuntu 24.04  | Beta         |
| alpha          | amd64, arm64v8            | Ubuntu 26.04  | Alpha        |
| legacy         | amd64, arm32v7*, arm64v8  | Ubuntu 24.04  | Legacy       |

\* During fall 2026, every image except `synology` moves to Ubuntu 26.04, one release stream at a time. Node.js no longer publishes 32-bit ARM builds, so `arm32v7` (32-bit ARM) is dropped when a stream moves to Ubuntu 26.04. If you run Homebridge in Docker on a 32-bit ARM device, move to a 64-bit (`arm64v8`) operating system to keep getting updates.

Each release is also published under a dated tag, for example `2026-10-30` for stable or `beta-2026-10-31` for beta. See [Available Images](https://github.com/homebridge/docker-homebridge#-available-images) in the README for the latest details.
