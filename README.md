# Oxi

Экосистема небольших инструментов и приложений, которые мы делаем вместе с OpenCode:
Android-приложения, Termux-утилиты и Wayland/desktop-окружение. У проектов общий
характер: автономность, минимум зависимостей, аккуратный интерфейс и понятные
изменения.

## Проекты

### Android и Termux

| Проект | Что это | Ссылки |
|---|---|---|
| **xiboard** | Android-клавиатура: 54 раскладки, свайп, Т9, эмодзи, офлайн-голос Vosk | [исходники](https://github.com/oxi-does-dev/xiboard) · [релиз 2.6.2](https://github.com/oxi-does-dev/xiboard/releases/tag/v2.6.2) |
| **OpenSchool** | Неофициальный дневник МЭШ для Android и терминала | [исходники](https://github.com/oxi-does-dev/openschool), ветка `local`, 2.32 |
| **cli-tools** | Консольные утилиты: alarm, bt-sound, phone, voxbuddy и другие | private |
| **tfm**, **tgtui** | Терминальные файловый менеджер и клиент | в разработке |

### Desktop и Wayland

| Проект | Что это | Статус |
|---|---|---|
| **oxide** (oxiDE) | Минималистичный Wayland-композитор на C/wlroots: master-stack тайлинг, воркспейсы, layer-shell, XWayland, IPC в духе driftwm. Прокси-режим (`oxide-proxy`): окна мигрируют через reload/перезапуск композитора без перезапуска приложений. Сборка — meson | [исходники](https://github.com/oxi-does-dev/oxide) |
| **rocksy-shell** | Рабочий стол на Quickshell (QML) для Wayland: панель, лаунчер, буфер обмена, эмодзи, AI-панель, уведомления/DND, пикер цвета и рисовалка поверх окон (точки, прямые на Shift, привязка штрихов к окнам и воркспейсам) | [исходники](https://github.com/oxi-does-dev/rocksy-shell) |
| **sch** | Тот же дневник тремя реализациями в одном репозитории: Android (Java, без Gradle), desktop на Rust (egui) и терминал на C++ (Python-версия meshlib для сравнения); офлайн-кэш, локальный JSON API на 127.0.0.1:8787 | в разработке |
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
