# Expedition-418 Interactive Character Sheet

## RU

### О проекте
Это интерактивный лист персонажа для TTRPG **Expedition-418**.
Приложение сделано как **один HTML-файл** с встроенными CSS и JavaScript, без фреймворков и сборки.

### Что умеет лист
- Режим создания персонажа (пошаговый мастер).
- Режим игры (характеристики, целостность, синхронизация, броски d10, состояния).
- Авторасчеты порогов и производных значений.
- Блоки справки по правилам (законы, десинхронизация, порядок раунда, действия в ход, дистанции).
- Переключение светлой/темной темы для всего интерфейса.
- Сохранение прогресса в `localStorage`.

### Технический стек
- HTML5
- CSS3 (дизайн-токены через CSS variables)
- Vanilla JavaScript (ES6)
- Без внешних runtime-зависимостей

### Структура кода (внутри `expedition-418-charsheet-interactive.html`)
- **Константы данных**: характеристики, формы, улучшения, состояния, таблица удачи, законы и т.д.
- **Состояние приложения**: объект `character`, текущий режим, тема, секции UI.
- **Рендеринг**: функции `render*()` собирают интерфейс по режимам.
- **Логика игры**: броски, подсчет успехов/последствий, пороги, состояние персонажа.
- **UI-логика**: сворачиваемые секции, выбор характеристик, переключение темы.

### Хранение данных
Сохраняется в `localStorage`:
- `expedition418_character`
- `expedition418_mode`
- `expedition418_step`
- `expedition418_theme`

### Как запустить локально
1. Откройте файл `expedition-418-charsheet-interactive.html` в браузере.
2. Либо запустите простой статический сервер и откройте файл через `http://localhost/...`.

### Как вносить изменения
- Основная точка входа: `expedition-418-charsheet-interactive.html`.
- Для визуальных правок сначала обновляйте CSS-токены темы.
- Для правил/механик правьте JS-константы и функции `roll*`, `update*`, `render*`.
- После изменений проверяйте:
  - корректность рендера в обоих режимах;
  - светлую и темную тему;
  - сохранение/загрузку из `localStorage`.

### Палитра
В проекте зафиксирована палитра страницы Expedition-418:
`#081329`, `#18213c`, `#243149`, `#2f3f58`, `#505c64`, `#c6d9c6`, `#d0e2cf`, `#f5efe0`, `#ec544c`, `#f67b40`, `#f78840`.

---

## EN

### About
This is an interactive character sheet for **Expedition-418** TTRPG.
The app is implemented as a **single HTML file** with embedded CSS and JavaScript, no framework and no build step.

### Features
- Character creation mode (wizard flow).
- Play mode (stats, integrity, sync/desync, d10 rolls, states).
- Automatic threshold and derived value calculations.
- Rules reference blocks (laws, desync effects, turn order, actions, distance table).
- Full light/dark theme switch across the whole UI.
- Progress persistence via `localStorage`.

### Tech stack
- HTML5
- CSS3 (theme tokens via CSS variables)
- Vanilla JavaScript (ES6)
- No runtime dependencies

### Code layout (inside `expedition-418-charsheet-interactive.html`)
- **Data constants**: characteristics, forms, upgrades, states, luck table, laws, etc.
- **Application state**: `character` object, mode, theme, collapsible sections.
- **Rendering**: `render*()` functions build UI for each mode.
- **Game logic**: roll resolution, success/consequence counting, thresholds.
- **UI logic**: collapsibles, stat selection, theme switching.

### Persistence
Saved in `localStorage`:
- `expedition418_character`
- `expedition418_mode`
- `expedition418_step`
- `expedition418_theme`

### Local run
1. Open `expedition-418-charsheet-interactive.html` in a browser.
2. Or serve it with any static server and open it via `http://localhost/...`.

### Development notes
- Main entry point: `expedition-418-charsheet-interactive.html`.
- For visual updates, prefer editing shared theme tokens first.
- For rules/mechanics, update constants and `roll*`, `update*`, `render*` functions.
- After each change, verify:
  - both app modes;
  - both themes;
  - `localStorage` save/load behavior.

### Palette
The project uses the locked Expedition-418 palette:
`#081329`, `#18213c`, `#243149`, `#2f3f58`, `#505c64`, `#c6d9c6`, `#d0e2cf`, `#f5efe0`, `#ec544c`, `#f67b40`, `#f78840`.
