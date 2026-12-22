# ConsolePDU V0.0.5 Preview · Windows 10/11 x64

作者 [@kenshin1215](https://github.com/kenshin1215) · 公開測試版

**[下載 ConsolePDU.exe](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v0.0.5/ConsolePDU.exe)** · [TTL 指令手冊](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.0.5/docs/TTL_COMMANDS.md) · [下載互動預演](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v0.0.5/interactive.ttl) · [驗收步驟](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.0.5/TESTING.md) · [回報問題](https://github.com/kenshin1215/ConsolePDU-Releases/issues)

只需下載 EXE，電腦須已有 WebView2 Runtime。請保留舊版並將本版存入可寫入的新資料夾。測試版需手動下載。EXE 的 SHA-256 如下。

    9E86CC8D7043636A2FEBCC9E164FA60588BF8BD8E3105D88F581821A4F67372B

## 自 v0.0.4 以來的變更

- **TTL 互動彈窗**　inputbox 可用 Enter 送出，yesnobox 回傳是或否，listbox 搭配 strdim 字串陣列選取項目。取消會回傳空字串、0 或 −1。按「停止腳本」則中止執行。
- **圈數檢查**　str2int 接受帶正負號的十進位整數。空白、小數、科學記號及超出安全範圍的輸入都回傳失敗。使用圈數前仍須檢查上下限。
- **PDU 顯示**　保留 5 秒輪詢。背景查詢不反覆停用按鈕，插座卡片只更新變動值。查詢失敗保留上次讀值並標示失效，鎖定內建切電操作直到回讀成功。HTTP 401 仍會暫停輪詢。查詢未完成時若按操作鍵會提示稍後再試，不會排隊切電。
- **文件**　新增 TTL 指令手冊、三個完整範例及互動驗收步驟。

## 第一次測試

開啟測試用 Console，載入 interactive.ttl，輸入 2，選「快速」並按「是」。預期看到兩輪進度。範例不對設備送指令，也不呼叫外部程式。預設 Log 路徑為 Windows「文件」下的 ConsolePDU\Logs。已修改位置時請按側欄「開啟資料夾」查看實際目錄。截圖存於該目錄下的 Screenshots。

## 驗證與限制

- 45 項 Rust 測試、17 項 JavaScript 測試、Chrome 12 種尺寸、WebView2 彈窗自測及發行檔更新簽章驗證通過。PDU 採模擬回覆，仍需實機驗收。
- 僅支援手冊列出的 TTL 子集。exec 可在本機執行外部程式，可能直接切電，不受內建 PDU 鎖定限制。先核對整份腳本及目標。
- 現場 Error 5、IP9258 HTTP 401、實體 COM、SSH 和跨版本自動更新仍需驗證。EXE 未取得 Windows Authenticode 發行者簽章。
