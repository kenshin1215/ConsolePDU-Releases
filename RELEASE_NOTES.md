# ConsolePDU V0.0.3 Preview · Windows 10/11 x64

作者 [@kenshin1215](https://github.com/kenshin1215) · 公開測試版

**[下載 ConsolePDU.exe](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v0.0.3/ConsolePDU.exe)** · [內網操作說明](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.0.3/LOCAL-TESTING.md) · [測試單](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.0.3/TESTING.md) · [回報問題](https://github.com/kenshin1215/ConsolePDU-Releases/issues)

只需下載 EXE。請放入可寫入的新資料夾，保留舊版。電腦須已有 WebView2 Runtime。程式只會提示正式版更新，這次請手動下載。若曾使用同名的內部測試版，請核對以下 SHA-256。

    4CA5EEEAF1BEC6F9476A502C316D4A96091123D2CBF47BE549E566FD1BB967B5

## 自 v0.0.2 以來的變更

- **遠端收藏**　Telnet 或 SSH 連線成功後按星號，保存主機、Port 與帳密。斷線後收藏排在底部，點選重連後回到頂端，按 × 可移除。密碼由目前 Windows 使用者的 DPAPI 保護。Telnet 以明文傳輸，請核對登入提示後再手動送出帳密。
- **連線狀態**　Telnet 和 SSH 等待輸入時維持綠燈，卡片不再持續顯示終端輸出。綠燈代表尚未偵測到斷線，網路中斷可能延後才會發現。Serial 保留 15 秒無資料轉橘的提示。
- **關閉視窗**　按 X 或 Alt+F4 會停止待送操作與 USB 重連，釋放該視窗的 Console 連線，寫完並關閉 Log。其他視窗可繼續使用。若驅動卡住，約兩秒後退出，最後的資料可能未完整寫入。
- **PNG 截圖**　點相機只存可見終端，按住 Shift 再點可存整個程式內容區。檔案放在 Log 資料夾下的 Screenshots，停錄時也能截圖。
- **錯誤診斷**　設定頁可查看本次視窗最近八筆錯誤。遇到 Error 5 時，請記下操作名稱與發生時機，方便區分連線、錄製或其他操作。

## 測試與限制

- 已通過 36 項 Rust 測試、6 項 JavaScript 測試、本機啟動自測、雙視窗 Telnet 回送關窗測試及更新簽章驗證。尚未取得 Windows Authenticode 發行者簽章。
- 實體 COM 插拔、現場 SSH、Error 5 和 IP9258 的 HTTP 401 仍待實機驗證。PDU 請先只查詢供電並核對面板。跨版本自動更新尚待實測。
- 回報問題前請遮蔽帳密、內網位址與機台資料。請勿上傳設定檔。
