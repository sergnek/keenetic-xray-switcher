# VPN Switcher для Keenetic

Инструменты для управления VPN-серверами на роутерах Keenetic с установленным XKeen.

## Возможности

- 📥 Загрузка серверов из подписки (BlancVPN и другие)
- 🔄 Быстрое переключение между серверами
- 📡 Пинг серверов для проверки задержки
- ⭐ Поддержка VLESS TLS и Reality (Extra)
- 🌐 Веб-интерфейс для управления из браузера
- 💻 CLI для управления через SSH

---

## Требования

- Роутер Keenetic с установленным Entware
- Установленный и настроенный XKeen
- Node.js

### Установка Node.js

```bash
opkg update
opkg install node
```

---

## CLI приложение

### Установка

1. Скопируй файл `vpn-switcher.js` на роутер в `/opt/bin/vpn`

   **Через SMB:**
   - Открой `\\192.168.1.1` в проводнике
   - Скопируй файл в `opt/bin/`
   - Переименуй в `vpn` (без расширения)

   **Или через SSH:**
   ```bash
   cat > /opt/bin/vpn << 'EOF'
   # вставь содержимое vpn-switcher.js
   EOF
   ```

2. Сделай исполняемым:
   ```bash
   chmod +x /opt/bin/vpn
   ```

3. Добавь алиас (если команда `vpn` не работает напрямую):
   ```bash
   echo 'alias vpn="node /opt/bin/vpn"' >> /opt/etc/profile
   source /opt/etc/profile
   ```

### Использование

```bash
# Показать справку
vpn help

# Загрузить серверы из подписки
vpn fetch

# Интерактивный выбор сервера
vpn switch

# Показать список серверов
vpn list

# Показать текущий активный сервер
vpn current
```

### Команда `vpn switch`

1. Показывает список всех серверов (Extra ⭐ сверху)
2. Введи текст для фильтрации (например: `герм`, `usa`, `finland`)
3. Введи номер сервера для переключения
4. `q` — выход

---

## Web приложение

### Установка

1. Скопируй файл `vpn-web.js` на роутер в `/opt/bin/vpn-web`

   **Через SMB:**
   - Открой `\\192.168.1.1` в проводнике
   - Скопируй файл в `opt/bin/`
   - Переименуй в `vpn-web` (без расширения)

   **Или через SSH:**
   ```bash
   cat > /opt/bin/vpn-web << 'EOF'
   # вставь содержимое vpn-web.js
   EOF
   ```

2. Сделай исполняемым:
   ```bash
   chmod +x /opt/bin/vpn-web
   ```

3. Добавь алиас:
   ```bash
   echo 'alias vpn-web="node /opt/bin/vpn-web"' >> /opt/etc/profile
   source /opt/etc/profile
   ```

### Изменение порта (опционально)

По умолчанию используется порт 3000. Чтобы изменить:

```bash
sed -i 's/const PORT = 3000/const PORT = 8080/' /opt/bin/vpn-web
```

**Рекомендуемые порты:** 3000, 5000, 8000, 8080, 8888, 9000

**Избегай:** 6666, 6667, 6668 (блокируются браузерами)

### Запуск

```bash
vpn-web
```

Откроется на:
```
http://192.168.1.1:8080
```

### Автозапуск при загрузке роутера

Чтобы веб-интерфейс запускался автоматически после перезагрузки:

```bash
# Создай init-скрипт
cat > /opt/etc/init.d/S99vpnweb << 'EOF'
#!/bin/sh

PIDFILE=/var/run/vpn-web.pid
LOGFILE=/var/log/vpn-web.log

start() {
    echo "Starting VPN Web..."
    nohup node /opt/bin/vpn-web > $LOGFILE 2>&1 &
    echo $! > $PIDFILE
}

stop() {
    echo "Stopping VPN Web..."
    if [ -f $PIDFILE ]; then
        kill $(cat $PIDFILE) 2>/dev/null
        rm -f $PIDFILE
    fi
    pkill -f "node /opt/bin/vpn-web"
}

case "$1" in
    start)
        start
        ;;
    stop)
        stop
        ;;
    restart)
        stop
        sleep 1
        start
        ;;
    *)
        echo "Usage: $0 {start|stop|restart}"
        exit 1
esac

exit 0
EOF

# Сделай исполняемым
chmod +x /opt/etc/init.d/S99vpnweb

# Запусти
/opt/etc/init.d/S99vpnweb start
```

### Управление сервисом

```bash
# Запустить
/opt/etc/init.d/S99vpnweb start

# Остановить
/opt/etc/init.d/S99vpnweb stop

# Перезапустить
/opt/etc/init.d/S99vpnweb restart
```

### Веб-интерфейс: возможности

| Функция | Описание |
|---------|----------|
| **Статус** | Показывает состояние XKeen и текущий сервер |
| **Подписка** | Сохранение URL подписки для загрузки серверов |
| **Загрузить серверы** | Скачивает список серверов из подписки |
| **Пинг всех** | Проверяет задержку до всех серверов |
| **Поиск** | Фильтрация серверов по названию или стране |
| **Переключение** | Клик по серверу для переключения |

---

## Структура файлов

```
/opt/
├── bin/
│   ├── vpn              # CLI приложение
│   └── vpn-web          # Web приложение
├── etc/
│   ├── init.d/
│   │   └── S99vpnweb    # Автозапуск веб-интерфейса
│   └── xray/
│       ├── servers.json      # Список серверов
│       ├── vpn-settings.json # Настройки (URL подписки)
│       └── configs/
│           └── 04_outbounds.json  # Конфиг текущего сервера
```

---

## Настройка подписки

### BlancVPN

URL подписки имеет формат:
```
https://XXXXX.withblancvpn.online/s/XXXXX
```

Найти его можно в личном кабинете BlancVPN или в приложении.

### Другие провайдеры

Поддерживаются любые подписки, которые возвращают список VLESS-ссылок в формате base64.

---

## Решение проблем

### Команда `vpn` не найдена

```bash
# Проверь, существует ли файл
ls -la /opt/bin/vpn

# Добавь алиас
echo 'alias vpn="node /opt/bin/vpn"' >> /opt/etc/profile
source /opt/etc/profile
```

### Веб-интерфейс не открывается

1. Проверь, запущен ли процесс:
   ```bash
   netstat -tlnp | grep 8080
   ```

2. Проверь локально:
   ```bash
   curl http://127.0.0.1:8080
   ```

3. Если `ERR_UNSAFE_PORT` — смени порт на 8080 или 3000

### Ошибка при переключении сервера

```bash
# Проверь статус XKeen
xkeen -status

# Проверь конфиг
cat /opt/etc/xray/configs/04_outbounds.json

# Перезапусти XKeen вручную
xkeen -restart
```

### Серверы не загружаются

1. Проверь URL подписки
2. Проверь интернет-соединение на роутере:
   ```bash
   curl -I https://google.com
   ```

---

## Обновление

Для обновления просто замени файлы `vpn` и `vpn-web` новыми версиями и перезапусти:

```bash
pkill -f vpn-web
/opt/etc/init.d/S99vpnweb start
```

---

## Удаление

```bash
# Остановить сервис
/opt/etc/init.d/S99vpnweb stop

# Удалить файлы
rm /opt/bin/vpn
rm /opt/bin/vpn-web
rm /opt/etc/init.d/S99vpnweb
rm /opt/etc/xray/servers.json
rm /opt/etc/xray/vpn-settings.json

# Убрать алиасы из профиля (вручную отредактировать)
nano /opt/etc/profile
```