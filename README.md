# П04. Деплой веб-сервера с помощью Ansible

Лабораторная работа по курсу DevOps: с помощью Ansible-плейбука на целевую виртуальную машину устанавливается nginx и копируется индексный файл.

## Цель

Написать Ansible-плейбук, который устанавливает nginx на управляемую машину, копирует на неё `index.html` и запускает сервис.

## Схема стенда

| ВМ | Имя в VirtualBox | Роль | IP-адрес | Пользователь |
|----|------------------|------|----------|--------------|
| VM-1 | mishgun | Control node (Ansible) | 10.0.2.15 | mia |
| VM-2 | clone_mishgun | Managed node (nginx) | 10.0.2.16 | runner |

Обе виртуальные машины работают в общей сети NAT VirtualBox `10.0.2.0/24`. Управление идёт по SSH с VM-1 на VM-2 с аутентификацией по ключу.

```
VM-1 (Ansible, 10.0.2.15)  --SSH-->  VM-2 (nginx, 10.0.2.16)
```

## Структура репозитория

```
.
├── README.md
├── inventory.ini      # инвентарь: группа webservers
├── playbook.yml       # плейбук установки nginx
├── index.html         # индексная страница
└── screenshots/       # скриншоты выполнения
```

## Ход выполнения

### 1. Подготовка виртуальных машин и сети

Вторая ВМ (`clone_mishgun`) создана клонированием первой (`mishgun`) с генерацией новых MAC-адресов. В VirtualBox создана сеть NAT `NatNetwork` с префиксом `10.0.2.0/24`, обе ВМ подключены к ней. Дополнительно настроен проброс портов: SSH на обе ВМ (2201 и 2202) и порт 80 второй ВМ на порт 8080 хоста.

![Сеть NAT и проброс портов](screenshots/01-nat-network.jpg)

На ВМ заданы статические адреса через netplan (`10.0.2.15/24` и `10.0.2.16/24`). Связь между ВМ подтверждена командой `ping`:

```bash
ip addr && ping -c 3 10.0.2.16
```

![Сетевые настройки VM-1 и ping до VM-2](screenshots/02-network-ping.jpg)

### 2. Пользователь runner на VM-2

На второй ВМ создан пользователь `runner` с правом выполнять `sudo` без пароля:

```bash
sudo adduser runner
echo "runner ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/runner
sudo chmod 440 /etc/sudoers.d/runner
```

Проверка:

```bash
id runner && sudo cat /etc/sudoers.d/runner
```

![Пользователь runner и правила sudo](screenshots/03-runner-sudo.jpg)

### 3. SSH-ключ

На VM-1 сгенерирован ключ и скопирован на VM-2 для пользователя `runner`:

```bash
ssh-keygen
ssh-copy-id runner@10.0.2.16
```

### 4. Установка Ansible на VM-1

```bash
sudo apt update
sudo apt install -y ansible
```

### 5. Файлы проекта

Файлы `inventory.ini`, `playbook.yml` и `index.html` расположены в каталоге `~/ansible-nginx` на VM-1.

![Файлы проекта](screenshots/04-project-files.jpg)

**inventory.ini** задаёт группу `webservers` с адресом второй ВМ:

```ini
[webservers]
10.0.2.16 ansible_user=runner
```

**playbook.yml** выполняет три задачи:

1. `Install nginx` устанавливает пакет nginx модулем `ansible.builtin.apt`;
2. `Copy index.html` копирует индексный файл в `/var/www/html/index.html` модулем `ansible.builtin.copy`;
3. `Start and enable nginx` запускает сервис и включает его автозапуск модулем `ansible.builtin.service`.

Выполнение идёт от пользователя `runner` с повышением привилегий (`become: true`, `become_method: sudo`).

### 6. Запуск плейбука

Проверка связи с управляемым узлом:

```bash
ansible -i inventory.ini webservers -m ping
```

Тестовый прогон без изменений и боевой запуск:

```bash
ansible-playbook -i inventory.ini playbook.yml --check --diff
ansible-playbook -i inventory.ini playbook.yml
```

### 7. Проверка идемпотентности

При повторном запуске плейбука все задачи завершаются со статусом `ok`, в итоговой сводке `changed=0` и `failed=0`. Это подтверждает идемпотентность: состояние системы уже соответствует описанному, поэтому изменений не вносится.

![Повторный запуск плейбука: changed=0](screenshots/05-playbook-idempotent.jpg)

### 8. Результат

Веб-сервер на VM-2 отвечает и отдаёт страницу, развёрнутую плейбуком. Проверка с VM-1 выполняется командой `curl http://10.0.2.16`, а с хоста страница открывается в браузере по адресу `http://127.0.0.1:8080` через проброс порта.

![Страница в браузере](screenshots/06-browser-result.jpg)

## Выводы

С помощью Ansible выполнена автоматизированная установка и настройка веб-сервера nginx на удалённой машине без установки агента на управляемом узле: достаточно SSH и Python. Плейбук идемпотентен, его можно безопасно запускать повторно.

## Запуск

```bash
git clone <URL репозитория>
cd ansible-nginx
ansible-playbook -i inventory.ini playbook.yml
```
