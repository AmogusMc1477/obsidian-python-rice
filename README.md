# Obsidian Python Rice for Ryoku

![Preview](./poster.png)

## Установка райса

```bash
ryoku-hub rice import https://github.com/AmogusMc1477/obsidian-python-rice
ryoku-hub rice apply obsidian-python
```

## Настройка Kitty (прозрачность и автозапуск fetch)

Скопируйте дополнительные конфиги терминала в папку настроек Kitty:

```bash
cp extras/kitty/*.conf ~/.config/kitty/
```

> **Примечание:** Если у вас не установлен **areofyl/fetch**, откройте `~/.config/kitty/kitty.conf` и закомментируйте строку автозапуска сессии (поставьте `#` в начале):
> ```conf
> # startup_session startup.conf
> ```
