# ConsolePDU V0.7 · Windows 10/11 x64

作者 [@kenshin1215](https://github.com/kenshin1215) · 公開測試版（內部版號 `0.7.0`）

**[下載 ConsolePDU.exe](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v0.7.0/ConsolePDU.exe)** · [TTL 寫檔範例](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.7.0/examples/ttl-log.ttl) · [指令手冊](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.7.0/docs/TTL_COMMANDS.md) · [驗收步驟](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.7.0/TESTING.md)

## 自 V0.0.6 以來的變更

- **終端機回捲與捲軸修正**　隱藏 xterm v6 假原生捲軸，讓真正的捲軸恆亮置頂並可直接拖曳；開啟 `scrollOnEraseInDisplay`，BIOS／開機過程送出清畫面控制碼（`ESC[2J]`）前的輸出會保留在回捲緩衝區，並補齊日／夜模式的清晰滑塊配色。
- **全新專屬圖示**　重新設計深海軍藍 `>_`＋電源符號圖示，補齊多解析度 PNG 與 ICO 並在啟動時掛載視窗圖示，修正執行後工作列顯示預設白框的問題。
- **自動更新選項**　設定新增三段式「更新模式」（自動檢查並詢問／自動下載並安裝／關閉）與「接收預覽版（Preview）」開關；更新安裝完成後可一鍵重新啟動，程式啟動時自動清理舊版 `.bak` 備份。

## 測試與限制

- 48 項 Rust 測試、獨立成品簽章驗證（`signed_artifact`）、JS 單元測試、12 種視窗尺寸版面測試與 `--self-test` 啟動自測全數通過。
- 需 Windows WebView2 Runtime，尚未取得 Windows Authenticode 發行者簽章。建議將更新模式設為「自動下載並安裝」並勾選「接收預覽版」，待下一測試版發布時實測端對端自動升級流程。

EXE SHA-256

    20A4E99A5564427B34E031A5CDEF76EC90070FCA575DEAB773F79CF165914819
