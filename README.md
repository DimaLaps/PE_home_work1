# Практические кейсы по настройке SSH-доступа к GitHub

## 1. Установка SSH-клиента и генерация ключевой пары

Проверил наличие SSH-клиента в системе:
```bash
ssh -V
```
Сгенерировал новую пару ключей:
```bash
ssh-keygen -t ed25519 -C "111dip111@mail.ru"
```
Проверил, что приватный ключ защищён паролем (passphrase), а публичный ключ сохранён:
```bash
ssh-keygen -y -f $env:USERPROFILE\.ssh\id_ed25519
```

```bash
ls $env:USERPROFILE\.ssh
```
![screenshots1](task/PE_home_work2.png)

## 2. Добавление публичного ключа в аккаунт GitHub

Публичный ключ из `~/.ssh/id_ed25519.pub` добавлен в Settings → SSH and GPG keys.
Данные совпадают с выводом:

```bash
ssh-keygen -lf ~/.ssh/id_ed25519.pub.
```
![screenshots2](task/PE_home_work3.png)

## 3. Проверка SSH-подключения к GitHub

```bash
ssh -T git@github.com
```
После выполнения команды возвращается приветствие от GitHub.

![screenshots3](task/PE_home_work5.png)

## 4. Работа с репозиторием по SSH
```bash
git clone git@github.com:DimaLaps/PE_home_work1.git
git remote -v
git add .
git commit -m "Screenshots for the task"
git push
```
Push выполнен без запроса пароля, аутентификация прошла по SSH-ключу.

![screenshots4](task/PE_home_work4.png)
![screenshots5](task/PE_home_work6.png)
