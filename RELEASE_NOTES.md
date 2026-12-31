# ConsolePDU V1.0 · Windows 10/11 x64 正式版

作者 [@kenshin1215](https://github.com/kenshin1215) · 正式發行版（內部版號 `1.0.0`）

**[下載 ConsolePDU.exe](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v1.0.0/ConsolePDU.exe)** · [TTL 寫檔範例](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.0.0/examples/ttl-log.ttl) · [指令手冊](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.0.0/docs/TTL_COMMANDS.md) · [驗收步驟](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v1.0.0/TESTING.md)

> **舊版使用者升級方式**：本版為正式發行版，所有舊版（V0.0.x ～ V0.9）開啟後皆可透過設定內的「檢查更新」（或自動更新）直接驗證簽章並升級至 **V1.0**。

---

## V1.0 主要功能與改進

### 1. 內建硬體巨集與三層 PDU 防誤觸鎖定
- **專屬硬體指令**：無需外部腳本即可在巨集內直接呼叫 `pdu_on`、`pdu_off`、`pdu_cycle`、`pdu_status`、`key`（支援 `F1–F12`、`DEL`、`ESC`、`Ctrl+P` 等）、`waitln`（整行比對並將該行存入 `inputstr`）與 `screenshot`（截取終端畫面）。
- **三層 PDU 保護鎖**：
  - 含 `pdu_*` 指令的巨集啟動前強制確認並拍下不可變目標快照（型號／IP／Port／埠數／Module）。
  - 巨集執行期間自動鎖定側欄整個 PDU 面板並暫停背景輪詢，防止中途誤改 IP 或插座導致切錯機台。
  - PDU 面板標題列新增手動 **「鎖定」** 按鈕（設定自動記憶），平時亦可鎖定目標機台。
- **語法修正與快速範本**：修正 `not` 邏輯運算、跨封包 ANSI 顏色碼剝離與 `wait` 逾時流程，補上 `elseif`、`==`、`&&`、`||`、`!`，編輯器內建 **AC Power Cycle**、**Warm Reboot**、**BIOS／Shell 讀值** 三組一鍵範本。

### 2. 終端機操作、複製與回捲全面升級
- **複製體驗強化**：支援 `Ctrl+C`（有選取時）、`Ctrl+Shift+C`、`Ctrl+Insert`（相容中文輸入法及 `Ctrl 直送` 模式）、**選取文字後按右鍵複製／無選取按右鍵貼上**，以及工具列獨立 **複製** 按鈕與複製字數提示。
- **回捲與捲軸修正**：隱藏 xterm v6 假原生捲軸，改為恆亮置頂可拖曳捲軸；開啟 `scrollOnEraseInDisplay`，保留 BIOS／開機清畫面控制碼（`ESC[2J]`）前的歷史輸出。
- **預設 Log 位置**：預設改存至 **`ConsolePDU.exe` 同目錄下的 `Logs`**（截圖位於 `Logs\Screenshots`），仍可隨時透過側欄自訂路徑；若 EXE 位於唯讀目錄則自動退回「文件\ConsolePDU\Logs」。

### 3. 全新視覺設計與自動更新
- **專屬眨眼電源圖示與統一風格**：採用拉絲鈦金屬＋燻黑玻璃「冰川青藍 `>` 眨眼＋開機翡翠綠 `⏻`」圖示，統整深／淺模式色板、圓角陰影與焦點樣式；暫時隱藏尚未實機驗證的 RDP 按鈕。
- **可選式自動更新**：設定提供三段更新模式（自動檢查並詢問／自動下載並安裝／關閉）與「接收預覽版」開關，所有更新皆經 minisign 公鑰驗章與 `--self-test` 通過才替換，並支援一鍵重啟與自動清理舊 `.bak` 檔。

---

## 驗證與環境需求

- 已通過 Rust 單元測試、獨立成品簽章驗證（`signed_artifact`）、24 項 JS 單元測試、12 種視窗尺寸版面測試與 `--self-test` 啟動自測。
- 需要 Windows 10/11 x64 與 Microsoft Edge WebView2 Runtime。單一免安裝 EXE，未使用 Windows Authenticode 簽署。

EXE SHA-256

    4ACBEDD1433E479D520B7BA9F2C6C09179ED0C004ABAC07C97DB1ECC4CCB1A5E
