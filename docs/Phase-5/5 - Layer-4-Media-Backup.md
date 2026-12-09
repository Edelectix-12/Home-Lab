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

<img width="782" height="709" alt="image" src="https://github.com/user-attachments/assets/cd515441-5e08-4a45-a141-0644c659a331" />
<img width="775" height="726" alt="image" src="https://github.com/user-attachments/assets/59d89d47-e1ed-435c-a1ca-d32cc61e3d3b" />
<img width="777" height="644" alt="image" src="https://github.com/user-attachments/assets/a1feadd5-5c68-4337-9b88-91c8744faf52" />
<img width="784" height="743" alt="image" src="https://github.com/user-attachments/assets/a0a9648b-f69b-46b9-8ad9-bdb6b4d56671" />

---

## 3. Layer Deployment & Verification

Before lifting the services, we have two times: Jellyfin and Duplicati.

Now to stop and remove them we need to enter the next commands: ```sudo docker stop jellyfin duplicati``` and ```sudo docker rm jellyfin duplicati```.

<img width="619" height="138" alt="image" src="https://github.com/user-attachments/assets/e1500ebd-c17e-46cc-ae78-6a62757ff794" />

Prepare directories and credentials, start Layer 4 from `~/homelab`, and inspect running containers:

If it's the first time doing this process, you must do the following steps, if not, if you have the directories from the Phases 2 (Jellyfin) and Phase 5 (Duplicati), just skip to the lift of the docker compose.
```
cd ~/homelab
mkdir -p ~/homelab/jellyfin/{config,cache,media} ~/homelab/duplicati/data
chmod 700 ~/homelab/duplicati/data
chmod 600 ~/homelab/duplicati/.env
sudo docker compose -f compose-versions/docker-compose-v4.yml up -d jellyfin duplicati
sudo docker ps
```

<img width="1288" height="585" alt="image" src="https://github.com/user-attachments/assets/ffb623da-5413-49bf-80c2-95242afb0f2d" />

### WARNING

If you got this problem:

<img width="1285" height="558" alt="image" src="https://github.com/user-attachments/assets/67116581-7df1-492b-8f75-99a70cc446a0" />

You need to load the variable in the ```.env```, to do it you need to run this command:

```
sudo docker compose --env-file /home/host/homelab/duplicati/.env -f compose-versions/docker-compose-v4.yml up -d duplicati
```
And the problem should have been erased.

---

## Test 1 (Jellyfin Container Status, Network & Web UI Reachability)

- Check Persistent Host Volumes:

Confirm that the host directory ~/homelab/jellyfin contains the mounted ```config```, ```cache```, and ```media``` subdirectories:

```ls -la ~/homelab/jellyfin```

<img width="493" height="160" alt="image" src="https://github.com/user-attachments/assets/23c67151-a149-4054-9afb-6509be1c0425" />

- Access the Jellyfin Web Interface:

Open a web browser on a client machine in the same network and navigate to [http://192.168.0.100:8096].

<img width="1544" height="582" alt="image" src="https://github.com/user-attachments/assets/64e8ba96-9503-4ad6-80f4-d640661ce6d6" />

<img width="2154" height="1174" alt="image" src="https://github.com/user-attachments/assets/e744caa7-1154-40fe-891c-b01d6af8308b" />


- Verify Internal Connectivity & Monitoring:

In Uptime-kuma:

<img width="1401" height="894" alt="image" src="https://github.com/user-attachments/assets/18c1435b-ee81-4d25-a85f-703ffb5bbf8b" />
<img width="2135" height="1267" alt="image" src="https://github.com/user-attachments/assets/12bccbea-d077-4a07-b6ea-842cf39a0462" />

## Test 2 (Duplicati, Verification, Monitoring and Creating a backup file)

- Verify HTTP Reachability and Log In to the Web Interface:

Confirm from the host that port 8200 responds:
    
```curl -I -s http://127.0.0.1:8200 | head -n 5```

<img width="571" height="152" alt="image" src="https://github.com/user-attachments/assets/d6ff17e9-15c1-425f-9b10-5d7fd7806f7f" />


Open [http://192.168.0.100:8200] in your browser and sign in using the password configured in DUPLICATI_WEB_PASSWORD (inspect it via grep DUPLICATI_WEB_PASSWORD ~/homelab/duplicati/.env if needed).

<img width="1318" height="795" alt="image" src="https://github.com/user-attachments/assets/43ea14b0-080a-4ff0-87ee-9c8406cac99e" />

<img width="2142" height="1376" alt="image" src="https://github.com/user-attachments/assets/dba3404e-4a41-4899-b5f8-b2b2bf21a87d" />

- Verify Read-Only (:ro) Source Mount Isolation:

Attempt to create a test file inside /source from within the container to prove that ```/home/host/homelab``` cannot be modified or deleted by the backup service:
    
    ```sudo docker exec duplicati touch /source/test_ro 2>&1```

<img width="628" height="79" alt="image" src="https://github.com/user-attachments/assets/0f79e3e0-af68-4eb9-8c8c-81a79998613a" />

- Run and Validate the Encrypted Backup Job:

In the Duplicati web UI, review (or create) the backup job configured with:

<img width="2138" height="679" alt="image" src="https://github.com/user-attachments/assets/5ddcc5d2-f833-4405-8491-b586b8bceb0f" />

```
Encryption: AES-256 encryption.

Source data: /source (mapped read-only from /home/host/homelab).

Destination: /data.
```
<img width="490" height="731" alt="image" src="https://github.com/user-attachments/assets/4d8decf2-6bca-4d79-b60b-833f7ed33378" />
<img width="2134" height="1315" alt="image" src="https://github.com/user-attachments/assets/f9411865-2852-46af-b3f7-f4b48d8ef01d" />
<img width="734" height="365" alt="image" src="https://github.com/user-attachments/assets/4ae22c71-d789-49d1-bd54-f8bf0d99eb24" />

In the next window, you need to select the manual path because you couldn't select the normal way because the destination is ro (Read only).

<img width="609" height="640" alt="image" src="https://github.com/user-attachments/assets/4752ecea-14f5-4c2c-8d2b-61e0138e3b58" />

Skip the schedule and in click on Submit:

<img width="549" height="449" alt="image" src="https://github.com/user-attachments/assets/09f4d2be-cc9e-4235-941b-d92ac5bdfda2" />

Wait for the backup to be completed:

<img width="2106" height="562" alt="image" src="https://github.com/user-attachments/assets/bade996c-8473-4bc6-b590-e16b115d6df0" />
<img width="1827" height="299" alt="image" src="https://github.com/user-attachments/assets/5bf1434c-26ce-4f6a-adae-8865e1604b97" />


Check on the host that encrypted backup archives (.dblock.zip.aes, .dindex.zip.aes, .dlist.zip.aes) are created in ~/homelab/duplicati/data:
   
```ls -lh ~/homelab/duplicati/data```

<img width="809" height="193" alt="image" src="https://github.com/user-attachments/assets/ae74cc0b-38a1-4020-a8fe-405ac73e1a17" />

- Uptime-kuma integration:

<img width="1397" height="674" alt="image" src="https://github.com/user-attachments/assets/62f32364-bc91-4875-8ed5-7f2c33aed632" />
<img width="1399" height="982" alt="image" src="https://github.com/user-attachments/assets/15d460c3-cd6d-407d-bd90-2793a4b2e343" />

- Dashy integration:

```nano ~/homelab/dashy/user-data/conf.yml```

```
- name: Backups
  icon: fas fa-shield-alt
  items:
    - title: Duplicati
      description: Encrypted volume backups (AES-256)
      icon: hl-duplicati
      url: http://192.168.0.100:8200
      statusCheck: true
```

<img width="706" height="748" alt="image" src="https://github.com/user-attachments/assets/0f2d6ad1-7112-40ff-8bd2-a3eee5f77704" />

Now reset dashy to confirm the changes: ```sudo docker restart dashy```

<img width="2126" height="486" alt="image" src="https://github.com/user-attachments/assets/bddc9020-fd42-4622-b8fd-c93cc1fec65a" />

---

### Sources:

- https://github.com/awesome-foss/awesome-sysadmin#backups
- https://docs.duplicati.com/platform-specific-guides/using-duplicati-from-docker
- https://jellyfin.org/docs/general/installation/container
