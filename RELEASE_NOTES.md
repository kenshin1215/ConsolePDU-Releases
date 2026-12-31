# ConsolePDU V1.2 · 圓角卡片介面、PDU 插座命名與中斷並更新 · Windows x64 正式版

作者 [@kenshin1215](https://github.com/kenshin1215) · 正式發行版（內部版號 `1.2.0`）

**[下載 ConsolePDU.exe](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v1.2.0/ConsolePDU.exe)** · [TTL 寫檔範例](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.2.0/examples/ttl-log.ttl) · [指令手冊](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.2.0/docs/TTL_COMMANDS.md) · [驗收步驟](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.2.0/TESTING.md)

> **舊版使用者可直接升級**：開啟 V1.1（或更早版本）後，中斷連線並在設定點擊「檢查更新」（或重新開啟程式自動更新）即可驗證簽章並一鍵升級至 **V1.2**。

## 自 V1.1 以來的變更

- **圓角卡片化與雙模式柔化配色**　左側 `Console`／`PDU`／`Log` 改為三張獨立浮起圓角卡片，終端機加上 12px 圓角內嵌框；淺色升級為「霧藍晨光（Nordic Mist）」、深色升級為「柔霧炭灰（Soft Nord Dim）」，並自動遷移舊版純黑終端設定。
- **標題圖示一體化**　側欄三區標題圖示統一為圓角方框家族（Console `[>_]`、PDU `[⏻]`、Log `[≡]`），與左上角品牌圖示風格一致。
- **PDU 插座自訂機台名稱**　新增「命名插座」按鈕（亦可在任一 Port 格子按右鍵命名），依 PDU IP 自動記憶；Port 格子、已選狀態列以及斷電／AC 重開確認視窗皆會直接顯示機台名稱，避免切錯電源。
- **PDU 面板精簡**　將較少使用的「讀取蜂鳴器／靜音」移入 PDU 標題旁的「進階」視窗（與本機診斷整合），並將標籤簡化為固定「靜音」核取方塊。
- **底部複製鍵與精簡快捷列**　移除底部 `DEL`、`ESC`、`F2`、`F10`（仍可由鍵盤圖示開啟完整按鍵表），將帶文字的「複製」鍵移至 `Ctrl 直送` 旁，反白選取文字時自動亮起提示且點擊不遺失選取。
- **巨集進度即時顯示**　巨集執行中按鈕改顯示 `停止 · L行號 · 秒數s`，一眼掌握執行位置與耗時。
- **連線中「中斷並更新」**　連線中偵測到新版本時，設定視窗顯示 `可更新至 vX.Y（目前連線中）` 並提供「中斷並更新」按鈕，先經使用者二次確認後才停止巨集、中斷連線並自動更新。

## 驗證

- 24 項 JS 單元測試、12 種視窗尺寸版面測試、`--self-test` 啟動自測與獨立成品簽章驗證（`signed_artifact`）全數通過。

EXE SHA-256

    F4C239754EADFA7383ABEEA3401CCB50D6151CD3AF9B7F8A08FDC24EB8A9C8DC
