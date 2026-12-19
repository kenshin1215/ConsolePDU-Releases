# ConsolePDU V0.0 Preview · Windows 10/11 x64

作者 [@kenshin1215](https://github.com/kenshin1215) · 首次公開測試，尚未通過實機驗收。請只在授權測試環境使用。

下載 Assets 的 **ConsolePDU.exe** 到可寫入的新資料夾。已有 WebView2 Runtime 即可免安裝啟動。可用 SHA256SUMS.txt 核對檔案。exe.sig 供程式更新驗證，EXE 未作 Windows Authenticode 簽署。GitHub 自動產生的 Source code 壓縮檔只有公開文件。

[測試步驟與預期結果](https://github.com/kenshin1215/ConsolePDU-Releases/blob/v0.0.0/TESTING.md) · [回報問題](https://github.com/kenshin1215/ConsolePDU-Releases/issues)

- 支援 Serial、Telnet、SSH PTY，多開視窗、COM 探測及重連、自動 Log、截圖、日夜配色、EFI 快捷鍵與固定行列。
- 可隱藏 PDU 面板。內建 Aviosys IP9258、NETIO JSON、Digital Loggers REST、APC rPDU2 驅動。先唯讀核對，切電僅限專用空載排插。
- 修正中斷時舊連線事件干擾、SSH 密碼回覆範圍、APC 表尾判斷和 WebView2 快取復原。加入自測異常診斷。
- 預設啟動時檢查正式版更新，可關閉。需使用者確認才下載安裝。測試版由此頁手動下載。

本機已通過 29 項 Rust 測試、獨立成品簽章驗證、EFI 按鍵測試、12 種視窗尺寸及 20 次 EXE 啟動自測。先前內部版本曾發生一次結束碼 101，本次未重現，根因仍未確認。

尚待另一台乾淨電腦、USB 重插、Linux 和 BIOS SSH、實體 PDU 與跨版本更新驗證。測試中請勿連接生產負載。
