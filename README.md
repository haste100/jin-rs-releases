# jin-rs

A modern and fast desktop chess client for playing on **FICS** (Free Internet Chess Server), written in Rust using `egui` / `eframe`.

[![Latest Release](https://shields.io)](https://github.com/releases/latest)
[![Platform](https://shields.io)](#download)

---

## Download

Select the archive for your operating system (links always lead to the latest release):

| Platform | Architecture | Download file | Checksum |
| :--- | :--- | :--- | :--- |
| **Windows** (10 / 11) | x86_64 | [**Download `jin-rs-windows-x86_64.zip`**](https://github.com/releases/latest/download/jin-rs-windows-x86_64.zip) | [`SHA256SUMS.txt`](https://github.com/releases/latest/download/SHA256SUMS.txt) |
| **Linux** | x86_64 | [**Download `jin-rs-linux-x86_64.tar.gz`**](https://github.com/releases/latest/download/jin-rs-linux-x86_64.tar.gz) | [`SHA256SUMS.txt`](https://github.com/releases/latest/download/SHA256SUMS.txt) |

> **Note:**The `Source code (zip)` and `Source code (tar.gz)` archives on the releases page are generated automatically by GitHub and contain only the files from this page. To run the program, download the binary archives from the table above.

---

## Installation and launch

### Windows
1. Download **`jin-rs-windows-x86_64.zip`** and unpack it into any convenient folder.
2. Run **`jin-ui.exe`**.
3. *If Windows SmartScreen displays the warning “Windows has protected your computer”*: click **More details** → **Run anyway**.

### Linux
1. Download and unpack the archive in the terminal:
   ```bash
   tar -xzf jin-rs-linux-x86_64.tar.gz
   chmod +x jin-ui
   ./jin-ui
   ```
2. **System requirements (Ubuntu / Debian):** for the graphical interface to work, the basic GTK3 and XCB libraries must be installed:
   ```bash
   sudo apt-get install -y libgtk-3-0 libxcb-render0 libxcb-shape0 libxcb-xfixes0 libxkbcommon0
   ```

---

## File integrity check (SHA256)

To make sure the archive was downloaded without damage, compare its hash with the value from `SHA256SUMS.txt`:

* **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\jin-rs-windows-x86_64.zip -Algorithm SHA256
  ```
* **Linux:**
  ```bash
  sha256sum -c SHA256SUMS.txt --ignore-missing
  ```

## Feedback
Found an error or have a suggestion for improvement? Create a request in the [**Issues**](https://github.com/issues) tab.