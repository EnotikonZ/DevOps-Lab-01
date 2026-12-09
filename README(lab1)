# Лабораторная работа № 1 — Базовое администрирование Linux

**Дисциплина:** Методы и инструменты DevOps  
**Выполнил:** Семешко А. А., студент 3 курса, группа ИКНТ-ПМИ-ИТ-5-6-2024.

Тема: управление пользователями, вход SSH по ключу, подключение через Visual Studio Code.

[Отчёт с результатами и скриншотами (DOCX)](DevOps_LR1_Semeshko.docx)

## Цель работы

Освоить базовое администрирование Ubuntu, диагностику ОС и сети, настройку прав пользователя и удалённого доступа по SSH.

## 1–3. Подготовка виртуальной машины

- Установить [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads) и [Ubuntu 24.04 LTS](https://releases.ubuntu.com/24.04/) либо использовать существующую виртуальную машину.
- В настройках VM открыть «Сеть → Адаптер 1», выбрать NAT и включить кабель.
- В разделе «Проброс портов» добавить правило:

| Параметр | Значение |
| --- | --- |
| Имя | ssh |
| Протокол | TCP |
| IP хоста | 127.0.0.1 |
| Порт хоста | 2222 |
| IP гостя | 10.0.2.15 (проверить через `ip addr`; можно оставить пустым при стандартном NAT) |
| Порт гостя | 22 |

Сохранить оба окна настроек. В данной работе использована уже установленная Ubuntu 24.04.1 LTS на Windows.

## 4. SSH-сервер

В терминале Ubuntu:

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
sudo systemctl status ssh
sudo ss -tlnp | grep :22
```

Ожидаемый результат: SSH активен (`active (running)`) и прослушивает порт 22. Для выхода из просмотра статуса нажать `q`. Полное обновление ОС (`sudo apt upgrade`) по заданию необязательно.

## 5. Диагностика Linux

```bash
uname -a
lsb_release -a
top
```

Выйти из `top` клавишей `q`.

```bash
ls -la
lsblk
sudo fdisk -l
mount
```

Для демонстрации управления правами создать отдельный тестовый файл:

```bash
workdir=$(mktemp -d)
touch "$workdir/test.txt"
sudo chown root:root "$workdir/test.txt"
sudo chmod 644 "$workdir/test.txt"
ls -l "$workdir/test.txt"
```

Права `644` — чтение и запись владельцу, чтение группе и остальным. `fdisk -l` только выводит сведения о дисках. Результат в работе: Ubuntu 24.04.1 LTS, ядро 6.8.0-48-generic, x86_64.

## 6. Диагностика сети

```bash
ip addr
ip route
sudo apt install traceroute -y
traceroute google.com
ping -c 4 google.com
```

В лабораторной интерфейс `enp0s3` получил адрес `10.0.2.15/24`. Первый узел traceroute — `10.0.2.2`; последующие узлы не ответили (`* * *`), полный маршрут не подтверждён.

## 7. Python и Git

```bash
sudo apt install python3 python3-pip git -y
python3 --version
pip3 --version
git --version
```

При необходимости можно установить `python-is-python3`, чтобы использовать команду `python`. В работе проверены Python 3.12.3 и Git 2.43.0.

## 8. Создание пользователя

```bash
sudo adduser student
id student
ls -ld /home/student
sudo usermod -aG sudo student
sudo visudo -f /etc/sudoers.d/student
```

В редакторе `visudo` добавить правило:

```text
student ALL=(ALL:ALL) NOPASSWD: ALL
```

Сохранить (`Ctrl+O`, Enter, `Ctrl+X` в Nano). При ошибке синтаксиса выбрать `e` для исправления, а не принудительное сохранение. Неограниченный sudo без пароля разрешён только в учебной VM.

Для явного разрешения SSH-доступа отредактировать `/etc/ssh/sshd_config`:

```bash
sudo nano /etc/ssh/sshd_config
```

В глобальной части файла (до активных блоков `Match`) указать, если необходимо:

```text
AllowUsers vboxuser student
PubkeyAuthentication yes
PasswordAuthentication yes
```

`vboxuser` — исходная учётная запись в данной VM; при другом имени нужно его заменить. Не дублировать действующие параметры. Учитывать настройки из `/etc/ssh/sshd_config.d/`.

```bash
sudo sshd -t && sudo systemctl restart ssh
sudo -iu student
whoami
pwd
sudo -n whoami
exit
```

Ожидаемые результаты: `student`, `/home/student`, `root`.

## 9. Настройка SSH-ключа

На хосте Windows, в PowerShell:

```powershell
ssh-keygen -t ed25519
```

Если ключ уже существует, не перезаписывать его. При использовании стандартного пути создаются `~/.ssh/id_ed25519` (приватный) и `~/.ssh/id_ed25519.pub` (публичный). Приватный ключ никому не передавать и не добавлять в Git; рекомендуется защитить его парольной фразой.

Проверить вход по паролю учётной записи:

```powershell
ssh -p 2222 student@127.0.0.1
```

При первом подключении сверить отпечаток ключа сервера (в Ubuntu: `sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`), подтвердить доверие и ввести пароль `student`. Затем выполнить `exit`, чтобы вернуться в PowerShell.

Скопировать только публичный ключ:

```powershell
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub" | ssh -p 2222 student@127.0.0.1 "umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys; chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys"
```

## 10. Проверка входа по ключу

В PowerShell:

```powershell
ssh -o PreferredAuthentications=publickey -p 2222 student@127.0.0.1
```

В удалённом терминале Ubuntu:

```bash
whoami
hostname
pwd
sudo -n whoami
```

Результаты лабораторной: `student`, `ubuntu`, `/home/student`, `root`. Вход с методом publickey прошёл успешно без пароля учётной записи (парольная фраза ключа, если она задана, может запрашиваться).

После успешной проверки можно дополнительно отключить аутентификацию паролем (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`), но это не обязательное требование работы. Перед закрытием действующего сеанса проверить новый вход.

## 11. Подключение через Visual Studio Code

1. Установить [VS Code](https://code.visualstudio.com/) на Windows и расширение [Remote - SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh).
2. Открыть палитру команд `Ctrl+Shift+P` → `Remote-SSH: Add New SSH Host...`.
3. Ввести `ssh -p 2222 student@127.0.0.1` и выбрать пользовательский файл `.ssh/config`.
4. Выбрать `Remote-SSH: Connect to Host...`, затем хост `127.0.0.1` и платформу Linux.

Эквивалентная конфигурация SSH на Windows (можно использовать вместо добавления через интерфейс):

```sshconfig
Host ubuntu-vm
    HostName 127.0.0.1
    User student
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

При использовании этого варианта выбрать `ubuntu-vm` в списке хостов.

После появления индикатора SSH в левом нижнем углу открыть `Terminal → New Terminal`:

```bash
whoami
hostname
pwd
python3 --version
git --version
sudo -n whoami
```

## Устранение ошибок

- **Connection refused**: проверить сохранение правила NAT, состояние SSH и порт 22 внутри Ubuntu. На Windows выполнить `Test-NetConnection 127.0.0.1 -Port 2222`. Если правило не применилось, корректно выключить и снова запустить VM.
- **Ошибка sudoers**: проверить написание `NOPASSWD`, редактировать файл только через `visudo`.
- **Opening Remote...**: проверить журнал `Output → Remote - SSH`. При зависании можно попробовать отключить `remote.SSH.useExecServer` и `remote.SSH.useLocalServer` в локальных настройках VS Code, затем переподключиться. В данной работе после устранения зависания подключение состоялось.

## Вывод

Выполнены базовая диагностика Linux и сети, настройка учётной записи student с домашним каталогом и sudo без пароля, аутентификация SSH по ключу и удалённая работа через VS Code. Результаты подтверждены скриншотами в отчёте; отдельные скриншоты части диагностических команд не сохранены. Репозиторий не должен содержать приватные ключи, пароли или токены.
