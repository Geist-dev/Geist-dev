<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img src="assets/header-light.svg" alt="Geist-dev — разработчик" width="960">
</picture>

Разрабатываю веб-приложения, ботов и инструменты для работы с геоданными. Интегрирую локальные AI-модели в приложения.

## Стек

| Направление | Технологии |
| --- | --- |
| Backend | Python, FastAPI, Node.js, Express, REST API, WebSocket |
| Frontend | JavaScript, React, HTML, CSS |
| Данные | SQLite, SQLAlchemy, JSON |
| AI / ML | Локальные LLM и VLM, Ollama, Qwen3-VL, PyTorch, YOLO |
| Боты и GIS | Discord API, disnake, Telegram, QGIS, PyQGIS, PyQt |
| Инструменты | Git, Docker, Linux, Bash, GitHub Actions, pytest, Playwright |

## Основные проекты

| Проект | Что делает |
| --- | --- |
| **Prism Relay** · [Играть](https://geist-dev.github.io/prism-relay/) · [Код](https://github.com/Geist-dev/prism-relay) | Логическая игра: направьте три луча через связанные зеркала, шесть уровней. |
| **Agent Checkpoint Guard** · [Быстрый старт](https://github.com/Geist-dev/agent-checkpoint-guard#readme) · [Статья](https://github.com/Geist-dev/agent-checkpoint-guard/blob/v1.0.0/docs/article.md) | Выявляет перепутанные результаты инструментов после сохранения и восстановления истории AI-агента. |
| **Ink Register** · [Demo](https://geist-dev.github.io/ink-register/) · [Code](https://github.com/Geist-dev/ink-register) | Two-color print registration stress test / проверка смещения печатных слоёв. |
| **Pairing Lab** · [Demo](https://geist-dev.github.io/pairing-lab/) · [Code](https://github.com/Geist-dev/pairing-lab) | Interactive statistics lesson / симулятор парных наблюдений. |
| **Penny Matrix** · [Quick start](https://github.com/Geist-dev/penny-matrix#readme) · [Article](https://github.com/Geist-dev/penny-matrix/blob/v1.0.0/docs/article.md) | Exact batch rounding / распределение целых сумм без систематического перекоса. |
| **Focus Route** · [Code](https://github.com/Geist-dev/focus-route) · [Article](https://github.com/Geist-dev/focus-route/blob/v1.0.0/docs/article.md) | Real keyboard-focus regression comparison / проверка клавиатурной навигации. |
| **Ping Preflight** · [Demo](https://geist-dev.github.io/ping-preflight/) · [Code](https://github.com/Geist-dev/ping-preflight) | Offline notification route rehearsal / проверка маршрутов уведомлений без отправки. |
| **Backdrop Range** · [Demo](https://geist-dev.github.io/backdrop-range/) · [Code](https://github.com/Geist-dev/backdrop-range) | Multi-shot studio backdrop planning / общий отступ от фона для фотосъёмки. |
| **Filament Fallback** · [Demo](https://geist-dev.github.io/filament-fallback/) · [Code](https://github.com/Geist-dev/filament-fallback) | Stress-test 3D-print batch spool weights / проверка запаса филамента для очереди печати. |
| **Saltmarsh Circuit** · [Play](https://geist-dev.github.io/saltmarsh-circuit/) · [Code](https://github.com/Geist-dev/saltmarsh-circuit) | Twelve-tide strategy duel with local bots / пошаговая стратегия с ботами и игрой вдвоём. |
| [File Storage](https://github.com/Geist-dev/File-Storage) | Файловое хранилище с авторизацией, поиском, тегами и корзиной. |
| [Close Bot](https://github.com/Geist-dev/close-discord) | Организация командных матчей и турниров в Discord. |
| [Alias](https://github.com/Geist-dev/Alias) | Браузерная командная игра со словами, таймером и очками. |

Плагины QGIS: [шаблоны атрибутов](https://github.com/Geist-dev/AttributeTemplateFiller) ([QGIS Plugins](https://plugins.qgis.org/plugins/AttributeTemplateFiller/)) · [экспорт HTML-карт](https://github.com/Geist-dev/html-web-map-exporter) ([QGIS Plugins](https://plugins.qgis.org/plugins/HtmlMapExporter/)).

<details>
<summary>Все репозитории и их стек</summary>

<!-- PROJECTS:START -->
| Репозиторий | Что делает | Технологии |
| --- | --- | --- |
| [File-Storage](https://github.com/Geist-dev/File-Storage) | Личное файловое хранилище: авторизация, загрузка, теги, поиск и восстановление из корзины. | Python · FastAPI · SQLite · JavaScript |
| [close-discord](https://github.com/Geist-dev/close-discord) | Discord-бот для командных матчей и турниров в CS2, Dota 2 и Valorant. | Python · disnake · SQLite |
| [Alias](https://github.com/Geist-dev/Alias) | Браузерная игра: команды, приватные слова, таймер, очки и восстановление соединения. | Node.js · Express · WebSocket |
| [AttributeTemplateFiller](https://github.com/Geist-dev/AttributeTemplateFiller) | Плагин QGIS: шаблоны атрибутов и автоматическое заполнение новых векторных объектов. | Python · PyQGIS · PyQt |
| [html-web-map-exporter](https://github.com/Geist-dev/html-web-map-exporter) | Плагин QGIS для экспорта проектов в интерактивные HTML-карты. | Python · PyQGIS · HTML / JavaScript |
| [agent-checkpoint-guard](https://github.com/Geist-dev/agent-checkpoint-guard) | Offline AI-agent checkpoint regression guard: detect tool-result binding swaps after saving and reloading OpenAI or Anthropic message histories. | Python |
| [backdrop-range](https://github.com/Geist-dev/backdrop-range) | Offline photography planner: one subject mark, every shot. Solve shared backdrop clearance across a studio shot list and lens kit. | JavaScript |
| [filament-fallback](https://github.com/Geist-dev/filament-fallback) | Stress-test a whole 3D-print batch against uncertain spool weights, with witnessed reassignments and local JSON reports. | JavaScript |
| [focus-route](https://github.com/Geist-dev/focus-route) | Real keyboard focus regression evidence for Playwright: compare two runs, find the first divergence, and generate offline HTML reports. | JavaScript |
| [geist-dev.github.io](https://github.com/Geist-dev/geist-dev.github.io) | Личный сайт с информацией о разработчике, проектами и контактами. | HTML · CSS · JavaScript |
| [geist-discord.github.io](https://github.com/Geist-dev/geist-discord.github.io) | Портфолио с двумя темами, живым статусом Discord и музыкой Spotify. | HTML · CSS · JavaScript · Express |
| [ink-register](https://github.com/Geist-dev/ink-register) | Offline two-color print registration stress tester. Inspect every integer shift, compare ink spread, export gap proofs. | JavaScript |
| [pairing-lab](https://github.com/Geist-dev/pairing-lab) | Interactive offline statistics lab: keep measurements fixed, change their pairing, and explore confidence intervals and repeated-experiment coverage. | HTML |
| [penny-matrix](https://github.com/Geist-dev/penny-matrix) | Exact batch allocation in integer units: preserve each row total and bound each recipient’s cumulative rounding error. Python API and CLI. | Python |
| [ping-preflight](https://github.com/Geist-dev/ping-preflight) | Offline notification route diff and event rehearsal. Review shared targets and preview messages without sending anything. | JavaScript |
| [prism-relay](https://github.com/Geist-dev/prism-relay) | A six-level offline logic game: flip linked mirrors, route three beams, and solve every board at par. | HTML |
<!-- PROJECTS:END -->

</details>

## Контакты

[Telegram: @flipgood](https://t.me/flipgood) · [aeromax.live@mail.ru](mailto:aeromax.live@mail.ru)
