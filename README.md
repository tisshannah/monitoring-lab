\# Monitoring Lab: Prometheus\&Grafana

Prometheus собирает метрики виртуальной машины, Grafana их визуализирует. Всё разворачивается через Docker Compose.

<img width="1896" height="859" alt="dashboard" src="https://github.com/user-attachments/assets/94c27f34-ad4c-4fc6-9487-d19a9e8cbfc8" />





\## Структура проекта



docker-compose.yml

prometheus/prometheus.yml            # цели сбора метрик

grafana/provisioning/datasources/    # источник данных Prometheus

grafana/provisioning/dashboards/     # провайдер дашбордов

grafana/dashboards/                  # JSON дашборда (Node Exporter Full, id 1860)

