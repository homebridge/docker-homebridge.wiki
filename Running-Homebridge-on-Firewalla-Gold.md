[Firewalla Gold](https://firewalla.com/products/firewalla-gold) ([GitHub](https://github.com/firewalla/firewalla)) is a multi-gigabit router with a firewall and built in VPN server and client that runs on Ubuntu and so it can run lots of things, including docker. Here are the steps necessary to get homebridge running on Firewalla.

- [Installation](#installation)
- [Starting Homebridge Docker Automatically at Firewalla Reboot 
](#Starting-Homebridge-Docker-Automatically-at-Firewalla-Reboot 
)
- [Updating Homebridge / Node.js](#updating-homebridge--nodejs)
- [Shell Access to Your docker Container](#shell-access-to-your-docker-Container)
- [Track firewalla CPU temperature](#track-firewalla-cpu-temperature)

## Installation

1. [Login](https://help.firewalla.com/hc/en-us/articles/115004397274-How-to-access-Firewalla-using-SSH-) to Firewalla. The username is `pi` (and is unchangable). Your password is generated in the Firewalla app. `Settings > Advanced > Configurations SSH Console`
1. Create a homebridge directory. 

```
pi@firewalla:~ (Firewalla) $ mkdir /home/pi/.firewalla/run/docker/homebridge/
pi@firewalla:~ (Firewalla) $ cd /home/pi/.firewalla/run/docker/homebridge/
```

3. Create a `docker-compose.yml` file

```
pi@firewalla:~/homebridge (Firewalla) $ vi docker-compose.yml
```
enter the following: 
```
version: '2'
services:
  homebridge:
    image: oznu/homebridge:latest
    container_name: homebridge
    restart: always
    network_mode: host
    environment:
      - PGID=1000
      - PUID=1000
      - HOMEBRIDGE_CONFIG_UI=1
      - HOMEBRIDGE_CONFIG_UI_PORT=8080
      - TZ=[Set your timezone appropriately]
    volumes:
      - ./homebridge:/homebridge
```
Note: 
* For TZ [lookup](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) your timezone.
* You can change `HOMEBRIDGE_CONFIG_UI_PORT` to another port if you are already running something on port `8080`.

4. Start docker and pull the latest image.

```
pi@firewalla:~/homebridge (Firewalla) $ cd /home/pi/.firewalla/run/docker/homebridge
pi@firewalla:~/homebridge (Firewalla) $ sudo systemctl start docker
pi@firewalla:~/homebridge (Firewalla) $ sudo docker-compose up -d
Pulling homebridge (oznu/homebridge:latest)...
latest: Pulling from oznu/homebridge
cbdbe7a5bc2a: Pull complete
611b74f36822: Pull complete
ea7e7f0d86d0: Pull complete
1b679d7d92e2: Pull complete
Digest: sha256:3bc5476f7003f6b95071c2bcace31479c7a6498051e431970f674c6bdcf5336f
Status: Downloaded newer image for oznu/homebridge:latest
Creating homebridge ... done
```

5. Verify the Homebrdige container is running.

```
pi@firewalla:~/homebridge (Firewalla) $ sudo docker ps
CONTAINER ID        IMAGE                    COMMAND             CREATED              STATUS              PORTS               NAMES
cfb1c63c8b36        oznu/homebridge:latest   "/init"             About a minute ago   Up About a minute                       homebridge
pi@firewalla:~/homebridge (Firewalla) $ 
```

6. Set docker to run after reboot.

```
sudo systemctl enable docker
```

7. Confirm the homebridge container is running using the terminal (step 5) or, open the webUI

```
http://yourfirewallaLANIP:8080
```

If firewalla is your DNS server, you can also try ``http://fire.walla:8080/``

The default homebridge `user/password` is `admin/admin`. It may take a minute for the docker container to start and be ready to serve the web page. 

8. Add `"mdns": { "interface": "LAN-IP-of-Gold" }` to your homebridge `config.json` file. Check [here](https://github.com/homebridge/homebridge/issues/1957) for more details. For example, 

```
{
"mdns": {
"interface": "192.168.0.1"
},
     "bridge": {
     "name": "Homebridge Firewalla",
     "username": "1B:20:2J:1A:1C:4B",
     "port": 52175,
     "pin": "093-48-135"
},
```
Note
* the `interface` should be the IP address of your Firewalla on your LAN. often, 192.168.0.1 but this will vary depending on how you configure it.
* the `username` does not have to be the MAC address of your firewalla but it can be.
* the `PIN` just be in the format `xxx-xx-xxx` but can be any digits you choose.

9. Change the user name, PIN, and hostname in the homebridge `config.json` file.
10. Delete “persist” and “accessories“ dirs in the `/home/pi/.firewalla/run/docker/homebridge/homebridge` directory. You can use the shell in the homebridge UI or login to the docker container from another machine.

```
% cd /home/pi/.firewalla/run/docker/homebridge/homebridge
% rm persist accessories
```

11. Open the homebridge UI in a browser again.
12. Restart the docker container. (In the homebridge UI top right menu, “Restart Container”.)
13. Go to the Homebridge UI and the Plugins tab. Search for, “Homebridge Dummy” and install it. 
14. Add the required configuration by opening the Config tab in thee UI. Within the accessories section, add this (an example). If there’s no accessory homekit may not show anything when you try to add the homebridge accessory. 

````
   "accessories": [
        {
            "accessory": "DummySwitch",
            "name": "switch",
            "stateful": true
        }
````

Note firewalla will show an IPV6 address in the UI even if you have disabled ipv6. Also, it will report your WAN IP as the ipv4 address which isn’t standard for homebridge. Neither of these seems to impact things working though.

15. Add the homebridge accessory to the iOS Home app by scanning the QR Code.

## Starting Homebridge Docker Automatically at Firewalla Reboot 

Note, currently this is only enabled on 1.971 early access and later.

1. Make and cd to the directory where you can create startup scripts `/home/pi/.firewalla/config/post_main.d`
```
pi@firewalla:~/ (Firewalla) $ mkdir /home/pi/.firewalla/config/post_main.d
pi@firewalla:~/ (Firewalla) $ cd /home/pi/.firewalla/config/post_main.dridge
```

2. Find out your docker container ID number.

```
pi@firewalla:~/.firewalla/config/post_main.d (Firewalla) $ sudo docker ps
CONTAINER ID        IMAGE                    COMMAND             CREATED             STATUS              PORTS               NAMES
f4d71703ff4a        oznu/homebridge:latest   "/init"             12 hours ago        Up 6 minutes                            homebridge
```
You will need the container id to put inside the quotes where it says `dockerid` below. 

3. Create a file called `start.sh` in `/home/pi/.firewalla/config/post_main.d` containing the following:

```
#!/bin/bash
dockerid=$(sudo docker ps | grep -v CONTAINER | cut -f1 -d ' ')
  
# start docker
cd /homebridge
sudo systemctl enable docker
sudo docker start $dockerid
```

Now docker should restart if you reboot Firewalla.

## Updating Homebridge / Node.js

To update Homebridge or Node.js to the latest version you just need to pull the latest version of [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/).

1. Go to the directory containing your `docker-compose.yml` file:

```
pi@firewalla:~/ (Firewalla) $ cd /home/pi/.firewalla/run/docker/homebridge/
```

2. Find out your docker ID number by 

```
pi@firewalla:~/.firewalla/config/post_main.d (Firewalla) $ sudo docker ps
CONTAINER ID        IMAGE                    COMMAND             CREATED             STATUS              PORTS               NAMES
f4d71703ff4a        oznu/homebridge:latest   "/init"             12 hours ago        Up 6 minutes                            homebridge
```

You will need the container id to put inside the quotes where it says `dockerid` below. 

3. Stop the container using the `dockerid` from above.

```
pi@firewalla:~/.firewalla/config/post_main.d (Firewalla) $ sudo docker stop f4d71703ff4a
```

4. Download the latest [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) image:

```
pi@firewalla:~/homebridge (Firewalla) $ sudo docker-compose pull oznu/homebridge:latest
```

If a newer version of the image was downloaded, upgrade the container using the new image by running the ```up``` command again:

```
pi@firewalla:~/homebridge (Firewalla) $ sudo docker-compose up -d
```

## Shell Access to your docker Container

If you require shell access to the container you can run:

```
pi@firewalla:~/homebridge (Firewalla) $ sudo docker-compose exec homebridge sh
```

## Track firewalla CPU temperature 

Bonus! If you want to track the CPU temperatures of firewalla in Homekit do this:

1. Add the following to the Accessory part of Homebridge `config.json`

````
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
````

2. Install [home bridge-Linux-temperature](https://github.com/cmsj/homebridge-linux-temperature#readme)
3. Restart homebridge
![](https://i.ibb.co/x8sWZgX/17-D20170-3373-42-DC-9843-DA7277871-C6-D.png[)