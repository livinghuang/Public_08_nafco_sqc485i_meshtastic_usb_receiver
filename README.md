# NAFCO Meshtastic USB Receiver — Public Binaries

這個 repo 只負責 **binary 發佈**。原始碼在 private repo，工作人員／客戶直接從本 repo 的 [Releases](https://github.com/livinghuang/Public_08_nafco_sqc485i_meshtastic_usb_receiver/releases) 下載對應平台的單一執行檔即可使用。

## 這是什麼
NAFCO Demo 所用的 Meshtastic 邊緣接收工具 — 從 SQC485I Edge Device 的 USB serial 介面讀取 Meshtastic mesh 網路上的 RS485 / Modbus RTU 封包，並在瀏覽器即時顯示每個 node 的狀態。

完整資料流：
```
[RS485 裝置] → [SQC485I Sender]
               → LoRa (Meshtastic)
               → [SQC485I Repeater(s)]
               → LoRa (Meshtastic)
               → [SQC485I Edge Device]
               → USB (本工具)
               → [瀏覽器 UI]
```

## 下載與使用
到 [Releases 頁](https://github.com/livinghuang/Public_08_nafco_sqc485i_meshtastic_usb_receiver/releases) 下載符合你作業系統的檔案：

| Platform | Binary |
|---|---|
| macOS (Apple Silicon) | `nafco-receiver-macos-arm64` |
| Linux (x86_64) | `nafco-receiver-linux-x86_64` |
| Windows (x86_64) | `nafco-receiver-windows-x86_64.exe` |

### macOS / Linux
```bash
chmod +x nafco-receiver-macos-arm64
./nafco-receiver-macos-arm64 --open
```

### Windows
直接雙擊 `nafco-receiver-windows-x86_64.exe`，或在 PowerShell：
```powershell
.\nafco-receiver-windows-x86_64.exe --open
```

啟動後瀏覽器會自動打開 http://127.0.0.1:8080/ ，在頁面頂端下拉選單選擇 SQC485I（有 **★** 的是推薦），按 **Connect**，開始接收資料。

### macOS 首次執行可能被 Gatekeeper 擋
binary 未簽名。若出現「無法打開」提示：
```bash
xattr -d com.apple.quarantine nafco-receiver-macos-arm64
./nafco-receiver-macos-arm64 --open
```
或在「系統設定 → 隱私權與安全性」點「仍要打開」。

## CLI 參數
```
--port PATH        預先指定 serial port（也可留空從 UI 選）
--http-port N      HTTP port（預設 8080）
--channel N        Meshtastic channel slot（預設 1 = nafco）
--open             啟動後自動開瀏覽器
```

## 回報問題
這個公開 repo **不收 issue**。若發現問題請聯絡維運者。
