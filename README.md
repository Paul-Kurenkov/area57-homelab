# 🛸 Area57 — Homelab Infrastructure

Добро пожаловать в **Area57** — мою домашнюю лабораторию для экспериментов с Linux, сетями, безопасностью и мониторингом.

Этот репозиторий служит start page для всех моих инфраструктурных проектов. Здесь вы найдете общую схему сети, описание узлов и ссылки на конкретные реализации.

**Доменная зона:** `area57.test` (внутренний DNS)

## 🗺️ Схема сети

![Схема лаборатории](docs/MyLab_public.png)
*(Схема нарисована в draw.io. Исходник доступен в `docs/MyLab.drawio`)*

## 🖥️ Узлы лаборатории

| Хостнейм | IP-адрес | ОС | Роль и сервисы |
| :--- | :--- | :--- | :--- |
| **london** | `192.168.15.220` | Debian 13 | **Мониторинг и HA**: Prometheus, Grafana, HAProxy, Bind9/Unbound (DNS), CA |
| **berlin** | `192.168.15.221` | Astra Linux 1.7 | **Резервный узел**: HAProxy (backup), Rsyslog (TLS), SNMP daemon, Nginx |
| **tokyo** | `192.168.15.222` | Astra Linux 1.8 | **База данных и веб**: MariaDB Primary, Nginx, Flask |
| **rome** | `192.168.15.223` | Debian 13 | **Реплика БД**: MariaDB Replica, Nginx, Flask. Также настроен режим "киоска" (автозапуск браузера с сайтом)|
| **dublin** | `192.168.15.224` | Debian 13 | **Файловый сервер**: Samba (SMB) |
| **denver** | `192.168.15.225` | Astra Linux | **ARM-сервер**: (дополнительные сервисы) |
| **paris** | `192.168.15.226` | Debian 13 | **Тестовый узел**: (эксперименты) |
| **madrid** | `192.168.15.227` | Debian 13 | **Прикладные сервисы**: Jellyfin (медиа), Keycloak (SSO), DNS |

## 📦 Репозитории с кодом

Ниже приведены ссылки на подробные реализации каждого компонента:

1. **[observability-and-alerting](https://github.com/Paul-Kurenkov/observability-and-alerting)** — Стек мониторинга (Prometheus, Grafana, SNMP, Telegram-алерты).
2. **[high-availability-web-gateway](https://github.com/Paul-Kurenkov/high-availability-web-gateway)** — Отказоустойчивый шлюз (Keepalived, HAProxy, VIP).
3. **[secure-access-and-auth](https://github.com/Paul-Kurenkov/secure-access-and-auth)** — Безопасность (SSH CA, 2FA, TLS-сертификаты).
4. **[web-application-stack](https://github.com/Paul-Kurenkov/web-application-stack)** — Веб-стек (Nginx, Flask, MariaDB с репликацией).
5. **[homelab-infrastructure-core](https://github.com/Paul-Kurenkov/homelab-infrastructure-core)** — Базовые настройки (DNS, LVM, сеть, RDP).
