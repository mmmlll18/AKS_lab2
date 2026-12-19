# Лабораторная работа № 2. Loki + Zabbix + Grafana

**Выполнила:** Марковник Полина Витальевна  
**ИСУ:** 466635  
**Университет ИТМО, 2026 г.**

## Цель работы

Развернуть систему мониторинга и централизованного сбора журналов на основе Loki, Promtail, Zabbix и Grafana. Проверить работу системы на примере сервиса Nextcloud и настроить визуализацию его состояния и журналов событий.

## 1. Развёртывание инфраструктуры

Для выполнения работы использовались Docker Desktop и PowerShell в Windows. Конфигурационные файлы размещены в каталоге `D:\итмо\АКС\lab2`. В файле `docker-compose.yml` описаны семь контейнеров, объединённых общей сетью Docker Compose.

Структура каталога лабораторной работы:

```text
lab2/
├── docker-compose.yml
├── promtail_config.yml
├── template.yml
├── README.md
└── screenshots/
```

| Сервис | Версия образа | Назначение |
| --- | --- | --- |
| Nextcloud | 29.0.6 | Контролируемый сервис |
| Loki | 2.9.0 | Хранение журналов |
| Promtail | 2.9.0 | Сбор журналов |
| Grafana | 11.2.0 | Визуализация |
| PostgreSQL | 15 | База данных Zabbix |
| Zabbix Server | 6.4 | Сбор данных мониторинга |
| Zabbix Web | 6.4 | Веб-интерфейс Zabbix |

Проверка конфигурации и запуск контейнеров выполнены следующими командами:

```powershell
docker compose config --quiet
docker compose up -d
docker compose ps -a
```

![Рисунок 1 – Состояние контейнеров после запуска](screenshots/01_docker_containers.png)

*Рисунок 1 – Состояние контейнеров после запуска*

## 2. Настройка Nextcloud

Веб-интерфейс Nextcloud открыт по адресу http://localhost:8080. При первоначальной настройке создана учётная запись администратора. Для хранения данных использована встроенная база SQLite; её тип проверен командой:

```powershell
docker exec -u www-data nextcloud php occ config:system:get dbtype
```

Команда вернула значение sqlite3. После установки выполнен вход в личный кабинет.

![Рисунок 2 – Главная страница Nextcloud после установки](screenshots/02_nextcloud_dashboard.png)

*Рисунок 2 – Главная страница Nextcloud после установки*

Журнал приложения находится в файле /var/www/html/data/nextcloud.log. Для передачи журналов между контейнерами Nextcloud и Promtail используется общий том nc-data.

```powershell
docker exec nextcloud ls -la /var/www/html/data
docker exec nextcloud tail -n 10 /var/www/html/data/nextcloud.log
```

## 3. Настройка сбора журналов

В файле promtail_config.yml указан путь к журналам Nextcloud и адрес Loki. Каждой записи присваивается метка job со значением nextcloud_logs.

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0
positions:
  filename: /tmp/positions.yaml
clients:
  - url: http://loki:3100/loki/api/v1/push
scrape_configs:
  - job_name: system
    static_configs:
      - targets:
          - localhost
        labels:
          job: nextcloud_logs
          __path__: /opt/nc_data/*.log
```

Командой docker logs --tail 50 promtail проверено обнаружение файла nextcloud.log. В журнале Promtail присутствуют сообщения Adding target и tail routine: started, что подтверждает начало чтения файла.

![Рисунок 3 – Журнал работы Promtail](screenshots/03_promtail_logs.png)

*Рисунок 3 – Журнал работы Promtail*

Запрос к API Loki подтвердил наличие метки nextcloud_logs:

```powershell
Invoke-RestMethod -Uri "http://localhost:3100/loki/api/v1/label/job/values"
```

## 4. Создание шаблона и узла Zabbix

В Zabbix (http://localhost:8082) импортирован шаблон Test ping template. Элемент данных Nextcloud: ping service имеет тип HTTP agent и обращается к http://{HOST.HOST}/status.php. Из JSON-ответа извлекается поле $.body.maintenance. Значение false заменяется на healthy, а true — на unhealthy. Триггер срабатывает при unhealthy и восстанавливается при healthy.

![Рисунок 4 – Импортированный шаблон мониторинга](screenshots/04_zabbix_template.png)

*Рисунок 4 – Импортированный шаблон мониторинга*

Для работы в сети Docker имя nextcloud добавлено в список доверенных доменов:

```powershell
docker exec -u www-data nextcloud php occ config:system:set trusted_domains 1 --value="nextcloud"
```

Создан узел nextcloud с отображаемым именем Nextcloud Server, группой Applications и шаблоном Test ping template. Интерфейс Zabbix Agent не требуется.

![Рисунок 5 – Добавление узла Nextcloud Server](screenshots/05_zabbix_host.png)

*Рисунок 5 – Добавление узла Nextcloud Server*

## 5. Проверка мониторинга

В разделе Monitoring → Latest data получено значение healthy, соответствующее обычному режиму работы Nextcloud.

![Рисунок 6 – Последнее значение элемента данных Nextcloud](screenshots/06_zabbix_healthy.png)

*Рисунок 6 – Последнее значение элемента данных Nextcloud*

Для проверки триггера сервис переведён в режим обслуживания. После получения нового значения unhealthy триггер регистрирует проблему. Затем нормальная работа восстановлена:

```powershell
docker exec -u www-data nextcloud php occ maintenance:mode --on
docker exec -u www-data nextcloud php occ maintenance:mode --off
```

![Рисунок 7 – Зарегистрированная и устранённая проблема Nextcloud](screenshots/08_zabbix_resolved.png)

*Рисунок 7 – Зарегистрированная и устранённая проблема Nextcloud*

В журнале Zabbix зафиксировано событие Nextcloud is in maintenance mode с уровнем Disaster и статусом RESOLVED. Продолжительность события составила одну минуту. Предупреждение об агенте стандартного узла Zabbix server не относится к контролируемому сервису Nextcloud.

## 6. Подключение источников данных Grafana

Для работы с Zabbix в Grafana установлен плагин alexanderzobnin-zabbix-app версии 4.5.4. После установки контейнер перезапущен, плагин активирован в веб-интерфейсе.

```powershell
docker exec grafana grafana cli plugins install alexanderzobnin-zabbix-app 4.5.4
docker restart grafana
```

![Рисунок 8 – Установка плагина Zabbix](screenshots/09_grafana_plugin.png)

*Рисунок 8 – Установка плагина Zabbix*

В разделе Connections → Data sources создан источник my_loki_datasource с адресом http://loki:3100. Для проверки подключения использована кнопка Save & test.

![Рисунок 9 – Успешное подключение Loki к Grafana](screenshots/10_grafana_loki.png)

*Рисунок 9 – Успешное подключение Loki к Grafana*

Сообщение Data source successfully connected подтверждает доступность источника.

## 7. Подключение Zabbix и проверка данных

Создан источник my_zabbix_datasource. В параметрах указан адрес http://zabbix-front:8080/api_jsonrpc.php и учётная запись Zabbix. По результатам Save & test получена версия API 6.4.21.

![Рисунок 10 – Проверка подключения к API Zabbix](screenshots/11_grafana_zabbix.png)

*Рисунок 10 – Проверка подключения к API Zabbix*

В разделе Explore выбран текстовый тип запроса, группа Applications, узел Nextcloud Server и элемент Nextcloud: ping service. В таблице видна история состояний healthy и unhealthy.

![Рисунок 11 – История значений состояния Nextcloud в Grafana](screenshots/14_zabbix_query.png)

*Рисунок 11 – История значений состояния Nextcloud в Grafana*

## 8. Запросы к Loki

В разделе Explore выполнен запрос LogQL по метке job, заданной в конфигурации Promtail:

```logql
{job="nextcloud_logs"}
```

![Рисунок 12 – Получение записей журнала Nextcloud](screenshots/12_loki_query.png)

*Рисунок 12 – Получение записей журнала Nextcloud*

Для определения количества записей за скользящий пятиминутный интервал выполнен запрос:

```logql
count_over_time({job="nextcloud_logs"}[5m])
```

![Рисунок 13 – График количества записей за пять минут](screenshots/13_loki_filtered_query.png)

*Рисунок 13 – График количества записей за пять минут*

## 9. Дашборд состояния Nextcloud

Создан дашборд Nextcloud Monitoring с панелью Stat. Для отображения последнего состояния используется расчёт Last (not null) только по текстовому полю. В Value mappings настроены зелёный цвет для healthy и красный для unhealthy, режим цвета — Background Solid.

![Рисунок 14 – Панель состояния в обычном режиме](screenshots/15_grafana_healthy.png)

*Рисунок 14 – Панель состояния в обычном режиме*

![Рисунок 15 – Панель состояния в режиме обслуживания](screenshots/16_grafana_unhealthy.png)

*Рисунок 15 – Панель состояния в режиме обслуживания*

Проверка показала, что при переключении режима обслуживания цвет и текст индикатора меняются в соответствии с данными Zabbix.

## 10. Дашборд журналов Nextcloud

Создан отдельный дашборд Nextcloud Logging с визуализацией Logs. Для удобства чтения JSON-записи преобразованы к виду «уровень, сообщение»:

```logql
{job="nextcloud_logs"} | json | line_format "Level: {{.level}} | {{.message}}"
```

При отсутствии свежих журналов выполнена контролируемая попытка входа в Nextcloud с неверным паролем. В файле nextcloud.log появилась запись Login failed, а Loki снова вернул метку nextcloud_logs.

![Рисунок 16 – Сохранённый дашборд с записью о неудачном входе](screenshots/17_grafana_logs_dashboard.png)

*Рисунок 16 – Сохранённый дашборд с записью о неудачном входе*

Для отбора предупреждений использован фильтр по числовому полю level:

```logql
{job="nextcloud_logs"} | json | level = 2
```

![Рисунок 17 – Результат фильтрации предупреждений](screenshots/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-12-19%20222929.png)

*Рисунок 17 – Результат фильтрации предупреждений*

## 11. Дополнительный запрос LogQL

Для поиска событий неудачной авторизации применён текстовый фильтр:

```logql
{job="nextcloud_logs"} |= "Login failed"
```

![Рисунок 18 – Поиск записей о неудачной авторизации](screenshots/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-12-19%20222957.png)

*Рисунок 18 – Поиск записей о неудачной авторизации*

В результате найдено одно событие, созданное в ходе проверки. Таким образом, проверены получение журналов, фильтрация по полю JSON, поиск по тексту и подсчёт записей за интервал.

## Контрольные вопросы

### 1. Чем SLO отличается от SLA?

SLO (Service Level Objective) — целевой показатель качества сервиса, например доступность 99,9 % за месяц. SLA (Service Level Agreement) — соглашение между поставщиком и потребителем услуги, в котором определены обязательства по уровню обслуживания и возможные последствия их нарушения. SLO задаёт техническую цель, а SLA закрепляет обязательства перед потребителем.

### 2. Чем отличается инкрементальный бэкап от дифференциального?

Инкрементальная копия содержит изменения после последнего резервного копирования любого типа. Для восстановления необходимы полная копия и последовательность последующих инкрементальных копий. Дифференциальная копия содержит все изменения после последней полной копии. Для восстановления достаточно полной и последней дифференциальной копии. Инкрементальный способ обычно требует меньше места, дифференциальный упрощает восстановление.

### 3. В чём разница между мониторингом и observability?

Мониторинг — регулярный сбор заранее определённых показателей и отслеживание отклонений от заданных условий. Он позволяет обнаружить известные проблемы, например переход сервиса в режим обслуживания. Observability (наблюдаемость) — способность судить о внутреннем состоянии системы по внешним данным: метрикам, журналам и трассировкам. Наблюдаемость помогает исследовать причины в том числе заранее неизвестных проблем. Мониторинг является одним из инструментов обеспечения наблюдаемости.

## Вывод

В ходе лабораторной работы развёрнуты семь контейнеров Docker. Настроен сбор журналов Nextcloud с помощью Promtail и Loki, создан шаблон мониторинга Zabbix и проверено срабатывание триггера при переходе сервиса в режим обслуживания. После восстановления обычного режима проблема получила статус RESOLVED.

В Grafana подключены источники данных Loki и Zabbix, созданы два дашборда: Nextcloud Monitoring для отображения состояния сервиса и Nextcloud Logging для просмотра журналов. Проверено изменение цвета индикатора и выполнены запросы LogQL для поиска, фильтрации и подсчёта записей. Цель лабораторной работы достигнута.

## Использованные материалы

Методические указания к лабораторной работе «Loki + Zabbix + Grafana», 9 с.
