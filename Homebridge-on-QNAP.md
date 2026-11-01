## Not Supported QNAP Devices ##

* QNAP TS-431P3

Homebridge Docker images are moving to Ubuntu 26.04, which drops 32-bit ARM (`arm32v7`). QNAP models with a 32-bit ARM processor will stop getting Homebridge updates.

## Step 1: Install Container Station

Install [Container Station](https://www.qnap.com/solution/container_station/en) from App Center. Open the app and create the Docker storage directory as the default, `/Container`.

## Step 2: Create Homebridge Storage Directory

Open File Station and create a new directory named `homebridge` under `/Container`.

![image](https://user-images.githubusercontent.com/3979615/63638294-be016780-c6c9-11e9-8b0d-4117135f33fd.png)

![image](https://user-images.githubusercontent.com/3979615/63638295-c063c180-c6c9-11e9-9974-04203e377515.png)

## Step 3: Create Homebridge Container

In Container Station, go to the **Create** tab and search for `homebridge` and click **Install** next to `homebridge/homebridge`.

If you are using Container Station 3 (2023 or later), you will see a blue "explore" button at the top that you need to use instead.  Be sure to select the `DEPLOY` button for `homebridge/homebridge` and not the old `oznu/homebridge` package!

![image](https://user-images.githubusercontent.com/3979615/63638285-a32ef300-c6c9-11e9-8c4a-54f290e04acf.png)

### Choose the `latest` tag

![image](https://user-images.githubusercontent.com/3979615/63638300-d3769180-c6c9-11e9-902f-55f4e62e1f1d.png)

## Step 4: Configure the Container

Name the container `homebridge` then click the **Advanced Settings** button:

![image](https://user-images.githubusercontent.com/3979615/63638323-22242b80-c6ca-11e9-9c00-1415c5b302ff.png)

### Set Environment Variables

Set this environment variable to your own time zone - [see the list of time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). See [Optional Parameters](https://github.com/homebridge/docker-homebridge#optional-parameters) for the other settings you can use.

If you are using Container Station 3 (2023 or later), click "add" to add the variable. There are a lot of existing variables you do not need to edit.

```
TZ=Australia/Canberra
```

The Homebridge UI is always turned on in this image, on port `8581`. You do not need to add the old `HOMEBRIDGE_CONFIG_UI` or `HOMEBRIDGE_CONFIG_UI_PORT` variables shown in the picture below.

![image](https://user-images.githubusercontent.com/3979615/63638325-23edef00-c6ca-11e9-9f86-5e7bb0f2372f.png)

### Set Network Mode To `Host`

Setting the Network Mode to `Host` is required for Homebridge to work. If you are using Container Station 3 (2023 or later), you will still find this under the networks tab, but you need to click the "CUSTOM" radio button in order to select "host."

![image](https://user-images.githubusercontent.com/3979615/63638326-25b7b280-c6ca-11e9-843e-69fc01ff28a8.png)

### Set The Volume Mount

Under the *Volume From Host* section create the following mount:

* Volume From Host: `/Container/homebridge`
* Mount Point: `/homebridge`

If you are using Container Station 3 (2023 or later), delete the mount point that is auto populated. Instead, select the dropdown next to "add volume" and select `Bind Mount Host Path`.  There, select the folder in the top one, and the "container" should utilize the mount point text `/homebridge`. Ensure "RW" is selected.

**The "Mount Point" must always be `/homebridge`. If you have multiple Homebridge instances, modify the "Volume from Host" side for each container, but keep the "Mount Point" as `/homebridge`.**

![image](https://user-images.githubusercontent.com/3979615/63638327-27817600-c6ca-11e9-8fab-3c94f64d361d.png)

### Confirm Settings Are Correct

Confirm the settings you selected are correct then click **OK** to create the container.

![image](https://user-images.githubusercontent.com/3979615/63638328-29e3d000-c6ca-11e9-8e95-2acb7acc109c.png)

Wait for image to download and the container to be created:

![image](https://user-images.githubusercontent.com/3979615/63638179-24858600-c6c8-11e9-8354-d167f1588afc.png)

## Step 5: View Running Container

Click the **Containers** tab to view the running Homebridge container.

![image](https://user-images.githubusercontent.com/3979615/63638193-4bdc5300-c6c8-11e9-8764-48d6e77b0583.png)

## Manage Homebridge

To manage homebridge go to `http://<ip of your nas>:8581`.

![image](https://user-images.githubusercontent.com/3979615/63638210-95c53900-c6c8-11e9-9d13-5a11a3d00177.png)

