\# Monitoring Lab: Prometheus\&Grafana

Prometheus собирает метрики виртуальной машины, Grafana их визуализирует. Всё разворачивается через Docker Compose.

!\[Дашборд](docs/dashboard.png)



\## Структура проекта



docker-compose.yml

prometheus/prometheus.yml            # цели сбора метрик

grafana/provisioning/datasources/    # источник данных Prometheus

grafana/provisioning/dashboards/     # провайдер дашбордов

grafana/dashboards/                  # JSON дашборда (Node Exporter Full, id 1860)

