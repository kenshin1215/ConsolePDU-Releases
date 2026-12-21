# ConsolePDU V0.0.2 Preview · Windows 10/11 x64

作者 [@kenshin1215](https://github.com/kenshin1215) · 公開測試版

**[下載 ConsolePDU.exe](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v0.0.2/ConsolePDU.exe)** · [內網操作說明](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.0.2/LOCAL-TESTING.md) · [測試單](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.0.2/TESTING.md) · [回報問題](https://github.com/kenshin1215/ConsolePDU-Releases/issues)

只需下載 EXE。請放入可寫入的新資料夾，保留舊版。電腦須已有 WebView2 Runtime。程式只會提示正式版更新，這次請手動下載。若曾使用同名的內部測試版，請核對以下 SHA-256。此發行檔包含遠端 Console 卡片。

`858B3D3FAF97218DF3B4C2722A4F4EBC8B2DF7CC25774E7A615A4235E148C6F4`

## 本版變更

- **Telnet 與 SSH**　左側清單第一列顯示目前的協定、主機、通訊埠及提示字串。掃描 COM 時保留，點卡片可回到終端輸入。中斷時移除。
- **狀態燈**　建立連線時亮藍燈，遠端連線建立後立即亮綠燈。15 秒沒收到資料時顯示橘色「已連線，閒置」，收到下一個字元即恢復。重新連線會清除舊的 Console 錯誤提示，PDU 錯誤獨立顯示。
- **Log**　新增「錄製」開關，預設開啟並記住選擇。連線中停錄會寫完並關閉舊檔，重新勾選時另開新檔。建立紀錄檔失敗時保留已建立的 Console 連線並提示。
- **TTL 巨集**　可選取 UTF-8 或 Big5 的 .ttl，預覽、檢查語法、確認目標後執行。支援常用傳送、等待、固定次數迴圈與部分條件跳轉。遇到不支援語法會在執行前停止。中斷連線會停止巨集，已送出的指令無法撤回。
- **Aviosys IP9258**　調整 HTTP 標頭格式。供電查詢支援 Basic 及設備要求的 Digest 協商，不自動重送切電命令。驗證遭拒時暫停輪詢，可在「診斷」查看最近結果。「讀取蜂鳴器」會讀取排插本體的聲音設定。

## 測試與限制

- 本機通過 32 項 Rust 測試、6 項 JavaScript 測試、12 種視窗尺寸、10 次啟動自測及成品更新簽章驗證。EXE 未作 Windows Authenticode 簽署。
- TTL 支援部分語法，請先檢查內容。[UEFI 範例](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.0.2/examples/uefi-version.ttl) 僅適用於空白的 Shell> 提示列。執行前確認設備和當前輸入狀態。
- IP9258 的 401 與遠端初連提示仍待現場驗證。先查詢並核對面板。電源操作限獲准的空載測試設備。跨版本自動更新尚待實測。
- 關閉錄製不會清除舊檔、截圖或終端畫面。回報前請移除帳密與機台資訊。
