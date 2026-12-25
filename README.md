# Desktop Sticky Notes (HTA)

Lightweight standalone Windows desktop sticky notes widget built on native HTML Application (`mshta.exe`). Requires no external runtimes, frameworks, or installation.

* **File:** `notes.hta`
* **Footprint:** ~9 KB file size, ~6–10 MB RAM per note, ~0% idle CPU load
* **Dependencies:** None (uses built-in Windows `mshta.exe`, `createPopup` native context menus, Windows Registry persistence, and WScript COM objects)

## Features
* **Multi-Window Support (`+`):** Create unlimited independent sticky notes. All active notes, their text, colors, dimensions, and screen coordinates are automatically restored upon launch or Windows reboot.
* **Persistent Registry Storage:** Saves state in real time to `HKCU\Software\MiniNotes\`, preventing data loss on system shutdown or cache cleanup.
* **Authentic Minimalist UI:**
  * Title bar controls (`+`, `✕`) and bottom-right resize grip (`◢`) remain hidden until hovered.
  * Custom built-in deletion confirmation dialog with a *"Don't show this message again"* option.
  * Automatic restoration to the desktop after `Win + D` (Minimize All).
* **Context Menu (Right-Click):**
  * Standard clipboard operations (`Cut`, `Copy`, `Paste`, `Delete`, `Select All`).
  * 6 color themes (`Blue`, `Green`, `Pink`, `Purple`, `White`, `Yellow`) with matching window borders.
  * One-click Windows Startup shortcut toggle (`Run at startup`).
* **Auto-Localization:** Automatically detects the active Windows Display Language (`PreferredUILanguages`) and switches the UI between Russian and English.

## Usage
1. Download `notes.hta` to a permanent directory (e.g., `C:\Notes\`).
2. Double-click the file to launch.
3. Hover over the note to add new notes (`+`), resize (`◢`), or close (`✕`). Right-click anywhere inside a note to change colors, edit text, or enable Windows startup.

---

# Десктопные стикеры-записки (HTA)

Лёгкий автономный виджет заметок для рабочего стола Windows на базе нативной технологии HTML Application (`mshta.exe`). Не требует установки, сторонних библиотек или фоновых служб.

* **Файл:** `notes.hta`
* **Ресурсы:** ~9 КБ размер файла, ~6–10 МБ ОЗУ на окно, ~0% нагрузки на ЦП в простое
* **Зависимости:** Отсутствуют (использует встроенный в Windows `mshta.exe`, нативные всплывающие меню `createPopup`, реестр Windows и COM-объекты WScript)

## Функционал
* **Многооконность (`+`):** создание неограниченного количества независимых стикеров. Все открытые записки, их текст, цвета, размеры и координаты на экране автоматически восстанавливаются при запуске или перезагрузке ПК.
* **Надёжное хранение в реестре:** сохранение состояния в реальном времени в ветку `HKCU\Software\MiniNotes\` без создания лишних файлов и риска потери данных при очистке кэша.
* **Минималистичный интерфейс:**
  * Кнопки управления (`+`, `✕`) и уголок изменения размера (`◢`) скрыты и появляются только при наведении курсора на окно.
  * Встроенное окно подтверждения удаления с галочкой *«Больше не показывать это сообщение»*.
  * Автоматический возврат на рабочий стол после нажатия `Win + D`.
* **Контекстное меню (ПКМ):**
  * Работа с текстом (`Вырезать`, `Копировать`, `Вставить`, `Удалить`, `Выделить все`).
  * 6 цветовых тем (`Синий`, `Зеленый`, `Розовый`, `Сиреневый`, `Белый`, `Желтый`) с адаптивным контуром окна.
  * Добавление и удаление из автозагрузки Windows в один клик (`Автозапуск`).
* **Автоопределение языка:** автоматически определяет активный язык интерфейса Windows (`PreferredUILanguages`) и переключает меню и диалоги между русским и английским.

## Запуск и использование
1. Скачайте `notes.hta` в постоянную папку (например, `C:\Notes\`).
2. Запустите файл двойным кликом.
3. Наведите курсор на стикер, чтобы создать новую записку (`+`), изменить размер (`◢`) или удалить её (`✕`). Нажмите правую кнопку мыши внутри заметки для смены цвета или настройки автозапуска.
