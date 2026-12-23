# ConsolePDU V0.0.6 Preview · Windows 10/11 x64

作者 [@kenshin1215](https://github.com/kenshin1215) · 公開測試版

**[下載 ConsolePDU.exe](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v0.0.6/ConsolePDU.exe)** · [TTL 寫檔範例](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v0.0.6/ttl-log.ttl) · [指令手冊](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.0.6/docs/TTL_COMMANDS.md) · [驗收步驟](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.0.6/TESTING.md)

## 自 v0.0.5 以來的變更

- **TTL 獨立錄製**　changedir、logopen、logwrite 和 logclose 現在會操作本機檔案。即使側欄停錄，logopen 仍會記錄之後的機台回顯及 logwrite。腳本結束、停止、斷線或關窗時關閉檔案。開關檔提示完整路徑，點側欄「TTL」可查看紀錄並開啟所在資料夾。
- **日間配色**　外框與側欄採淺色，預設終端採深藍灰與淺字。調色盤的「紙白」同步更新前景、背景、游標、選取色與 ANSI 16 色。舊版自訂配色會保留，若對比不足則自動調整顯示字色。
- **更新機制**　補充正式版更新說明。此版仍需手動下載，不會由舊版自動推送。

預設為 Windows 文件下的 ConsolePDU\Logs，與側欄自訂錄製位置分開。changedir 接受本機磁碟絕對路徑或相對於預設目錄的子目錄，缺少的目錄在 logopen 時建立。每次執行會重設目錄。若 logopen 使用絕對路徑，則以該路徑為準。側欄錄製可同時開啟。TTL 開檔期間，logwrite 只寫入該檔案。側欄「TTL」保留本視窗最近 20 筆開關檔紀錄。 同名檔預設加流水號避免覆蓋。若需附加請用 logopen 'run.log' 0 1。側欄停錄不會阻止腳本自行錄製。

## 測試與限制

- 47 項 Rust、20 項 JavaScript、12 種 Chrome 尺寸及兩個視窗的本機 Telnet 回送測試通過。已驗證側欄與 TTL 檔案的末行，以及更新簽章。
- 仍需現場驗證 UEFI 畫面、實體 COM、SSH、PDU 與跨版本正式更新。需 WebView2 Runtime，尚未取得 Windows Authenticode 發行者簽章。

EXE SHA-256

    C2A59692721CF661BD8AD7B6865DFB2ABF8CC6D2AAFEBAD4120ED48BA2A0509C
