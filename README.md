# Ansible Homework

Репозиторий содержит практические задания по автоматизации системного администрирования с помощью Ansible в рамках обучения на курсе Netology DevOps.

## Выполненные задания

### 1. Kafka (`kafka.yml`)
- Скачивание дистрибутива Apache Kafka.
- Создание директории для установки.
- Распаковка архива.
![ansible-playbook](screenshots/Снимок экрана от 2026-12-29 22-02-57.png)

### 2. Tuned (`tuned.yml`)
- Установка пакета `tuned`.
- Запуск службы.
- Настройка автоматического запуска службы при загрузке системы.
![ansible-playbook](screenshots/Снимок экрана от 2026-12-29 22-03-37.png)

### 3. MOTD (`motd.yml`)
- Настройка приветственного сообщения системы.
- Использование переменной Ansible.
- Запись сообщения в `/etc/motd`.
![ansible-playbook](screenshots/Снимок экрана от 2026-12-29 22-04-18.png)

## Структура проекта

```text
ansible-homework/
├── kafka.yml
├── tuned.yml
├── motd.yml
├── README.md
└── screenshots/
```

## Окружение

- Ubuntu
- Ansible
- YAML
- VirtualBox
