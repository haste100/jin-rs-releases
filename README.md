# jin-rs

Современный и быстрый настольный шахматный клиент для игры на **FICS** (Free Internet Chess Server), написанный на Rust с использованием `egui` / `eframe`.

[![Latest Release](https://img.shields.io/github/v/release/haste100/jin-rs-releases?label=Версия&color=brightgreen)](https://github.com/haste100/jin-rs-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Платформы-Windows%20%7C%20Linux-blue)](#скачивание)

---

## Скачивание

Выберите архив для вашей операционной системы (ссылки всегда ведут на актуальный релиз):

| Платформа | Архитектура | Файл для загрузки | Контрольная сумма |
| :--- | :--- | :--- | :--- |
| **Windows** (10 / 11) | x86_64 | [**Скачать `jin-rs-windows-x86_64.zip`**](https://github.com/haste100/jin-rs-releases/releases/latest/download/jin-rs-windows-x86_64.zip) | [`SHA256SUMS.txt`](https://github.com/haste100/jin-rs-releases/releases/latest/download/SHA256SUMS.txt) |
| **Linux** | x86_64 | [**Скачать `jin-rs-linux-x86_64.tar.gz`**](https://github.com/haste100/jin-rs-releases/releases/latest/download/jin-rs-linux-x86_64.tar.gz) | [`SHA256SUMS.txt`](https://github.com/haste100/jin-rs-releases/releases/latest/download/SHA256SUMS.txt) |

> **Примечание:** Архивы `Source code (zip)` и `Source code (tar.gz)` на странице релизов генерируются платформой GitHub автоматически и содержат только файлы этой страницы. Для запуска программы скачивайте бинарные архивы из таблицы выше.

---

## Установка и запуск

### Windows
1. Скачайте **`jin-rs-windows-x86_64.zip`** и распакуйте его в любую удобную папку.
2. Запустите **`jin-ui.exe`**.
3. *Если Windows SmartScreen покажет предупреждение «Система Windows защитила ваш компьютер»*: нажмите **Подробнее** → **Выполнить в любом случае**.

### Linux
1. Скачайте и распакуйте архив в терминале:
   ```bash
   tar -xzf jin-rs-linux-x86_64.tar.gz
   chmod +x jin-ui
   ./jin-ui
   ```
2. **Системные требования (Ubuntu / Debian):** для работы графического интерфейса должны быть установлены базовые библиотеки GTK3 и XCB:
   ```bash
   sudo apt-get install -y libgtk-3-0 libxcb-render0 libxcb-shape0 libxcb-xfixes0 libxkbcommon0
   ```

---

## Проверка целостности файлов (SHA256)

Чтобы убедиться, что архив скачался без повреждений, сравните его хеш со значением из `SHA256SUMS.txt`:

* **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\jin-rs-windows-x86_64.zip -Algorithm SHA256
  ```
* **Linux:**
  ```bash
  sha256sum -c SHA256SUMS.txt --ignore-missing
  ```

---

## Обратная связь
Нашли ошибку или есть предложение по улучшению? Создайте обращение во вкладке [**Issues**](https://github.com/haste100/jin-rs-releases/issues).
