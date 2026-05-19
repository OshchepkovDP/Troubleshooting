# Домашнее задание к занятию "`«Troubleshooting» - Ощепков Дмитрий`"

## Цель задания

Устранить неисправности при деплое приложения.

## Задание. При деплое приложение web-consumer не может подключиться к auth-db. Необходимо это исправить

1. Установить приложение по команде:
`kubectl apply -f https://raw.githubusercontent.com/netology-code/kuber-homeworks/main/3.5/files/task.yaml`

2. Выявить проблему и описать.
3. Исправить проблему, описать, что сделано.
4. Продемонстрировать, что проблема решена.

### Ответ: 

1. При попытке установки приложения, возникла проблема с отсутствием namespace `web` и `data` относящихся к ресурсам (Deployment и Service) описанных в манифесте `task.yaml`.
Kubernetes не создаёт неймспейсы автоматически — они должны существовать до создания ресурсов внутри них.

**Решение:** 
Пришлось вручную создать namespace `web` и `data`.

Скриншот установки приложения и решение проблемы с отсутствием namespace.
![setup_task_yml.jpg](https://github.com/OshchepkovDP/Troubleshooting/blob/main/img/setup_task_yml.jpg)

2. При проверке подов, обнаружилась проблема с установкой образа `radial/busyboxplus:curl`. Данный образ использует устаревший формат `Docker Image Manifest V1` более не 
используемый в версии Kubernetes v1.35.1.

**Решение:**
Пришлось заменить устаревший образ на современный аналог — `curlimages/curl:latest`.

Скриншот поиска проблемы со скачиванием образа.
![error_version.jpg](https://github.com/OshchepkovDP/Troubleshooting/blob/main/img/error_version.jpg)

Скриншот замены образа на современный аналог.
![patch_web.jpg](https://github.com/OshchepkovDP/Troubleshooting/blob/main/img/patch_web.jpg)

3. Основная проблема задания с подключением к `auth-db`.

**Решение**
В манифесте `task.yaml`, `web-consumer` обращается к `auth-db` по короткому DNS-имени. Сервис `auth-db` создан в неймспейсе `data`, а `web-consumer` запущен в неймспейсе `web`. 
При использовании короткого имени Kubernetes DNS автоматически добавляет текущий неймспейс, поэтому запрос уходит в `auth-db.web.svc.cluster.local` — которого не существует.

**Решение:**
Потребовалось использовать полное доменное имя (FQDN) `auth-db.data.svc.cluster.local`

Скриншот замены доменного имени.
![patch_web2.jpg](https://github.com/OshchepkovDP/Troubleshooting/blob/main/img/patch_web2.jpg)

Скриншот проверки логов подтверждающих подключение к `auth-db`
![logs_web.jpg](https://github.com/OshchepkovDP/Troubleshooting/blob/main/img/logs_web.jpg)
