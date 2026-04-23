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

## 整合：WebSocket + REST API（Node-RED / Python / 任何工具）
這個 webapp 同時也是一個資料來源 — 瀏覽器看到的所有封包都是透過 WebSocket 推送的，任何外部工具都能訂閱。本段說明協議格式與 Node-RED 接法。

### WebSocket 端點
```
ws://<host>:<port>/ws
```
預設就是 `ws://127.0.0.1:8080/ws`。

- **方向**：server → client（單向推播，client 不需傳送任何訊息）
- **訊息格式**：每筆都是一行 JSON 字串
- **連線一建立**：server 會**補送最近 200 筆事件**（replay buffer），之後才開始即時推新事件。中途連上的 client 不會遺漏前面的封包。

### 事件 schema
所有事件都有共同欄位：
```json
{
  "kind": "...",
  "ts": "2026-04-24T07:25:11+08:00"
}
```

`kind` 可能值與對應欄位：

| kind | 用途 | 附加欄位 |
|---|---|---|
| `status` | 連線 / 斷線 / 錯誤 | `message` (string) |
| `packet` | 解碼成功的 NAFCO 封包 | `from_id`, `snr`, `rssi`, `hops_used`, `hop_start`, `payload`（見下） |
| `empty` | NAFCO channel 但 payload 為空 | `from_id`, `snr`, `rssi`, `hops_used`, `hop_start` |
| `skip` | 不是 NAFCO channel 的封包 | `channel`, `portnum`, `from_id` |
| `decode_error` | base64 / 結構錯誤 | `from_id`, `error` |
| `error` | 其他例外 | `error`, `keys` |

### `packet` 的 payload 結構
每個 `packet` 都帶一個 `payload` 物件，**依 `payload.kind` 分三種**：

#### 1. `modbus_ok` — 成功讀到 Modbus RTU 資料
```json
{
  "kind": "packet",
  "ts": "2026-04-24T07:25:11+08:00",
  "from_id": "!81b9645c",
  "snr": 6.0,
  "rssi": -43,
  "hops_used": 0,
  "hop_start": 3,
  "payload": {
    "kind": "modbus_ok",
    "pkt_id": 2758094290,
    "pkt_id_hex": "0xA466EFD2",
    "type": 1,
    "type_hex": "0x01",
    "rst_code": 1,
    "rst_str": "PWR",
    "addr": 17,
    "addr_hex": "0x11",
    "func": 3,
    "func_hex": "0x03",
    "raw_hex": "00 01 00 02 00 03 00 04 00 05 00 06 00 07 00 08 00 09 00 0A",
    "regs": [1, 2, 3, 4, 5, 6, 7, 8, 9, 10],
    "regs_hex": "0001 0002 0003 0004 0005 0006 0007 0008 0009 000A"
  }
}
```
`regs` 是 10 個 16-bit unsigned register 值，對應 Modbus response data bytes 的大端解碼結果。直接用就是。

#### 2. `rs485_error` — 上游 sender 的 RS485 沒收到回應
```json
{
  "kind": "packet",
  "payload": {
    "kind": "rs485_error",
    "pkt_id_hex": "0x52B252A0",
    "rst_str": "PWR",
    "sentinel_hex": "00 01 02 03"
  }
}
```

#### 3. `unknown` — 未定義的 type
```json
{
  "payload": {
    "kind": "unknown",
    "type_hex": "0x42",
    "data_hex": "42 00 ..."
  }
}
```

### REST endpoints
| Method | Path | 用途 |
|---|---|---|
| GET  | `/api/health` | 取目前 `connected_port`、WebSocket client 數 |
| GET  | `/api/ports` | 列出本機所有 serial port + metadata |
| POST | `/api/connect` | body `{"port": "/dev/cu.usbmodem83101"}` — 切換到該 port |
| POST | `/api/disconnect` | 斷開目前 port |

錯誤回應為 HTTP 400 + `{"detail": "..."}`。

### Node-RED 接法
最小範例：一個 `websocket in` node → `debug` node。

1. 在 Node-RED palette 找 **websocket in**（或 `node-red-node-websocket` 套件）
2. 拖一個到 canvas，設定：
   - **Type**：`Connect to`（client mode）
   - **URL**：`ws://127.0.0.1:8080/ws`
   - **Send/Receive**：`a payload`
3. 把輸出接到 `json` node（把字串 parse 成 object），再接 `debug`
4. Deploy → debug panel 會即時顯示每筆封包

#### 直接匯入的 flow（複製貼到 Node-RED 的 Menu → Import）
```json
[
  {
    "id": "nafco_ws_client",
    "type": "websocket in",
    "z": "nafco_flow",
    "name": "NAFCO WS",
    "server": "",
    "client": "nafco_ws_config",
    "x": 120,
    "y": 120,
    "wires": [["nafco_json"]]
  },
  {
    "id": "nafco_json",
    "type": "json",
    "z": "nafco_flow",
    "name": "parse",
    "property": "payload",
    "action": "obj",
    "x": 280,
    "y": 120,
    "wires": [["nafco_switch"]]
  },
  {
    "id": "nafco_switch",
    "type": "switch",
    "z": "nafco_flow",
    "name": "by kind",
    "property": "payload.kind",
    "propertyType": "msg",
    "rules": [
      { "t": "eq", "v": "packet", "vt": "str" },
      { "t": "eq", "v": "status", "vt": "str" },
      { "t": "else" }
    ],
    "checkall": "true",
    "repair": false,
    "outputs": 3,
    "x": 440,
    "y": 120,
    "wires": [
      ["nafco_debug_packet"],
      ["nafco_debug_status"],
      ["nafco_debug_other"]
    ]
  },
  {
    "id": "nafco_debug_packet",
    "type": "debug",
    "z": "nafco_flow",
    "name": "packet",
    "active": true,
    "tosidebar": true,
    "console": false,
    "tostatus": false,
    "complete": "payload",
    "x": 620,
    "y": 80,
    "wires": []
  },
  {
    "id": "nafco_debug_status",
    "type": "debug",
    "z": "nafco_flow",
    "name": "status",
    "active": true,
    "tosidebar": true,
    "complete": "payload",
    "x": 620,
    "y": 120,
    "wires": []
  },
  {
    "id": "nafco_debug_other",
    "type": "debug",
    "z": "nafco_flow",
    "name": "other",
    "active": true,
    "tosidebar": true,
    "complete": "payload",
    "x": 620,
    "y": 160,
    "wires": []
  },
  {
    "id": "nafco_ws_config",
    "type": "websocket-client",
    "path": "ws://127.0.0.1:8080/ws",
    "tls": "",
    "wholemsg": "false",
    "hb": "30",
    "subprotocol": ""
  },
  {
    "id": "nafco_flow",
    "type": "tab",
    "label": "NAFCO Receiver",
    "disabled": false,
    "info": ""
  }
]
```
匯入後打開 `websocket-client` 確認 URL，按 Deploy 即可。**只有 `msg.payload.kind === "packet"` 的分支才是真的工業資料**，其他分支是連線狀態與診斷訊息。

### Python 最小範例
```python
import asyncio, json, websockets

async def main():
    async with websockets.connect("ws://127.0.0.1:8080/ws") as ws:
        async for raw in ws:
            event = json.loads(raw)
            if event["kind"] == "packet" and event["payload"]["kind"] == "modbus_ok":
                p = event["payload"]
                print(f"{event['from_id']}  addr={p['addr_hex']}  regs={p['regs']}")

asyncio.run(main())
```

## 回報問題
這個公開 repo **不收 issue**。若發現問題請聯絡維運者。
