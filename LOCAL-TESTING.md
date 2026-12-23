# ConsolePDU V0.0.6 內網測試版

單獨攜帶 ConsolePDU.exe 即可。Windows 10/11 x64 需已有 WebView2 Runtime。範例和文件可選。建議到設定取消「啟動時自動檢查更新」。內建功能不需要外網、AI、Python 或 Tera Term。外部命令的相依環境需另備。

## 遠端 Console

Telnet 和 SSH 建立連線後亮綠燈。等待命令輸入時即使長時間無輸出，也不會因為 15 秒沒收到字元變橘。程式沒有額外送出 Enter 探測。綠燈表示連線已建立且尚未偵測到中斷，無法保證遠端設備仍有回應。網路突然中斷時可能需要等到下一次讀寫或系統逾時才會知道。Serial 保留 15 秒沒有收到資料的橘燈提示。

1. Telnet 或 SSH 成功連線後，按頂端連線卡右方星號，保存主機、Port、帳號和密碼。登入密碼使用目前 Windows 使用者的 DPAPI 加密，主機與帳號可在設定檔讀到。請勿分享設定檔。
2. 斷線後收藏列在 COM 清單底部。按收藏即可重新連線，當前連線會回到最上方。按 × 或實心星號確認移除。其他已開啟的視窗需重開才會重新載入收藏。
3. SSH 沿用主機指紋檢查。Telnet 為明文傳輸，帳密欄可留空。需要登入時先核對提示及目標，按鑰匙按鈕分別送出帳號或密碼。資料不會自動送出。端點若回顯輸入，文字仍可能進入 Log。
4. 設定頁下方可展開最近錯誤，最多保留本次視窗的八筆。若出現 Error 5，記下訊息開頭的操作名稱，分享時遮蔽內網資料。

## PNG 截圖

按相機只存可見的終端區域，Shift＋點相機可存整個程式內容區。兩者都在 Log 資料夾下的 Screenshots，檔名以 Console 或 Window 開頭。即使關閉 Log，手動截圖仍可用。截圖沒有遮蔽終端內的文字，分享前請自行確認。

## TTL 腳本編輯與執行

**[TTL 指令手冊](docs/TTL_COMMANDS.md)** · [互動圈數預演](examples/interactive.ttl)

- **TTL 互動彈窗**　inputbox 可用 Enter 送出，yesnobox 回傳是或否，listbox 搭配 strdim 字串陣列選取項目。取消會回傳空字串、0 或 −1。按「停止腳本」則中止執行。
- **圈數檢查**　str2int 接受帶正負號的十進位整數。空白、小數、科學記號及超出安全範圍的輸入都回傳失敗。使用圈數前仍須檢查上下限。
- **PDU 顯示**　保留 5 秒輪詢。背景查詢不反覆停用按鈕，插座卡片只更新變動值。查詢失敗保留上次讀值並標示失效，鎖定內建切電操作直到回讀成功。HTTP 401 仍會暫停輪詢。查詢未完成時若按操作鍵會提示稍後再試，不會排隊切電。
- **文件**　新增 TTL 指令手冊、四個完整範例及互動驗收步驟。

1. 按下「巨集 TTL」，直接輸入或選取 .ttl。可以離線編輯。支援 UTF-8 和 Big5，開啟後若有亂碼，請在修改前切換編碼。星號表示尚未儲存。語法檢查會標示錯誤行，按「前往錯誤行」可選取該行。
2. 「儲存」或 Ctrl+S 寫回目前檔案。尚未選檔時會詢問位置。「另存 .ttl」或 Ctrl+Shift+S 可以保留原檔。Big5 無法表示的字元會阻止存檔，可另存為 UTF-8。一般儲存會檢查原檔是否遭修改。關閉編輯器仍會保留草稿，退出程式會丟失未儲存的內容。
3. 連線後請核對目標及整份腳本。「執行到目前連線」使用編輯器最新內容，不必先儲存。若有外部程式，另有一次授權確認，涵蓋整次執行的所有迴圈與副程式。確認後會直接執行變數組合出的命令。請勿執行來源不明的腳本。
4. 執行時按紅色停止按鈕可中止。斷線或 USB 重連也會停止。執行期間請避免手動輸入。已送出的指令或已發生的切電無法撤回，停止腳本可能讓設備維持斷電。先用 [不切電範例](examples/ttl-dry-run.ttl) 測試。另一份 uefi-version.ttl 會送出 Enter 和 ver，僅限空白的 UEFI Shell 提示列。

### 本機 Python 與 BAT

exec 的四個參數依序為命令字串或變數、視窗模式、是否等待、工作目錄。後三項可依序省略。預設 show、0、繼承程式目錄環境。請在第四項指定工作目錄，含空格的程式路徑請用雙引號包住，再以單引號包住整個命令。

~~~ttl
; 下列兩個檔案需自行準備，僅示範參數
pwrCmd = 'python "D:\Lab Tools\check.py"'
exec pwrCmd 'hide' 1 'D:\Lab Tools'
if result = 0 then
    exec '"D:\Lab Tools\report.bat" 1' 'hide' 1 'D:\Lab Tools'
else
    dispstr 'Check failed' #13#10
endif
~~~

- 命令在執行 ConsolePDU 的 Windows 使用者帳號下執行，具備該帳號權限。使用 Python 需已備妥解譯器及所需套件。ConsolePDU 本身無需 Python。BAT、CMD 經 Windows cmd.exe 執行。外部程式可自行連網或控制 PDU，不受內建 PDU 按鈕的確認流程限制。
- show / hide 控制主控台視窗，外部 GUI 可自行顯示。等待值 1 會等到程式結束，result 為退出碼。0 不等待，成功啟動時回傳 0。無法建立程序時為 -1，BAT 內部錯誤則由 cmd.exe 回報。請在下一個會改寫 result 的命令前檢查它。非同步程序在巨集正常結束後可繼續到完成或連線關閉，並行上限 8。
- 預設不記錄外部輸出。啟用 Log 並勾選 exec 輸出後，stdout 和 stderr 各保留前 256 KiB，按 UTF-8 解讀，串流關閉時分別送入當時的 Log，順序可能與原畫面不同。請留意機密資料，停錄後不補寫。

### 相容範圍

| 類別 | 本版支援 |
| --- | --- |
| 流程 | do / loop，可加 while 或 until。while / endwhile、for / next、break、continue、if 條件 then / else / endif、if 條件 goto 或 call、goto、:label、call / return、end |
| 運算 | 字串與整數賦值、括號、+ - * / %、比較 = <> != > < >= <=、and or xor not。整數運算以 JavaScript 安全整數範圍為限 |
| 字串 | strcopy 從第 1 個字元起算、strconcat、strsplit 單字元分隔至 groupmatchstr1–9、int2str、str2int、sprintf2 常用 %s %d %i %u %o %x %X %c %% 與固定寬度補零 |
| 時間 | getdate、gettime 使用本機時間，預設 YYYY-MM-DD、HH:MM:SS。支援 %Y %y %m %d %H %M %S %I %p %w %j %% |
| 終端 | send、sendln、wait、timeout、mtimeout、pause、mpause、flushrecv、dispstr、logwrite、settitle。#13 為 CR，#10 為 LF，#16 為 Ctrl+P。settitle 在執行結束後還原。支援 changedir、logopen、logwrite、logclose |
| 提示後略過 | restoresetup、logautoclosemode、messagebox。這些指令不會切換目錄、控制 Log 或暫停等待使用者回覆 |

支援分號行尾註解及 /* … */。wait 只看執行後的新資料，timeout 與 mtimeout 合計為 0 時持續等待，逾時後若下一條為 if 可處理 result = 0，否則停止。檔案上限 256 KiB，每次最多 100 萬步、128 層副程式呼叫。未實作完整 Tera Term，例如 connect、include、waitregex、檔案指令及完整 printf / 時區語法。檢查通過仍可能有執行期錯誤。

## Log

預設為 Windows 文件下的 ConsolePDU\Logs，與側欄自訂錄製位置分開。changedir 接受本機磁碟絕對路徑或相對於預設目錄的子目錄，缺少的目錄在 logopen 時建立。每次執行會重設目錄。若 logopen 使用絕對路徑，則以該路徑為準。側欄錄製可同時開啟。TTL 開檔期間，logwrite 只寫入該檔案。側欄「TTL」保留本視窗最近 20 筆開關檔紀錄。

[TTL 寫檔範例](examples/ttl-log.ttl)。下方的停錄說明僅適用於側欄錄製。

預設 Log 路徑為 Windows「文件」下的 ConsolePDU\Logs，截圖位於其中的 Screenshots。自訂位置請按側欄「開啟資料夾」查看。

預設勾選「錄製」，記住上次選擇。取消勾選後等到顯示「已關閉」才輸入敏感資料。關閉時不建立新 Log，先前紀錄仍保留。連線中重新勾選會從當下另開新檔。停錄不清除終端畫面、指令歷史或截圖。

## IP9258

按 PDU 面板的 ↻ 查詢，再按「診斷」。查看本機結果即可，無須上傳資料。401 表示有 HTTP 回應但未通過驗證。收到 401 會暫停輪詢，請核對機型、帳密及 API 權限。新版本支援 Basic 及供電查詢要求的 Digest 協商。未經實機確認前只做查詢，不要切電。

「讀取蜂鳴器」查詢排插本體的聲音設定。讀取後勾選方框表示靜音，取消勾選表示有聲，變更前需確認。這會寫入排插系統設定，首次連線測試請略過。

## 關閉視窗

正常按 X 或 Alt+F4 會取消待送的 Console 操作，停止 USB 自動重連，中斷目前視窗的 Telnet、SSH 或 Serial，再寫完並關閉 Log。已送到機台的指令無法撤回。驅動或系統 I/O 卡住時最多等待約兩秒後讓視窗退出，這種情況不保證最後的資料已全部寫入。其他視窗各自維持連線。

內網驗收時，先用測試板連線並收到最後一行，再直接關閉視窗。立刻從另一個視窗重新開啟同一 COM 並核對原 Log 尾端。也請在拔掉 USB 等待重連時關閉，插回後確認舊視窗未再次占用。可在 PowerShell 執行以下離線自測，使用本機回送位址，不會讀取個人設定或操作 PDU。

~~~powershell
(Start-Process .\ConsolePDU.exe -ArgumentList '--self-test','--close-test' -Wait -PassThru).ExitCode
~~~

回傳 0 表示通過。
