# ConsolePDU V1.4

Windows 10/11 x64 工程用終端機與選配 PDU 控制工具 · 作者 [@kenshin1215](https://github.com/kenshin1215)

**正式版 V1.4（內部版號 1.4.0）。** [下載單一 EXE](https://github.com/kenshin1215/ConsolePDU-Releases/releases/download/v1.4.0/ConsolePDU.exe) · [版本說明](RELEASE_NOTES.md) · [測試步驟](TESTING.md) · [回報問題](https://github.com/kenshin1215/ConsolePDU-Releases/issues)

請將 EXE 存在可寫入的新資料夾。首次測試請先移除非測試用途的串口設備。需要系統已具備 Microsoft Edge WebView2 Runtime，實體 Serial 另需轉接器驅動。執行時無需外網或安裝開發套件。GNU 版本會在 %LOCALAPPDATA%/ConsolePDU/runtime 快取內嵌的 Microsoft WebView2 載入器，每次載入前核對內容。Windows 需要允許寫入使用者資料夾。未使用 Windows Authenticode 簽署。

## 本版重點

- **動態品牌狀態圖示、三分頁設定與 QA 操作防呆升級**　左上角 38px 品牌圖示升級為即時動態雙眼狀態燈（左眼 `>_` 反映 Console、右眼 `⏻` 反映 PDU，懸停顯示完整兩行狀態）搭配單行無框狀態字；設定視窗重整為「一般／終端機／更新與診斷」三分頁卡片（支援鍵盤方向鍵切換）；多孔 PDU 選取列固定顯示 `ON`/`OFF` 且點擊自動捲回該孔；「自訂行列」按 `Esc` 正確還原；淺色電源鍵文字對比度拉高至 6:1 以上，並全面優化圖示語意（`ScanSearch`／`Settings`／`FileCode`／`✈`）與次要按鈕無框化。
- **極簡側欄與工具列收納**　頂部「偵測裝置」統一為純圖示按鈕（懸停提示說明）；`Console` 卡片移除冗餘圖示與列數（`↻` 掃描 COM 僅 Serial 顯示、Telnet 選填帳密預設收合點 `🔑` 展開、「顯示 PDU 面板」與「送 Enter 探測」收進終端設定）；`PDU` 卡片改為 **`AC Cycle`**／**`Power ON`**／**`Power OFF`** 搭配小巧 `✎ 命名`（斷電等待秒數收進「進階」）；`Log` 路徑設定收進終端設定，主畫面更專注俐落。
- **圓角卡片化與霧藍／柔霧炭灰護眼配色**　左側 `Console`／`PDU`／`Log` 改為三張獨立浮起圓角卡片、終端機加 12px 圓角內嵌框；淺色採霧藍晨光（Nordic Mist）、深色採柔霧炭灰（Soft Nord Dim），並將三區標題圖示統一為圓角方框家族（`[>_]`／`[⏻]`／`[≡]`）。
- **PDU 插座自訂名稱與進階收納**　可點「命名插座」或在 Port 格子按右鍵設定機台別名（依 PDU IP 自動記憶），Port 格子與斷電／AC 重開確認視窗同步顯示機台名稱；「讀取蜂鳴器／靜音」收進 PDU「進階」視窗，主畫面更精簡。
- **底部複製鍵、精簡快捷列、巨集進度與中斷並更新**　移除 `DEL`/`ESC`/`F2`/`F10`，將帶文字的「複製」鍵移至底部 `Ctrl 直送` 旁（反白文字自動高亮）；巨集執行中同步顯示行號與秒數（`停止 · L行號 · 秒數s`）；連線中偵測到新版時，設定內提供「中斷並更新」（二次確認後自動中斷並更新）。
- **柔和護眼淺色模式與版面精簡**　淺色介面改為暖霧灰底＋護眼微暖米白終端（`#f4f5f2`）＋低飽和鼠尾草綠／霧海藍／柔暖琥珀按鈕；側欄標題統一精簡為 `Console`／`PDU`／`Log`，並精簡底部快捷列只保留常用 BIOS 鍵（`DEL`、`ESC`、`F2`、`F10`）、鍵盤面板與 `Ctrl 直送`。
- **巨集執行期間 PDU 狀態即時更新**　執行 `pdu_cycle` 等巨集指令期間保留唯讀 5 秒輪詢，復電後插座燈號自動更新回綠燈 `ON`，同時維持面板鎖定不誤觸。
- **內建硬體巨集與三層 PDU 防誤觸鎖定**　新增專屬巨集指令 `pdu_on`／`pdu_off`／`pdu_cycle`／`pdu_status`、`key`、`waitln`、`screenshot`，並附 AC Power Cycle、Warm Reboot、BIOS／Shell 讀值三組一鍵範本；含 PDU 指令的巨集啟動時自動拍下目標快照並鎖定側欄 PDU 面板，平時亦可手動按「鎖定」防誤改。
- **終端機複製強化與預設 Log 路徑**　修正中文輸入法／失焦情境的 `Ctrl+C`、`Ctrl+Shift+C`、`Ctrl+Insert` 複製，選取文字後按右鍵改為複製、工具列新增複製鈕；預設 Log 與截圖改存於 `ConsolePDU.exe` 同目錄的 `Logs`（保留自訂修改，唯讀目錄自動退回「文件」）。
- **全新眨眼電源圖示與統一視覺風格**　採用精密拉絲鈦金屬＋燻黑玻璃「青藍 `>` 眨眼＋開機翡翠綠 `⏻`」專屬圖示，統整深／淺色設計系統、圓角陰影與焦點框，並隱藏尚未實機驗證的 RDP 按鈕。
- **終端機回捲與捲軸修正**　隱藏 xterm v6 假原生捲軸，讓真正的捲軸恆亮置頂並可直接拖曳；開啟 `scrollOnEraseInDisplay`，清畫面控制碼（`ESC[2J]`）前的開機與 BIOS 輸出會保留在回捲緩衝區，並為日／夜模式補上清晰滑塊配色。
- **全新專屬圖示**　重新設計深海軍藍 `>_`＋電源符號圖示，補齊多解析度 PNG 與 ICO，修正執行後工作列顯示預設空白視窗圖示的問題。
- **自動更新選項**　設定新增三段式「更新模式」（自動檢查並詢問／自動下載並安裝／關閉）與「接收預覽版（Preview）」開關；更新完成後可一鍵重啟，啟動時自動清理舊版 `.bak` 備份。
- **TTL 獨立錄製**　changedir、logopen、logwrite 和 logclose 現在會操作本機檔案。即使側欄停錄，logopen 仍會記錄之後的機台回顯及 logwrite。腳本結束、停止、斷線或關窗時關閉檔案。開關檔提示完整路徑，點側欄「TTL」可查看紀錄並開啟所在資料夾。
- **日間配色**　外框與側欄採淺色，預設終端採深藍灰與淺字。調色盤的「紙白」同步更新前景、背景、游標、選取色與 ANSI 16 色。舊版自訂配色會保留，若對比不足則自動調整顯示字色。
- **更新機制**　補充正式版更新說明。此版仍需手動下載，不會由舊版自動推送。

[TTL 寫檔範例](examples/ttl-log.ttl) · 預設為 Windows 文件下的 ConsolePDU\Logs，與側欄自訂錄製位置分開。changedir 接受本機磁碟絕對路徑或相對於預設目錄的子目錄，缺少的目錄在 logopen 時建立。每次執行會重設目錄。若 logopen 使用絕對路徑，則以該路徑為準。側欄錄製可同時開啟。TTL 開檔期間，logwrite 只寫入該檔案。側欄「TTL」保留本視窗最近 20 筆開關檔紀錄。

**[TTL 指令手冊](docs/TTL_COMMANDS.md)** · [互動圈數預演](examples/interactive.ttl)

- **TTL 互動彈窗**　inputbox 可用 Enter 送出，yesnobox 回傳是或否，listbox 搭配 strdim 字串陣列選取項目。取消會回傳空字串、0 或 −1。按「停止腳本」則中止執行。
- **圈數檢查**　str2int 接受帶正負號的十進位整數。空白、小數、科學記號及超出安全範圍的輸入都回傳失敗。使用圈數前仍須檢查上下限。
- **PDU 顯示**　保留 5 秒輪詢。背景查詢不反覆停用按鈕，插座卡片只更新變動值。查詢失敗保留上次讀值並標示失效，鎖定內建切電操作直到回讀成功。HTTP 401 仍會暫停輪詢。查詢未完成時若按操作鍵會提示稍後再試，不會排隊切電。
- **文件**　新增 TTL 指令手冊、四個完整範例及互動驗收步驟。

預設 Log 路徑為 Windows「文件」下的 ConsolePDU\Logs。已修改位置時請按側欄「開啟資料夾」查看實際目錄。截圖存於該目錄下的 Screenshots。

[變更清單](CHANGELOG.md) · [內網與 TTL 操作說明](LOCAL-TESTING.md) · [UEFI 範例](examples/uefi-version.ttl)

測試版請手動下載。若使用過舊的同版本號測試檔，請比對 Release 的 SHA256SUMS.txt。內網使用者可在設定取消「啟動時自動檢查更新」。

- **TTL 編輯器**　直接修改腳本、即時檢查語法、跳到錯誤行。星號標示未儲存的變更。可用 Ctrl+S 儲存或 Ctrl+Shift+S 另存，執行時採用最新編輯內容。
- **壓力測試流程**　新增 do / loop、while / endwhile、多行 if / else / endif、call / return、整數運算、時間與字串處理。支援單個等號比較、行尾註解和 #13、#10。
- **本機外部程式**　exec 可指定命令、show 或 hide、等待旗標與工作目錄。等待後可用 result 檢查退出碼。可選擇將 stdout 和 stderr 寫入 Log。
- **畫面與紀錄**　支援 dispstr、logwrite、settitle。僅 restoresetup、logautoclosemode、messagebox 提示後略過。

**請先確認整份腳本和外部程式。** exec 會在本機 Windows 執行，可能直接切換 PDU 電源。每次執行含 exec 的腳本會額外詢問一次，迴圈內不再重複詢問。只有呼叫 Python 的腳本需要自備 Python 環境。

[不切電 TTL 範例](examples/ttl-dry-run.ttl) · [完整相容表與操作方式](docs/TTL_COMMANDS.md)

- Log 預設勾選「錄製」。取消後等到「已關閉」再輸入敏感資料，重新勾選會另開新檔。
- **遠端收藏**　Telnet 或 SSH 連線成功後按星號，保存主機、Port 與帳密。斷線後收藏排在底部，點選重連後回到頂端，按 × 可移除。密碼由目前 Windows 使用者的 DPAPI 保護。Telnet 以明文傳輸，請核對登入提示後再手動送出帳密。
- **連線狀態**　Telnet 和 SSH 等待輸入時維持綠燈，卡片不再持續顯示終端輸出。綠燈代表尚未偵測到斷線，網路中斷可能延後才會發現。Serial 保留 15 秒無資料轉橘的提示。
- **關閉視窗**　按 X 或 Alt+F4 會停止待送操作與 USB 重連，釋放該視窗的 Console 連線，寫完並關閉 Log。其他視窗可繼續使用。若驅動卡住，約兩秒後退出，最後的資料可能未完整寫入。
- **PNG 截圖**　點相機只存可見終端，按住 Shift 再點可存整個程式內容區。檔案放在 Log 資料夾下的 Screenshots，停錄時也能截圖。
- **錯誤診斷**　設定頁可查看本次視窗最近八筆錯誤。遇到 Error 5 時，請記下操作名稱與發生時機，方便區分連線、錄製或其他操作。

## 日常操作

- 連線後直接點終端機就能打字，按下按鍵就送出。是否要 Enter 執行由遠端程式決定。底部指令列可以先編輯，按 Enter 或「送出」傳送。上下方向鍵回看本次連線的最近 80 條指令，斷線即清空。請在終端內輸入密碼，避免進入指令歷史。
- 截圖可能包含 IP、帳密和終端輸出，不含 Windows 標題列、外部 RDP 視窗或其他應用程式。分享前請檢查畫面。
- 用太陽或月亮切換日夜模式。調色盤提供字型、字級、游標、文字和背景色，兩種模式分別保存。單色文字會統一標準 16 個 ANSI 顏色，設備明確指定的擴充色仍可能出現。
- 自適應模式依視窗與字級計算行列。Setup 80×25、Diag 100×31、Shell 120×40 或 160×50 是可選範例。自訂支援 20–400 欄、5–180 列。固定模式優先縮小字型，最小 8 px，仍不足時可在終端區捲動。SSH 傳遞 PTY 尺寸，Telnet 在對方同意 NAWS 後通知行列。COM 無法強制改變韌體的顯示模式，請依實際機台選用行列數。
- SSH 可連入已啟用 SSH 的 Windows 主機使用文字 Shell。圖形桌面請按 RDP，填入可到達的主機或既有隧道端點。程式開啟系統 mstsc，Windows 另行詢問密碼。程式不會建立 SSH 隧道、啟用遠端服務或變更防火牆。RDP 視窗獨立運作。
- 勾選「使用 PDU」才顯示電源區。關閉會停止新查詢並保留設定，已送出的實體操作不會被取消。舊版有 PDU IP 而無開關設定時自動開啟。已移除 Profile UI，舊版已另存的組態留在原檔，程式只載入最後一次的設定。

### EFI 鍵盤規則

| 要做的事 | 操作 | 送出的資料 |
|---|---|---|
| 呼叫 Ctrl+P | 點終端後按 Ctrl+P，不用 Enter | 0x10 |
| 單手操作 | 點「Ctrl 一次」，放開再按 P。Esc 取消 | 0x10，隨即解除 |
| 不經實體鍵盤 | 點鍵盤圖示再點 ^P | 0x10 |
| 直送 Ctrl+C、V、F | 終端取得焦點後按 Ctrl+Shift+F12，放開，再按所需的 Ctrl 組合 | Ctrl+C 為 0x03，V 為 0x16，F 為 0x06 |
| 關閉直送 | 再按 Ctrl+Shift+F12 或點「Ctrl 直送」 | 恢復一般複製、貼上、搜尋，斷線自動解除 |

直送模式下單按 P 仍為一般字母。Ctrl 配方向鍵或 F1–F12 使用 xterm 跳脫序列，鍵盤面板可預覽。Ctrl 本身的按下、放開及硬體掃描碼無法以這類字元連線等效傳送。需要實體按鍵狀態、BIOS 圖形畫面或 OS 尚未開機時，請使用 BMC 提供的遠端 KVM。



## 使用

- 開啟時被動掃描可用 COM，無需連線即可讀取已設定的 PDU。勾選送 Enter 只影響手動探測，會對各可開啟的埠傳送 CR。開啟串口本身可能影響部分板子的控制線。
- Serial 為 8N1、無流控。點卡片選埠。綠燈代表近期有接收，橘燈代表 15 秒未收到資料，未必已斷電。已開啟的 COM 自動重試同一埠號。雙擊程式可多開，實體埠仍為獨占。
- SSH 首次請透過其他可信方式核對 SHA-256 十六進位指紋。指紋依「主機:Port」分別記憶，指紋變更時會同時顯示新舊值，僅在確認主機重建或更換金鑰時才信任。優先使用 password。僅提供 keyboard-interactive 時，支援單次、隱藏輸入的 Password 或密碼提示，不支援 OTP 或多因素互動。Telnet 和 PDU HTTP 僅宜使用於可信的隔離網路。
- Ctrl+C 選取時複製，未選取送中斷。右鍵或 Ctrl+V 逐行貼上，Ctrl+F 搜尋。小視窗用左上角按鈕開關設定，字級與貼上間隔可在側欄底部調整。Backspace 預設自動：SSH 送 DEL（0x7F），Serial 與 Telnet 送 BS（0x08），可在終端設定固定。
- 預設輸出到使用者文件下 ConsolePDU/Logs。改完 Log 選項後按「新開 Log」或重新連線。紀錄接收內容，包含設備回顯，分享前請檢查敏感資料。
- %APPDATA%/com.consolepdu.desktop/config.json 保存最後設定，遠端收藏、SSH 和 PDU 的密碼以目前使用者 DPAPI 加密。多開時共用設定，最後一次修改為下次啟動值。複製到其他帳號的密碼無法解密時會清空該欄並提示；設定檔損毀時會改名為 config.corrupt-時間.json 保留，再以預設值啟動。
- PDU 每 5 秒讀取供電。先核對設備與藍框 Port，切電及 AC 重開會要求確認。IP9258 先按「讀取蜂鳴器」才能改變排插聲音設定。HTTP 401 會暫停輪詢，請按「診斷」查看結果。蜂鳴器依賴韌體的 HTML 欄位，無法辨識時停止送出。若顯示待確認，請稍候再查詢，請勿連續操作。新增型號可從 src-tauri/src/pdu.rs 的 PduDriver 和 driver 工廠開始，另更新型號選單及埠數。

## PDU 相容性

選擇型號後填入 IPv4、通訊埠和帳密，按 PDU 面板的重新整理按鈕。編輯連線欄位後會暫停輪詢，手動查詢後恢復。切換型號會清空 IP 和憑證。初次測試建議先查詢並比對實體面板，確認無誤後再用空載插座驗證。

| 選單 | 連線與限制 | AC 重開 |
|---|---|---|
| Aviosys IP9258 | 供電查詢支援 HTTP Basic 和 Digest，預設 TCP 80，固定四路。僅此型號顯示蜂鳴器。 | 1 至 999 秒 |
| NETIO PowerPDU | [JSON API](https://www.netio-products.com/files/M2M-HTTP-JSON_NETIO-API-protocol_v2-6_.pdf)，啟用 netio.json 的讀寫權限。可分開輸入兩組帳密，ID 須由 1 連續編號。 | Action 2，將秒數換算為毫秒 |
| Digital Loggers | [REST API](https://www.digital-loggers.com/rest.html)，須支援 HTTP Digest 和 physical_state 布林陣列。介面 Port 1 對應 API 索引 0。 | 使用設備 cycle |
| APC rPDU2 | [Schneider 文件](https://www.se.com/us/en/faqs/FA156163/)及 [PowerNet 控制表](https://mibs.observium.org/object/PowerNet-PDU/rPDU2OutletSwitchedControlCommand)。只支援已開放 SNMPv2c 的單機 Switched Rack PDU，預設 UDP 161。使用 GETBULK，讀取及寫入 Community 分開填，寫入留空即唯讀。 | 使用設備 Reboot Duration |

NETIO 與 DLI 可選 HTTPS，使用 Windows 信任鏈，憑證須符合 IP。HTTP 與 SNMPv2c 不提供傳輸加密，只在隔離管理網路使用。APC 不支援 SNMPv3、網路串接群組或索引與實體插座不符的機型。畫面按查詢結果顯示最多 128 路，操作前再次檢查數量和目標狀態。逾時時先重新查詢，避免重複切電。設備端群組或排程可能影響其他插座，請先核對設備設定。

## 更新

「檢查更新」會透過 HTTPS 查詢 [GitHub Releases](https://github.com/kenshin1215/ConsolePDU-Releases/releases) 最近 30 筆資料。啟動時預設也會檢查，可在設定關閉。只選比目前版本新的最高正式版 vX.Y.Z，略過草稿和 Pre-release。無須 Git。無外網時可以繼續使用本機功能。

請先儲存未存檔的腳本、中斷 Console、等待 PDU 操作結束，並關閉其他視窗。確認後程式會下載 ConsolePDU.exe 和 .sig，在原 EXE 同目錄寫入暫存檔，核對簽章、檔名及版本，再執行新版啟動自測。通過後將原檔備份為 ConsolePDU.舊版號.bak，再將新檔改成原檔名。目錄需可寫，備份已存在時會停止替換。更新成功後仍需自行關閉舊視窗並重開程式。

更新器不替換 AppData 的 config.json、Log、截圖或已儲存的 TTL。尚未儲存的草稿在退出時會丟失。新檔更名失敗會嘗試還原備份。若要手動回退，先關閉所有視窗，另存新檔並把備份改回原 EXE 檔名。正式 Release 的跨版本下載替換流程仍待實測。

原始碼暫不公開。第三方元件見 [授權聲明](THIRD_PARTY_NOTICES.txt)。

## 編譯

本機 PowerShell 進入專案，執行 .\build.ps1，會套用本機工具鏈並將 EXE 複製至 portable。請先關閉正在使用的舊 EXE。

其他開發機準備 Node.js 22.12+、pnpm、Rust stable x64 MSVC、C++ Build Tools 與 Windows SDK。另一選項為 Rust stable-x86_64-pc-windows-gnu 搭配 WinLibs x64 UCRT 並將 mingw64/bin 加入 PATH。首次下載依賴需要網路。

```powershell
cargo install tauri-cli --version 2.13.1 --locked
pnpm install --frozen-lockfile
cargo tauri build
```

成品 src-tauri/target/release/ConsolePDU.exe。Tauri 不建立安裝程式。GNU 產物目錄可能同時含建置套件自動複製的 WebView2Loader.dll，發行時只帶 EXE。

## 驗證

```powershell
node --test tests/*.test.js
cargo test --manifest-path src-tauri/Cargo.toml --release
pnpm exec vite build --mode layout --outDir layout-dist
node tests/layout.mjs
```

以 portable/ConsolePDU.exe --self-test 可測試 WebView2 初始化、IPC、xterm、PDU 選單與初始鎖定。測試不開啟 COM、不讀取個人設定、不接觸 PDU，成功結束碼為 0，逾時為 5，截圖失敗為 6，啟動回傳錯誤為 7。

包含 Python 實測的開發測試需要 python 指令。版面測試使用 Windows Edge 無頭模式與獨立暫存設定。測試 CSS 視窗大小，未實測所有實體螢幕與 DPI 組合。實機驗收時請先使用空載 PDU Port，核對供電狀態、蜂鳴器及網路設定。SSH PTY、USB 重插、不同 IP9258 韌體仍需目標硬體驗證。
