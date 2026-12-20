# RTL8852AU — Mercusys MA72XH / AX1800 (`2c4e:0124`) patch for Linux Kernel 7.x

[English](#english) | [Русский](#русский)

---

## Русский

Патч для out-of-tree драйвера `rtl8852au`, чтобы завести USB Wi-Fi адаптер **Mercusys MA72XH / AX1800 (`2c4e:0124`)** на свежих ядрах **Linux 7.0+ / 7.2 / 7.3+**.

### Что исправляет
- **Поддержка устройства:** добавлен USB ID `2c4e:0124` (`RTL8852A`).
- **Совместимость с ядром Linux 7.x:**
  - `cfg80211_rtw_*` переведены с `struct net_device *` на `struct wireless_dev *` (`add_key`, `get_key`, `del_key`, `set_default_mgmt_key`, `get_station`, `add_station`, `del_station`, `change_station`, `dump_station`).
  - `cfg80211_new_sta` / `cfg80211_del_sta` переведены на `padapter->rtw_wdev`.
  - В `cfg80211_rtw_remain_on_channel` добавлен параметр `const u8 *rx_addr` для ядра `>= 7.0.0` и возвращаемый тип `int`.
  - Убран удалённый флаг `WIPHY_FLAG_SUPPORTS_5_10_MHZ`.
  - `strncpy` заменён на `strscpy` / `memcpy` и собственную реализацию `_os_strncpy`.
  - `hmac_sha256` переименован в `rtw_hmac_sha256` (устранён конфликт символов с ядром).
- **Стабильность подключения:**
  - `CONFIG_BR_EXT = n` + защита `core_br_client_tx` через `#ifdef CONFIG_BR_EXT`.
  - Проверка границ `band_idx` при `!hal_com->dbcc_en` и `band_idx >= disp_eng->phy_num` (чинит ошибки переключения канала/PHL).
  - Fallback при сбое `_connect_swch_done_notify` → `start_clnt_join`, увеличен `MAX_JOIN_TIMEOUT` до `15000` мс и минимальный `scan_ms` до `900` мс.
  - Включён `CONFIG_RTW_DEBUG = y` (`CONFIG_RTW_LOG_LEVEL = 5`) для диагностики (при желании можно вернуть `0`/`3` в `Makefile`).

### Проверено на
- Arch Linux, ядро `7.3.4-zen2-1-zen` (изначально патч собирался под `7.2.x`)
- Адаптер: **Mercusys MA72XH / AX1800** (`lsusb`: `2c4e:0124`)

### Как применить
```bash
# 1. Склонируйте исходники драйвера rtl8852au (например, с вашей ветки)
cd /path/to/rtl8852au

# 2. Примените патч
git apply /path/to/rtl8852au-mercusys-ax1800-kernel7.2.patch

# 3. Соберите и установите (нужны linux-headers / linux-zen-headers)
make -j$(nproc)
sudo make install
sudo modprobe 8852au
```

*(Если используете `dkms`, добавьте патч в `PATCH[0]=...` или примените перед `dkms install`.)*

### Примечания
- В `Makefile` патч включает `CONFIG_RTW_DEBUG = y` и `CONFIG_RTW_LOG_LEVEL = 5`. Если не нужен подробный лог в `dmesg`, после применения патча поменяйте обратно на `0` и `3`.
- Патч предоставляется «как есть» — перед применением на другой версии исходников `rtl8852au` проверьте конфликты командой `git apply --check`.

---

## English

Patch for the out-of-tree `rtl8852au` driver to get the **Mercusys MA72XH / AX1800 (`2c4e:0124`)** USB Wi-Fi adapter working reliably on **Linux kernel 7.0+ / 7.2 / 7.3+**.

### What it fixes
- Adds USB ID `2c4e:0124` (`RTL8852A`).
- **Linux 7.x build compatibility:**
  - Updates `cfg80211_rtw_*` callbacks from `struct net_device *` to `struct wireless_dev *`.
  - Updates `cfg80211_new_sta` / `cfg80211_del_sta` to pass `padapter->rtw_wdev`.
  - Updates `cfg80211_rtw_remain_on_channel` signature for kernel `>= 7.0.0` (`int` return + `const u8 *rx_addr`).
  - Drops removed `WIPHY_FLAG_SUPPORTS_5_10_MHZ`.
  - Replaces `strncpy` calls with `strscpy` / `memcpy` and inline `_os_strncpy`.
  - Renames `hmac_sha256` → `rtw_hmac_sha256` to avoid kernel symbol conflict.
- **Connection stability:**
  - Guards `core_br_client_tx` behind `#ifdef CONFIG_BR_EXT` (`CONFIG_BR_EXT = n`).
  - Bounds-checks `band_idx` when `!hal_com->dbcc_en` or `band_idx >= disp_eng->phy_num`.
  - Adds direct `start_clnt_join` fallback if `_connect_swch_done_notify` fails, raises `MAX_JOIN_TIMEOUT` to `15000` ms and minimum `scan_ms` to `900` ms.

### Usage
```bash
cd /path/to/rtl8852au
git apply --check /path/to/rtl8852au-mercusys-ax1800-kernel7.2.patch
git apply /path/to/rtl8852au-mercusys-ax1800-kernel7.2.patch
make -j$(nproc)
sudo make install
sudo modprobe 8852au
```

### Tested on
- Arch Linux (`7.3.4-zen2-1-zen`), originally built for kernel `7.2.x`
- Mercusys MA72XH / AX1800 (`2c4e:0124`)
