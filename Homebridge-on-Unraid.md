## How to setup Homebridge & Docker on an Unraid Server

This guide will show you how to run the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) docker image on an Unraid Server.

- [Requirements](#requirements)
- [Installing Docker on an Unraid Server](#installing-docker-on-an-unraid-server)
- [Step 1: Download Docker Image](#1-download-docker-image)
- [Step 2: Create Container](#2-create-container)
- [Step 3: Installing Plugins](#3-installing-plugins)
- [Step 4: Customising config.json](#4-customising-configjson)
- [Viewing Homebridge Logs](#viewing-homebridge-logs)
- [Connect iOS / HomeKit](#connect-ios--homekit)
- [Updating Homebridge](#updating-homebridge)

## Requirements 

* An [Unraid Server](https://unraid.net) setup with `Unraid Server OS 6.x` or above.

## Installing Docker on an Unraid Server

Docker is built in to unraid server 6, with a built in [Docker Manager](https://wiki.unraid.net/UnRAID_6/Docker_Management).

## 1. Download Docker Image

- From the Unraid Dashboard, go to the `Apps` section and then search for and download the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) image.
- Click `Click Here To Get More Results From DockerHub`, so that it pulls in [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/). 

<span align="center">

<a href=""><img width="355" alt="oznu/homebridge" src="https://user-images.githubusercontent.com/9875439/79282627-4c09a880-7e7b-11ea-971c-6805c3e7fb23.png?small" width="500px"></a>

</span>

- From here you will see the docker image `homebridge` by `oznu`. 
- Click Install, this will initial the Create of the Container.

![Download oznu/homebridge docker image](https://user-images.githubusercontent.com/9875439/79185265-0a75f080-7ddc-11ea-8b60-34ebc865cc2c.png?small)

## 2. Create Container

A new container using the [oznu/homebridge](https://hub.docker.com/r/oznu/homebridge/) image will be created once configured.

- Name your container appropriately and then click ```Advanced View```.

- For `WebUI` This field allows you to launch homebridge from Unraid to the Homebridge WebUI. You will want to imput your Unraid Server IP with the Port You select for the Config UI. 
	- Example: `http://192.168.7.206:8584`

- `Network Type` must be `Host`.

- For `Extra Parameters` type in `--restart=always`. This is recommended if you want your container to automatically restart after your Unraid Server reboots or if Homebridge crashes.

![Create container](https://user-images.githubusercontent.com/9875439/79395221-cb13e500-7f3e-11ea-896d-669ecd1dba03.png)

- Select `Add another Path, Port, Variable, Label or Device` to add the following: `Web UI Port`, `PUID`, `PGID`, `Homebridg Config UI`, and `Config UI Port`.

![General settings](https://user-images.githubusercontent.com/9875439/79395224-cbac7b80-7f3e-11ea-8b79-f4d9f41448a9.png)

- Setup Each Below:
	- `Config Folder`: 
		- `Config Type`: `Path`
		- `Name`:`Config Folder` 
		- `Container Path`: `/homebridge` 
		- `Host Path`: `/mnt/user/appdata/homebridge` 
		- `Access Mode`: `Read/Write`
		- `Required`: `Yes` 

	![Config Folder](https://user-images.githubusercontent.com/9875439/79282636-4f049900-7e7b-11ea-9300-48506a0dcfe5.png?small)

	- `Web UI Port`:
		- `Config Type`: `Port`
		- `Name`:`Web UI` 
		- `Host Port`: `8581`, The Port you want the Web UI on.
		- `Default Value`: `8581`, Same as `Host Port`
		- `Connection Type`: `TCP`
		- `Required`: `Yes`

	![Web UI Port](https://user-images.githubusercontent.com/9875439/79395218-ca7b4e80-7f3e-11ea-89d5-613101e09473.png?small)

	- `PUID`:
		- `Config Type`: `Variable`
		- `Name`:`PUID` 
		- `Key`: `PUID`
		- `Value`: `1000`
		- `Required`: `Yes`

	![PUID](https://user-images.githubusercontent.com/9875439/79395216-c94a2180-7f3e-11ea-93c9-c854c83ef9f1.png?small)

	- `PGID`:
		- `Config Type`: `Variable`
		- `Name`:`PGID` 
		- `Key`: `PGID`
		- `Value`: `1000`
		- `Required`: `Yes`

	![PGID](https://user-images.githubusercontent.com/9875439/79395214-c8b18b00-7f3e-11ea-8c74-3a377b7e3d8c.png?small)

	- `Homebridge Config UI`:
		- `Config Type`: `Variable`
		- `Name`:`Homebridge Config UI` 
		- `Key`: `HOMEBRIDGE_CONFIG_UI`
		- `Value`: `1`
		- `Required`: `Yes`

	![Homebridg Config UI](https://user-images.githubusercontent.com/9875439/79395213-c7805e00-7f3e-11ea-8252-831474ad0487.png?small)

	- `Config UI Port`:
		- `Config Type`: `Variable`
		- `Name`:`Homebridge Config UI Port` 
		- `Key`: `HOMEBRIDGE_CONFIG_UI_PORT`
		- `Value`: `8581`, Same as `Web UI Port`
		- `Required`: `Yes`

	![onfig UI Port](https://user-images.githubusercontent.com/9875439/79395208-c5b69a80-7f3e-11ea-89ec-bbb519ccc49a.png?small)

## 3. Installing Plugins

Plugins can be install on Config UI X as you would normally.

## 4. Customising ```config.json```

Most Homebridge plugins require you to add additional configuration in the Homebridge ```config.json``` file which will have been created in the Homebridge configuration folder defined in the above steps. 

You can open and edit the ```config.json``` in a text editor of your choice.

Some editors like **TextEdit** on OSX will try and replace the `"` with non standard quotes which will cause issues - to avoid this use a plain text editor like [Atom](https://atom.io/) or [Visual Studio Community](https://www.visualstudio.com/vs/community/).

You can use [jsonlint.com](http://jsonlint.com/) to verify your ```config.json``` is syntactically correct.

After editing the ```config.json``` file restart the Homebridge container to apply the changes.

## Viewing Homebridge Logs

You can view the Homebridge logs using the ```Log``` tab on Config UI X.

## Connect iOS / HomeKit

You should now be able to see the ```Homebridge``` as a new HomeKit accessory in the Apple iOS Home App. You can pair the device using the default pin. You can change the pin by editing the `config.json` file.

### Default Pairing Pin: `031-45-154`

When using iOS 11 you will need to select `Don't have a Code or Can't Scan` and then under the **Manual Code** heading select the `Enter code...` link.

![Home app add accessory](https://github.com/oznu/docker-homebridge/wiki/images/oznu-homebridge-docker-1-home-app-add-accessory.png)

## Updating Homebridge

To update to the latest version of Homebridge and the oznu/homebridge container:

1. [Download the latest version of Homebridge](#1-download-docker-image)
2. On the `Apps` tab, Click `Check for Updates`
3. If Updates existing for homebridge container, Unraid Dashboard will display.
3. Select `Update` then wait, Unraid Docker managment will do the rest.
5. If all setup correctly the `homebridge` container will start up as normal.