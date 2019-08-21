Example `docker-compose.yml` file showing how to configure multiple instances:

```yml
version: '2'
services:
  homebridge-one:
    image: oznu/homebridge:latest
    restart: always
    network_mode: host
    environment:
      - TZ=Australia/Canberra
      - PGID=1000
      - PUID=1000
    volumes:
      - ./volumes/homebridge-one:/homebridge
  homebridge-two:
    image: oznu/homebridge:latest
    restart: always
    network_mode: host
    environment:
      - TZ=Australia/Canberra
      - PGID=1000
      - PUID=1000
    volumes:
      - ./volumes/homebridge-two:/homebridge
  homebridge-three:
    image: oznu/homebridge:latest
    restart: always
    network_mode: host
    environment:
      - TZ=TZ=Australia/Canberra
      - PGID=1000
      - PUID=1000
    volumes:
      - ./volumes/homebridge-three:/homebridge
```