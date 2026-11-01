**:bulb: Homebridge now supports [Child Bridges](https://github.com/homebridge/homebridge/wiki/Child-Bridges) which are an easier to manage alternative to running multiple instances.**

---

Example `docker-compose.yml` file showing how to configure multiple instances:

```yml
services:
  homebridge-one:
    image: homebridge/homebridge:latest
    restart: always
    network_mode: host
    environment:
      - TZ=Australia/Canberra
      - HOMEBRIDGE_CONFIG_UI_PORT=8581
    volumes:
      - ./volumes/homebridge-one:/homebridge
  homebridge-two:
    image: homebridge/homebridge:latest
    restart: always
    network_mode: host
    environment:
      - TZ=Australia/Canberra
      - HOMEBRIDGE_CONFIG_UI_PORT=8582
    volumes:
      - ./volumes/homebridge-two:/homebridge
  homebridge-three:
    image: homebridge/homebridge:latest
    restart: always
    network_mode: host
    environment:
      - TZ=Australia/Canberra
      - HOMEBRIDGE_CONFIG_UI_PORT=8583
    volumes:
      - ./volumes/homebridge-three:/homebridge
```

Notes:

* All the containers share the host's network, so each Homebridge UI needs its own port. In this example the UIs are at `http://<ip address of your server>:8581`, `:8582` and `:8583`.
* `HOMEBRIDGE_CONFIG_UI_PORT` is only used when the `config.json` file has no UI port set yet, for example the first time Homebridge starts. To change the port later, change it in the Homebridge UI settings, or in the `config.json` file.
* Each instance must have its own storage folder.
* Change `TZ` to your own time zone - [see the list of time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
