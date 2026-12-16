# 🛡️ zabbix-token-expiry-monitor

Zabbix LLD-мониторинг сроков действия различных токенов и SSL-сертификатов. Thin-backend: статическая HTML-форма + Flask + tokens.json + Zabbix LLD.

[![Zabbix](https://img.shields.io/badge/Zabbix-6.0%2B-red)](https://www.zabbix.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Готовый «будильник», который следит за сроками действия токенов и сертификатов без зависимости от тяжёлых корпоративных систем. Построен на нативном Zabbix LLD и маленьком Flask-сервисе. Хранит только метаданные — никогда сами секреты.

---

## 🔥 Зачем это нужно

Токены и сертификаты протухают внезапно: в GitLab, vCenter, Jira, облаках, Kubernetes, внутренних PKI.
Информация разбросана по десяткам систем, Vault может лежать, а Excel-таблички забываются.

Этот «будильник» решает боль:

- Zabbix сам создаёт элементы данных и триггеры для каждого токена через **LLD**.
- Предупреждает **за месяц**, **за неделю** и кричит **«ПРОСРОЧЕН»**, если токен уже умер.
- Не зависит от тяжёлых корпоративных систем (Vault, Expiry-exporter и т.п.).
- Работает как фолбэк — простой и понятный инструмент без скрытых зависимостей.

---

## 🏗️ Архитектура
![](images/8.png)
*Браузер общается с Flask, Flask читает и пишет `tokens.json` в Volume, а Zabbix забирает JSON через HTTP-агент и создаёт элементы и триггеры через LLD*

## 📊 Examples
![](images/6.png)
*Веб-форма и успешная сборка/запуск.*

---

![](images/7.png)
*End-to-end: Flask отдаёт /token-json, контейнер запущен, а data/tokens.json лежит в Volume.*

## ⚙️ Требования

*   Zabbix Server: 6.0+ (проверено на 6.0)
*  Docker Engine: 24+ (проверено на 29.1.3)
*  Docker Compose: v2+
*  Python: 3.11 (внутри контейнера)
*  Flask: 3.0.3
*  Сеть: Zabbix Server должен иметь доступ к http://<IP>:8080/token-json

## 🚀 Быстрый старт
- Скачайте templates/token_expiry.yaml.
- Импортируйте в Zabbix: Configuration → Templates → Import.
- Создайте узел Token monitoring и привяжите шаблон Token expiry.
- Задайте макрос {$TOKEN_URL_JSON} = http://<IP>:8080/token-json.
- Подождите пару минут или нажмите «Execute now» на элементе get.token.raw.
- Элементы данных и триггеры для токенов появятся автоматически.

## 📚 Publications

![](images/time1.jpg)

В процессе...
