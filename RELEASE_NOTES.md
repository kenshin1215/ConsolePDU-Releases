# ConsolePDU V1.4 · 動態雙狀態品牌圖示、三分頁設定與 QA 操作精修 · Windows x64 正式版

作者 [@kenshin1215](https://github.com/kenshin1215) · 正式發行版（內部版號 `1.4.0`）

**[下載 ConsolePDU.exe](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v1.4.0/ConsolePDU.exe)** · [TTL 寫檔範例](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.4.0/examples/ttl-log.ttl) · [指令手冊](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.4.0/docs/TTL_COMMANDS.md) · [驗收步驟](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.4.0/TESTING.md)

> **舊版使用者可直接升級**：開啟 V1.2／V1.3 後，於設定點擊「檢查更新」（若連線中可直接按「**中斷並更新**」確認後自動升級）即可驗證簽章並一鍵更新至 **V1.4**。

## 自 V1.3 以來的變更

- **動態品牌狀態圖示**　左上角 38px 品牌圖示升級為即時動態雙眼狀態燈：左眼 `>_` 反映 Console 狀態、右眼 `⏻` 反映 PDU 狀態（關閉 PDU 時右眼淡化），旁配極簡無框單行狀態字，懸停顯示完整兩行細節。
- **三分頁卡片化「設定」視窗**　將原本冗長的設定重整為「一般」「終端機」「更新與診斷」三分頁，並支援鍵盤左右方向鍵切換與 `height: fit-content` 緊湊排版。
- **QA 操作防呆升級**　多孔 PDU 捲動時，電源鍵正上方固定顯示 `已選 Port N（機台名）· ON/OFF` 且點擊即可自動捲回該孔；「自訂行列」未按套用直接按 `Esc` 會還原開啟前尺寸。
- **視覺層次、圖示語意與高對比優化**　淺色模式 `AC Cycle`／`Power ON`／`Power OFF` 文字加深加粗至 WCAG 6:1 以上；`Console` 卡片改為自然高度並常駐右上角 `↻`（連線 Telnet 時也能背景重掃 COM）；次要按鈕（`鎖定`/`進階`/`✎ 命名`）改為無框輕量樣式；全域偵測換為 `ScanSearch`、設定換為齒輪 `Settings`、腳本鈕換為程式文件 `FileCode`、Telnet 帳密送出改為 `✈` 修正雙鑰匙問題。

## 驗證

- 24 項 JS 單元測試、12 種視窗尺寸版面測試、`--self-test` 啟動自測與獨立成品簽章驗證（`signed_artifact`）全數通過。

EXE SHA-256

    1C3923BB3DF28233DE54B7BB7F5740D1D3BF96B5882E888732D842D81F8987EC
