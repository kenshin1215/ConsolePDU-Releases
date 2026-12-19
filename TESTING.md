# ConsolePDU V0.0 ｜ Muse 測試單

請在 Windows 10 或 11 x64 測試機操作。首次驗證請使用沒有連接生產設備的電腦。啟動時程式會開啟可用 COM 被動監聽，部分轉接器可能改變控制線。若先前有設定 PDU，啟動時可能讀取狀態。

## 第一輪　不接硬體

1. 從 [v0.0.0](https://github.com/kenshin1215/ConsolePDU-Releases/releases/tag/v0.0.0) 的 Assets 下載 **ConsolePDU.exe** 到可寫入的新資料夾。不要下載 Source code。用 PowerShell 執行 `Get-FileHash .\ConsolePDU.exe`，比對 Release 的 SHA256SUMS.txt。檔案沒有 Windows 發行者簽章。若公司政策攔截，請記錄提示交給 IT，勿關閉防護。
2. 確認電腦已有 WebView2 Runtime。斷開外網，雙擊 EXE。預期顯示 V0.0 Preview 主畫面，沒有安裝精靈或缺 DLL 的訊息。重開五次，再同時開兩個視窗，關掉一個，另一個仍可操作。
3. 切換日夜、字色、字級、隱藏 PDU，重新啟動確認設定保留。切換 Setup 80×25、Diag 100×31、Shell 120×40 與自適應。以 100% 和 150% 縮放檢查按鈕是否可達。高度不足可捲動。點相機，確認 Log 資料夾下 Screenshots 有可讀 PNG。
4. 有外網時手動檢查更新。尚無新正式版時應正常提示。離線查詢失敗不應影響 Console。遇到意外版本請先停止。

若啟動閃退，請在 EXE 目錄的 PowerShell 跑以下指令。自測會隱藏視窗，不會連實機。0 代表通過。記錄其他代碼與時間，查看 %TEMP% 下有無 ConsolePDU-self-test-*.txt，分享前請遮蔽路徑。

```powershell
1..5 | ForEach-Object {
  (Start-Process .\ConsolePDU.exe -ArgumentList '--self-test' -Wait -PassThru).ExitCode
}
```

## 第二輪　只接指定測試設備

- **Serial**　只接測試板，先取消「送 Enter 探測」，選對 COM 和鮑率。連線後點終端輸入，確認字元直接送出。靜置超過 15 秒，無輸出時應轉橘，再收到資料應轉綠。拔插 USB 並確認同一 COM 恢復、舊畫面保留。中斷或關閉後用其他工具開啟同一 COM，驗證已釋放。
- **Log**　送兩行無敏感資料的文字，確認自動建立紀錄，切換四種時間戳後各按「新開 Log」。關閉後檢查最後一行、時間與 ANSI 顏色碼清除。
- **SSH / Telnet**　僅連授權測試機。先在連線中按中斷，再重連，確認無殘留事件。SSH 首次先拒絕，再從可信管道核對指紋後接受。切換兩台主機再回第一台，確認各自記憶。若有專用金鑰變更環境，驗證提示新舊指紋並拒絕。不要改正式機金鑰。Telnet 限隔離網路。
- **EFI / Shell**　在可安全測試的提示畫面按 Ctrl+P，應直送 0x10、無列印視窗。選取文字按 Ctrl+C 應複製，無選取時會送中斷，請只在可中斷的測試程序操作。驗證 Backspace，SSH 預設 DEL，BIOS 必要時改 BS。測試兩行無害文字貼上。
- **PDU 唯讀**　經管理者同意才輸入指定設備資訊。先查詢，逐埠對照面板和埠號。任何不一致、超時或設備不明時停止操作並回報。

## 第三輪　選做，需獲准的專用空載排插

所有插座均須空載，確認沒有群組連動或排程。先測取消 OFF，面板應維持原狀。再對單一測試埠執行 ON → OFF → ON → AC 重開，每一步回讀並對照實體面板與其他埠。結束後恢復原狀。逾時不要重送。IP9258 蜂鳴器會寫入系統表單，需另行授權、備份網路設定並具備復原方式才驗證，否則跳過。

## 回報

每項請標「通過／失敗／未測」，附 Windows 版本、DPI、設備與韌體、操作步驟、預期和實際結果。使用 [GitHub Issues](https://github.com/kenshin1215/ConsolePDU-Releases/issues/new/choose)。公開回報請移除 IP、公司資訊、帳密、序號、主機指紋和敏感輸出，請勿上傳 config.json 或完整 Log。
