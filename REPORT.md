# Проверка DevOps-процесса Temperature API

Для проверки я собрал версию `v1.0.0` из коммита `26918ff`, запустил три контейнера через Docker Compose, подал нагрузку и восстановил API из сохранённого образа. CI успешно повторил этот цикл на GitHub. Отдельная ветка показывает, как тесты останавливают сборку при ошибке в формуле. [Исходный код релиза](https://github.com/only1l/devops-temperature-api/tree/v1.0.0) · [Сборка релиза](https://github.com/only1l/devops-temperature-api/actions/runs/46261977382)

## Проверка требований ТЗ

| № | Требование | Результат и доказательство |
| ---: | --- | --- |
| 1 | Публичный Git-репозиторий | Исходники, история коммитов и отчёт доступны без входа в GitHub. [Репозиторий](https://github.com/only1l/devops-temperature-api) · [История основной ветки](https://github.com/only1l/devops-temperature-api/commits/main/) |
| 2 | Отсутствие секретов | Gitleaks проверил историю и рабочие файлы и не обнаружил секретов. В настройках GitHub Actions список Repository secrets пуст. [Правила исключений](.gitignore) · [Протокол Gitleaks](evidence/security.txt) · [Ответ API](evidence/secrets.json) · [Скриншот настроек Actions](evidence/github-secrets.png) |
| 3 | Инструкция по запуску | Указаны зависимости, команда запуска, адреса и действия при занятом порте. [Запуск по README](README.md#запуск) |
| 4 | HTTP API | `/health` вернул HTTP 200 и версию, перевод 20 °C дал 68 °F, строка вместо числа вернула HTTP 400. [Команды и ожидаемые ответы](README.md#проверка-api) · [Фактические ответы curl](evidence/api.txt) |
| 5 | Автоматический CI | При push и pull request в `main` успешно прошли проверки и интеграционная сборка. На контрольной регрессии тесты обнаружили ошибку, этап сборки пропущен. [Успешный push](https://github.com/only1l/devops-temperature-api/actions/runs/46261977601) · [Pull request № 1](https://github.com/only1l/devops-temperature-api/pull/1) · [Проверка pull request](https://github.com/only1l/devops-temperature-api/actions/runs/46262281287) · [Отказ на регрессии](https://github.com/only1l/devops-temperature-api/actions/runs/46261977522) · [Workflow](.github/workflows/ci.yml) |
| 6 | Статический анализ | Ruff 0.14.6 завершился с кодом 0. Все 12 тестов прошли. Конфигурацию workflow дополнительно проверил actionlint. [Правила Ruff](pyproject.toml) · [Вывод анализатора и тестов](evidence/checks.txt) · [Проверка workflow](evidence/security.txt) |
| 7 | Запуск одной командой | `docker compose up -d` запускает API, Prometheus и Grafana. [Compose](docker-compose.yml) · [Состояние трёх контейнеров](evidence/image.txt) |
| 8 | Версионированный образ | Образ Linux/amd64 доступен в релизе. После `docker load` я запустил отдельный контейнер и получил HTTP 200 от `/health`. [Архив образа и SHA256SUMS](https://github.com/only1l/devops-temperature-api/releases/tag/v1.0.0) · [Версия, OCI-метки и запуск](evidence/image.txt) |
| 9 | Prometheus и Grafana | Prometheus опрашивал приложение каждые 5 секунд. Проверены шесть панелей Grafana, включая счётчик, задержку, ошибки и доступность. [Конфигурация опроса](monitoring/prometheus.yml) · [Дашборд](monitoring/grafana/dashboards/temperature-api.json) · [Скриншот](evidence/grafana.png) · [Данные панелей](evidence/monitoring.json) |
| 10 | Нагрузочное тестирование | За 60 секунд выполнено 600 запросов. Все ответы прошли проверку содержимого и статуса. [Сценарий](tools/load_test.py) · [Подробный отчёт](evidence/load-report.md) · [Исходные измерения](evidence/load.json) |

## Настройки GitHub Actions

На вкладке **Secrets** в разделе **Repository secrets** GitHub показывает, что список пуст.

![Раздел Repository secrets на странице настроек GitHub Actions](evidence/github-secrets.png)

## Результаты нагрузки

29 ноября 2026 года с 15:23:20 до 15:24:20 МСК я проверил локальный контейнер с Windows-клиента. Генератор планировал 10 запросов в секунду и допускал до четырёх одновременных соединений. Данные ниже относятся к запросам генератора.

| Сценарий | HTTP | Запросы | Клиентский p95, мс | Неожиданные ответы |
| --- | ---: | ---: | ---: | ---: |
| Перевод 20 °C в °F | 200 | 360 | 26,145 | 0 |
| Проверка работоспособности | 200 | 180 | 26,265 | 0 |
| Ошибочное значение `bad` | 400 | 60 | 25,540 | 0 |
| **Весь прогон** | | **600** | **26,245** | **0** |

HTTP 400 ожидается по сценарию и проверяет обработку ввода. Ответов 5xx и пропущенных запросов не было. В 15:24:08 МСК Prometheus показал 10 запросов/с, 10% ответов 4xx и `up = 1`. Клиентский p95 включает соединение, передачу и проверку ответа. Гистограмма приложения оценивает время обработки до отправки ответа, поэтому её p95 за контрольное 30-секундное окно составил около 0,095 мс. [Данные Prometheus и выражения PromQL](evidence/load-prometheus.json)

![Дашборд Temperature API за интервал испытания](evidence/grafana.png)

На снимке 604 запроса и 61 ответ с ошибкой. Помимо 600 запросов нагрузки, счётчик включает разогрев и три контрольных запроса curl, один из которых проверял некорректный ввод. [Протокол curl](evidence/api.txt)

## Как показать цикл на защите

Откройте успешный запуск CI и шаги задания `integration`. Там видны сборка, запуск Compose, проверка метрик, сохранение и восстановление образа. Затем откройте запуск ветки `demo/ci-regression`: изменение константы в формуле даёт 67 °F для 20 °C, три проверки завершаются ошибкой, образ не собирается. После локального запуска выполните сценарий нагрузки и откройте дашборд. [Успешный цикл](https://github.com/only1l/devops-temperature-api/actions/runs/46261977382) · [Изменение формулы](https://github.com/only1l/devops-temperature-api/compare/v1.0.0...demo/ci-regression) · [Вывод отказавших тестов](evidence/regression.txt) · [Порядок демонстрации](README.md#сценарий-демонстрации)
