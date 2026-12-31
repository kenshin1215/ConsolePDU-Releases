# ConsolePDU V1.3 · 側欄與工具列全面極簡化 · Windows x64 正式版

作者 [@kenshin1215](https://github.com/kenshin1215) · 正式發行版（內部版號 `1.3.0`）

**[下載 ConsolePDU.exe](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v1.3.0/ConsolePDU.exe)** · [TTL 寫檔範例](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.3.0/examples/ttl-log.ttl) · [指令手冊](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.3.0/docs/TTL_COMMANDS.md) · [驗收步驟](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.3.0/TESTING.md)

> **舊版使用者可直接升級**：開啟 V1.2 後，於設定點擊「檢查更新」（若連線中可直接按「**中斷並更新**」確認後自動升級）即可驗證簽章並一鍵更新至 **V1.3**。

## 自 V1.2 以來的變更

- **Console 卡片極簡化**　移除「連線」按鈕多餘插頭圖示並修正 Telnet 帳密列對齊；「掃描 COM」縮成小 `↻` 鈕且僅在 Serial 模式顯示；Telnet 選填帳密預設收合（點 `🔑` 展開，SSH 維持直接顯示）；「顯示 PDU 面板」（預設開啟）與「掃描 COM 時送 Enter 探測」收進終端設定。
- **PDU 卡片重整**　「`已選 Port` ＋ 小巧 `✎ 命名`」整合於同一排；電源操作列精簡為等寬 **`AC Cycle`**／**`Power ON`**／**`Power OFF`**；手動 AC Cycle 斷電等待秒數與蜂鳴器設定統一收進 PDU「進階」視窗，並統一「鎖定／進階」按鈕視覺風格。
- **Log 卡片精簡**　將較少變動的「Log 輸出資料夾路徑與瀏覽」收進終端設定，主畫面聚焦於錄製狀態、檔名前綴、時間戳與「新開 Log／開啟資料夾」。
- **頂部工具列與狀態列升級**　頂部狀態改為柔和狀態色膠囊（已連線亮淡綠底＋發光綠點 `● Telnet`／`● PDU`，未連線為淡灰空心圓）；原「測試連線狀態」改為純圖示按鈕（懸停提示「偵測裝置」）；底部「巨集 TTL」改為精簡「**▶ 腳本**」按鈕。

## 驗證

- 24 項 JS 單元測試、12 種視窗尺寸版面測試、`--self-test` 啟動自測與獨立成品簽章驗證（`signed_artifact`）全數通過。

EXE SHA-256

    BEF1C96293FF0FDCBC5E9E972F5F0EA93AA2B77080BE17C9A2D7A182E0491182
