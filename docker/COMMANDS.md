# Команды Docker

## Урок 1. Первый контейнер

| Команда | Что делает | Пример | Осторожно |
|---|---|---|---|
| `sudo apt update` | обновить список пакетов | | ничего не ставит |
| `sudo apt install docker.io` | поставить Docker из магазина Ubuntu | | не путать с apt upgrade |
| `uname -r` | версия ядра (**r**elease) | | после обновления ядра нужен reboot |
| `systemctl is-enabled docker` | запустится ли сам после загрузки | | проверять перед перезагрузкой |
| `sudo docker run образ` | создать новую коробку и запустить | `sudo docker run hello-world` | каждый раз новая, чистая |
| `sudo docker run -it ubuntu bash` | войти в новую коробку (**i**nteractive, **t**erminal) | | выход exit или Ctrl+D, не Ctrl+C |
| `sudo docker ps -a` | все коробки, включая закрытые (**a**ll) | | без -a только работающие |
| `sudo docker start -ai имя` | включить существующую и войти (**a**ttach) | | файлы внутри сохранились |
| `sudo docker rm имя` | удалить коробку (**r**e**m**ove) | | всё внутри пропадает навсегда |
| `ls -l /var/run/docker.sock` | розетка Docker | | группа docker почти равна root |