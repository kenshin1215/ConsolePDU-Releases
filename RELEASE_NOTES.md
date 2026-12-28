# ConsolePDU V0.8 · Windows 10/11 x64

作者 [@kenshin1215](https://github.com/kenshin1215) · 公開測試版（內部版號 `0.8.0`）

**[下載 ConsolePDU.exe](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v0.8.0/ConsolePDU.exe)** · [TTL 寫檔範例](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.8.0/examples/ttl-log.ttl) · [指令手冊](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.8.0/docs/TTL_COMMANDS.md) · [驗收步驟](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.8.0/TESTING.md)

## 自 V0.7 以來的變更

- **左上角品牌圖示**　將專屬深海軍藍 `>_`＋電源符號圖示融入主畫面左上角標題列，取代原本純文字 `›_`，與工作列圖示風格一致。
- **自動更新端對端驗證版**　供已安裝 **V0.7** 的使用者實測完整自動更新流程（從 GitHub Releases 下載 → minisign 驗章 → `--self-test` → 替換 EXE → 一鍵重啟）。

## 測試方式（從 V0.7 實測自動更新）

1. 開啟 **V0.7** 的 `ConsolePDU.exe`，點右上角設定圖示。
2. 勾選 **「接收預覽版（Preview）」**，並將更新模式設為 **「自動下載並安裝」**（或直接按 **「檢查更新」**）。
3. 重新開啟（或點檢查更新）後，應會自動偵測到 **`v0.8`**、完成下載驗章與替換，並詢問是否立即重啟。
4. 重啟後確認視窗標題變為 **`ConsolePDU V0.8`** 且左上角出現新品牌圖示，即代表自動更新全流程驗證通過。

EXE SHA-256

    928728033C53AFB576BD7D5D321C18BA3E1325AE77D5666375E5354378CF4524
