# Layer 3 (`docker-compose-v3.yml`): Service Availability & Host Telemetry Stack

## 1. Purpose and Motivation
Layer 3 extends the homelab (`v1` DNS/network + `v2` MariaDB, Adminer, Dashy) with proactive service monitoring:

* **Uptime Kuma:** Monitors HTTP/service availability (`http://192.168.0.100:3001`) using internal container hostnames (such as `http://dashy:8080`) with SQLite persistence in `./data:/app/data`.
* **Node Exporter:** Collects host OS and hardware metrics (`quay.io/prometheus/node-exporter:latest`) using `--path.rootfs=/host` and `/:/host:ro,rslave` on port `9100:9100`.
* **Prometheus:** Scrapes metrics every `15s` (`http://192.168.0.100:9090`) with read-only configuration mount (`./prometheus.yml:/etc/prometheus/prometheus.yml:ro`) and persistent storage (`./data:/prometheus`).
* **Grafana:** Visualizes metrics from Prometheus (`http://prometheus:9090`) on port `3000` (`http://192.168.0.100:3000`), using `./data:/var/lib/grafana` (`472:472`) and the Node Exporter dashboard (`ID: 1860`).

---

## 2. Incremental Compose Configuration (`docker-compose-v3.yml`)

All services communicate over the external `homelab-network` bridge with persistent host directories or read-only host mounts where required.

First we need to create the file in the compose-versions directory with: nano docker-compose-v3.yml

In compose-versions/docker-compose-v2.yml, we are going to add the 4 services to monitoring the host and the rest of the services connected to the shared homelab-network:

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

networks:
  homelab-network:
    external: true
```

<img width="785" height="717" alt="image" src="https://github.com/user-attachments/assets/8d807b41-dcb7-4f55-9ec6-125ba98705ed" />
<img width="782" height="723" alt="image" src="https://github.com/user-attachments/assets/1496dec5-54f0-4d17-9c90-9e20c098b355" />
<img width="465" height="456" alt="image" src="https://github.com/user-attachments/assets/eb7f9bee-9c06-4a3b-9f66-07763eb724c3" />

---

## 3. Layer Deployment & Network Verification

Before lifting the services, we have two times: Uptime-kuma, Node Exporter, Pormetheus and Grafana.

Now to stop and remove them we need to enter the next commands: ```sudo docker stop uptime-kuma node-exporter prometheus grafana``` and ```sudo docker rm uptime-kuma node-exporter prometheus grafana```

<img width="849" height="183" alt="image" src="https://github.com/user-attachments/assets/225206f7-b94e-4fec-af17-d6c4437790bb" />

Deploy Layer 3 from `~/homelab` and verify running containers and network membership:

```
sudo docker compose -f compose-versions/docker-compose-v3.yml up -d
sudo docker ps
sudo docker network inspect homelab-network
```
<img width="741" height="202" alt="image" src="https://github.com/user-attachments/assets/bb966a74-1d32-4d09-a8b5-b254a41d63f6" />
<img width="1284" height="422" alt="image" src="https://github.com/user-attachments/assets/855108d3-b312-4f62-a205-7bfb00add3f0" />
<img width="799" height="809" alt="image" src="https://github.com/user-attachments/assets/ede78763-ce6a-4db7-b047-0f439dce00a3" />

Uptime-Kuma should be there too, inside the network.

---

## 4. Partial Testing & Verification Results

### Test 1: Uptime Kuma Initialization & Monitor Checks

- Procedure: Accessed http://192.168.0.100:3001, selected SQLite, created the admin account, added monitors using internal Docker service names (http://jellyfin:8096 and http://dashy:8080), and added Uptime Kuma to Dashy (conf.yml).

<img width="573" height="474" alt="image" src="https://github.com/user-attachments/assets/869d27bc-1f4b-424f-989c-7959d4a350da" />

And after enter the administrator information, we will be here:
<img width="1296" height="511" alt="image" src="https://github.com/user-attachments/assets/196a9533-402e-4100-a773-24b4f08d3f3e" />

<img width="1397" height="397" alt="image" src="https://github.com/user-attachments/assets/c67e7d9a-a874-42b0-9ed8-0b6343d633f5" />

### Add the services:

Open the Monitor Creation Form:

Click the + Add New Monitor button in the top-left corner of the dashboard.

Configure Each HTTP(s) Monitor:

For each service listed in the table above, fill in the form with the following settings:

- Monitor Type: HTTP(s)

- Friendly Name: Enter the service name (e.g., Pi-hole, Adminer, Dashy, Prometheus, Grafana, Node Exporter).

- URL: Enter the corresponding internal URL from the table (for example, http://pihole:80/admin or http://grafana:3000).

- Heartbeat Interval: 60 (seconds)

- Retries: 3

Save and Repeat:
Click Save at the bottom of the form. Repeat steps 2 and 3 for each remaining service in the stack.

<img width="1414" height="1334" alt="image" src="https://github.com/user-attachments/assets/4e94f2ad-56c7-443e-b927-3f5ec5fcebe6" />

<img width="2129" height="1077" alt="image" src="https://github.com/user-attachments/assets/1e09d4bf-652f-401c-bf52-6d94e422457e" />

- Result: Uptime Kuma initialized cleanly and tracked service status without relying on host IP addresses inside monitor URLs.

<img width="2136" height="1075" alt="image" src="https://github.com/user-attachments/assets/4ae521e4-15c8-45e0-a2d9-719d48afb48f" />

---

### Test 2: Node Exporter Metrics Endpoint & Prometheus Scrape Targets

- Procedure: Run the following command on your Linux host to confirm that Node Exporter is exposing host OS and hardware metrics on port 9100:

```curl http://localhost:9100/metrics```

Expected result: A continuous stream of Prometheus-formatted metrics (such as node_cpu_seconds_total and node_memory_MemTotal_bytes) appears in the terminal.

<img width="975" height="821" alt="image" src="https://github.com/user-attachments/assets/286f9d18-062b-46f2-aa22-24a7d4427fa1" />

Configure the Scrape Job in prometheus.yml:
  Open your Prometheus configuration file:

  ```nano ~/homelab/prometheus/prometheus.yml```


<img width="859" height="269" alt="image" src="https://github.com/user-attachments/assets/f681df1f-2d94-49a2-9716-143bee7de6db" />

Ensure the scrape_configs section includes both prometheus and node-exporter using internal Docker network service names:
- Result: Open [http://192.168.0.100:9090](http://192.168.0.100:9090) in the web browser.

In the top navigation bar, click Status and select Target health.

<img width="632" height="488" alt="image" src="https://github.com/user-attachments/assets/09b45a89-6045-459e-a912-4d8e0c5b668d" />

Confirmed that both prometheus (http://localhost:9090/metrics) and node-exporter (http://node-exporter:9100/metrics) show a green UP state

<img width="2147" height="647" alt="image" src="https://github.com/user-attachments/assets/4a79e26a-fc6e-47ef-912b-ada7115e52ad" />

We can also test the queries:

- If a target is up or down:

<img width="2143" height="955" alt="image" src="https://github.com/user-attachments/assets/a7b3b9a5-89d6-4f0a-83ae-155e8391844f" />

CPU usage percentage:

<img width="2129" height="981" alt="image" src="https://github.com/user-attachments/assets/cdd8d9e4-6d25-402f-bffa-5cef43eaa182" />

- RAM memory usage:

<img width="2137" height="1005" alt="image" src="https://github.com/user-attachments/assets/11e10357-bf75-46cb-b334-08649dff3c0e" />

---

### Test 3: Grafana Data Source, Node Exporter Dashboard & Dashy Integration

1. Logged into Grafana (http://192.168.0.100:3000 with admin/admin), added http://prometheus:9090 as a data source, imported dashboard 1860 (Node Exporter), and added Grafana and Prometheus entries under the Monitoring section in Dashy's conf.yml.

<img width="1265" height="974" alt="image" src="https://github.com/user-attachments/assets/c2172499-d0b8-441b-8152-c74ac87edc94" />

Connect Prometheus as a Data Source:

- In the left-hand sidebar, navigate to Connections -> Data sources -> Add data source.

- Select Prometheus from the list.

<img width="1649" height="795" alt="image" src="https://github.com/user-attachments/assets/bc2c6eb9-a9f4-4b76-b959-99cc88c966e3" />

- Under Connection, enter the internal Docker service URL: ```http://prometheus:9090```

<img width="680" height="652" alt="image" src="https://github.com/user-attachments/assets/6f579ce5-41d5-4d83-afbb-495458a3fc6f" />

- Scroll to the bottom and click Save & test.

<img width="355" height="216" alt="image" src="https://github.com/user-attachments/assets/2075d09f-d8fe-499e-8ad8-1feacdf260c4" />

A green confirmation banner reads "Successfully queried the Prometheus API."

<img width="1786" height="245" alt="image" src="https://github.com/user-attachments/assets/02dad8f6-344a-406b-96c5-0075aaba1620" />

2. Import the Node Exporter Full Dashboard (ID 1860):

- In the left-hand sidebar, go to Dashboards -> click New -> select Import.

<img width="2138" height="785" alt="image" src="https://github.com/user-attachments/assets/892094ff-7f07-4528-b291-0ec714fce3ec" />

- In the Find and import dashboards field, type 1860 and click Load.

<img width="647" height="326" alt="image" src="https://github.com/user-attachments/assets/09d8232a-e517-4de2-9560-0ceda9a3ebb9" />

- Select your Prometheus data source from the dropdown menu at the bottom and click Import.

<img width="1226" height="732" alt="image" src="https://github.com/user-attachments/assets/c3dc815f-5a3a-41af-a3a7-062a3bbb8d4d" />

Expected result: The Node Exporter Full dashboard loads and displays real-time host metrics (CPU, memory, disk, and network utilization).

<img width="2115" height="1310" alt="image" src="https://github.com/user-attachments/assets/45ec19a6-e9e7-46a3-9274-421343e75803" />

---

### Verify Monitoring Links in Dashy (conf.yml):

Confirm that ```~/homelab/dashy/user-data/conf.yml``` contains the Monitoring section pointing to all three Layer 3 interfaces:
   
   - name: Monitoring
      icon: fas fa-chart-line
      items:
        - title: Uptime Kuma
          description: Monitoring Application
          icon: hl-uptime-kuma
          url: http://192.168.0.100:3001
        - title: Grafana
          description: Monitoring dashboards
          icon: hl-grafana
          url: http://192.168.0.100:3000
        - title: Prometheus
          description: Metrics database
          icon: hl-prometheus
          url: http://192.168.0.100:9090

  <img width="859" height="663" alt="image" src="https://github.com/user-attachments/assets/5aef7050-9f4b-4d25-a541-bb260fd53b33" />


  Open [http://192.168.0.100:8080] and verify that Uptime Kuma, Grafana, and Prometheus are correctly placed

  <img width="2076" height="440" alt="image" src="https://github.com/user-attachments/assets/9d47c60d-f24c-4ce2-84b4-5c1aa309ca9b" />

---

## 5. Layer Conclusion

Layer 3 (docker-compose-v3.yml) completes the service availability and host observability stack on top of the previous homelab layers:

- Service & Host Telemetry: Uptime Kuma monitors application availability while Node Exporter exposes host OS metrics scraped by Prometheus and visualized in Grafana.

- Unified Navigation: All monitoring interfaces remain accessible from Dashy (conf.yml), keeping the homelab ready for subsequent application layers (such as media services).
---

Sources: 

- https://github.com/awesome-foss/awesome-sysadmin#monitoring--status-pages
- https://github.com/louislam/uptime-kuma
- https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/
- https://prometheus.io/docs/prometheus/latest/installation/
- https://github.com/prometheus/node_exporter
