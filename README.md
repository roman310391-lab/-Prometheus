# Домашнее задание к занятию «Система мониторинга Prometheus»

**Студент:** Кузнецов Роман

---

## Задание 1. Установка Prometheus

Создан системный пользователь `prometheus`, бинарные файлы и конфигурация размещены в `/usr/local/bin/` и `/etc/prometheus/`, настроен и запущен systemd-сервис `prometheus.service`.

### Использованные команды


sudo useradd --no-create-home --shell /bin/false prometheus
sudo mkdir /etc/prometheus /var/lib/prometheus
sudo chown prometheus:prometheus /etc/prometheus /var/lib/prometheus

cd /tmp
wget [https://github.com/prometheus/prometheus/releases/download/v2.53.3/prometheus-2.53.3.linux-amd64.tar.gz](https://github.com/prometheus/prometheus/releases/download/v2.53.3/prometheus-2.53.3.linux-amd64.tar.gz)
tar -xvf prometheus-2.53.3.linux-amd64.tar.gz
cd prometheus-2.53.3.linux-amd64

sudo cp prometheus promtool /usr/local/bin/
sudo chown prometheus:prometheus /usr/local/bin/prometheus /usr/local/bin/promtool
sudo cp -r consoles console_libraries /etc/prometheus/
sudo cp prometheus.yml /etc/prometheus/
sudo chown -R prometheus:prometheus /etc/prometheus/

sudo tee /etc/systemd/system/prometheus.service > /dev/null <<'EOF'
[Unit]
Description=prometheus.service — Prometheus Service Netology Lesson 9.4 — Кузнецов Роман
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
    --config.file /etc/prometheus/prometheus.yml \
    --storage.tsdb.path /var/lib/prometheus/ \
    --web.console.templates=/etc/prometheus/consoles \
    --web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
sudo systemctl status prometheus --no-pager

<img width="1679" height="1010" alt="Screenshot_1" src="https://github.com/user-attachments/assets/26bed77b-a434-429e-b877-71efaf262a65" />

## Задание 2. Установка Node Exporter
Создан пользователь node_exporter, установлен экспортер версии 1.8.2 в /usr/local/bin/node_exporter, настроен и запущен сервис node-exporter.service.

Использованные команды

sudo useradd --no-create-home --shell /bin/false node_exporter

cd /tmp
wget [https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz](https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz)
tar -xvf node_exporter-1.8.2.linux-amd64.tar.gz
sudo cp node_exporter-1.8.2.linux-amd64/node_exporter /usr/local/bin/
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter

sudo tee /etc/systemd/system/node-exporter.service > /dev/null <<'EOF'
[Unit]
Description=node-exporter.service — Node Exporter Netology Lesson 9.4 — Кузнецов Роман
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now node-exporter
sudo systemctl status node-exporter --no-pager

<img width="1679" height="1011" alt="Screenshot_2" src="https://github.com/user-attachments/assets/2989cd6e-a3d2-46e7-9346-7e7489760dd4" />


## Задание 3. Подключение Node Exporter к серверу Prometheus
В файл /etc/prometheus/prometheus.yml добавлен новый таргет node_exporter (localhost:9100), выполнена проверка конфигурации через promtool check config и перезапущен сервис prometheus.

Фрагмент конфигурации /etc/prometheus/prometheus.yml

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node_exporter"
    static_configs:
      - targets: ["localhost:9100"]

<img width="1679" height="352" alt="Screenshot_3" src="https://github.com/user-attachments/assets/8a440cea-f1e0-4101-9698-9c23ba2ce7fa" />
<img width="1679" height="771" alt="Screenshot_4" src="https://github.com/user-attachments/assets/f7bd9549-dc9b-4d79-8fd2-f046499c7cba" />
<img width="1185" height="972" alt="Screenshot_5" src="https://github.com/user-attachments/assets/58b2f739-5b78-442c-a33a-fb30a4e2f176" />
<img width="1000" height="953" alt="Screenshot_6" src="https://github.com/user-attachments/assets/95219f79-ec50-445a-a6ee-63ae0fb9f3cc" />

## Задание 4*. Установка Grafana
Установлена Grafana 11.5.2, служба grafana-server запущена и добавлена в автозагрузку. В профиле пользователя указаны ФИО (Roman Kuznetsov).

sudo apt-get install -y adduser libfontconfig1 musl
wget [https://dl.grafana.com/oss/release/grafana_11.5.2_amd64.deb](https://dl.grafana.com/oss/release/grafana_11.5.2_amd64.deb)
sudo dpkg -i grafana_11.5.2_amd64.deb
sudo systemctl enable --now grafana-server
sudo systemctl status grafana-server --no-pager

<img width="1679" height="1013" alt="Screenshot_8" src="https://github.com/user-attachments/assets/3c27f54e-5bd2-42e4-80a3-4660c9872dc8" />
<img width="1668" height="974" alt="Screenshot_9" src="https://github.com/user-attachments/assets/f9365b0f-c049-42bf-9825-2b265c4f4898" />

## Задание 5*. Интеграция Grafana и Prometheus
В разделе Connections → Data sources добавлен источник данных Prometheus (http://localhost:9090) и выполнена проверка соединения.

<img width="1678" height="964" alt="Screenshot_10" src="https://github.com/user-attachments/assets/54b56e8d-d390-4a07-ba13-790cf415fcdb" />
<img width="1679" height="970" alt="Screenshot_11" src="https://github.com/user-attachments/assets/3874a6ba-7d8d-4198-ba95-9253156524ab" />
