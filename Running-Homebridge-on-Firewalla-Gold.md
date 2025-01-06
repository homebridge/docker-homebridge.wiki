This guide provides step-by-step instructions to show you how to install Homebridge on [Firewalla Gold](https://firewalla.com/products/gold) ([GitHub](https://github.com/firewalla/firewalla)), a multi-gigabit router and [Firewalla Purple](https://firewalla.com/products/purple) with a firewall and built in VPN server and client that runs on Ubuntu and so it can run lots of things, including Docker - with Homebridge.

- [Installing Homebridge](#installing-homebridge)
  * [Step 1: Create Homebridge Storage Directory](#step-1-create-homebridge-storage-directory)
  * [Step 2: Create `docker-compose.yml` File](#step-2-create-docker-composeyml-file)
  * [Step 3: Start Homebridge Container](#step-3-start-homebridge-container)
  * [Step 4: Login to the Homebridge UI](#step-4-login-to-the-homebridge-ui)
  * [Step 5: Set `mdns` Settings](#step-5-set-mdns-settings)
  * [Step 6: Reset Homebridge](#step-6-reset-homebridge)
  * [Step 7: Add To HomeKit](#step-7-add-to-homekit)
- [Major Node.js Version Updates](#major-nodejs-version-updates)
- [Updating Homebridge](#updating-homebridge)
- [Shell Access to your docker Container](#shell-access-to-your-docker-container)
- [Optional Features](#optional-features)
  * [Track firewalla CPU temperature](#track-firewalla-cpu-temperature)
  * [Scheduled reboot](#scheduled-reboot)
- [Configuration Reference](#configuration-reference)

# Installing Homebridge

Note, currently this is only tested on Firewalla Gold and Purple 1.971 and later.

## Step 1: Create Homebridge Storage Directory

[Login](https://help.firewalla.com/hc/en-us/articles/115004397274-How-to-access-Firewalla-using-SSH-) to Firewalla via SSH.

The username is `pi` (and is unchangable). Your password is generated in the Firewalla app. `Settings > Advanced > Configurations SSH Console`

Create the Homebridge storage directory, and navigate to it:

```bash
# make homebridge storage directory
mkdir /home/pi/.firewalla/run/docker/homebridge/

# change directory
cd /home/pi/.firewalla/run/docker/homebridge/
```

## Step 2: Create `docker-compose.yml` File

Create a new file named `docker-compose.yml` using your favorite editor (vi, vim, or nano) for example, by running:

```
nano docker-compose.yml
```

then enter the following:

```yml
version: '2'
services:
  homebridge:
    image: homebridge/homebridge:ubuntu
    container_name: homebridge
    restart: always
    network_mode: host
    environment:
      - PGID=1000
      - PUID=1000
      - HOMEBRIDGE_CONFIG_UI=1
      - HOMEBRIDGE_CONFIG_UI_PORT=8581
      - TZ=Australia/Sydney
      - ENABLE_AVAHI=0
    volumes:
      - '/data/homebridge:/homebridge'
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
```

Note: 

* Firewalla changed their recommendation for where to map the `/homebridge` folder. Use the path above instead of the old recommendation. If you want to edit your `config.json` outside of the homebridge UI, go to `/data/homebridge` on firewalla. 

* Adjust the `TZ` option to match your current location - [see list of timezones here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
* You can change `HOMEBRIDGE_CONFIG_UI_PORT` to another port if you are already running something on port `8581`.

Press `CTRL+X` to save the file and exit `nano`.

## Step 3: Start Homebridge Container

Run the following commands to start Docker, ensure it starts again after a reboot, and to launch the Homebridge docker container:

```bash
# start docker
sudo systemctl start docker

# tell docker to start on boot
sudo systemctl enable docker

# bring up the Homebridge docker container
sudo docker-compose up -d
```

Verify the Homebridge container is running by running `sudo docker ps`:

```bash
sudo docker ps
# CONTAINER ID        IMAGE                    COMMAND             CREATED              STATUS              PORTS               NAMES
# cfb1c63c8b36        homebridge/homebridge:ubuntu   "/init"             About a minute ago   Up About a minute                       homebridge
```

## Step 4: Login to the Homebridge UI

The container is now setup and ready for use. It may take a minute for the docker container to start and be ready to serve the web page. 

You can access the Homebridge UI using `http://FIREWALLA_LAN_IP_ADDRESS:8581`.

If Firewalla is your DNS server, you can also try `http://fire.walla:8581/`.

The [Homebridge UI](https://github.com/homebridge/homebridge-config-ui-x) web interface will allow you to install, remove and update plugins, and modify the Homebridge config.json and manage other aspects of your Homebridge service.

<p align="center">
  <img width="600px" src="https://github.com/user-attachments/assets/5bf20298-26b3-4df4-9031-471e488d2109">
</p>

If you cannot get to the homebridge UI, make edits using your favorite text editor as shown in Step 5 `mdns` Settings. Edit the `config.json` file as shown in that step. And then see if the UI will be reachable. 

## Step 5: Set `mdns` Settings

### mdns on Homebridge 1.3.0 and newer


Go to the side menu and open the `Settings` (cog). If you are running Homebridge 1.2.5 or older, skip to [here](#mdns-on-homebridge-125-and-older).

<p align="center">
  <img width="600px" src="https://github.com/user-attachments/assets/e579bae2-074e-44a4-b8a8-1d14a5825672">
</p>

Edit `Network Interfaces` under the Network section. You will want to choose the same Interface that your Home Hub (Apple HomePod or Apple TV) runs on. If you aren’t sure, go to firewalla and open the Hub device under Devices and note the Network name. In this case, it is `LAN0`. Yours may be called simply `LAN` (which is the default firewalla name). 

<p align="center">
  <img width="600px" src="https://i.ibb.co/0sjz9jL/Firewalla-hub.jpg">
</p>

`LAN0`in this example is on `192.168.0.1` (Check Firewalla `Network > LAN0`)

<p align="center">
  <img width="600px" src="https://i.ibb.co/8P3Wdj6/LAN0.jpg">
</p>
 
So back in Homebridge, choose `br0` and save (your option may look different). 

<p align="center">
  <img width="600px" src="https://github.com/user-attachments/assets/107f572d-99a5-41b1-acff-dbd5c0908c04">
</p>

Next go to `mDNS Advertiser`. 

<p align="center">
  <img width="600px" src="https://github.com/user-attachments/assets/e579bae2-074e-44a4-b8a8-1d14a5825672">
</p>

Choose `Ciao` if not already selected, and restart Homebridge via the `Power Options` item in the side menu.

<p align="center">
  <img width="600px" src="https://i.ibb.co/ZcT5n5R/Restart.png">
</p>

Note If you had previously configured `mDNS` in Homebridge as described in the section below, edit your `config.json` to remove the mDNS section below.

For more details see [mDNS Options](https://github.com/homebridge/homebridge/wiki/mDNS-Options).

### mdns on Homebridge 1.2.5 and older

When running Homebridge on Firewalla, you need to set the `mdns.interface` options in Homebridge. This tells Homebridge to only advertise your internal / local IP address, rather than your public WAN address.

Using the Homebridge UI, go to the **Config** tab, under the first `{` add the following:

```json
"mdns": { "interface": "FIREWALLA_LAN_IP_ADDRESS" },
```

Replace `FIREWALLA_LAN_IP_ADDRESS` with the internal / local IP address of your Firewalla device, then save the config by clicking **Save**.

**:warning: the `interface` should be the IP address of your Firewalla on your LAN. Often that is `192.168.0.1` but this will vary depending on how you configure it.**

## Step 6: Reset Homebridge

Within the [Homebridge UI](https://github.com/homebridge/homebridge-config-ui-x), use the drop down menu in the upper-right-corner to select *Homebridge Settings* and then choose *Reset Homebridge Accessory*.

## Step 7: Add To HomeKit

1. Open the Home <img src="https://user-images.githubusercontent.com/3979615/78010622-4ea1d380-738e-11ea-8a17-e6a465eeec35.png" height="16.42px"> app on your device.
2. Tap the Home tab, then tap <img src="https://user-images.githubusercontent.com/3979615/78010869-9aed1380-738e-11ea-9644-9f46b3633026.png" height="16.42px">.
3. Tap *Add Accessory*, then scan the QR code shown in the Homebridge UI on the **Status** tab.

Your bridge does not have any accessories yet, so you may receive a message saying Additional Set-up Required, this is ok, as you add plugins they will show up in the Home app without the need to pair again (except for Cameras and TVs).

# Major Node.js Version Updates

You should not try to upgrade the version of node.js in your local install. To upgrade Node.js you will need to download the latest version of the Docker image when it is ready. This can be done using the following commands in the section, “Updating homebridge”.

# Updating Homebridge

Updates to Homebridge can be done inside the container using the Homebridge UI, or by pulling down the latest version of the container:

```shell
# run these commands from the same directory you created the docker-compose.yml file in
cd /home/pi/.firewalla/run/docker/homebridge

# pull latest image
sudo docker-compose pull

# restart (if a new image was available)
sudo docker-compose up -d
```

After running these commands your Homebridge Docker container will automatically restart if there was an update available.

Note, once you verify that your new homebridge container is running, you may wan to run docker's [`prune` command](https://docs.docker.com/config/pruning/) to get rid of code no longer in use. 

```
sudo docker system prune
```

# Shell Access to your docker Container

If you require shell access to the container you can run:

```
sudo docker-compose exec homebridge sh
```

You can also access the containers terminal from the Homebridge UI, use the drop down menu in the upper-right-corner and select **Terminal**.

# Optional Feature

## Track firewalla CPU temperature

Bonus! If you want to track the CPU temperatures of firewalla in Homekit do this:
1. Install the [homebridge-linux-temperature](https://github.com/cmsj/homebridge-linux-temperature#readme) plugin

2. Add the following to the Accessory part of Homebridge `config.json`:

for Firewalla Gold:

```json
{
  "accessory": "LinuxTemperature",
  "name": "Core 0 Temperature",
  "sensor_path": "/sys/bus/platform/devices/coretemp.0/hwmon/hwmon1/temp2_input",
  "divisor": 1000
},
{
  "accessory": "LinuxTemperature",
  "name": "Core 1 Temperature",
  "sensor_path": "/sys/bus/platform/devices/coretemp.0/hwmon/hwmon1/temp3_input",
  "divisor": 1000
},
{
  "accessory": "LinuxTemperature",
  "name": "core 2 Temperature",
  "sensor_path": "/sys/bus/platform/devices/coretemp.0/hwmon/hwmon1/temp4_input",
  "divisor": 1000
},
{
  "accessory": "LinuxTemperature",
  "name": "Core 3 Temperature",
  "sensor_path": "/sys/bus/platform/devices/coretemp.0/hwmon/hwmon1/temp5_input",
  "divisor": 1000
}
```

for Firewalla Purple:
```json 
{
"accessory": "LinuxTemperature",
"name": "Core 0 Temperature",
"sensor_path": "/sys/class/thermal/thermal_zone0/temp",
"divisor": 1000
},
{
"accessory": "LinuxTemperature",
"name": "Core 1 Temperature",
"sensor_path": "/sys/class/thermal/thermal_zone1/temp",
"divisor": 1000
}
```


3. Restart Homebridge

The temperature of your device will be displayed:

<p align="center">
<img src="https://github.com/user-attachments/assets/b18cb8cf-e724-4e40-8492-bdd9d6627c4d" width="600px">
</p>

## Scheduled Reboot
Optionally, you can schedule homebridge to reboot at a convenient time such as the middle of the night. There are two ways to do this.

## Method 1
Do not just edit your crontab file on Firewalla or it will be wiped out every time you restart your Firewalla. Use the instructions below:
1. Login to firewalla. 
1. Edit `/home/pi/.firewalla/config/user_crontab` using your favorite editor (vi, vim, or nano).

```
cd /home/pi/.firewalla/config
nano user_crontab
```

3. Now add the following. 
```
2 1 * * * sudo /usr/bin/docker container restart homebridge
```
In this example the homebridge container will restart at 1:02am nightly in your timezone. You can use a tool like [this](https://crontab-generator.org/) to adjust the time as you wish.

Now save the file and exit the editor.

The next time your firewalla reboots, it will add this to the system crontab file and homebridge will reboot when you asked it to.

## Method 2
Use [this script](https://gist.github.com/mbierman/dd45821b53d5d22147cef217f0c0fe95) instead of directly rebooting. This allows you to do other things such as automatically update plugins and randomize your login wallpaper. 

# Configuration Reference

This table contains important information about your setup. You can use the information provided here as a reference when configuring or troubleshooting your environment after setting up Homebridge using the instructions below.

|                       | File Location / Command                      |
|-----------------------|----------------------------------------------|
| **Config File Path**  | `/homebridge/config.json` (inside container shell) |
| **Storage Path**      | `/homebridge` (inside container shell)             |
| **Restart Command**   | `sudo docker restart homebridge`                  |
| **Stop Command**      | `sudo docker stop homebridge`                     |
| **Start Command**     | `sudo docker start homebridge`                    |
| **View Logs Command** | `sudo docker logs -f homebridge`                  |