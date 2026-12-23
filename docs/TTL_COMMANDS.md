# ConsolePDU v0.0.6｜TTL 指令手冊

[回首頁](../README.md) · [互動預演腳本](../examples/interactive.ttl) · [驗收步驟](../TESTING.md)

在底部按「巨集 TTL」即可編輯。執行需要目前視窗已有 Serial、Telnet 或 SSH 連線。按「執行到目前連線」會使用最新編輯內容，包含還沒存檔的修改。建議先跑本文範例一，它只更新本機畫面。

**操作安全**　請先核對整份腳本與連線目標。`exec` 會在本機啟動外部程式，可能直接切電。彈窗中的「取消」會回傳特定答案並繼續執行，若要中止請按「停止腳本」。已送出的命令無法撤回。

## 讀表方式

- 每行一條指令，參數用空白分隔。表中 `[ ]` 代表可選參數，陣列索引的方括號需實際輸入。`…` 表示可重複。表格「—」表示不改寫 `result`。
- 指令、標籤及變數名稱不分大小寫，字串內容保留大小寫。識別字由英文字母、底線開頭，可接數字。分號後為行尾註解，`/* … */` 為區塊註解。引號內的分號會保留。
- `result` 初值為 0，`inputstr` 和 `groupmatchstr1` 到 `groupmatchstr9` 初值為空字串。每次執行重新初始化。需要保留答案時，先寫 `mode = result` 再執行下一條可能改寫它的指令。
- 字串使用一對單引號或雙引號。反斜線沒有跳脫功能，路徑可直接寫 `'D:\Lab Tools'`。含單引號時可寫 `"it's ready"` 或 `'it'#39's ready'`。換行用 `#13#10`，不使用 `\n`。

## 1. 終端收發與等待

| 指令 | 語法格式 | 參數說明 | 回傳或變數 | 備註 |
|---|---|---|---|---|
| send | `send 值 …` | 字串或 ASCII 整數，依序相接 | — | 不自動換行，不加空格 |
| sendln | `sendln [值 …]` | 同 send | — | 補上設定中的 CR、LF 或 CRLF，空參數只送換行 |
| ASCII | `#13`、`#10`、`#$1B` | 十進位或十六進位 0–127 | 字元 | 依序為 CR、LF、ESC。`send 3` 送 Ctrl+C，送數字文字用 `send '3'` |
| wait | `wait 字串1 [字串2 …]` | 1–10 個目標，精確比對 | `result` 匹配位置從 1 起，逾時 0 | 先完成的匹配優先，同時完成取參數順序。比對後消耗到該匹配結尾 |
| timeout | `timeout = 秒數` | 整數秒 | `timeout` | 初值 0，和 mtimeout 相加 |
| mtimeout | `mtimeout = 毫秒數` | 整數毫秒 | `mtimeout` | 合計不大於 0 時無期限等待。要取消時限請將兩者都設為 0 |
| flushrecv | `flushrecv` | 無 | — | 清除巨集接收緩衝，不清終端或 Log |
| pause | `pause 秒數` | 非負整數秒 | — | 單次上限一天，可停止 |
| mpause | `mpause 毫秒數` | 非負整數毫秒 | — | 例如 `mpause 500` 等半秒 |

`wait` 僅看巨集啟動後收到的資料，含彈窗等待期間，最多保留最近 524288 個 UTF-16 單位。若只想看下一條命令的回覆，先 `flushrecv`。**逾時後下一條執行指令必須是 if**，否則 ConsolePDU 會停止腳本。例見範例二。

## 2. 流程控制與副程式

| 指令 | 語法格式 | 參數說明 | 回傳或變數 | 備註 |
|---|---|---|---|---|
| while / endwhile | `while 條件` … `endwhile` | 每輪開始前檢查 | — | 整數 0 為假，非 0 為真 |
| do / loop | `do` … `loop` | 可在 do 或 loop 後接 `while 條件` 或 `until 條件` | — | do 後為前測，loop 後為後測。無條件時需自行退出 |
| for / next | `for i 起值 終值` … `next` | 起訖均包含，方向自動決定 | `i` | 每輪 +1 或 −1。`for i 1 0` 會跑兩次，請先驗證圈數 |
| break / continue | `break` 或 `continue` | 最內層迴圈 | — | 離開或進入下一輪 |
| if / else / endif | `if 條件 then` … `else` … `endif` | else 可省略，各指令分行 | — | 相等用 `=`，不支援 `==` |
| 條件跳轉 | `if 條件 goto 名稱` 或 `if 條件 call 名稱` | 條件成立時跳轉或呼叫 | — | 單行，不加 then |
| 標籤 / goto | `:名稱`、`goto 名稱` | 宣告時才加冒號 | — | 避免跳入未初始化的迴圈 |
| call / return | `call 名稱` … `:名稱` … `return` | 共用變數，返回呼叫點下一行 | — | 最深 128 層，主程式尾端先 end，避免落入副程式 |
| end | `end` | 無 | — | 結束整份腳本，不關閉 Console |

## 3. 變數、字串與時間

| 指令 | 語法格式 | 參數說明 | 回傳或變數 | 備註 |
|---|---|---|---|---|
| 賦值與運算 | `i = i + 1`、`s = 'OK'` | 整數、字串、括號、`+ - * / % mod` | 左側變數 | 整數除法向 0 截斷，字串相接用 strconcat |
| 比較、位元 | `= <> != < <= > >=`、`and or xor not` | 比較時請用同類型 | 比較為 1 或 0 | 位元運算使用 32 位元，`not` 是位元反相 |
| strdim | `strdim arr N` | 一維字串陣列，1–4096 項 | `arr` | 初始各項為空字串，重複宣告會重設 |
| 索引 | `arr[i] = '文字'`、`s = arr[i]` | 整數索引 0 到 N−1 | 元素或目的變數 | 越界停止，單項最多 4096 個 UTF-16 單位 |
| str2int | `str2int n 字串` | 去前後空白，接受正負號與十進位整數 | `n` 和 `result` | 成功 1，失敗 0 並將 n 設 0。空白、小數、科學記號、超出安全整數均失敗 |
| int2str | `int2str s 整數` | 整數轉十進位文字 | `s` | `result` 不變 |
| strcopy | `strcopy 來源 起點 長度 目的` | 起點從 1 起算 | 目的字串 | 依 Unicode 字元擷取，超出尾端取剩餘字串 |
| strconcat | `strconcat 目的 文字` | 附加至目的字串 | 目的字串 | 不加空白 |
| strsplit | `strsplit 來源 分隔符 [數量]` | 單一分隔字元，數量 1–9，預設 9 | `groupmatchstr1` 至 `groupmatchstr9` 及 `result` | 多餘內容合併到最後一項，缺項補空字串。回傳組數，未指定數量且超過 9 組時為 10 |
| sprintf2 | `sprintf2 s 格式 [值 …]` | `%s %d %i %u %o %x %X %c %%` | `s`，成功 `result=0` | 支援固定寬度、補零與精度，例如 `'%03d'`。不支援浮點或星號動態寬度 |
| getdate | `getdate s [格式]` | 本機日期時間，預設 `%Y-%m-%d` | `s`，成功 `result=0` | 可混用日期和時間 |
| gettime | `gettime s [格式]` | 本機日期時間，預設 `%H:%M:%S` | `s`，成功 `result=0` | 不支援指定時區 |

日期格式支援 `%Y %y %m %d`（年、兩位年、月、日）、`%H %I %M %S %p`（24 時、12 時、分、秒、AM/PM）、`%w %j %%`（星期日為 0、年內第幾日、百分號）。可用 `%#d` 去掉前導零。未支援的格式可能讓腳本報錯停止。

## 4. 互動彈窗

| 指令 | 語法格式 | 參數說明 | 回傳或變數 | 備註 |
|---|---|---|---|---|
| inputbox | `inputbox 訊息 標題 [預設值]` | 單行文字，可按 Enter | `inputstr`，`result` 不變 | 取消或 Esc 回傳空字串。一般文字欄位，請勿輸入密碼 |
| yesnobox | `yesnobox 訊息 標題` | 是或否 | `result` | 是為 1，否或 Esc 為 0 |
| listbox | `listbox 訊息 標題 陣列名` | 傳入整個 strdim 陣列 | `result` | 預選第一項，確定回傳 0 起算的索引，取消或 Esc 為 −1。可按 Enter 或雙擊 |

彈窗出現在目前 ConsolePDU 視窗。TTL 等待作答期間，終端仍接收資料。按「停止腳本」、連線中斷、USB 重連或關窗都會解除等待。**選項 0 是有效選擇**，取值前請先判斷 `if result = -1 goto done`。

## 5. 畫面、Log 與外部程式

| 指令 | 語法格式 | 參數說明 | 回傳或變數 | 備註 |
|---|---|---|---|---|
| dispstr | `dispstr 值 …` | 字串、ASCII 碼 | — | 僅顯示於終端，不送到設備，不自動記錄 |
| changedir | `changedir 目錄` | 字串或變數 | — | 設定後續 TTL Log 目錄。空字串重設，不改變 exec |
| logopen | `logopen 檔名 [binary [append [plain [timestamp]]]]` | 除檔名外均為整數旗標，預設 0 | 成功 result=0 | 寫入其後的機台接收資料。開檔失敗會停止並顯示行號。請先 logclose 再開下一檔 |
| logwrite | `logwrite 值 …` | 字串、ASCII 碼 | — | 不補換行，建議加 #13#10。未開 TTL 檔時沿用側欄錄製，兩者都沒開時不寫檔 |
| logclose | `logclose` | 無 | — | 刷新並關閉 TTL 檔案，不影響側欄錄製 |
| settitle | `settitle 文字` | 標題附加內容 | — | 最多 180 個非控制字元。結束或停止後還原 |
| exec | `exec 命令 [顯示方式 [等待值 [工作目錄]]]` | 命令字串或變數，`'show'` 或 `'hide'`，整數 0 或 1，目錄字串 | `result` | 預設 show、0。等待 1 回傳退出碼，0 回傳啟動結果。無法建立程序為 −1 |

### TTL 獨立檔案

預設為 Windows 文件下的 ConsolePDU\Logs，與側欄自訂錄製位置分開。changedir 接受本機磁碟絕對路徑或相對於預設目錄的子目錄，缺少的目錄在 logopen 時建立。每次執行會重設目錄。若 logopen 使用絕對路徑，則以該路徑為準。側欄錄製可同時開啟。TTL 開檔期間，logwrite 只寫入該檔案。側欄「TTL」保留本視窗最近 20 筆開關檔紀錄。

- binary 非零時保留原始接收位元組。文字模式移除 ANSI，換行統一為 LF。timestamp 非零時在文字行首加本機時間。plain 不另行處理。為相容舊腳本，後續視窗、緩衝區及進階時間參數可解析但不套用。
- append 非零會附加到指定檔案。與 [Tera Term logopen](https://teratermproject.github.io/manual/5/en/macro/command/logopen.html) 的覆寫行為不同，append 為 0 若遇同名檔會新建 _001、_002 等檔案，不覆蓋既有資料。可用 .log、.txt、.csv、.bin、.dat 或無副檔名。拒絕 ..、UNC 及裝置路徑。
- 自動關檔涵蓋 end、執行到底、錯誤、停止、USB 重連、斷線及正常關窗。logclose 不會等候尚未抵達的回顯，請用 wait 等到所需訊息後再關檔。腳本可獨立錄製敏感資料，執行前請確認內容。exec 的 stdout / stderr 擷取仍依側欄錄製設定。

### 側欄 Log 與外部程式

預設 Log 位於 Windows「文件」下的 `ConsolePDU\Logs`。更改過位置時以側欄為準，按「開啟資料夾」可查閱。截圖在其中的 `Screenshots`。

- `exec` 在執行 ConsolePDU 的 Windows 使用者帳號下運作，不在 SSH 或 Telnet 遠端執行。每次含 exec 的巨集會要求額外授權一次，含整份腳本的迴圈與副程式。外部程式不受內建 PDU 的失效鎖或斷電確認保護。勿將未驗證的輸入串成命令。
- 省略工作目錄時繼承程序工作目錄，不會自動切至 TTL 所在目錄。第四參數可指定絕對路徑。含空格的路徑可寫 `exec 'python "D:\Lab Tools\check.py"' 'hide' 1 'D:\Lab Tools'`。Python 需另備解譯器與所需套件。BAT、CMD 經 cmd.exe 執行。hide 控制主控台視窗，GUI 仍可能自行顯示。
- 等待值 0 只代表啟動成功，不保證工作完成。非同步程序在巨集正常結束後可能繼續執行。每條連線最多同時 8 個外部程序。等待值 1 不會套用 wait 的 timeout。
- 需同時啟用側欄錄製和編輯器中的 exec 輸出選項，才會擷取 stdout 與 stderr。每個串流分別保留前 256 KiB，結束後按 UTF-8 解讀並寫入當下開啟的 Log，順序不保證一致。輸出可能含機密。

## 6. 提示後略過的指令

以下指令在執行前列出，原行參數不求值，`result` 保持原值。若腳本依賴它們的副作用，請先調整流程。

| 指令 | 辨識格式 | 參數說明 | 回傳 | 本版行為 |
|---|---|---|---|---|
| restoresetup | `restoresetup 設定檔` | 設定檔路徑 | — | 不載入 Tera Term 設定 |
| logautoclosemode | `logautoclosemode 模式` | 自動關閉選項 | — | 依 ConsolePDU 錄製流程 |
| messagebox | `messagebox 訊息 標題` | 訊息與標題 | — | 不顯示、不暫停。需確認請改用 yesnobox |

## 7. 可直接執行的範例


### 圈數、間隔與確認

只更新本機畫面，預設三圈。取消、拒絕或輸入超出 1–100 都不會開始迴圈。 [開啟腳本](../examples/interactive.ttl)

~~~ttl
inputbox '請輸入圈數（1 到 100）' '壓力測試預演' '3'
str2int rounds inputstr
if result = 0 goto invalid
if rounds < 1 goto invalid
if rounds > 100 goto invalid
strdim modes 2
modes[0] = '快速'
modes[1] = '一般'
listbox '選擇間隔' '壓力測試預演' modes
if result = -1 goto done
mode = result
yesnobox '只更新畫面，不送指令。開始嗎？' '確認'
if result = 0 goto done
for i 1 rounds
    sprintf2 line '%s %d / %d' modes[mode] i rounds
    settitle line
    dispstr line #13#10
    if mode = 0 then
        mpause 100
    else
        pause 1
    endif
next
:done
end
:invalid
dispstr '未輸入有效圈數，已結束。' #13#10
end
~~~

### UEFI Shell 版本查詢

僅在測試板已停於空白 Shell> 提示列時執行。會送一次 Enter，五秒內收到提示才送 ver。不要在登入框、已有指令的命令列或 Setup 選單執行。 [開啟腳本](../examples/uefi-version.ttl)

~~~ttl
; ConsolePDU - run only at an idle, empty UEFI Shell> prompt.
timeout = 5
flushrecv
sendln
wait 'Shell>'
if result=0 goto done
sendln 'ver'
:done
end
~~~

### 外部命令、退出碼與 Log

使用 Windows 內建 cmd，無需 Python，不操作 PDU。故意回傳 7，預期兩次 PASS exit=7。可用同一流程先驗證自己的 BAT 或 Python 測試替身。 [開啟腳本](../examples/ttl-dry-run.ttl)

~~~ttl
; Local smoke test. No remote input or PDU operations.
; Keep Log recording on and enable exec capture to see both streams.
i = 0
do
    i = i + 1
    call report
    exec 'cmd.exe /d /c "echo TTL_OK & echo TTL_ERR 1>&2 & exit /b 7"' 'hide' 1
    if result = 7 then
        dispstr 'PASS exit=7' #13#10
        logwrite 'PASS exit=7' #13#10
    else
        dispstr 'FAIL' #13#10
        end
    endif
    mpause 500
loop while i < 2
end

:report
getdate stamp '%Y-%m-%d %H:%M:%S'
sprintf2 line 'TTL %02d / 02    %s' i stamp
settitle line
dispstr line #13#10
logwrite line #13#10
return
~~~

### 獨立 Log 寫檔

[下載範例](../examples/ttl-log.ttl)。執行後在預設目錄下的 TTL 子資料夾查看 BEGIN、END 和三秒內接收的資料。範例不傳送命令。

~~~ttl
; Local file only. No console commands or external applications.
; Remove changedir to save directly under Documents\ConsolePDU\Logs.
changedir 'TTL'
getdate stamp '%Y%m%d_%H%M%S'
sprintf2 filename 'Check_%s.log' stamp
logopen filename 0 0
logwrite 'BEGIN' #13#10
pause 3
logwrite 'END' #13#10
logclose
end
~~~

## 8. 與原廠的差異及限制

- ConsolePDU 內建 TTL 子集，不依賴 Tera Term。只支援上表格式。原廠 [inputbox](https://teratermproject.github.io/manual/5/en/macro/command/inputbox.html) 和 [yesnobox](https://teratermproject.github.io/manual/5/en/macro/command/yesnobox.html) 的特殊旗標、[listbox](https://teratermproject.github.io/manual/5/en/macro/command/listbox.html) 的額外選項、[exec](https://teratermproject.github.io/manual/5/en/macro/command/exec.html) 的 minimize / maximize 均未提供。
- 不支援 connect、include、waitregex、檔案操作、多維陣列或完整 printf 語法。未知指令會在執行前阻止整份腳本。部分錯誤如未初始化、陣列越界、格式不符需到執行期才會發現，先前操作無法撤回。
- 檔案上限 256 KiB，支援 UTF-8、Big5，解碼後的腳本文字也會檢查 UTF-8 大小。終端收發採 UTF-8。巨集上限 100 萬步，整數限 ±9007199254740991，選項文字合計上限 262144 個 UTF-16 單位。
- 編輯器星號表示未存檔。Ctrl+S 儲存，Ctrl+Shift+S 另存。退出程式前請先儲存。回報問題時請移除帳密、機台資料、內網位址與命令中的敏感內容。
