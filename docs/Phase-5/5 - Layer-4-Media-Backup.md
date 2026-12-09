# Layer 4 (`docker-compose-v4.yml`): Media Streaming & Encrypted Backup Stack

## 1. Purpose and Motivation
Layer 4 expands the homelab (`v1` DNS/network + `v2` MariaDB, Adminer, Dashy + `v3` Uptime Kuma, Prometheus, Node Exporter, Grafana) with media streaming and automated backups:

* **Jellyfin:** Self-hosted media server (`http://192.168.0.100:8096`) with persistent `./config`, `./cache`, and `./media` directories on `homelab-network`.
* **Duplicati:** Centralized backup service (`http://192.168.0.100:8200`) using secrets from `.env` (`DUPLICATI_WEB_PASSWORD` and `DUPLICATI_SETTINGS_ENCRYPTION_KEY`), reading `/home/host/homelab` in read-only mode (`:ro`) and storing AES-256 encrypted backup in `./data`.

---

## 2. Incremental Compose Configuration (`docker-compose-v4.yml`)

First we need to create the file in the compose-versions directory with: ```nano docker-compose-v4.yml```

All services remain attached to the external `homelab-network` bridge with persistent host directories and read-only source access for backups.

```
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    hostname: pihole
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "8081:80/tcp"
    environment:
      TZ: "Europe/Madrid"
      FTLCONF_webserver_api_password: "5057"
      FTLCONF_dns_listeningMode: "ALL"
    volumes:
      - /home/host/homelab/pihole/data:/etc/pihole
    networks:
      - homelab-network

  mariadb:
    image: mariadb:latest
    container_name: mariadb
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: "5057"
      MARIADB_DATABASE: "homelab"
      MARIADB_USER: "host"
      MARIADB_PASSWORD: "5057"
    ports:
      - "3306:3306"
    volumes:
      - /home/host/homelab/mariadb/data:/var/lib/mysql
    networks:
      - homelab-network

  adminer:
    image: adminer:latest
    container_name: adminer
    restart: unless-stopped
    ports:
      - "8082:8080"
    networks:
      - homelab-network

  dashy:
    image: lissy93/dashy:latest
    container_name: dashy
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - /home/host/homelab/dashy/user-data:/app/user-data
    environment:
      NODE_ENV: "production"
    healthcheck:
      test: ["CMD", "node", "/app/services/healthcheck"]
      interval: 90s
      timeout: 10s
      retries: 3
      start_period: 40s
    networks:
      - homelab-network

  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - /home/host/homelab/uptime-kuma/data:/app/data
    environment:
      - TZ=Europe/Madrid
    networks:
      - homelab-network

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - /home/host/homelab/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - /home/host/homelab/prometheus/data:/prometheus
    networks:
      - homelab-network

  node-exporter:
    image: quay.io/prometheus/node-exporter:latest
    container_name: node-exporter
    restart: unless-stopped
    command:
      - '--path.rootfs=/host'
    volumes:
      - '/:/host:ro,rslave'
    ports:
      - "9100:9100"
    networks:
      - homelab-network

  grafana:
    image: grafana/grafana-oss:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - /home/host/homelab/grafana/data:/var/lib/grafana
    networks:
      - homelab-network

  jellyfin:
    image: jellyfin/jellyfin
    container_name: jellyfin
    restart: unless-stopped
    ports:
      - "8096:8096"
    volumes:
      - /home/host/homelab/jellyfin/config:/config
      - /home/host/homelab/jellyfin/cache:/cache
      - /home/host/homelab/jellyfin/media:/media
    environment:
      - TZ=Europe/Madrid
    networks:
      - homelab-network

  duplicati:
    image: duplicati/duplicati:latest
    container_name: duplicati
    restart: unless-stopped
    env_file:
      - /home/host/homelab/duplicati/.env
    ports:
      - "8200:8200"
    environment:
      DUPLICATI__WEBSERVICE_PASSWORD: ${DUPLICATI_WEB_PASSWORD}
      SETTINGS_ENCRYPTION_KEY: ${DUPLICATI_SETTINGS_ENCRYPTION_KEY}
    volumes:
      - /home/host/homelab/duplicati/data:/data
      - /home/host/homelab:/source:ro
    networks:
      - homelab-network

networks:
  homelab-network:
    external: true
```

<img width="784" height="714" alt="image" src="https://github.com/user-attachments/assets/fbc03ae3-9c34-4f4c-b12e-9d2c01d3c3f9" />
<img width="782" height="732" alt="image" src="https://github.com/user-attachments/assets/66fcbdac-1f3d-40f7-b9a3-ec9785773e9a" />
<img width="777" height="644" alt="image" src="https://github.com/user-attachments/assets/a1feadd5-5c68-4337-9b88-91c8744faf52" />
<img width="775" height="741" alt="image" src="https://github.com/user-attachments/assets/49091936-1667-44aa-a635-45d6ef47f67f" />

---

## 3. Layer Deployment & Verification

Before lifting the services, we have two times: Jellyfin and Duplicati.

Now to stop and remove them we need to enter the next commands: ```sudo docker stop jellyfin duplicati``` and ```sudo docker rm jellyfin duplicati```.

<img width="619" height="138" alt="image" src="https://github.com/user-attachments/assets/e1500ebd-c17e-46cc-ae78-6a62757ff794" />

Prepare directories and credentials, start Layer 4 from `~/homelab`, and inspect running containers:

```
cd ~/homelab
mkdir -p ~/homelab/jellyfin/{config,cache,media} ~/homelab/duplicati/data
chmod 700 ~/homelab/duplicati/data
chmod 600 ~/homelab/duplicati/.env
sudo docker compose -f compose-versions/docker-compose-v4.yml up -d jellyfin duplicati
sudo docker ps
```
