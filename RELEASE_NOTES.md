# ConsolePDU V0.0.4 Preview · Windows 10/11 x64

作者 [@kenshin1215](https://github.com/kenshin1215) · 公開測試版

**[下載 ConsolePDU.exe](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v0.0.4/ConsolePDU.exe)** · [內網操作說明](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.0.4/LOCAL-TESTING.md) · [測試單](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.0.4/TESTING.md) · [回報問題](https://github.com/kenshin1215/ConsolePDU-Releases/issues)

只需下載 EXE。請放入可寫入的新資料夾，保留舊版。電腦須已有 WebView2 Runtime。程式只會提示正式版更新，這次請手動下載。若曾使用同名的內部測試版，請核對以下 SHA-256。

    DD235A5BE4A474E0669393F91421179C75D699438B7388150C65ABECEC3819F3

## 自 v0.0.3 以來的變更

- **TTL 編輯器**　直接修改腳本、即時檢查語法、跳到錯誤行。星號標示未儲存的變更。可用 Ctrl+S 儲存或 Ctrl+Shift+S 另存，執行時採用最新編輯內容。
- **壓力測試流程**　新增 do / loop、while / endwhile、多行 if / else / endif、call / return、整數運算、時間與字串處理。支援單個等號比較、行尾註解和 #13、#10。
- **本機外部程式**　exec 可指定命令、show 或 hide、等待旗標與工作目錄。等待後可用 result 檢查退出碼。可選擇將 stdout 和 stderr 寫入 Log。
- **畫面與紀錄**　支援 dispstr、logwrite、settitle。對 changedir、logopen 等六種相容指令，執行前會列出並略過。Log 由側欄設定控制。

**請先確認整份腳本和外部程式。** exec 會在本機 Windows 執行，可能直接切換 PDU 電源。每次執行含 exec 的腳本會額外詢問一次，迴圈內不再重複詢問。只有呼叫 Python 的腳本需要自備 Python 環境。

[下載不切電 TTL 範例](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v0.0.4/ttl-dry-run.ttl) · 預期兩次 PASS exit=7，範例刻意回傳 7 測試錯誤分支，不會送出遠端指令。

## 測試與限制

- 通過 42 項 Rust 測試、13 項 JavaScript 測試、Chrome 12 種版面尺寸、EXE 啟動自測及更新簽章驗證。已在本機實跑 Python、BAT 和 cmd，未操作實體 PDU。
- 僅支援 TTL 子集，請參閱內網操作說明。現場壓測腳本、實體 COM 插拔、SSH、Error 5 和 IP9258 HTTP 401 仍待驗收。請勿上傳含帳密的腳本或 Log。
- 尚未取得 Windows Authenticode 發行者簽章。跨版本自動更新尚待實測。
