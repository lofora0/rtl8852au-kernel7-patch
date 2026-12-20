<div align="center">

# RTL8852AU / RTL8852A — Linux Kernel 7.x Patch

**Fix Realtek `RTL8852AU` (`1.15.0.1`) USB Wi-Fi 6 adapters on Linux `7.0+` / `7.2` / `7.3+`**  
*(Includes USB ID `2c4e:0124` for Mercusys MA72XH / AX1800)*

![Kernel](https://img.shields.io/badge/Linux_Kernel-7.0%20%7C%207.2%20%7C%207.3+-fcc624?style=for-the-badge&logo=linux&logoColor=black)
![Chipset](https://img.shields.io/badge/Chipset-Realtek_RTL8852AU-0078d4?style=for-the-badge&logo=realtek&logoColor=white)
![DKMS](https://img.shields.io/badge/DKMS-1.15.0.1-1793d1?style=for-the-badge&logo=archlinux&logoColor=white)
![License](https://img.shields.io/badge/Status-Tested_%26_Working-2ea44f?style=for-the-badge)

[**Русский**](#русский) · [**English**](#english)

</div>

---

## Русский

> **Важно:** это патч **для всего чипсета Realtek `RTL8852AU` / `RTL8852A`** (драйвер `rtl8852au 1.15.0.1`), а не только под один конкретный «свисток».  
> Он чинит сборку и стабильность работы на ядрах Linux `7.0+`, `7.2` и `7.3+`, а **дополнительно** добавляет USB ID `2c4e:0124` (Mercusys MA72XH / AX1800).

### Подходит для адаптеров на чипе `RTL8852AU`
- Все адаптеры, уже поддерживаемые драйвером `rtl8852au 1.15.0.1` (Realtek `0bda:885a` / `0bda:885c`, ASUS USB-AX56 `0b05:1997` / `0b05:1a62` и др.)
- **Mercusys MA72XH / AX1800** (`lsusb`: `2c4e:0124 Mercucys INC 802.11ax WLAN Adapter`) — добавлен этим патчем

### Проверено на
| Система | Ядро | DKMS | Статус |
| :--- | :--- | :--- | :---: |
| Arch Linux | `7.2.15-arch1-1` | `rtl8852au/1.15.0.1` | ✅ Работает |
| Arch Linux | `7.3.4-zen2-1-zen` | `rtl8852au/1.15.0.1` | ✅ Работает |

### Что именно исправляет патч
1. **Совместимость с API ядра Linux 7.x:**
   - `cfg80211_rtw_*` переведены с `struct net_device *` на `struct wireless_dev *` (`add_key`, `get_key`, `del_key`, `set_default_mgmt_key`, `get_station`, `add_station`, `del_station`, `change_station`, `dump_station`).
   - `cfg80211_new_sta` / `cfg80211_del_sta` обновлены под `padapter->rtw_wdev`.
   - `cfg80211_rtw_remain_on_channel`: возвращаемый тип `int` и добавлен `const u8 *rx_addr` для `LINUX_VERSION_CODE >= 7.0.0`.
   - Удалён устаревший флаг `WIPHY_FLAG_SUPPORTS_5_10_MHZ`.
   - `strncpy` заменён на `strscpy` / `memcpy` и безопасный inline `_os_strncpy`.
   - `hmac_sha256` переименован в `rtw_hmac_sha256` (убран конфликт символов с ядром).
2. **Стабильность Wi-Fi и подключения:**
   - Отключён `CONFIG_BR_EXT` (`n`) и обёрнут вызов `core_br_client_tx` в `#ifdef CONFIG_BR_EXT`.
   - Исправлены выходы за пределы `band_idx` в `phl/hal_g6/hal_chan.c` и `phl/phl_cmd_dispatch_engine.c` при `!hal_com->dbcc_en` и `band_idx >= disp_eng->phy_num`.
   - Добавлен fallback при сбое `_connect_swch_done_notify` → `start_clnt_join`.
   - Увеличен `MAX_JOIN_TIMEOUT` (`6500` → `15000` мс) и минимальный `scan_ms` (`900` мс).
3. **Поддержка устройства:** добавлен USB ID `2c4e:0124` в `os_dep/linux/usb_intf.c`.

### Установка

#### 1. Проверка чипа / адаптера
```bash
lsusb | grep -iE '2c4e:0124|0bda:885|0b05:1997|0b05:1a62|802\.11ax|realtek'
```

#### 2. Применение патча (из корня исходников `rtl8852au 1.15.0.1`)
```bash
cd /path/to/rtl8852au-1.15.0.1

# Сначала проверить без изменений:
git apply --check /path/to/rtl8852au-mercusys-ax1800-kernel7.2.patch
# Если папка не git-репозиторий:
# patch -p1 --dry-run < /path/to/rtl8852au-mercusys-ax1800-kernel7.2.patch

# Применить:
git apply /path/to/rtl8852au-mercusys-ax1800-kernel7.2.patch
# или:
# patch -p1 < /path/to/rtl8852au-mercusys-ax1800-kernel7.2.patch
```

#### 3. Сборка и установка (Arch Linux + DKMS)
```bash
# Убедитесь, что стоят headers под ваше ядро (linux-headers / linux-zen-headers)
sudo pacman -S --needed dkms linux-headers # или linux-zen-headers

# Пересборка через DKMS:
sudo dkms remove rtl8852au/1.15.0.1 --all 2>/dev/null || true
sudo dkms add -m rtl8852au -v 1.15.0.1
sudo dkms install rtl8852au/1.15.0.1 -k $(uname -r)

# Загрузить модуль:
sudo modprobe 8852au
```

#### Или обычная сборка без DKMS
```bash
make -j$(nproc)
sudo make install
sudo modprobe 8852au
```

### Отключение подробных логов (по желанию)
В `Makefile` патч включает `CONFIG_RTW_DEBUG = y` и `CONFIG_RTW_LOG_LEVEL = 5` для отладки. Если всё стабильно и не хотите спам в `dmesg`, после применения патча поменяйте в `Makefile` обратно на:
```makefile
CONFIG_RTW_DEBUG = 0
CONFIG_RTW_LOG_LEVEL = 3
```

---

## English

> **Note:** This patch targets the **entire Realtek `RTL8852AU` / `RTL8852A` chipset** (`rtl8852au 1.15.0.1`), not just a single dongle.  
> It fixes Linux `7.0+` / `7.2` / `7.3+` compilation and connection stability across all `RTL8852AU` adapters, and **additionally** registers USB ID `2c4e:0124` (Mercusys MA72XH / AX1800).

### Tested Environments
| Distro | Kernel | DKMS | Status |
| :--- | :--- | :--- | :---: |
| Arch Linux | `7.2.15-arch1-1` | `rtl8852au/1.15.0.1` | ✅ Working |
| Arch Linux | `7.3.4-zen2-1-zen` | `rtl8852au/1.15.0.1` | ✅ Working |

### What's Fixed
- **Linux 7.x API compatibility:** `cfg80211_rtw_*` migrated from `net_device` to `wireless_dev`, `cfg80211_new_sta` / `cfg80211_del_sta` updated to `rtw_wdev`, `remain_on_channel` signature updated for kernel `>= 7.0.0`, removed `WIPHY_FLAG_SUPPORTS_5_10_MHZ`, replaced `strncpy` with `strscpy` / `memcpy` / inline `_os_strncpy`, renamed `hmac_sha256` → `rtw_hmac_sha256`.
- **Stability fixes:** `CONFIG_BR_EXT = n` with `#ifdef CONFIG_BR_EXT` guard, `band_idx` bounds clamping when `!hal_com->dbcc_en` or `band_idx >= disp_eng->phy_num`, direct `start_clnt_join` fallback on `_connect_swch_done_notify` failure, `MAX_JOIN_TIMEOUT` raised to `15000` ms, minimum `scan_ms` raised to `900` ms.
- **Extra USB ID:** `2c4e:0124` (`Mercucys INC 802.11ax WLAN Adapter` / Mercusys MA72XH AX1800).

### Quick Start
```bash
cd /path/to/rtl8852au-1.15.0.1
patch -p1 --dry-run < /path/to/rtl8852au-mercusys-ax1800-kernel7.2.patch
patch -p1 < /path/to/rtl8852au-mercusys-ax1800-kernel7.2.patch
make -j$(nproc)
sudo make install
sudo modprobe 8852au
```

*(Tip: set `CONFIG_RTW_DEBUG = 0` and `CONFIG_RTW_LOG_LEVEL = 3` in `Makefile` if you don't want verbose `dmesg` logs.)*
