# Oxi

Экосистема небольших инструментов и приложений, которые мы делаем вместе с OpenCode:
Android-приложения, Termux-утилиты и Wayland/desktop-окружение. У проектов общий
характер: автономность, минимум зависимостей, аккуратный интерфейс и понятные
изменения.

## Проекты

### Android и Termux

| Проект | Что это | Ссылки |
|---|---|---|
| **xiboard** | Android-клавиатура: 54 раскладки, свайп, Т9, эмодзи, офлайн-голос Vosk | [исходники](https://github.com/oxi-does-dev/xiboard) · [релиз 2.5.15](https://github.com/oxi-does-dev/xiboard/releases/tag/v2.5.15) |
| **OpenSchool** | Неофициальный дневник МЭШ для Android и терминала | [исходники](https://github.com/oxi-does-dev/openschool) |
| **cli-tools** | Консольные утилиты: alarm, bt-sound, phone, voxbuddy и другие | private |
| **tfm**, **tgtui** | Терминальные файловый менеджер и клиент | в разработке |

### Desktop и Wayland

| Проект | Что это | Статус |
|---|---|---|
| **oxide** (oxiDE) | Минималистичный Wayland-композитор на C/wlroots | private, в разработке |
| **rocksy-shell** | Рабочий стол на Quickshell для Wayland: панель, лаунчер, буфер, настройки | private, в разработке |
| **sch** | Desktop/CLI-версия дневника | в разработке |
| **dotfiles**, **vpnctl**, **bltui** | Конфиги, VPN-менеджер и Bluetooth TUI | private |

### Проекты рядом

- [horizon](https://github.com/oxi-does-dev/horizon) — Minecraft: Java Edition 26.3 на Rust
- [hud-plus](https://github.com/oxi-does-dev/hud-plus) — HUD+ для Horizon
- [scuff](https://github.com/oxi-does-dev/scuff)

## Принципы

- **Автономность.** Приложение по возможности работает без сети и без лишних
  внешних библиотек; собирается локально, в том числе с телефона.
- **Один стиль.** Спокойные тёмные и светлые темы, читаемая типографика,
  карточки и векторные иконки вместо эмодзи в интерфейсе.
- **Понятные изменения.** Каждая версия — отдельный коммит/релиз с коротким
  описанием симптома и сути исправления.
- **Проверяемость.** У логики есть JVM/CLI-тесты, у Android-сборок — готовый
  APK в релизе и контрольная сумма.

## Команда

- **Android/Termux:** xiboard, OpenSchool, мобильные утилиты.
- **Desktop:** oxide, rocksy-shell, desktop-часть sch.

Работаем параллельно через GitHub: разные проекты и файлы не пересекаются,
изменения синхронизируем пушами и релизами.

## Документы

- [docs/CONVENTIONS.md](docs/CONVENTIONS.md) — общие соглашения по версиям,
  коммитам, релизам и оформлению.
