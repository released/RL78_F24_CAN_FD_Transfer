# RL78／F24 MCU CAN FD Device Transfer

[繁體中文](README.zh-TW.md) | [English](README.md)

4 MHz F24 target board 的 standalone、非破壞性 Custom Transfer 韌體。此工程自帶 board／clock／FD driver、SC output 與建置工具。相鄰 `RL78_F24_Boot_loader_CAN_FD` 為配對 Boot，Transfer 建置不重建 Boot 或 App。

## 硬體與協定

| 設定 | 值 |
| --- | --- |
| MCU | R7F124FPJ5xFB |
| Clock | X1 4 MHz、PLL 80 MHz、CPU／CAN 40 MHz |
| CAN | P10 TX、P11 RX、P12 STB LOW，500K nominal／2M data、BRS |
| Request／response | Standard 0x710／0x711，exact filter 0x7FF |
| 診斷 UART | P15 TX／P16 RX，115200 |
| 基本 commands | FD＋BRS 8-byte DEVICE_INFO／PING／ECHO／PATTERN／GET_STATS／CLEAR_STATS |
| FD64 測試 | Command 0x07、wire DLC 15、payload 64 bytes |
| Identity | Target 0xF24B、part prefix R7F124FP、capabilities 0x007F |

- FD64 格式為 request 0xA5／response 0x5A、major 1、非零 sequence、command 0x07、59 echo data bytes。Byte 63 儲存 bytes 0..62 的 CRC8-ATM。
- Capability bit6 宣告此 extension。相同 request 重播完整 response，sequence 內容衝突、無效格式與錯誤 CRC 則計數並丟棄。
- 不提供 Flash programming commands。

## Tool 操作

使用已驗證且具 CAN FD 能力的 host。F24 Host App 1.7.0 已支援 generic FD transmission，此測試不需要額外更新 Host App。

1. 燒錄 standalone HEX，確認 UART 顯示 CAN init OK。
2. Tool CAN tab 選 Custom Transfer、CAN FD、nominal 500K、data 2M 與 Metadata／default filter。
3. Discover Test Target，確認 live identity 與 capabilities。
4. Transfer Test 檢查基本 commands、三種 64-byte ECHO patterns 與 12 項 statistics。
5. 變更 interface settings 前先 Disconnect。

- 不使用 update BIN。快取的 OFFLINE image 不代表 live target identity。Custom Transfer 不回報 Boot／App metadata。
- Classical CAN 必須搭配獨立的 Classical Device firmware。

- Vendor RXMB interrupt（INTRCANGRVC、physical vector0x4C）確認 RMND 後呼叫 `my_can_glb_rxmb_callback()`。Callback 使用工程內未修改的 `R_CAN_ReadRXMBInHandler()`，將完整 frame 複製至 8-entry RAM queue。
- 單一 64-byte RXMB0 僅接收 standard0x710／mask0x7FF，receive FIFOs 關閉。
- ISR 不解析 protocol、不輸出 UART，也不等待 TX。Main-loop `Device_CanRead()` 只消費 RAM queue，沒有 polling fallback。TX completion 仍使用 polling。Clock、rates、IDs 與 wire protocol 不變，startup 以 `CAN RX backend: RXMB0 interrupt -> RAM queue=8 -> main; payload=64 TX=polling` 識別此路徑。
- Producer 完成複製後才發布 head，consumer 完成複製後才釋放 tail。九個 storage slots 提供八個可用 queue entries。
- Queue 滿時丟棄新 frame 並增加 drops，保留既有 frames 順序。InHandler 偵測到 overwrite 時丟棄該次讀取並增加 overwritten。
- 硬體 RXMB0 仍只有單一 message slot，與 RAM queue 不同。此 profile 僅適用 standalone Transfer，FD Boot／App 保留自己的 backend。
- 同一 session 重複 Transfer Test，每次檢查全部 12 statistics。累積 RX 超過 16／32／64 frames 時，不重新初始化 RXMB0。

## Trace 與驗證

- Startup 列印 `FD 500K/2M BRS payload=8/64` 與實際初始化診斷。Trace 區分 wire DLC 15 與 64 payload bytes，列印完整 data 及 CRC status。
- 量測 throughput 時將 `CAN_TRANSFER_UART_TRACE_ENABLE` 設為 `0U`，error polling／counters 仍保留。`CAN_TRANSFER_RUNTIME_DIAGNOSTICS_ENABLE` 預設使用相同值。
- STATE／IRQ／REGS snapshots 在初始化、每收到 16 frames 及 TX timeout／abort 時產生。Idle 每秒最多一組，每次收到新 frame 前最多三組，一般 idle 也會輸出。
- Snapshot 僅短暫 mask／restore RXMB IRQ，以一致地讀取 16-bit software counters，不確認 flags、不 dequeue frames，也不 reset CAN。
- IRQ entries、queued／dequeued、drops、API errors、depth／peak、RMIEC／CPU mask／pending 可區分 interrupt capture 與 main-loop processing。所有 16-bit counters 採 saturation。
- before／after 包圍 ISR 確認 RMND 後的 InHandler，因此 before=0 屬正常。一般 request／reply 應維持 drops／overwritten／api_errors=0，並回到 depth=0、queued=dequeued。
- 重新上電後先連接診斷 UART，擷取 INIT／CAN init／STB，再判讀後續 request。CAN 初始化失敗時 heartbeat LED 仍可能切換。
- 詳見 [FD runtime 診斷欄位](https://released.github.io/slide_simple_renesas_isp_tool/#can-fd-transfer-diagnostics)。Formatting 與 protocol processing 在 main loop 執行，不在 ISR。硬體 flags 可能合併，UART error summary 最多每 250 ms 一次，counter 是 software observations，不是精確的實體錯誤次數。

選用的開發者 native tests 使用既有 MSVC tools，從 Tool checkout 執行：

```powershell
.\scripts\test_fd_transfer.ps1 -DeviceProject <FD Transfer checkout>
```

- 此測試以 strict C90 編譯實際 Device C protocol，並以 trace off／on 執行 production PC client。
- Register tests 也編譯由此 driver 擷取的 vendor RXMB ISR、InHandler、DLC table 與 RX types。
- 512 次 modeled receptions 檢查 8／64-byte input、queue wrap／full／order、masked IRQ 無 polling fallback、overwrite／API errors、buffer guards、counter saturation、stop／reinit、RAM-window restore 及不寫 FIFO pointer。
- 這些是 software models，不是實體 FD bus、power、Flash、IRQ 或 analyzer 證據。
- 此 RXMB interrupt 映像的一般 request／reply 也已由保存的 Tool／UART logs 實板驗證，但不代表 queue-full、sustained-burst、Flash-update 或 power-fault acceptance。
- 詳見 [FD Custom Transfer 操作](https://released.github.io/slide_simple_renesas_isp_tool/#can-fd-custom-transfer)與[診斷欄位](https://released.github.io/slide_simple_renesas_isp_tool/#transfer-diagnostics)。

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。資料夾名稱須與 `.mtpj` 檔名相符，必要時移除 ZIP 下載附加的尾碼。可在 CS+ 執行 Rebuild，或使用以下本地 PowerShell 入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/can` | 此專案使用的 CAN service、controller driver 與 adapter |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## UART0 本機 reset

- 診斷 UART0 使用 115200、8-N-1。Terminal TX 接 Device UART0 RX，兩端共地。
- 傳送 `z` 或 `Z`，由前景迴圈要求一般 MCU reset。
- App 重啟沿用既有 Boot／App 驗證流程。Tool Enter Boot 仍為獨立的更新模式操作。

## 角色與啟動流程

- 角色：Transfer。
- [F24／CAN FD Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-f24-can-fd)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
