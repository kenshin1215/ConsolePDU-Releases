# ConsolePDU V1.1 · Windows 10/11 x64 正式版

作者 [@kenshin1215](https://github.com/kenshin1215) · 正式發行版（內部版號 `1.1.0`）

**[下載 ConsolePDU.exe](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v1.1.0/ConsolePDU.exe)** · [TTL 寫檔範例](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.1.0/examples/ttl-log.ttl) · [指令手冊](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.1.0/docs/TTL_COMMANDS.md) · [驗收步驟](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.1.0/TESTING.md)

> **舊版使用者可直接升級**：開啟 V1.0（或更早版本）後，透過啟動自動更新或設定內的「檢查更新」即可驗證簽章並一鍵升級至 **V1.1**。

## 自 V1.0 以來的變更

- **柔和護眼淺色模式**　去死白改為暖霧灰面板（`#f4f6f9`／`#e8ecf1`）＋微暖米白終端（`#f4f5f2`），降低「巨集鎖定／停止／送出」飽和度與邊框對比，長時間看開機 Log 更舒適；舊版已存的紙白設定會自動套用新柔色。
- **巨集期間 PDU 燈號即時更新**　修正執行 `pdu_cycle` 復電後側欄仍停在 `OFF` 的顯示問題；巨集運行期間保留唯讀 5 秒輪詢（與巨集指令互斥），設備復電後 Port 燈號自動跳回綠燈 `ON`，同時維持整個 PDU 面板鎖定不誤觸。
- **版面精簡**　側欄三區標題統一為 **`Console`**／**`PDU`**／**`Log`**；底部快捷列移除 `F4`、`Ctrl+C`、`Enter`、`Ctrl 一次`，保留最常用的 **`DEL`、`ESC`、`F2`、`F10`**、完整鍵盤面板與 **`Ctrl 直送`**。

## 驗證

- 24 項 JS 單元測試、12 種視窗尺寸版面測試、`--self-test` 啟動自測與獨立成品簽章驗證（`signed_artifact`）全數通過。

EXE SHA-256

    D1EEBFBAB55AC07CEED87AD5B6F4FFC3D6761BF8D8DDF69FF81675D62F4B24DE
