# t3code-customize

[English](README.md) | [繁體中文](README.zh-TW.md)

在 T3 Code 輸入框下方顯示 5 小時與每週用量、脈絡使用量，以及每秒產生的 token 數。

非官方專案，與 T3 Tools 無關。支援 Linux（AppImage）、macOS 與 Windows 上的 T3 Code（Nightly、Beta 或 Release），包括後端在 WSL 執行的 Windows 桌面版。

## 功能

- **用量計量條**：5 小時與每週額度的使用情況，資料來自 T3 已經向模型供應商取得的額度資訊。所有回報額度的模型供應商都會顯示，前面加上各自的圖示與強調色，目前對話串的排在最前面；也可以設定成只顯示目前的模型供應商。對話串或它的子代理用過、但不回報額度的模型供應商（例如 Antigravity）會標示「Not reported」；撞到額度上限後，改為倒數到重置時間。
- **脈絡使用量**：目前對話串用掉的脈絡。滑鼠移上去可以看到脈絡視窗大小、自動壓縮門檻，以及「立即壓縮」按鈕。
- **每秒 token 數**：上一則回覆的產生速度。滑鼠移上去可以看到該輪耗時與 token 明細。
- **快取命中率**：上一輪的快取命中率。
- **效能指標**：首個 token 時間、首段回答時間，即時、平均與峰值 tokens/s，token 與快取用量，工具耗時與整輪耗時，以及每一輪的模型供應商、模型、推理強度與速度模式。可以顯示在每則回覆下方、輸入框下方（本輪與上一輪，排成一行）、Thread details 側欄，或任意組合。估計值標示 `≈`，無法取得的值顯示 `—`；有哪些指標取決於模型供應商。Codex、Claude Code 與 Antigravity 等 ACP 代理都依串流內容計時。效能明細可以在「最後一輪」、「整個對話串」與「各模型」之間切換；Usage 儀表板的模型明細也會加上各模型的 tok/s、TTFT 與 TTFA。定義見 [docs/performance-metrics.md](docs/performance-metrics.md)。
- **訂閱切換**：同一個模型有多個已登入的訂閱可用時，若目前的訂閱照這個速度會在 5 小時或每週額度重置前用完，會出現像 **Opus 5.5 on Personal →** 的標籤，點一下就把對話串切到額度最充裕的那個訂閱上的同一個模型。每週額度將在一天內重置、卻還剩很多的訂閱也會提示。滑鼠移上去可以看到判斷依據。
- **WSL 主機橋接**（使用 WSL 後端的 Windows Desktop）：WSL 中的代理可以透過 T3 原生的 Linked environments，把需要 Windows 的工作（瀏覽器、Computer Use、GUI 程式或 PowerShell）交給同一台電腦上的 Windows 後端。Desktop 經由 `wsl.exe` 的 stdio 轉送，Windows 後端不必開放網路存取。可在 Environments 地圖上的 **Host bridge** 連線，或在 **Settings > Connections > Local host bridge** 開啟。說明見 [docs/wsl-host-bridge.md](docs/wsl-host-bridge.md)。
- **Antigravity 額度**：**Usage → Limits** 會再次顯示 Antigravity 的額度（Gemini，以及 Claude 和 GPT 共用；5 小時與每週）。T3 Code 0.1.13 不再從 Google 的內部 API 讀取（0.1.12 仍會讀），0.1.14 已自行讀取，所以該組不含這項；這裡改用 Google 支援的 `agy -p "/usage" --output-format json`，不消耗 token。顯示的是 `agy` CLI 登入帳號（`~/.gemini/antigravity-cli`）的額度，可能和 T3 裡登入的帳號不同；在終端機執行一次 `agy` 即可登入。最多每五分鐘讀一次。
- **Credits**：在 Thread details、**Usage → Limits** 和輸入框的額度提示框裡，額度旁邊多一行：Codex 剩餘 credits（「58,547 credits」）、Claude 本月 extra usage 已用金額與上限（「$12.34 / $50.00 this month」），以及 Antigravity 的 AI credits 餘額。Antigravity 用 `agy -p "/credits" --output-format json` 讀取，Google 說明這是唯讀指令、不消耗額度；若結果顯示花掉了一輪對話，就停止讀取直到 T3 重啟。0.1.12 不支援。
- **Antigravity 跨機器同一帳號**：兩台機器登入同一個 Google 帳號的 Antigravity，在 **Usage → Limits** 和 Thread details 只顯示一列，跟 Codex、Claude 帳號一樣。帳號以 agy 登入檔裡 email 的雜湊值辨識；只讀 email，不讀 token。
- **Ctrl+Enter 只做一件事，快捷鍵可以用按鍵反查**：Windows 和 Linux 上，閒置時按 Ctrl+Enter 就是一般送出；「送出並跳下一個 thread」改用 Ctrl+Alt+Shift+Enter，「送出第一則排隊訊息」只在 composer 裡吃 Ctrl+Enter，側邊 thread 列和留言框保有自己的 Ctrl+Enter。舊的快捷鍵設定檔若把新預設排到最前面，會一次性排回原位；你改過的規則不動，原版也照樣讀得了。**Settings → Keybindings** 新增**錄製按鍵**：按下組合鍵就列出所有綁在它上面的功能，標出各自在什麼情境勝出，App 內建的快捷鍵也列出來；只在部分情境才重疊的也會標示。0.1.13 和 0.1.14 沒有這些 Ctrl+Enter 預設，所以只帶排序修復和反查；0.1.12 沒有。
- **macOS 上用 Claude Desktop 裝的最新版 Claude CLI**：Claude 執行檔路徑維持預設時，每次啟動新的 Claude 程序，都會從 Claude Desktop 裝的各份 Claude Code CLI 裡挑版本最新的那份，不管它放在哪個位置。Desktop 還在寫入的那份會跳過；在 Settings 手動指定的路徑照原樣使用；沒有 Desktop 的 CLI 時，照原本的方式找 Claude。這份 CLI 還沒登入的話，從 T3 登入 Claude Code 即可。
- **Windows 上用 Codex app 內附的 Codex**：從 Microsoft Store 安裝的 Codex app 不會把 `codex` 加進 PATH，而且每次 app 更新，資料夾都會換一個。Codex 執行檔路徑維持 `codex` 但 PATH 上找不到時，或路徑指向已被更新移除的 Codex app 資料夾時，T3 會改用目前安裝的最新版 Codex app 內附的 CLI。PATH 上找得到 `codex`，或設定成其他路徑時，照原本的方式使用。
- **Limits 裡跨 T3 Code 版本仍算同一個帳號**：只要有一台機器同時回報某帳號的 email 和憑證指紋，其他只回報這個指紋的機器（例如還在舊版 T3 Code 的機器）就會併進同一列，不會多出第二個帳號。
- **使用自己的轉錄伺服器**（0.1.18）：在 **Settings → Voice → External transcription server** 填入 OpenAI 相容的伺服器（`/v1/audio/transcriptions`），語音輸入就會交給它轉錄，不用環境本機的語音模型。填好位址後，可以從伺服器提供的模型裡選一個。每個環境各自設定，只有該環境需要連得到伺服器。開啟 **Share with other devices** 後，所有選擇用該環境轉錄的裝置都能使用，包含手機 app；關閉時只有執行該環境的 T3 Code app 能用，其他裝置使用該環境本機的語音模型。說話時，目前聽到的內容會顯示在輸入框上方；停止後會把整段錄音再轉錄一次，放進草稿的是這份結果。為了即時顯示，目前這段話大約每 1.2 秒會重送一次，按分鐘計費的伺服器每次都會計費；關閉 **Settings → Voice → Streaming transcription** 就只送出完整錄音。即時文字需要客製版的桌面或網頁 app，手機 app 只會顯示最後結果。伺服器出錯時會說明是哪一台、什麼原因，不會自動改用其他模型。
- **Sub threads 清單**：Thread details 會列出這個對話串的代理開啟、而且你可以直接對話的 sub threads，包含其他已連線機器上的（例如經由主機橋接的 Windows）。只列出曾經或正在要求你核准、回答的，正在等你的排最前面；其他只是自己跑完任務的，收合在 **Never asked you** 底下。以前它們和代理混在 **Lineage** 裡，閒置的常常看不到。在 Thread details 選單隱藏這一區，它們就會回到 Lineage。
- **核准卡顯示命令**：Antigravity 要求核准時，會顯示它要執行的命令，不再只有「Ran command」。代理沒有送出命令時，核准卡會直接說明。哪些動作需要核准不變。
- **客製版控制項**：視窗標題與 **Settings > About** 會標示「(Customized)」；**Settings > About > Restart** 可以重新載入視窗、重新啟動 T3 Code，或在後端卡住時強制重啟；WSL 後端會顯示 runtime 安裝與啟動進行到哪一步。
- **保留官方更新**：T3 Code 與模型供應商的更新照原版一樣提示、一樣可以安裝。更新 T3 Code 會換掉官方 App，所以安裝前會先說明更新後會開啟什麼；Windows 搭配 WSL runtime 時，會先重新建置客製版再開啟。

客製版沿用官方 App 的原生相依套件與 T3 Connect 公開設定。Windows 簽章變動與平台限制說明如下。

## 支援的 T3 Code 版本

版本分成兩種，彼此獨立：

- **T3 Code 版本**（例如 0.1.13）：你安裝的官方版本。
- **補釘版本**（例如 1.0.0）：這些 patch 的發佈版本。每次補釘發佈都涵蓋所有支援的 T3 Code 版本，所以更新補釘後，拿到的就是適用你目前 T3 Code 的最新補釘。

**Settings > About** 會同時顯示兩者，例如 `0.1.12 (Customized 1.0.0)`；`t3code-customize status` 也會。補釘發佈的 tag 是 `release-<補釘版本>`；`1.0.1-alpha.1` 這類版本還在試用，尚未確認。

每個支援的 T3 Code 版本在 `patches/<T3 Code 版本>/` 各有一組；工具會讀取已安裝 T3 Code 對應的 upstream commit，自動選用相符的那一組。會持續更新最近五個正式版的補釘；更舊的版本（例如 0.1.12）會從仍收錄它的最新 release tag 取得（0.1.12 是 `release-1.2.0`）。

| T3 Code | Patch 組 | 差異 |
| --- | --- | --- |
| 0.1.18 | `patches/0.1.18` | 沿用 0.1.17 的省略項目（0020、0021、0023）。0008 在輸入框和 Thread details 顯示 GitHub Copilot 的每月方案額度。開啟「Keep running in tray」後，仍可重新啟動並交由啟動器接手更新。只有這一組包含 0030 和 0032，因為它們依賴此版本的語音程式碼。 |
| 0.1.17 | `patches/0.1.17` | 沿用 0.1.16 的省略項目（0020、0021），另省略 0023。官方已依目前登入的 Antigravity 帳號整合跨機器的額度（pingdotgg/t3code#55404）。0008 保留 Thread details 可收合的額度群組，0017 會等官方更新準備完成才交給啟動器，0024 保留任意順序搜尋快捷鍵的功能。 |
| 0.1.16 | `patches/0.1.16` | 跟 0.1.14 一樣不含 0020 和 0021。這個版本的核准卡已會顯示 Antigravity 的命令，所以 0016 只補「agent 沒送命令」的提示；它新增的 **Show usage consumed** 設定也會讓 0008 在 composer 和 Thread details 的列改顯示已用量 |
| 0.1.15 | `patches/0.1.15` | 跟 0.1.14 一樣不含 0020 和 0021 |
| 0.1.14 | `patches/0.1.14` | 不含 0020 和 0021：這個版本已內建（pingdotgg/t3code#47750、#47811），列在該組的 `upstream.txt` |
| 0.1.13 | `patches/0.1.13` | |

沒有專屬 patch 組的版本，會從最接近的較舊版本那組開始建置。如果那些 patch 套不上去，請見〈nightly 更新讓 patch 失效時〉；移植完成後會另存成新的一組，舊的那幾組都會保留。

## 安裝

請先安裝 T3 Code（Nightly、Beta 或 Release）。需要 Git、Python **3.10 以上**、網路連線，以及約 **6 GB** 的可用空間。工具會使用 upstream 在 `engines.node` 指定的 Node 版本；如果系統上的 Node 版本不同，會另外下載一份經過校驗和驗證的私用版本。第一次建置約需 5 到 15 分鐘，視電腦效能而定。

> 0.1.13 的 patch、WSL runtime 與 macOS 的 `boot.cjs` 方式目前在 `wsl-runtime` 分支，`main` 還是較舊的版本，所以下面的指令都指定了分支。

### Windows（PowerShell）

安裝 Git for Windows 與 Python，並確認 `git` 和 `python.exe` 在 PATH 中。複製本儲存庫後直接用 Python 執行，不需要 Git Bash，也不需要系統管理員權限：

```powershell
git clone --branch wsl-runtime https://github.com/acqxi/t3code-customize.git
cd t3code-customize
python .\t3code-customize build
```

如果安裝在非預設位置，請傳入**已安裝的執行檔**，不是 NSIS 安裝程式：

```powershell
python .\t3code-customize build --app 'C:\Apps\T3 Code\T3 Code (Nightly).exe'
```

也可以執行儲存庫裡的 `install.ps1`，它會把本儲存庫複製到工具的私用資料夾並進行建置。用 `-App` 指定執行檔，目前請加上 `-Branch wsl-runtime`。它不會更改執行原則。

### 後端在 WSL 執行的 Windows 桌面版（Windows 端不需要 Python、Git 或 Node）

如果你的 Windows 版 T3 Code 後端在 WSL 中執行，請**在 WSL 裡**執行工具，並確認可以呼叫 Windows 互通功能（`powershell.exe`）。JavaScript 與 Linux runtime 在 WSL 中建置；檔案複製、雜湊計算、執行檔的完整性資源與「開始」功能表捷徑則透過 Windows PowerShell 處理：

```sh
git clone --branch wsl-runtime https://github.com/acqxi/t3code-customize.git
cd t3code-customize
python3 ./t3code-customize build --target windows
```

工具會在 Windows 的 `%LOCALAPPDATA%\Programs` 底下尋找安裝位置（其他位置請傳入 `--app '/mnt/c/.../T3 Code (Beta).exe'`）。WSL 需要 `git`、`python3` 與網路連線，且必須是 x64。建置時會把 App 複製到 `%LOCALAPPDATA%\t3code-customize\builds`，用同一組 patch 重新產生 `resources/wsl-runtime.tar.gz` 與它的 `.sha256`，並在「開始」功能表加入 **T3 Code (Customized)**。已安裝的 App 和它的 WSL runtime 都不會被修改。客製版第一次啟動時，會把自己的 runtime 安裝到獨立的 `~/.t3/wsl-runtime/sha256-…` 資料夾，跟原版的並存。

兩個 App 共用同一份 T3 設定檔（帳號、設定、專案、對話串），所以開啟客製版前請先完全結束原版。`t3code-customize check` 會以唯讀方式回報目前發行版中執行的 runtime、專案與對話串數量，以及每個模型供應商最近完成的一輪；切換前後各執行一次即可比對。

### Linux 與 macOS

```sh
export T3_CUSTOMIZE_BRANCH=wsl-runtime
bash -c "$(curl -fsSL https://raw.githubusercontent.com/acqxi/t3code-customize/wsl-runtime/install.sh)"
```

也可以複製本儲存庫後執行 `python3 ./t3code-customize build`。放在 `~/Applications`、`~/Downloads` 及其他標準搜尋資料夾的 AppImage 會自動找到。其他路徑請傳入 `--app /path/to/T3-Code.AppImage`。舊的 `--appimage` 參數仍可使用。

### 啟用統計

建置成功後，**完全結束 T3 Code**。從 Windows「開始」功能表、Linux 應用程式選單或 macOS 的 Spotlight 開啟 **T3 Code (Customized)**，然後開啟 **Settings > Appearance > Stats for nerds**。

客製版開啟後是一般的 T3 Code 主畫面，不會跳出另外的設定精靈。找不到開關的話，請自行打開 Settings 搜尋 **Stats for nerds**。這個開關預設是關閉的。開啟後，統計會顯示在輸入框下方與每則回覆下方；能顯示哪些數值，取決於模型供應商與對話內容。同一個設定區塊裡，每個指標和每個顯示位置都有各自的開關。客製版的視窗標題結尾會加上「(Customized)」，方便跟原版區分。

**Settings > About > Restart** 可以重新載入視窗、重新啟動 T3 Code，或在後端卡住時強制重啟。在 WSL 中建置的版本，重新啟動後會開啟最新的客製版建置；用 Windows 的 Python 或在 Linux 上建置的，重新啟動後仍是目前執行的那份建置。WSL runtime 安裝與啟動期間，設定裡的 WSL backend 那一列與 Environments 地圖上的卡片會顯示目前進行到哪一步。

指令包裝程式在 Linux 位於 `~/.local/bin`，在 Windows 位於 `%LOCALAPPDATA%\t3code-customize\bin`。如果它不在 PATH 中，請把該資料夾加入 PATH，或在儲存庫資料夾中執行 `python t3code-customize <指令>`（Linux 用 `python3`）。

macOS 請從 Spotlight、Launchpad 或 `~/Applications` 開啟 **T3 Code (Customized)**。設定方式、日常使用，以及為什麼是把 patch 載入你的 App 而不是重新建置，請見 [macOS 說明](docs/macos.md)。工具會在 `/Applications` 與 `~/Applications` 尋找 `T3 Code (Nightly).app`、`T3 Code (Beta).app` 與 `T3 Code.app`；其他位置請用 `--app "/path/to/T3 Code (Beta).app"` 指定一次。2026 年 11 月 25 日之後的版本擋掉了啟動器的啟動掛鉤，這時工具會改在 App 的 `boot.cjs` 加一行，之後不管從哪裡開啟 T3 Code 都是客製版，也就不需要另外的啟動器（[詳細說明](docs/macos.md#releases-with-the-inspect-fuse-off)）。

## 更新

### 1. 先確認是哪一種情況

每台機器分開判斷，指令也要在**要更新的那台**執行。T3 Code 可能同時顯示好幾台（Environments 地圖會列出，例如兩台電腦各有自己的 WSL 發行版），每台有各自的 T3 Code 版本、儲存庫與建置。

看 **Settings > About** 的 T3 Code 版本，再對照〈[支援的 T3 Code 版本](#支援的-t3-code-版本)〉裡的 patch 組（目前是 **0.1.13** 到 **0.1.18**）。

| 已安裝的 T3 Code | 情況 |
| --- | --- |
| 比所有 patch 組都舊，或你想升級到 T3 Code 新版 | **A**：先更新官方 App，再更新 patch |
| 有對應的 patch 組 | **B**：只更新 patch |

比所有 patch 組都舊的 T3 Code 拿不到新補釘，要做 A。想用的 T3 Code 比最新的 patch 組還新時，請見〈[nightly 更新讓 patch 失效時](#nightly-更新讓-patch-失效時)〉。

不論哪一種，先注意：

- **結束或重新啟動 T3 Code 會中斷它的後端正在執行的工作階段**，請先等工作跑完。
- 在 **T3 Code 以外**的終端機執行工具；T3 Code 內建的終端機會跟著它一起關閉。
- 建置不會影響執行中的 T3 Code，只有步驟寫到時才需要關閉它。

模型供應商（Codex、Claude Code 等）的更新不會動到客製內容：T3 Code 提示時直接安裝即可，不必重新建置。

### 2. 照你的主機操作

#### 後端在 WSL 執行的 Windows 桌面版

**A. 更新 T3 Code 與 patch**

在 T3 Code (Customized) 出現更新時：

1. 在側欄的更新按鈕或 **Settings > About** 下載，再按 **Install**。確認視窗會說明更新後會重新建置客製版。
2. T3 Code 會關閉，執行官方安裝程式，再開一個主控台視窗重新建置（需要幾分鐘）。不要關掉那個視窗，關掉就會開啟原版。
3. 完成後會自動開啟新版的 T3 Code (Customized)。重新建置失敗時，主控台視窗會停留兩分鐘顯示錯誤，接著跳出同樣內容的說明並開啟原版，資料都還在。錯誤也會存到 launcher 旁的 `last-error.txt` 和建置日誌結尾。在 WSL 發行版執行 `t3code-customize` 可以再試一次。WSL 記憶體不足時，從 WSL 啟動 Windows 程式可能暫時失敗，工具會先重試幾次才放棄。

如果是在原版裡更新的，關閉它，再從「開始」功能表開啟 **T3 Code (Customized)**，它會詢問是否現在重新建置。

手動更新（例如目前的客製版還不會提供更新）：

1. 關閉所有 T3 Code 視窗，原版與客製版都要關。
2. 在 Windows 安裝官方新版：從 [T3 Code releases](https://github.com/pingdotgg/t3code/releases) 下載 `T3-Code-<版本>-x64.exe` 並執行。安裝完如果自動開啟原版，請再關掉。
3. 開啟 Windows Terminal，進入當初建置用的 WSL 發行版（`wsl -l -v` 可列出）。
4. 執行 `t3code-customize`，等到出現 `Done in … min: T3 Code <版本> …`。
5. 執行 `t3code-customize status`：**Customized build** 要是新版本，**Next launch opens** 要是 `customized build`。
6. 從「開始」功能表開啟 **T3 Code (Customized)**。第一次啟動會安裝新的 WSL runtime。

**B. 只更新 patch**

1. 開啟 Windows Terminal，進入當初建置用的 WSL 發行版。
2. 執行 `t3code-customize`。結束時會顯示 `Done in … min`；沒有新內容則顯示 `Already up to date`。
3. 執行 `t3code-customize status`：**Customized build** 要是新的建置時間，**Next launch opens** 要是 `customized build`。
4. 等執行中的工作跑完，在 T3 Code (Customized) 開啟 **Settings > About > Restart**，按 **Restart T3 Code** 旁的 **Restart** 並確認。它會關閉 T3 Code，再自動開啟新的建置；第一次啟動會安裝新的 WSL runtime。

   後端卡住時改用 **Hard restart**。不要用 **Reload**，它只重新載入視窗，仍是舊的建置。如果執行中的是原版 T3 Code，就沒有 Restart 區塊：請關閉所有 T3 Code 視窗，再從「開始」功能表開啟 **T3 Code (Customized)**。

#### Windows（PowerShell）

如果 `t3code-customize` 不在 PATH 中，請改用 `& "$env:LOCALAPPDATA\t3code-customize\bin\t3code-customize.cmd"`。

**A. 更新 T3 Code 與 patch**

1. 在客製版或原版讓 T3 Code 自己更新。更新後開啟的是原版。
2. 關閉所有 T3 Code 視窗。
3. 開啟 PowerShell，執行 `t3code-customize`，等到出現 `Done in … min: T3 Code <版本> …`。
4. 執行 `t3code-customize status`，確認版本與 `customized build`。
5. 從「開始」功能表開啟 **T3 Code (Customized)**。

**B. 只更新 patch**

1. 開啟 PowerShell，執行 `t3code-customize`。
2. 執行 `t3code-customize status`，確認建置時間與 `customized build`。
3. 關閉所有 T3 Code 視窗。這裡不能用設定裡的 **Restart**，它重新開啟的是目前執行的那份建置。
4. 從「開始」功能表開啟 **T3 Code (Customized)**。

#### macOS

如果 `t3code-customize` 不在 PATH 中，請改用 `~/.local/bin/t3code-customize`。

**A. 更新 T3 Code 與 patch**

1. 照平常讓 T3 Code 自己更新。做完後面的步驟之前，開啟的是原版；使用 `boot.cjs` 方式時，更新會換掉加上去的那一行。
2. 開啟「終端機」，執行 `t3code-customize`，等到出現 `Done in … min: T3 Code <版本> …`。
3. 執行 `t3code-customize status`，確認版本與 `customized build`。
4. 完全結束 T3 Code（Cmd+Q），再依工具最後幾行的說明開啟：`boot.cjs` 方式照平常開啟，否則開 **T3 Code (Customized)**。

**B. 只更新 patch**

1. 開啟「終端機」，執行 `t3code-customize`。
2. 執行 `t3code-customize status`，確認建置時間與 `customized build`。
3. 完全結束 T3 Code（Cmd+Q），再依工具最後幾行的說明開啟。

權限與疑難排解請見 [macOS 說明](docs/macos.md)。

#### Linux 桌面版（AppImage）

**A. 更新 T3 Code 與 patch**

1. 讓 T3 Code 自己更新，或關閉它再換掉 AppImage。
2. 在終端機執行 `t3code-customize`，等到出現 `Done in … min: T3 Code <版本> …`。
3. 執行 `t3code-customize status`，確認版本與 `customized build`。
4. 關閉 T3 Code，再從應用程式選單開啟 **T3 Code (Customized)**。

**B. 只更新 patch**

1. 在終端機執行 `t3code-customize`。
2. 執行 `t3code-customize status`，確認建置時間與 `customized build`。
3. 關閉 T3 Code，再從應用程式選單開啟 **T3 Code (Customized)**。

#### 只執行 T3 Code 後端的主機（SSH、VPS）

不支援：工具只修改桌面 App 與它內含的 WSL runtime。請照當初的安裝方式更新那台的 T3 Code；那個後端維持原版，所以它的對話串不會有由客製伺服器測量的數值。

### 3. 在 T3 Code 裡確認

- **Settings > About** 顯示版本與「(Customized)」。
- 使用 WSL runtime 時，`t3code-customize check`（唯讀）會顯示 `Running runtime: … (customized, …)` 與 `Windows desktop: customized`。

### 結果不對時

- **開啟的是原版**：上次建置之後官方 App 又更新了，再執行一次 `t3code-customize`。不會遺失任何東西。
- **補釘還是舊的**：比對 `t3code-customize status` 的 `Patches here` 與 `Customized build`。不一樣就重新建置，再重新啟動 T3 Code (Customized)。
- **顯示 `Already up to date`，但應該有新的 patch**：儲存庫在別的分支。`cat ~/.local/bin/t3code-customize` 會顯示儲存庫位置（`install.sh` 用 `~/.local/share/t3code-customize/repo`，`install.ps1` 用 `%LOCALAPPDATA%\t3code-customize\repo`）。如果是從本儲存庫複製的，在該資料夾執行：

  ```sh
  git fetch origin
  git switch wsl-runtime
  ```

- **沒有更新可裝，或顯示自動更新已停用**：這份建置或啟動器比這項修改舊。執行一次 `t3code-customize`，關閉 T3 Code，再從「開始」功能表開啟 T3 Code (Customized)。想手動更新，請看你的主機那一節的手動步驟。

## nightly 更新讓 patch 失效時

upstream 變動很快，有時 nightly 會改到 patch 動到的程式碼。這時可以：

- 如果有安裝 Claude Code 或 Codex，工具會當場提議讓它們幫你移植 patch。
- 或等本儲存庫跟上之後，再執行一次 `t3code-customize`。
- 或請任何 coding agent 依照 [AGENTS.md](AGENTS.md) 處理本儲存庫。

這段期間，你現在的 T3 Code 都能照常使用。

## 運作方式

T3 Code 是開放原始碼軟體（MIT）。本儲存庫包含一支腳本，以及每個功能各一個 patch（[清單見下方](#patch-清單)）。腳本會：

1. 讀取已安裝的 App：它對應的 upstream commit，以及 T3 Connect 需要的公開設定，
2. 把 patch 套用到該 commit 並執行測試，
3. 重新建置 web、伺服器與桌面版的 JavaScript，
4. 在 Linux 與 Windows 上，把建置結果覆蓋到 App 的副本，並逐位元組檢查封存檔中沒變動的項目，
5. 在 Windows 上，更新副本中 Electron 內嵌的封存檔完整性中繼資料，
6. 在 WSL 中為 Windows 建置時，同時重新產生 WSL runtime 封存檔，並保留其中的原生檔案。

有獨立 `server.asar` 的 Windows 版，兩個封存檔都會套用 patch。Linux 使用合併的 `app.asar`。原生函式庫與未封裝的檔案都從已安裝的 App 複製，不會重新編譯替代的二進位檔。

macOS 上不會複製也不會重新簽署，所以 App 會保留簽章、鑰匙圈存取權、密碼金鑰與自動更新。啟動器會用啟動掛鉤開啟你自己的 T3 Code App，在任何 App 程式碼執行前載入重新建置的套件，再關閉掛鉤。用其他方式開啟 T3 Code 就是原版。關閉了 inspect fuse 的版本，則改在 `app.asar` 內的 `boot.cjs` 加一行來載入同樣的套件；這是對 App 唯一的改動，`uninstall` 會把它移除。

所有作業都在你的電腦上進行。建置不會修改你的 T3 資料，也不會修改已安裝的 App；唯一的例外是上面提到、關閉了 inspect fuse 的 macOS 版本裡 `boot.cjs` 那一行。客製版跟原版使用同一份 T3 設定檔，切換前請先結束原版。

## Patch 清單

`patches/<T3 Code 版本>/` 的每一組都是相同的 patch，依此順序套用。每個 patch 都附有自己的測試（列在 `checks.json`）以及所有 web 語系的字串；後面的 patch 建立在前面的 patch 之上。

| Patch | 功能 | 主要修改 |
| --- | --- | --- |
| 0001 | Stats for nerds：輸入框下方的統計列、回覆的 tokens/s 與開關 | Claude 與 Codex adapter、輸入框 |
| 0002 | 用量額度：背景輪詢、跨重置合併、依擷取時間排序 | 伺服器端模型供應商、provider-core |
| 0003 | 脈絡視窗：自動壓縮門檻與 **Compact now** | 輸入框 |
| 0004 | 訂閱切換標籤 | 輸入框 |
| 0005 | 效能指標：每輪計時的資料定義，以及 Claude、Codex、ACP 的計時器 | contracts、provider-core、adapter |
| 0006 | 效能指標顯示在輸入框下方、每則回覆下方與明細格 | web |
| 0007 | Appearance 裡的 Stats for nerds 設定、顯示位置、Thread details 的 **Turn performance** | web 設定、Thread details |
| 0008 | 輸入框與 Thread details 顯示所有模型供應商的用量額度，可選顯示剩餘或已用，0.1.17 起保留可收合的群組，0.1.18 支援 Copilot 每月額度 | web |
| 0009 | 效能明細格的最後一輪、整個對話串與各模型檢視 | web |
| 0010 | Usage 儀表板模型明細的效能欄位 | 伺服器、web |
| 0011 | 「(Customized)」標題標記 | 桌面版、web |
| 0012 | **Settings > About** 的 Restart 區塊 | 桌面版、web |
| 0013 | Connections 與 Environments 地圖上的 WSL runtime 狀態 | 桌面版、web |
| 0014 | WSL 主機橋接：輔助程式、原生連結路徑與 Desktop 監管程式 | 伺服器、桌面版、shared |
| 0015 | Connections 與 Environments 地圖上的 WSL 主機橋接控制項 | web、client-runtime（0.1.17–0.1.18） |
| 0016 | 核准卡顯示代理要執行的命令；upstream 修好 [#39824](https://github.com/pingdotgg/t3code/issues/39824) 後即可移除 | provider-acp、Antigravity adapter、web |
| 0017 | 在客製版安裝官方更新：說明更新後會開啟什麼；Windows 搭配 WSL 時先重新建置再開啟 | 桌面版、web |
| 0018 | 提及機器與連結卡片會直接使用既有連結，例如 WSL 主機橋接 | 伺服器、web、client-runtime |
| 0019 | Thread details 的 Sub threads 清單，跨已連線的機器 | web、client-runtime、server、contracts |
| 0020 | 用 Google 支援的 agy CLI `/usage` 讀取 Antigravity 額度，取代 Google 的內部 API（0.1.12 會讀，0.1.13 已不讀）；0.1.14 已恢復顯示，該組不含 | server、shared |
| 0021 | Codex thread 在新開、resume、fork 時就套用選定的 reasoning effort；Codex 會忽略高於 thread 載入時的 turn effort。0.1.14 已內建修正，該組不含 | server |
| 0022 | 額度旁顯示 Credits：Codex 剩餘 credits、Claude extra usage 本月已用與上限、Antigravity AI credits 餘額（`agy -p "/credits"`，只接受沒花掉對話輪次的結果）；0.1.12 不含 | web、server、contracts、provider-core、shared |
| 0023 | Antigravity 跨機器同一帳號：額度帶上 agy 登入檔裡 email 的雜湊值。0.1.17 已由官方依目前登入帳號比對，省略此 patch | server |
| 0024 | 快捷鍵：Windows/Linux 閒置時 Ctrl+Enter 只送出、遷移過來的設定維持預設順序、標出條件重疊，Settings → Keybindings 可錄製按鍵反查（含內建快捷鍵）；Ctrl+Enter 預設從 0.1.15 起調整，0.1.12 沒有 | web, server, shared |
| 0025 | Claude（macOS）：預設執行檔改用 Claude Desktop 安裝的最新版 CLI | server |
| 0026 | Codex（Windows）：PATH 上沒有 `codex`，或設定的 Codex app 資料夾已不存在時，改用已安裝 Codex app 內附的 CLI | server |
| 0027 | 用量額度：只回報帳號憑證指紋的機器，併入該指紋所屬 email 的那一列 | shared |
| 0028 | 用量額度：檢查在讀到登入資訊前就失敗時，保留額度的同時也保留帳號 email；沒有 email 的回報，會併入同一 workspace 唯一已知的帳號 | provider-core、shared |
| 0029 | 預覽：專案動作的預覽網址若在區域網路的其他主機（10/8、172.16/12、192.168/16）也會檢查，等候回應 3 秒；設定的網址沒有回應時，列為「無回應」而不是消失；0.1.12 不含 | web、server、contracts、shared |
| 0030 | 語音：環境可以把錄音送到你自己的 OpenAI 相容轉錄伺服器，並選擇要不要分享給其他裝置；模型從伺服器回報的清單裡選；只有 0.1.18 包含 | web、server、client-runtime、contracts |
| 0031 | WSL 主機橋接：橋接關閉時仍認得保留的連結，重新啟用不必再配對 | web |
| 0032 | 語音：說話時在輸入框上方顯示目前聽到的內容，使用自己的轉錄伺服器也可以；依賴 0030，所以只有 0.1.18 包含 | web、server、contracts |

指標定義見 [docs/performance-metrics.md](docs/performance-metrics.md)，主機橋接的設計見 [docs/wsl-host-bridge.md](docs/wsl-host-bridge.md)。

## 指令

```text
t3code-customize             更新 patch，並針對已安裝的 T3 Code 建置
t3code-customize status      顯示下次啟動會開哪個版本
t3code-customize check       唯讀：執行中的 runtime、資料數量、各模型供應商最近的統計
t3code-customize off | on    在原版與客製版之間切換
t3code-customize uninstall   移除工具、啟動器、建置結果與快取
```

## 注意事項

- **回報問題**：向 T3 Code 回報任何問題前，請先執行 `t3code-customize off`，重新開啟並確認原版也會發生。客製功能的問題請回報到這裡。
- **macOS**：從啟動器開啟 T3 Code 時才會套用客製功能。如果 T3 Code 已經在執行，啟動器只會把它帶到前景。關閉了啟動掛鉤（`--inspect-brk`）的版本，只要 asar 完整性檢查也是關的，就會改用 `boot.cjs` 那一行；兩者都擋住的話，建置會停下來並說明原因。
- **Windows 簽章**：更新內嵌封存檔的雜湊值會改動副本的執行檔，因此它不再有官方的 Authenticode 簽章。這是本機的客製副本，不是有簽章、可散佈的安裝程式。
- **Windows WSL 環境**：在 WSL 中建置（`--target windows`）時，Windows 原生伺服器與內嵌的 WSL runtime 都會套用 patch。用 Windows 的 Python 建置時，只會修改原生伺服器，WSL runtime 維持原版（Windows 上無法建置 Linux 單一執行檔）。
- **處理器架構**：私用 Node 下載支援 x64 與 arm64。請在與已安裝 App 相同的架構與平台上建置；唯一的例外是 Windows 桌面版也可以在 WSL 中建置。
- **Linux 與 macOS 的檔案位置**：資料與建置結果在 `~/.local/share/t3code-customize`，原始碼與記錄檔在 `~/.cache/t3code-customize`。
- **Windows 的檔案位置**：資料與建置結果在 `%LOCALAPPDATA%\t3code-customize`，原始碼與記錄檔在其中的 `cache` 子資料夾。在 WSL 中建置時，建置結果與啟動器狀態同樣在這裡，原始碼、記錄檔與設定則留在 WSL 中（`~/.cache/t3code-customize`、`~/.config/t3code-customize`），指令位於 `~/.local/bin/t3code-customize`。

## 開發檢查

```sh
python -m unittest discover -s tests -v
python t3code-customize verify            # 驗證每一組 patch
python t3code-customize verify --patch-set 0.1.13
```

Linux 請用 `python3`。第一個指令用測試資料驗證 App 配置、分離與合併的封存檔、更新後的回退、檔案鎖、指令包裝程式與完整性中繼資料。在 Windows 上還會測試實際的 PE 資源 API。第二個指令會把所有 patch 套用到基準 commit，並執行 `checks.json` 中的所有測試與型別檢查；它會下載 upstream 原始碼與相依套件。

CI 會在 Linux、macOS 與 Windows 上執行平台測試，並在 Linux 與 macOS 上驗證 upstream patch。測試資料的驗證與實際桌面啟動、模型供應商整合的驗證是分開進行的。

## 授權

MIT，與 T3 Code 相同。
