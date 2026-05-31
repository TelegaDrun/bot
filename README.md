# Minecraft Bot Web UI — GitHub Pages

Frontend для управления Minecraft-ботом.

## Использование

### 1. Online (GitHub Pages)
Открой `https://<твой-юзер>.github.io/minecraft-bot/` — увидишь демо-сцену с камерой.

### 2. Подключение к боту
Добавь `?server=IP:PORT` в URL:
```
https://<твой-юзер>.github.io/minecraft-bot/?server=192.168.1.100:3005
```

Бот должен быть запущен, порт указан как в `webui.js` (по умолчанию 3005).

### 3. Локально (полный функционал)
Запусти бота на своей машине:
```bash
node index.js
```
Открой `http://localhost:3005`

## Деплой на GitHub Pages

1. Создай репозиторий на GitHub (например, `minecraft-bot`)
2. Загрузи файлы из этой папки в репозиторий
3. В Settings → Pages выбери ветку `main`, папку `/ (root)`
4. Готово — через минуту сайт будет доступен
