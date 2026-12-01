# HadePanda｜brHades × Pandas 雲端自主開發

## 專案目標與最高原則

以 `AoShinRO/brHades` 為唯一核心基底，保留 brHades 原有架構、自訂功能及既有修改；選擇性移植 `PandasWS/Pandas` develop 的指定功能。禁止以 Pandas 整套覆蓋 brHades。所有移植項目均須完成架構比對、相依性分析、實作及驗證，不能以文件複製或空殼指令視為完成。

本文件是本專案唯一正式說明及進度資料庫。跨對話恢復一律先讀取本文件及核對 GitHub 實際檔案、分支與 Commit；聊天內容不構成完成證據。

## 儲存庫與分支

| 用途 | 儲存庫 | 分支 |
|---|---|---|
| 核心基底 | [AoShinRO/brHades](https://github.com/AoShinRO/brHades) | `main` |
| 正式進度紀錄 | [forever5206526/HadePanda](https://github.com/forever5206526/HadePanda) | `main` |
| Pandas 功能參考 | [PandasWS/Pandas](https://github.com/PandasWS/Pandas) | `develop` |

## 核心基底初始核對

核對日期：2026-11-30

- brHades 預設分支：`main`
- 核對到的 brHades HEAD：`cffe264644a32e059a505d744587c1e696c67ac0`
- HEAD 提交：`Fix badge links in README.md (#239)`
- HEAD 提交時間：2026-08-26 15:56:14 UTC
- brHades 根目錄包含 `brHades.sln`、`CMakeLists.txt`、`src/`、`db/`、`conf/`、`npc/`、`sql-files/`、`tools/`。
- `src/` 包含 `char/`、`common/`、`config/`、`custom/`、`login/`、`map/`、`tool/`、`web/`。
- `.github/workflows/` 已有 clang、CMake、GCC、MSBuild、build modes、packet versions、VIP 及 NPC DB validation 工作流程。
- `doc/` 已有 `atcommands.txt`、`script_commands.txt`、`mapflags.txt`、`item_bonus.txt` 等對應文件，後續必須以實際內容比對，不能假定缺少功能。
- 核心開發 Fork 已建立為 `forever5206526/brHades`，目前已核對其 `main` 可讀取，且本專案後續修改以該 Fork 的 `main` 為準；上游 `AoShinRO/brHades` 仍為來源基底，不得將 Fork 的提交描述成已合併至上游。

## Pandas 五份官方文件讀取紀錄

以下五份 develop 文件已於 2026-11-30 透過 GitHub 來源完整讀取，取得完整文字內容並確認檔案長度。讀取完成不等於功能已移植。

| 官方文件 | 行數 | 字元數 | 讀取狀態 | 移植狀態 |
|---|---:|---:|---|---|
| [pandas_atcommands.txt](https://github.com/PandasWS/Pandas/blob/develop/doc/pandas_atcommands.txt) | 89 | 1,876 | 已完整讀取 | 尚未完成逐項程式碼對照 |
| [pandas_script_commands.txt](https://github.com/PandasWS/Pandas/blob/develop/doc/pandas_script_commands.txt) | 3,463 | 82,839 | 已完整讀取 | 尚未完成逐項程式碼對照 |
| [pandas_events.txt](https://github.com/PandasWS/Pandas/blob/develop/doc/pandas_events.txt) | 1,266 | 25,067 | 已完整讀取 | 尚未完成逐項程式碼對照 |
| [pandas_mapflags.txt](https://github.com/PandasWS/Pandas/blob/develop/doc/pandas_mapflags.txt) | 310 | 6,502 | 已完整讀取 | 尚未完成逐項程式碼對照 |
| [pandas_bonus.txt](https://github.com/PandasWS/Pandas/blob/develop/doc/pandas_bonus.txt) | 355 | 8,011 | 已完整讀取 | 尚未完成逐項程式碼對照 |

初步辨識到的文件主題：
- 管理指令：光環及 Laphine 資料庫相關管理指令等。
- 腳本指令：角色朝向、銀行、副本玩家數、背包／倉庫索引操作、快捷鍵、裝備租期、狀態檢查、批次腳本執行等。
- 事件標籤：物品、技能、裝備、交易／倉庫、隊伍／公會、狀態計算及即時 Express／Filter 事件等。
- 地圖標記：noautoloot、notoken、nocapture、nomail、倍率／傷害上限、nopet、nohomun、nomerc、noattack 等。
- 效果調整器：復活回血、技能距離、技能前置條件解除、狀態條件傷害、最終種族／類型傷害及最大 HP 承傷限制等。

## Visual Studio 驗收規格

正式建置環境只採用 Visual Studio，目標為 VS2019、VS2022、VS2026。每個版本必須完成以下四種 x64 組態的 Clean + Rebuild：

| Visual Studio | Debug PRE | Debug RE | Release PRE | Release RE |
|---|---|---|---|---|
| VS2019 | 未執行 | 未執行 | 未執行 | 未執行 |
| VS2022 | 未執行 | 未執行 | 未執行 | 未執行 |
| VS2026 | 未執行 | 未執行 | 未執行 | 未執行 |

總計 12 次完整重建。任何未實際執行的組態不得標記通過。需要同時提供本機 PowerShell 重建腳本及可在 fork 執行的 GitHub Actions Windows 矩陣，保存每格建置紀錄。

## 已完成工作

1. 建立本正式進度庫 README 作為唯一進度紀錄入口。
2. 核對正式進度庫 `main`，初始提交為 `f2989ed1d2986b94d47ff01f54dac74ec52771d6`（Initial commit）。
3. 核對 brHades `main` 的 HEAD、根目錄結構、主要原始碼目錄及既有工作流程。
4. 完整讀取上述五份 Pandas 官方文件並記錄行數、字元數及初步功能範圍。

## 尚未完成工作與執行順序

### A. 核心開發 Fork 與分支
- [x] 已建立可用的核心開發 Fork：`forever5206526/brHades`。
- [x] 已核對核心 Fork 目前只保留 `main` 分支；正式進度庫 `forever5206526/HadePanda` 目前也只保留 `main` 分支。
- [ ] 持續核對 Fork 與上游核心基底的提交差異，避免基底漂移或覆蓋自訂修改。
- [ ] 未經明確必要性及使用者要求，不建立其他分支；所有後續修改直接提交 Fork `main`。

### B. 五類功能逐項對照
- [ ] 管理指令：逐條對照 brHades 的 `src/`、既有管理指令註冊及資料庫載入機制。
- [ ] 腳本指令：逐條對照腳本解析、參數型別、執行上下文及既有同名指令。
- [ ] 事件標籤：盤點事件註冊、觸發點、Filter／Express 語意及 `run_func` 限制。
- [ ] 地圖標記：逐條對照地圖標記解析、儲存結構、地圖載入及執行時檢查。
- [ ] 效果調整器：逐條對照 bonus 解析、資料結構、狀態計算、傷害計算及相依常數。
- [ ] 建立功能矩陣：每項標記為「brHades 已有／部分具備／缺少／不相容／待驗證」，附上對應檔案與符號位置。
- [ ] 依相依性安排移植批次，先處理共用資料結構與註冊機制，再處理功能呼叫點。

### C. 實作與測試
- [ ] 在 fork 工作分支實際實作優先項目，不以空殼註冊代替。
- [ ] 為新增功能補上可重現的測試或測試腳本。
- [ ] 執行可用的靜態檢查與功能測試，記錄完整結果及限制。

### D. Visual Studio 12 格驗收
- [ ] 建立本機 PowerShell x64 Clean + Rebuild 腳本。
- [ ] 建立 fork GitHub Actions VS2019／VS2022／VS2026 × Debug／Release × PRE／RE 矩陣。
- [ ] 實際執行全部 12 格，保存 log、錯誤及警告摘要。
- [ ] 修正相容性問題後重新執行受影響格，直到全部通過或明確記錄阻礙。

### E. 整合及驗收
- [ ] 將驗證通過的成果整合至 fork `main`。
- [ ] 對原始核心提出 PR；未獲合併前不得宣稱已整合至 AoShinRO/brHades `main`。
- [ ] 核對 PR、Commit、Actions 與測試紀錄。
- [ ] 完成所有功能與驗收矩陣，列明尚存問題。

## 目前執行位置與下一步

目前工作分為兩條並行線：一是核心 Fork `main` 的 HadePanda 品牌更名及繁體中文文件整理；二是 Pandas 五類功能的底層架構比對與移植規劃。核心 Fork 已可用，無須再等待建立 fork；但五類功能逐項語意對照、實際移植與完整建置驗收仍未完成。

下一步應以核心 Fork `main` 的實際檔案為準，完成文件全檔校對及終端機輸出盤點，同時繼續追查 NPC Filter／Express、mapflag 與 bonus 的底層執行路徑。

## 驗收總狀態

- Pandas 五份文件完整讀取：完成。
- 五類功能逐項對照：未完成。
- 指定功能實際移植：未完成。
- brHades 原有架構／自訂功能保留驗證：未完成。
- VS2019／2022／2026 共 12 格 x64 完整重建：0/12。
- 核心 Fork `main`：已存在並持續直接提交；目前未建立 PR。
- 上游 AoShinRO/brHades `main`：尚未合併 HadePanda 的專案變更；不得將 Fork 狀態視為上游已更新。
- 專案最終驗收：未完成。


## 第一輪原始碼／文件對照（2026-11-30）

本輪只做「同名符號及文件條目」盤點。名稱未命中不能直接證明語意功能不存在；每個項目仍須追查底層流程與相近實作後，才能定義為缺少或不相容。

### Pandas 管理指令

- Pandas 文件共列出 7 個管理指令：`@recallmap`、`@title`、`@suspend`、`@afk`、`@aura`、`@reloadauradb`、`@reloadlaphinedb`。
- 在 brHades `doc/atcommands.txt`、`conf/atcommands.yml`、`src/map/atcommand.cpp` 對這 7 個名稱做精確字串檢索，均未命中。
- 初步判定：7 項皆列入待確認移植候選；需再確認 brHades 是否已有不同命名或等效流程。

### Pandas 腳本指令

- Pandas 文件抽取到 86 個指令名稱。
- 與 brHades `doc/script_commands.txt` 以名稱做不區分大小寫的精確比對，初步重疊 6 項：`readparam`、`delitemidx`、`getiteminfo`、`getunitdata`、`setunitdata`、`unitexists`。
- 其餘 80 項名稱未在 brHades 腳本文檔抽取結果中精確命中，應列入語意比對清單，不可直接判定全部缺少。
- 代表性待確認項目包含：背包／倉庫索引操作、快捷鍵操作、租賃裝備時間、`script4each*`、`searcharray`、非同步 SQL、動態 bonus script 等。
- 已檢視 brHades 的 `doc/script_commands.txt`、`src/map/script.cpp`、`src/map/script.hpp`；例如 `openbank`、`getinventorylist` 在 brHades 中存在，但不是本次 Pandas 文件中上述 86 個新指令的精確同名證據。

### Pandas 地圖標記

- Pandas 文件列出 24 個擴充標記；brHades `doc/mapflags.txt` 抽取到 70 個既有標記名稱，兩份文件本輪精確同名交集為 0。
- Pandas 24 項全部先列為待語意比對候選：`mobinfo`、`noautoloot`、`notoken`、`nocapture`、`hideguildinfo`、`hidepartyinfo`、`nomail`、`mobdroprate`、`mvpdroprate`、`maxheal`、`maxaspd`、`maxdmg_skill`、`maxdmg_normal`、`nopet`、`nohomun`、`nomerc`、`noskill2`、`noaura`、`noslave`、`nobank`、`nouseitem`、`hidedamage`、`noattack`、`noattack2`。
- 已檢視 brHades `src/map/map.cpp`、`src/map/map.hpp` 與 `src/map/script_constants.hpp` 的部分內容；尚未完成 mapflag parser、地圖狀態儲存與各系統檢查點的語意對照。

### Pandas 事件標籤

- Pandas 文件列出 47 個事件標籤，分為一般事件、Filter 與 Express 類型。
- brHades 現有 `doc/script_commands.txt`、`src/map/script.cpp`、`src/map/script_constants.hpp` 尚未完成 47 個事件的逐項搜尋及觸發流程對照。
- 本類功能必須先釐清事件的呼叫時機、同步／即時限制、參數注入、Filter 是否可阻擋原操作，以及遞迴／重入風險；不可只增加事件標籤常數。

### Pandas 效果調整器

- Pandas 文件列出 9 個效果調整器：`bNoFieldGemStone`、`bRebirthWithHeal`、`bAddSkillRange`、`bSkillNoRequire`、`bStatusAddDamage`、`bStatusAddDamageRate`、`bFinalAddRace`、`bFinalAddClass`、`bAbsorbDmgMaxHP`。
- 在已檢視的 brHades `src/map/status.cpp`、`src/map/status.hpp` 中，上述名稱未精確命中；`bAbsorbDmgMaxHP` 在 `src/map/script_constants.hpp` 與 `src/map/pc.cpp` 有命中，代表此項存在同名符號或相關程式路徑，仍需追查其完整資料結構與傷害計算語意。
- 其他 8 項列為待追查候選；不能因名稱未命中就宣稱功能不存在。

## Visual Studio 工作流程初步稽核

已讀取 brHades `.github/workflows/build_servers_msbuild.yml` 與 `brHades.sln`：

- Solution 明確列出 `Debug|x64`、`Release|x64`，具備 x64 Debug／Release 解決方案組態。
- 現有 MSBuild workflow 的矩陣只有 `windows-latest` 與 `PRE/RE`。
- 現有 workflow 僅執行 Debug PRE 與 Debug RE 的 `msbuild ... -t:rebuild`；沒有 Release PRE／RE 步驟。
- 現有 workflow 沒有 VS2019／VS2022／VS2026 三版本矩陣，也沒有明確固定每一版的 Visual Studio 安裝環境。
- 因此現有 workflow 不符合本專案要求的 3 × 4 = 12 格驗收；目前實際通過數仍為 0/12。此為靜態檔案稽核，並非實際編譯結果。

### 本輪讀取的 brHades 檔案

`doc/atcommands.txt`、`conf/atcommands.yml`、`src/map/atcommand.cpp`、`doc/script_commands.txt`、`src/map/script.cpp`、`src/map/script.hpp`、`doc/mapflags.txt`、`src/map/map.cpp`、`src/map/map.hpp`、`src/map/script_constants.hpp`、`src/map/status.cpp`、`src/map/status.hpp`、`src/map/skill.cpp`、`src/map/pc.cpp`、`brHades.sln`、`.github/workflows/build_servers_msbuild.yml`。

## 更新後的下一步

1. 取得可寫入的 brHades fork 工作分支。原始 `AoShinRO/brHades` 目前權限回報為唯讀；現有 GitHub 工具連線沒有建立 fork 的動作，因此不能在原始庫直接建立工作分支或修改程式。
2. 在取得 fork 寫入能力前，繼續完成事件標籤與地圖標記的底層語意盤點，並對 bonus 的 `bAbsorbDmgMaxHP` 追查實際執行路徑。
3. 取得可寫入核心分支後，先提交可重現的 VS 三版本 × 四組態矩陣及 PowerShell 腳本，再開始第一批功能實作。


## NPC Filter／Express 執行架構深入比對（2026-11-30）

本輪已直接讀取 Pandas 與 brHades 的 `script.cpp`、`script.hpp`、`npc.cpp`、`npc.hpp`，確認 NPC Filter／Express 不是單純新增事件名稱即可完成。

### Pandas 已有的核心機制

1. `npc.hpp` 定義可選擇編譯的 Filter／Express 事件列舉，並在 `Pandas_ScriptEngine_Express` 條件下公開：
   - `npc_event_is_express(enum npce_event)`
   - `npc_event_is_filter(enum npce_event)`
   - `npc_event_is_realtime(enum npce_event)`
2. `npc.cpp` 實作三類事件分類。Filter 事件與 Express 事件分別由條件編譯清單組成；Realtime 判斷是 Express 或 Filter 的聯集。
3. `npc_event_rightnow()` 驗證事件存在且屬於即時事件，暫存並設定玩家目前執行事件，注入 `@interrupt_npcid`，執行事件腳本後還原事件上下文。
4. `script.hpp` 的腳本執行狀態包含目前函式名稱、可選的 `unlockcmd` 欄位；玩家工作資料另保存目前執行中的事件型別。
5. `script.cpp::run_func()` 在即時／Filter 事件中執行內建腳本指令前，檢查禁止使用清單。清單包含對話、選單、輸入、倉庫、製作、睡眠、郵件、拍賣、進度條等可能與即時執行不相容的指令。違規會記錄警告、來源並終止該腳本狀態。
6. `unlockcmd` 只能在 Realtime 事件中使用，明確解除該腳本狀態的內建指令限制。
7. `processhalt` 只允許在事件腳本中使用，且事件名稱必須包含 `Filter`；其工作是設定指定 Filter 事件的中斷狀態。它不是一般事件的通用停止指令。

### brHades 現況

- brHades `src/map/npc.hpp` 未找到 `NPCF_*`、`npc_event_is_filter`、`npc_event_is_realtime` 等對應宣告。
- brHades `src/map/npc.cpp` 未找到上述 Filter／Realtime 分類實作。
- brHades `src/map/script.hpp` 未找到 Pandas 的 `workinevent`／`unlockcmd` 對應欄位。
- brHades `src/map/script.cpp::run_func()` 有一般內建指令執行流程，但未找到 Pandas 在 Realtime 事件中執行指令前的 blocklist 檢查。
- 對 Pandas 文件中的 47 個事件標籤名稱，在 brHades 已讀取的 `script.cpp`、`script_constants.hpp`、`npc.cpp`、`npc.hpp` 中做精確搜尋，本輪只找到 `OnSellItem` 一項；其餘 46 項需以底層觸發點及同義事件再確認。
- 以上屬於已讀取檔案範圍內的結果，不等於已對 brHades 全部原始碼做完語意稽核。

### 第一批 NPC Filter 架構實作順序（待在 fork 開發）

1. 建立事件列舉及事件名稱映射，保持 brHades 原有事件編號穩定，新增值不得改變既有值。
2. 建立 Filter／Express 分類 API 與條件編譯開關；預設開關策略需考慮是否保留功能可用性及編譯矩陣。
3. 為玩家工作資料及 script_state 增加最小必要上下文，定義巢狀事件、重入、腳本中止、玩家離線及 NPC 卸載時的還原規則。
4. 建立即時事件呼叫入口，使用 RAII 或等效保護確保事件上下文在所有退出路徑都能還原，並避免全域暫存狀態互相污染。
5. 實作 Filter 的中斷旗標及 `processhalt`；只允許 Filter 使用，並定義預設中斷狀態。
6. 在 `run_func()` 加入即時事件危險指令限制；blocklist 應以明確註冊／能力分類維護，並加入測試避免漏列或大小寫差異。
7. 實作 `unlockcmd` 的明確授權與事件範圍限制；不得讓一般 NPC 腳本取得繞過能力。
8. 先選少量低風險 Filter（例如識別、使用道具）驗證，再逐項擴大事件覆蓋範圍。
9. 為每個事件測試正常通過、processhalt 阻擋、錯誤腳本、巢狀事件、NPC unload、角色登出及禁止指令等情境。

### 尚未完成

- [ ] 逐項核對 47 個事件的觸發點、傳入參數、回傳／中斷語意及生命週期。
- [ ] 對照 Pandas 所有 Filter 與 Express 編譯開關和相關呼叫點。
- [ ] 確認 brHades 事件引擎與 Pandas 來源版本的共同祖先差異，避免直接搬入不相容程式碼。
- [ ] 在可寫入 fork 中實作並編譯；目前沒有核心庫寫入權限，尚未修改核心原始碼。


## 地圖標記與效果調整器的底層架構差異（2026-11-30）

### 地圖標記

- Pandas `src/map/map.cpp` 在 `Pandas_Mapflags` 條件下建立 `mapflag_config`，以 `s_mapflag_item` 保存標記名稱、預設值處理規則、是否禁止透過管理指令開啟，以及每個參數的預設值／最小值／最大值／單位。
- Pandas 另提供參數索引有效性檢查等 helper；擴充地圖標記不是只增加 `e_mapflag` 常數，還要納入配置、解析、參數驗證、地圖載入／儲存及實際功能檢查點。
- brHades `src/map/map.cpp` 有既有 `map_getmapflag_by_name()`、`map_getmapflag_name()`、`map_getmapflag_sub()` 等標準地圖標記機制，但已檢視內容沒有 Pandas 的 `mapflag_config`／`Pandas_Mapflags` 結構。
- brHades 的 mapflag 基礎 API 可以作為整合入口，但不能直接複製 Pandas map.cpp 片段；必須先確認兩邊 mapflag enum、參數表示方式、載入流程及既有地圖旗標的相容性。

### 效果調整器

- Pandas 的 9 個 bonus 由不同條件編譯開關控制，且需要跨 `map.hpp`、`script_constants.hpp`、`pc.hpp`、`pc.cpp`、`status.cpp`、`skill.cpp` 等檔案協作。
- Pandas 玩家資料會保存不同 bonus 的專用資料，例如復活機率／HP／SP 比例、技能距離與免除施法需求清單、狀態傷害調整清單、依種族／類型分組的最終傷害調整，以及承傷觸發比例與傷害上限比例。
- Pandas 在角色能力重算時清理／重建這些動態容器；技能距離變更還會刷新客戶端技能資訊。這些生命週期要求必須一併移植。
- brHades 的 `pc.cpp` 已有標準 `SP_ABSORB_DMG_MAXHP` 與 `SP_ABSORB_DMG_MAXHP2`，並更新 `sd->bonus.absorb_dmg_maxhp`／`absorb_dmg_maxhp2`。這與 Pandas 文件中的三參數 `bonus2 bAbsorbDmgMaxHP,n,x` 並非可直接視為完全相同；應保留既有單參數 bonus 語意，再分析 Pandas 新增觸發門檻及承傷上限比例的擴充方式。
- Pandas `pc.hpp` 為新 bonus 增加條件式玩家資料欄位及向量容器；這些容器必須配合角色重算、登出／初始化、裝備卸除及傷害計算的生命週期。
- 初步移植依賴順序：先定義 bonus 常數與玩家資料結構，再實作 bonus 解析／合併與清理，最後接入復活、技能施放、傷害結算等實際執行點。

### 管理指令的程式實作確認

- Pandas `src/map/atcommand.cpp` 可找到 `@recallmap`、`@suspend`、`@afk`、`@aura`、`@reloadauradb`、`@reloadlaphinedb` 等實作，並以 `Pandas_AtCommand_*` 開關包覆。
- brHades 已讀取的 `src/map/atcommand.cpp`、`doc/atcommands.txt`、`conf/atcommands.yml` 未找到這些同名項目；需在 fork 中補齊時同步檢查 atcommand 註冊、權限、訊息、設定及所依賴的 aura／suspend／Laphine 資料庫系統，不能只搬函式本體。
- `@title` 需另追查角色稱號控制器及事件呼叫點，不能因文件列出就假定 brHades 的客戶端封包及角色資料已支援。

## 本階段結論

目前已取得足以建立第一批移植設計的架構差異證據，尤其是 NPC Filter／Express 的事件上下文與指令安全限制、Pandas 地圖標記參數配置層，以及 bonus 專用玩家資料與計算生命週期。

但尚未建立 fork，也未修改 brHades 核心檔案。正式進度不得將本節的架構盤點誤標為移植完成或編譯通過。


## 第二輪底層程式碼追查（2026-11-30）

### 管理指令依賴確認

本輪直接讀取 Pandas／brHades 的 `src/map/atcommand.cpp`：

| Pandas 指令 | Pandas 實作確認 | 主要依賴／整合風險 | brHades 精確同名 |
|---|---|---|---|
| `@recallmap` | 有 | 地圖索引解析、地圖限制、跨地圖召喚與權限 | 未找到 |
| `@title` | 有 | 客戶端封包版本、角色稱號事件與資料同步 | 未找到 |
| `@suspend` | 有 | 離線暫停模式、角色狀態保存與重新登入流程 | 未找到 |
| `@afk` | 有 | AFK 模式、頭飾自動裝備、狀態及地圖限制 | 未找到 |
| `@aura` | 有 | Aura DB、光環效果套用與客戶端刷新 | 未找到 |
| `@reloadauradb` | 有 | Aura DB 重載、在線角色效果重建與客戶端刷新 | 未找到 |
| `@reloadlaphinedb` | 有 | Laphine synthesis／upgrade DB 重載 | 未找到 |

此表僅確認 Pandas 函式存在及其直接依賴方向。是否移植仍須先檢查 brHades 是否已有可重用的相同子系統；缺少依賴時必須連同資料庫、設定、角色生命週期及封包流程一併設計，不能只搬管理指令。

### 地圖標記 parser 架構確認

- Pandas `map.cpp` 宣告 `std::unordered_map<e_mapflag, s_mapflag_item> mapflag_config`，並提供以配置定義標記參數、預設值及合法範圍的機制。
- Pandas 另有 `map_getmapflag_param()`，先驗證地圖 ID、mapflag enum、參數索引，再回傳指定參數或預設值。
- brHades 的 `map.cpp` 有標準 `map_getmapflag_by_name()`、`map_getmapflag_name()` 及 map data 的 mapflag 存取 API，但未找到上述 Pandas 配置表與參數 API。
- 第一批地圖標記移植不可一次把 24 個標記全部加進 enum；應先定義可向後相容的參數儲存格式、mapflag 註冊資料、地圖設定解析與管理指令寫入限制，再逐個接入功能消費端。

### 效果調整器實際程式路徑確認

本輪讀取 Pandas `src/map/pc.cpp`、`src/map/status.cpp`、`src/map/skill.cpp`，確認以下路徑：

| 效果調整器 | Pandas 實際程式路徑 | 核心依賴 |
|---|---|---|
| `bRebirthWithHeal` | `pc.cpp` 累加復活機率及 HP/SP 恢復比例；`status.cpp` 角色死亡時判定機率並復活 | 玩家 bonus 欄位、復活流程、可選 NoToken 地圖標記 |
| `bAddSkillRange` | `pc.cpp` 建立技能距離 bonus；`skill.cpp` 查詢技能距離時套用並限制上限；能力重算時刷新客戶端技能資訊 | 玩家向量、技能距離 API、客戶端技能資訊封包 |
| `bSkillNoRequire` | `pc.cpp` 建立技能免除需求旗標；`skill.cpp` 在技能 HP／SP／物品／施法需求檢查中套用 | 玩家向量、技能需求檢查流程、位元旗標 |
| `bStatusAddDamage` | `pc.cpp` 建立狀態與攻擊條件規則；`skill.cpp` 在傷害計算時比對狀態及 BF 類型後加固定傷害 | 狀態類型、戰鬥旗標、傷害計算 |
| `bStatusAddDamageRate` | `pc.cpp` 建立倍率規則；`skill.cpp` 傷害結算時計算總倍率 | 同上，另需倍率上限及整數溢位保護 |
| `bFinalAddRace` | `pc.cpp` 建立依種族分類的規則；`skill.cpp` 最終傷害階段比對種族及 BF 類型 | 種族 enum、戰鬥旗標、最終傷害階段 |
| `bFinalAddClass` | `pc.cpp` 建立依職業分類的規則；`skill.cpp` 最終傷害階段比對職業及 BF 類型 | 職業 enum、戰鬥旗標、最終傷害階段 |
| `bAbsorbDmgMaxHP` | 文件定義為三參數 bonus；本輪已確認 brHades 只有既有單參數 `SP_ABSORB_DMG_MAXHP` 與 `SP_ABSORB_DMG_MAXHP2` 的一般 bonus 解析，Pandas 的額外參數及觸發門檻路徑仍需定位 | 承傷事件、HP 上限、觸發條件與傷害吸收順序 |
| `bNoFieldGemStone` | `pc.cpp` 設定特殊狀態；`skill.cpp` 在技能消耗寶石需求處，僅對指定技能將寶石數量設為 0 | 玩家特殊狀態、技能物品需求檢查 |

注意：`bAbsorbDmgMaxHP` 不可與 brHades 現有單參數同名 bonus 當作完全相同功能；移植時應保留原有語意並採用相容擴充方式。

### 事件標籤清單與下一輪稽核分組

Pandas 文件實際列出 47 個標籤：

- 一般事件（8）：`OnSellItem`、`OnPCIdentifyEvent`、`OnPCInsertCardEvent`、`OnPCUseItemEvent`、`OnPCUseSkillEvent`、`OnPCKillMvpEvent`、`OnPCEquipEvent`、`OnPCUnequipEvent`。
- Filter（27）：識別、聊天室、插卡、使用道具／技能、輪盤、查看裝備、裝備／卸下、稱號、Buff、OC 識別、復活代幣、公會、隊伍、丟棄道具、墓碑、倉庫、手推車及收藏等事件。
- Express（12）：角色能力計算、進度中止、Buff 開始／結束、進圖、單位擊殺、怪物掉落、攻擊、魅惑、傭兵召喚／離開及對話等事件。

以上依 Pandas 文件中的 47 個實際標籤逐項計數（8 + 27 + 12 = 47）。下一輪將直接按每個事件的文件章節、Pandas 觸發呼叫點及 brHades 等效流程建立逐項表格。

## GitHub 寫入環境重新核對（2026-11-30）

- 已確認目前授權 GitHub 帳號為 `forever5206526`。
- 目前 GitHub 連線可列出的儲存庫只有 `forever5206526/HadePanda`，其權限為 admin／push。
- 尚未找到 `forever5206526/brHades` 或其他可寫入的 brHades fork。
- 可用 GitHub 工具清單沒有建立 Fork 的操作；原始 `AoShinRO/brHades` 仍為唯讀。因此目前無法安全地建立核心工作分支或修改核心程式碼。
- 不會把 HadePanda 進度庫錯當成核心程式庫，也不會在該庫偽造一份 brHades 原始碼副本冒充 fork。

## 更新後的執行位置

目前已完成管理指令依賴、地圖標記配置層及九項 bonus 的主要程式路徑追查。尚未完成 47 個事件逐項觸發點、86 個腳本指令語意差異及 24 個地圖標記消費端的完整稽核。

下一個可執行步驟：繼續對照 Pandas 47 個事件各自的觸發函式與 brHades 等效呼叫點，並完成腳本指令／地圖標記剩餘項目。核心實作仍以取得可寫入的 brHades fork 為前提。


## 第三輪事件註冊／觸發點檢索（2026-11-30）

本輪使用 GitHub 程式碼搜尋，分別在 PandasWS/Pandas 與 AoShinRO/brHades 預設分支查找代表性事件名稱及共用事件入口。

### Pandas 事件系統證據

- `npc_event_rightnow()` 的實作位於 `src/map/npc.cpp`，是即時 Filter／Express 執行入口之一。
- 事件列舉及分類清單位於 `src/map/npc.hpp`、`src/map/npc.cpp`。
- 各事件腳本名稱設定欄位位於 `src/map/script.hpp`，事件名稱到設定欄位的映射亦位於 `src/map/npc.cpp`。
- 事件功能開關位於 `src/config/pandas.hpp`，以 `Pandas_NpcFilter_*` 及 `Pandas_NpcExpress_*` 控制。
- `OnPCIdentifyFilter`、`OnPCUseItemFilter`、`OnPCGuildJoinFilter`、`OnPCProgressAbortExpress`、`OnPCStatCalcEvent`、`OnPCEnterMapExpress`、`OnPCAttackExpress` 均可在 Pandas 的事件文件及對應註冊／設定程式中找到。
- Pandas changelog 顯示部分事件在後續版本調整過即時執行語意；移植時必須以目前 develop 程式碼為準，不能僅依事件文件名稱或舊版說明。

### brHades 搜尋結果

- 對上述代表性事件名稱及 `npc_event_rightnow` 在 `AoShinRO/brHades` 預設分支執行 GitHub 程式碼搜尋，沒有取得對應結果。
- 這與前一輪檢視 `npc.hpp`、`npc.cpp`、`script.hpp` 未找到 Pandas Filter／Express 分類 API 的結果一致。
- 搜尋無結果只能作為「目前預設分支未找到同名實作」的證據；不代表所有底層行為都不存在。後續仍須逐個檢查 brHades 的物品、技能、公會、隊伍、倉庫、地圖切換、傷害及角色能力計算流程，尋找可以安全插入事件的既有 hook。

### 第一批事件實作風險排序

1. 低風險候選：進圖 Express、能力計算 Express（仍須避免重入與重複計算）。
2. 中風險候選：識別／使用道具 Filter、公會／隊伍 Filter（須確保中止發生在資料修改之前）。
3. 高風險候選：攻擊／魅惑／擊殺／掉落 Express、倉庫／手推車 Filter（涉及傷害結算、交易一致性、物品複製及資料庫交易）。
4. 每個 Filter 必須明確定義「事件觸發前／後」與中止時是否已產生副作用；Express 則須定義事件執行期間可修改哪些資料及哪些指令禁止使用。

以上僅是風險排序，不代表已完成每個事件的觸發點稽核或實作。

## 目前核心工作環境限制

再次核對 GitHub 授權儲存庫清單，只有 `forever5206526/HadePanda` 可寫入；未發現 brHades fork。可用 GitHub 操作沒有建立 fork 的 API 動作。核心庫程式碼變更仍被寫入權限阻擋，不能在沒有 fork 的情況下宣稱已開始核心實作。

## 下一個具體工作

- [ ] 逐項整理 47 個事件的事件章節說明、觸發前後時機、可修改參數及中斷語意。
- [ ] 對照 brHades 的對應底層操作流程，找出每個事件最安全的插入點。
- [ ] 完成 86 個 Pandas 腳本指令的逐項語意差異表。
- [ ] 完成 24 個 Pandas mapflag 的儲存、解析與執行端差異表。
- [ ] 取得可寫入的 brHades fork 後，開始實際程式修改。


## 腳本指令文件抽取方式校正（2026-11-30）

前一輪以較窄的格式正規表示式抽取腳本指令名稱，得到 86 個名稱及 6 個同名項目。重新按 Pandas 文件所有以 `*指令名稱` 開頭的章節標題逐行抽取後，得到較完整結果如下；本節取代前述 86／6 的初步統計：

- Pandas 文件：112 個唯一指令章節名稱。
- brHades `doc/script_commands.txt`：664 個唯一指令章節名稱。
- 精確同名交集：10 個：`openbank`、`readparam`、`delitemidx`、`getiteminfo`、`getunitdata`、`setunitdata`、`unitexists`、`bonus_script`、`announce`、`setmapflag`。
- Pandas 文件中未在 brHades 文件標題找到精確同名的名稱：102 個。

這是文件章節名稱比較，不是完整功能等價判定。即使名稱相同，也必須比較參數、回傳值、副作用及執行上下文；名稱不同者仍需搜尋 brHades 是否已有等效官方指令或自訂 API。

### 102 個未找到同名章節的候選分組

- 角色外觀／狀態：`setheaddir`、`setbodydir`、`setchartitle`、`getchartitle`、`statuscalc`、`status_calc`、`statuscheck`、`sc_check`、`logout`、`login`、`resume`、`checksuspend`。
- 物品索引／裝備／倉庫：`getinventorylist`、`getcartlist`、`getguildstoragelist`、`getstoragelist`、`countitemidx`、`countinventory`、`delinventory`、`identifyidx`、`identifybyidx`、`unequipidx`、`unequipinventory`、`equipidx`、`equipinventory`、`itemexists`、`existitem`、`renttime`、`setrenttime`、`getequipidx`、`getequipexpiretick`、`isrental`、`updateinventory`、`getinventoryinfo`、`getcartinfo`、`getguildstorageinfo`、`getstorageinfo`、`setinventoryinfo`、`renttimeidx`、`storagegetitem`、`getinventorysize`、`expandinventory_adjust`。
- 事件／批次腳本／NPC：`script4each`、`script4eachmob`、`script4eachnpc`、`processhalt`、`settrigger`、`copynpc`、`npcexists`、`unlockcmd`、`getareagid`。
- 陣列／搜尋／資料查詢：`searcharray`、`getsameipinfo`、`gettimefmt`、`getconstant`、`preg_search`、`getunittarget`、`getskillinfo`、`getquesttime`、`query_sql_async`、`query_logsql_async`、`getmapspawns`、`getmobspawns`、`getcalendartime`、`getbossinfo`、`whodropitem`、`getrateidx`。
- 地圖／隊伍／戰鬥／單位：`instance_users`、`mobremove`、`battleignore`、`party_leave`、`warppartyrevive`、`warpparty2`、`boss_monster`、`unitspecialeffect`、`next_dropitem_special`、`unitaura`、`aura`。
- 其他系統：`cap`、`mesclear`、`gethotkey`、`sethotkey`、`showvend`、`viewequip`、`messagecolor`、`mpet`、`multicatchpet`、`selfdeletion`、`getcharmac`、`batrec_query`、`batrec_rank`、`batrec_sortout`、`batrec_reset`、`enable_batrec`、`disable_batrec`、`bonus_script_remove`、`bonus_script_list`、`bonus_script_exists`、`bonus_script_getid`、`bonus_script_info`、`sleep3`、`getgradeitem`。

上列分組是待查名稱的整理，尚未逐一確認所有參數、內部函式及等效替代指令。下一步應先從高使用價值且影響較低的背包索引查詢、租賃裝備查詢、技能／單位資料查詢及批次腳本開始逐項核對。

## 腳本指令下一輪優先對照

1. 先比對背包／個人倉庫／手推車／公會倉庫 list 與 info 系列：資料索引穩定性、權限、倉庫開啟狀態、交易鎖及資料庫一致性。
2. 再比對裝備索引與租賃時間系列：裝備位置、裝備切換、租期 tick 與登出／登入恢復。
3. 再比對 `script4each*`、`searcharray`、`query_sql_async`：腳本狀態生命週期、迭代中 NPC／單位卸載、SQL callback 執行緒及回呼安全。
4. 最後比對 `processhalt`、`unlockcmd`、`bonus_script*`：與 NPC Filter／Express 及 bonus 資料生命週期相依，應等底層架構穩定後整合。


## 地圖標記逐項比對補充（2026-11-30）

重新以 Pandas `MF_*` 實作符號對照 brHades `src/map/map.hpp`、`src/map/map.cpp` 及相關消費端後，確認「文件標記名稱沒有精確交集」不等於 24 項全部都要新增：

| Pandas 標記 | brHades 對照結果 | 暫定處理 |
|---|---|---|
| `nobank` | brHades 已有 `MF_NOBANK` | 先比對功能條件及管理指令語意，優先沿用 |
| `nocapture` | Pandas 自己將其映射到 `MF_NOPETCAPTURE`；brHades 已有 `MF_NOPETCAPTURE` | 可視為既有基礎能力的相容別名候選，需核對 Pandas 其他寵物捕捉條件 |
| `nopet` | brHades 未找到 `MF_NOPET`；現有 `MF_NOPETCAPTURE` 只限制捕捉，不等於禁止寵物 | 需新增獨立功能 |
| `nohomun` | brHades 未找到對應 `MF_NOHOMUN` | 待新增及檢查召喚／移動／戰鬥入口 |
| `nomerc` | brHades 未找到對應 `MF_NOMERC` | 待新增及檢查傭兵召喚／續約／戰鬥入口 |
| `noautoloot` | brHades 未找到對應 `MF_NOAUTOLOOT` | 待新增並接入掉落自動拾取 |
| `notoken` | brHades 未找到對應 `MF_NOTOKEN` | 待新增並確認復活代幣、復活 bonus 等入口 |
| `nomail` | brHades 未找到對應 `MF_NOMAIL` | 待新增並接入郵件送出／接收 |
| `mobdroprate`、`mvpdroprate` | brHades 未找到對應參數化 mapflag | 待新增參數解析及一般／MVP 掉落計算 |
| `maxheal`、`maxaspd`、`maxdmg_skill`、`maxdmg_normal` | brHades 未找到對應 Pandas 符號 | 待新增並接入治療、攻速及傷害上限計算 |
| `hideguildinfo`、`hidepartyinfo`、`hidedamage` | brHades 未找到對應 Pandas 符號 | 待新增並接入封包／顯示流程 |
| `noskill2`、`noslave`、`nouseitem`、`noattack`、`noattack2` | brHades 未找到對應 Pandas 符號 | 待新增並分別接入技能、從屬單位、道具及攻擊檢查 |

本表中的「未找到」是對已搜尋符號及相關檔案的結果，不是已完成全域呼叫點證明。後續需逐項定位實際操作入口，避免只在 NPC 腳本或管理指令層擋住而漏掉其他伺服器入口。

### 重要設計決策

- 不新增與 brHades 已有 `MF_NOBANK` 重複的第二套銀行限制狀態。
- `nocapture` 先評估以既有 `MF_NOPETCAPTURE` 做別名／相容層，不重複實作捕捉邏輯。
- `nopet` 必須獨立於 `nocapture`，不可混為同一功能。
- 參數化標記（倍率、傷害上限、攻速上限等）應先完成 mapflag 參數儲存與驗證層，再接入實際功能計算。


## HadePanda 全面更名工作（2026-11-30）

使用者已明確確認三層全部改名：使用者可見品牌、開發專案／建置產物名稱、專案自有原始碼內部識別名稱。

### 核心 Fork 與工作分支

- 核心 Fork：[forever5206526/brHades](https://github.com/forever5206526/brHades)
- 上游基底：[AoShinRO/brHades](https://github.com/AoShinRO/brHades)
- 已核對 Fork 建立時與上游 main 同步，基準 HEAD：`cffe264644a32e059a505d744587c1e696c67ac0`。
- 已建立工作分支：`feature/hadepanda-full-rename`。
- 本輪更新 Fork README，將專案對外品牌改為 HadePanda，並明確記錄上游來源、相容性及保留授權聲明。
- 本輪 README 提交尚未合併至 Fork main。

### 更名範圍與安全邊界

1. 使用者可見：README、啟動黑窗／伺服器標題、訊息、文件、安裝與建置說明。
2. 開發專案：Visual Studio Solution／Project 顯示名稱與檔名、執行檔名稱、建置輸出及相關工作流程。
3. 內部識別：專案自有命名空間、巨集、變數、設定識別及資源名稱；逐項檢查 ABI、設定相容性與外部依賴。

不可盲目全域取代的保留項目：上游來源網址與作者／版權資訊、GPL 授權聲明、第三方程式庫識別、客戶端封包格式、SQL schema／既有資料、外部相容 API、既有設定鍵及會被外部腳本引用的符號。若要更改相容性識別，必須先提供轉接層及遷移方案。

### 本輪實際變更

- [x] 建立 `feature/hadepanda-full-rename` 分支。
- [x] 更新 Fork 根目錄 `README.md` 為 HadePanda 品牌說明。
- [ ] 更改 GitHub repository metadata 名稱（目前連線工具未提供 repository rename 動作）。
- [ ] 更名 Visual Studio Solution／Project、執行檔及輸出路徑。
- [ ] 更名啟動器／伺服器 console 標題與所有面向使用者的字串。
- [ ] 盤點並安全更名專案自有內部識別名稱。
- [ ] 更新 CI、PowerShell、安裝文件及所有路徑引用。
- [ ] 執行靜態搜尋，確認剩餘 brHades 字串均有保留理由或待處理記錄。
- [ ] 執行 VS2019／2022／2026 × Debug/Release × PRE/RE 共 12 格 x64 Clean/Rebuild。
- [ ] 驗證後整合至 Fork main，並核對 commit。

### 目前狀態與下一步

本輪只完成工作分支建立與根目錄 README 品牌更新；尚未更動 Solution、Project、執行檔、啟動端或內部程式識別，亦未執行編譯。GitHub repository metadata rename 能力尚未由目前工具提供，需另以可用 GitHub 設定操作處理。下一步先完整盤點根目錄、Visual Studio 專案、啟動腳本、console title 及程式內品牌字串，再分批實施可驗證的更名。


## 文件繁體中文化工作（2026-11-30）

使用者要求：HadePanda 專案所有文件內容統一為繁體中文，移除其他自然語言版本。此規範適用於專案自行維護的 README、Markdown／文字說明、操作指引、GitHub Issue／Pull Request 範本及文件註解。

### 本輪已完成（核心 Fork 分支）

核心開發儲存庫：[forever5206526/brHades](https://github.com/forever5206526/brHades)，工作分支：`feature/hadepanda-full-rename`。

已翻譯或重寫為繁體中文：
- [x] 根目錄 `README.md`：HadePanda 專案說明與繁體中文規範。
- [x] `.github/ISSUE_TEMPLATE/bug_report.yml`：錯誤回報表單文字。
- [x] `.github/ISSUE_TEMPLATE/feature_request.yml`：功能建議表單文字。
- [x] `.github/PULL_REQUEST_TEMPLATE.md`：Pull Request 範本。
- [x] `.github/CONTRIBUTING.md`：貢獻指南（原文為葡萄牙文）。
- [x] `.github/donation/README.md`：贊助說明（原文為葡萄牙文）。
- [x] `CODE_OF_CONDUCT.md`：社群行為準則。
- [x] `conf/readme.md`：設定檔匯入目錄說明。
- [x] `db/readme.md`：資料庫匯入目錄說明。
- [x] `doc/map_server_generator.md`：地圖伺服器產生工具說明。
- [x] `doc/packet_struct_notation.md`：封包結構表示法。
- [x] `doc/whisper_sys.txt`：NPC 密語系統說明。
- [x] `doc/woe_time_explanation.txt`：城戰時間設定說明。

### 語言處理原則

- 專案自行維護的自然語言說明統一使用繁體中文（臺灣用語）。
- 程式碼、NPC 腳本語法、指令名稱、設定鍵、資料庫欄位、封包欄位、API 符號及必要的英文識別碼不可翻譯，避免破壞執行與相容性。
- 第三方授權原文、上游作者／版權資訊及外部協定規格保留原文，不得擅自刪除。
- `conf/msg_conf/` 內多語系訊息檔是執行時資源，不是一般說明文件。移除前必須先完成語系載入、預設語系、訊息 ID 對應及 fallback 稽核；本輪未刪除，以免伺服器啟動或訊息顯示失效。
- `doc/script_commands_en.txt` 等英文文件副本仍待確認引用關係及主文件內容，再決定整併或移除；目前不得宣稱其他語言檔案已全部清除。

### 尚待處理

- [ ] 根目錄及 `doc/` 其餘 Markdown／TXT 文件逐檔繁體中文化，保留所有指令語法、範例與參數。
- [ ] 檢查 `conf/`、`db/` 的說明註解；只翻譯自然語言註解，不修改設定鍵、資料欄位及資料值。
- [ ] 盤點 GitHub Actions YAML 中供使用者閱讀的名稱與說明；保留 workflow 語法、參數及 action 識別碼。
- [ ] 盤點英文重複文件及多語系執行時資源，確認相依性後再整併／移除。
- [ ] 全庫搜尋英文／葡萄牙文等自然語言殘留，逐項分類為「文件待翻譯」、「程式／協定識別不可翻譯」、「授權／上游原文保留」或「執行時語系資源待處理」。
- [ ] 驗證 Markdown 連結、YAML 格式、設定範例及文件內部錨點。

本輪只完成上列 13 份文件／範本的中文化；不代表全庫文件已完成，也未刪除任何語系執行資源。工作仍在更名分支，尚未合併至核心 Fork 的 `main`。


### 第二輪文件中文化進度補記（2026-11-30）

核心 Fork 工作分支本輪新增翻譯：
- [x] `doc/atcommands.txt`：已將文件前段「系統指令」及「資料庫指令／玩家資訊指令」前段說明翻譯為繁體中文，保留管理指令、參數、程式識別碼及實際輸出格式中的必要技術字串。
- [ ] `doc/atcommands.txt`：其餘管理、隊伍、公會、寵物、生命體、頻道及氏族指令章節仍待翻譯；目前此文件尚非全篇繁體中文。

本輪文件修改累計包含：根目錄 README、GitHub 錯誤／功能表單、Pull Request 範本、貢獻指南、贊助說明、社群行為準則、conf 與 db 匯入說明、地圖產生工具、封包結構、NPC 密語及城戰時間說明，以及管理指令文件前段。實際修改均位於 `feature/hadepanda-full-rename`，尚未合併至核心 Fork `main`。

### 目前語言清理限制

本專案含有 2,557 個追蹤檔案，其中大量 TXT 是 NPC 腳本、資料庫資料或設定檔，不是一般說明文件。不可把這些檔案內的英文識別碼、腳本語法、資料欄位或遊戲名稱當成可刪除的語言內容。接下來依序處理自然語言文件及註解；多語系訊息檔與第三方原始文件則先確認載入依賴及授權，再決定保留、整併或移除。


### 腳本指令文件處理進度（2026-11-30）

- 已確認 `doc/script_commands.txt` 原始內容為葡萄牙文，且開頭註明仍在翻譯、另參照英文版。
- 已將該文件標題、作者欄、說明、文件結構及搜尋方式等前言改為繁體中文，並移除「翻譯中／參閱英文版」的前言文字。
- `doc/script_commands.txt` 全文約 11,541 行，後續仍需分段翻譯全部指令描述；不可只翻譯前言就標記完成。
- `doc/script_commands_en.txt` 仍是英文版完整參考文件。待主文件完整翻譯並確認儲存庫內沒有引用後，再依「單一繁體中文文件」規範刪除英文副本。
- `doc/atcommands.txt` 已翻譯前段，但後續指令分類尚未完成。


## Git 提交訊息語言規範

【強制規則】HadePanda 專案所有 Git Commit 的「標題（Subject）」與「說明內文（Body／Description）」一律必須使用繁體中文（臺灣用語），不得使用英文或其他語言撰寫標題及說明。此規則適用於每一次新增、修正、合併、同步、文件更新及進度紀錄提交，不得因提交類型不同而例外。Commit 標題須簡潔準確描述實際變更；說明內文亦須以繁體中文交代變更內容、原因及必要的驗證結果。程式識別碼、函式／API 名稱、檔名、路徑、版本號、Commit SHA 等必要技術字串可保留原文，但不得以此為由使用英文敘述。所有操作均遵守只使用 main 分支的專案規則；不得建立其他分支。


## Git 提交歷史繁體中文化稽核（2026-11-30）

- 已核對核心 Fork：`forever5206526/brHades` 的 `feature/hadepanda-full-rename` 分支，相對基準提交 `cffe264644a32e059a505d744587c1e696c67ac0` 領先 18 個提交。
- 這 18 個開發分支新增提交中仍有英文提交訊息；上游 brHades 原始歷史另行區分，不應與 HadePanda 開發提交混為一談。
- GitHub 目前可用的提交操作介面無法直接修改既有提交訊息；若重建提交歷史，會改變所有重建提交的 SHA，且目前介面無法保證保留原作者及原始提交時間。
- 為避免破壞既有歷史，本次未強制改寫分支。已建立後續提交訊息一律使用繁體中文的規範。
- 待安全處理方案：先建立並核實完整備份分支，再以能保留作者資訊的 Git 歷史重寫工具重建 HadePanda 自有提交；上游原始歷史是否納入改寫需另行確認。完成後核對檔案樹與提交差異，再更新正式分支。


## 既有 Git 提交訊息繁體中文化結果（2026-11-30）

### 已完成

- 核心 Fork：已將 `feature/hadepanda-full-rename` 相對 brHades 基準新增的 18 個 HadePanda 專案提交，重建為繁體中文提交訊息；分支最新提交：`3ed4e3bca8484c854e90a1841582f069ff2c3c17`。
- 正式進度庫：已將 `main` 上初始提交之後的 15 個專案提交，重建為繁體中文提交訊息；分支最新提交：`6a5bfed6d75f16bd378f0e63dbbcf0364fd7a8cb`。
- 重建前均建立備份分支：核心 Fork `backup/pre-commit-translation-20261130`；正式進度庫 `backup/pre-commit-translation-20261130`。
- 核心 Fork 重建前後最新提交的 Git tree SHA 相同（`0e599fc8209750eca58cfc50ce09a7c18ec9a512`），確認檔案樹未因提交訊息改寫而變更。

### 範圍與保留事項

- 重建提交會產生新的 SHA 與新的提交時間；原始提交保存在備份分支中，可供追溯及還原。
- brHades 上游繼承的歷史提交未改寫，避免更動上游作者歷史。
- 正式進度庫最初的根提交 `Initial commit` 因目前可用的 GitHub 提交建立介面要求指定父提交，未能安全重建成無父提交的繁體中文根提交；其後 15 個專案提交已全部中文化。
- 核心 Fork 的 HadePanda 自有 18 個提交已全部使用繁體中文；分支祖先中的上游原始提交維持原文。
- 後續所有新提交仍須使用繁體中文（臺灣用語）。


## 管理指令文件翻譯進度更新（2026-11-30）

### 本次已完成

- 核心 Fork：`forever5206526/brHades`。
- 工作分支：`feature/hadepanda-full-rename`。
- 已完成 `doc/atcommands.txt` 第 6 至第 11 節繁體中文化：隊伍、公會、寵物、生命體、頻道及氏族指令。
- 保留所有管理指令名稱、參數佔位符、設定鍵、設定檔路徑、權限識別、頻道選項名稱及範例數值；只翻譯自然語言說明。
- 修改提交：`3526e2a4e8eaf11584e67c2f7a2628a02a5836a1`（翻譯隊伍公會寵物生命體頻道與氏族指令）。

### 驗證與待辦

- 已重新讀取工作分支上的 `doc/atcommands.txt`，確認第 6 至第 11 節說明文字已更新，檔案目前約 39,745 個字元。
- 此項只完成第 6 至第 11 節；第 3 至第 5 節仍需檢查是否存在重複區段及未翻譯英文內容，不能將整份管理指令文件標示為完成。
- 下一步先稽核 `doc/atcommands.txt` 第 3 至第 5 節重複區塊與翻譯完整性，再完成剩餘自然語言內容；之後繼續處理 `doc/script_commands.txt` 葡萄牙文正文。
- 尚未執行編譯；本次屬文件修改，不宣稱任何建置驗證結果。


### 管理指令文件重複區塊修復與玩家資訊章節完成（2026-11-30）

- 已檢查 `doc/atcommands.txt` 第 3 節，發現先前翻譯過程留下重複的玩家資訊章節：部分中文段落後又接回原始英文段落，並且有一個指令標題與說明錯位。
- 已重新整理第 3 節，將重複區塊合併為單一完整的「玩家資訊指令」章節，涵蓋 @commands、@charcommands、@help、@exp、@stats、@storagelist、@cartlist、@itemlist、@who 系列、@whomap 系列、@whogm、@users、@where、@jailtime 及 @accinfo。
- 保留指令名稱、參數、輸出範例中的伺服器原始輸出欄位及帳號資料格式；只翻譯文件敘述。
- 核心分支修改提交：`6ba87861ab3c04dd3da254d14627a7c4e157038c`（修正玩家資訊指令重複區塊並完成翻譯）。
- 目前第 3 節重複問題已修復；第 4 節「動作指令」與第 5 節「管理指令」仍待翻譯，整份 `atcommands.txt` 尚未完成。


### 管理指令第 4、5 節翻譯完成（2026-11-30）

- 核心 Fork 工作分支：`feature/hadepanda-full-rename`。
- 已完成 `doc/atcommands.txt` 第 4 節「動作指令」與第 5 節「管理指令」繁體中文化。
- 第 4 節涵蓋物品建立／刪除／綁定、精煉、倉庫、地圖傳送、角色能力值、職業、外觀、決鬥、治療、復活、變身、VIP、NPC 操作及冷卻時間等說明。
- 第 5 節涵蓋語言設定、電子郵件、性別、婚姻／收養、GM 公告、擊殺／禁言／監禁、踢除／封鎖、伺服器關閉、資料庫／設定重新載入、變數與戰鬥旗標、群組權限及 NPC 腳本載入操作。
- 保留所有管理指令名稱、參數佔位符、設定鍵、設定路徑、資料庫名稱、檔名、權限識別碼及必要輸出範例；只翻譯說明文字與文件標籤。
- 另校正 RO 職業名稱及氣彈術語，修正提交：`f93f89e56879f369a976471db6eb0611c5d34784`。
- 相關核心提交：`45a6555911a8c87ec78670f806d745ddff0ca625`（動作指令第一批）、`eb3641323f93b063bee77bfd6a382921eb60256c`（動作指令第二批）、`c7f71c1724f70b937ad3b66121ea6927bfe9ea2e`（管理指令）。

### 管理指令文件目前狀態

- [x] 第 1 節：系統指令（先前已翻譯）。
- [x] 第 2 節：資料庫指令（先前已翻譯）。
- [x] 第 3 節：玩家資訊指令；已修復重複區塊及標題／說明錯位。
- [x] 第 4 節：動作指令。
- [x] 第 5 節：管理指令。
- [x] 第 6 節：隊伍指令。
- [x] 第 7 節：公會指令。
- [x] 第 8 節：寵物指令。
- [x] 第 9 節：生命體指令。
- [x] 第 10 節：頻道指令。
- [x] 第 11 節：氏族指令。

以上代表各章節的自然語言說明已完成初步翻譯，不代表全檔案校對已完成。下一步必須掃描殘留英文、核對章節數量與指令名稱、確認重複段落已消除，並檢查 Markdown／文字格式及參數佔位符未遭改動。完成該輪檢查後，才可將 `doc/atcommands.txt` 標示為正式完成。


## 腳本指令手冊繁體中文化進度更新（2026-11-30）

核心 Fork：`forever5206526/brHades`；工作分支：`feature/hadepanda-full-rename`。

### 本輪已翻譯範圍

- `doc/script_commands.txt`：完成前言後的「語法」、「腳本載入結構」及頂層指令概念說明。
- 完成永久怪物重生點說明，包含重生座標範圍、數量、延遲、事件標籤、體型、AI 類型及 Boss 重生差異。
- 完成 NPC 名稱格式、傳送點、NPC 物件、觸發區域、NPC 狀態及相關範例說明。
- 完成浮動 NPC、一般商店／商城／物品商店／點數商店／市集商店、複製物件、函式物件、RID／GID、物品與寵物腳本及數字格式說明。
- 相關核心提交：
  - `fe2a6476ff349a5256ad61a9781a6fdc256bf815`：腳本語法與載入結構。
  - `981fe35cf64a56872a1645a30883e421b09b0a04`：永久怪物重生點與 AI 參數。
  - `44eac7cdd8c2fd988f19e97832c35e5b94004564`：NPC 名稱、傳送點與 NPC 物件。
  - `72e42e57cf687f34d2b8b7bfb22c8aadb6ba017f`：商店、函式、RID／GID、物品／寵物腳本及數字。

### 語法與相容性原則

- 保留腳本指令關鍵字、函式名稱、事件標籤、變數前綴、設定鍵、檔案路徑、常數及可執行範例結構。
- 修正原葡萄牙文文件中被翻譯成葡萄牙文的實際腳本關鍵字，例如將頂層怪物重生指令還原為 `monster`，不得把語法關鍵字翻譯成自然語言。
- 參數佔位文字可本地化，但不得改動實際程式識別碼。
- 以上僅為手冊前段的分批翻譯；後續「變數」章節、運算子及各類腳本指令仍有大量葡萄牙文，尚未完成。

### 下一步

先完成「變數」章節（範圍、生命週期、前綴／後綴、特殊變數、指派、字串及陣列），再依章節逐步翻譯 1 至 15 類腳本指令。每批均需保留語法並進行識別碼核對；不得以翻譯前言或少量章節宣稱整份手冊完成。


### 腳本變數、運算子與事件標籤翻譯進度（2026-11-30）

核心 Fork 工作分支：`feature/hadepanda-full-rename`。

本輪已完成 `doc/script_commands.txt`：
- [x] 變數類型、作用範圍、生命週期、前綴／後綴及變數範例。
- [x] 特殊內建變數與伺服器常數清單說明。
- [x] 變數指派、字串跳脫、陣列及索引規則。
- [x] 變數參照章節標題與待補充標記整理。
- [x] 數學、比較、邏輯、位元、一元及三元運算子說明。
- [x] 事件標籤：時鐘、初始化、WoE、副本、觸碰、玩家登入／登出／死亡／擊殺、地圖載入、密語及導航產生等事件。
- [x] 腳本指令與函式分類總覽。

相關核心提交：
- `69f8ad8`：變數作用範圍、前綴與特殊變數。
- `d181b97`：變數指派、字串與陣列。
- `8e1bb5a`：變數參照與運算子。
- `9ebe0dc`：事件標籤與觸發條件。
- `1e25a7b`：腳本指令分類與使用說明。

### 程式範例修正原則

原葡萄牙文文件曾將部分腳本關鍵字或事件標籤翻譯成自然語言，導致範例可能無法執行。本輪在中文化時恢復必要的原始識別碼，例如 `set`、`OnTouch`、`OnTouchNPC`、`getinstancevar`、`monster` 等；範例中的自然語言訊息可翻譯，但函式名稱、變數前綴、事件標籤及指令語法必須保留。

目前只完成腳本手冊前段及基礎語法章節；第 1 至第 15 類指令的正文仍待逐項翻譯及校對，不能標示整份手冊完成。


### 腳本指令第 1 類「基本指令」翻譯完成（2026-11-30）

核心 Fork 工作分支：`feature/hadepanda-full-rename`。

已完成第 1 類基本指令，範圍包含：
- 訊息視窗、色彩代碼、多行訊息、導航連結、物品／URL／任務／訊息／提示框連結。
- 對話流程：`next`、`clear`、`close`、`close2`、`close3`、`end`。
- 變數與函式操作：`set`、`setd`、`getd`、`getvariableofnpc`、`getvar`、`callfunc`、`callsub`、`getarg`、`getargcount`、`return`、`function`、`is_function)。
- 條件與流程控制：`if`、`jump_zero`、`switch`、`while`、`for`、`do...while`、`freeloop)。
- 陣列操作：`setarray`、`cleararray`、`copyarray`、`deletearray`、`inarray`、`countinarray`。

核心提交包含：
- `f232971`：訊息視窗、色彩、導航及連結語法。
- `2fc10e1`：對話流程與變數指令。
- `0c11a1b`：選單、動態選項及輸入指令。
- `41b7894`：函式呼叫與使用者自訂函式。
- `ac61627`：子程序呼叫及重複程式碼範例。
- `859022c`：參數回傳、函式定義及函式存在檢查。
- `048e0b7`：條件判斷與巢狀流程。
- `4d29dd4`：條件跳躍與迴圈控制。
- `f50001e`：陣列建立、複製與搜尋。

已對第 1 類區段進行初步文字掃描，未發現常見葡萄牙文敘述詞殘留；仍需再校對程式範例、參數、函式名稱與語法正確性。第 2 類「資訊查詢指令」正文已開始處理，但尚未翻譯完成。


### 腳本手冊資訊查詢指令持續翻譯（2026-11-30）

核心 Fork 工作分支：`feature/hadepanda-full-rename`。

已完成第 2 類「資訊查詢指令」的下列範圍：
- 角色／帳號／NPC 資訊：`strcharinfo`、`convertpcinfo`、`strnpcinfo`。
- 陣列資訊：`getarraysize`、`getelementofarray`。
- 角色能力與識別：`readparam`、`getcharid`、`getnpcid`、`getchildid`、`getmotherid`、`getfatherid`、`ispartneron`、`getpartnerid`、`getlook`、`getsavepoint`、`getcharip`。
- VIP／氣彈／逾時：`vip_status`、`vip_time`、`addspiritball`、`delspiritball`、`countspiritball`、`ignoretimeout`。
- 裝備／物品資料：`getequipid`、`getequipuniqueid`、`getequipname`、`getitemname`、`getbrokenid`、`getequipisequiped`、`getequipisenableref`、`getequiprefinerycnt`、`getequipweaponlv`、`getequiparmorlv`、`getequippercentrefinery`、`getequiprefinecost`、`getareadropitem`、`getequipcardcnt)、`getinventorylist`、`cardscnt`、`getrefine`、`getnameditem`、`getitemslots`、`getiteminfo`、`getequipcardid`、`mergeitem`、`mergeitem2`、`getequiptradability`、`identifyall`、`getenchantgrade`、`getitempos`。
- 地圖／時間／單位數量：`getmapxy`、`mapid2name`、`getgmlevel`、`getgroupid`、`gettimetick`、`gettime`、`gettimestr`、`getusers`、`getmapusers`、`getareausers`、`getunits`、`getmapunits`、`getareaunits`。
- 公會資訊：`getguildname`、`getguildmember`、`getguildmaster`、`getguildmasterid`、`is_guild_leader`、`getcastlename`、`getcastledata`、`setcastledata`、`getgdskilllv`、`requestguildinfo`、`getmapguildusers`。
- 技能與怪物資訊：`getskilllv`、`getskilllist`、`getrandmobid`、`getmonsterinfo`、`getmobdrops`、`skillpointcount`、`getscrate`。

相關核心提交：
- `86cec5a`：角色／NPC／陣列／能力資訊查詢。
- `637bbf4`：角色、公會及 NPC 識別資訊。
- `9a6578f`：VIP、氣彈與逾時控制。
- `380cd38`：裝備欄位與精煉資訊。
- `4c3a8a1`：武器、防具、精煉成本與掉落區域查詢。
- `f5a5783`：物品清單與命名物品查詢。
- `820e7e1`：物品資料、合併與鑑定指令。
- `08d45ce`：地圖位置、群組與時間查詢。
- `fa25ac2`：公會成員、城堡與技能查詢。
- `931013a`：技能清單與隨機怪物查詢。
- `cd99cb3`：怪物資料、掉落與技能點數查詢。

第 2 類仍有後續命令尚未翻譯；第 3 類「條件檢查指令」已開始，尚未完成。後續須持續核對葡萄牙文文件中被翻譯錯誤的指令名稱，恢復真正的腳本函式／常數識別碼。

## 最新同步進度（2026-11-30）

本節以核心 Fork `forever5206526/brHades` 的 GitHub 實際提交狀態為準，補正前述較早階段的工作分支紀錄。正式進度庫仍以本檔 `main/README.md` 作為唯一進度入口。

### 核心 Fork 合併狀態

- [x] Pull Request #1 已合併至 `forever5206526/brHades` 的 `main`。
- 合併提交：`2e02080c6ea78d650a5b6025e9a78b6b14746bd2`。
- 本輪文件翻譯修改已直接提交至核心 Fork 的 `main`，不再以尚未合併的舊工作分支作為本輪成果依據。
- `doc/script_commands.txt` 最近一批提交：`7d100681c9bde0853994654d943e24b45e71f573`（翻譯權限與怪物控制指令說明（十二））。
- 上述提交更新的檔案 Blob SHA：`4e51c98cf45606b5b5f68159da51b796dc056bbc`。

### 文件中文化最新進度

#### `doc/script_commands.txt`

- [x] 已分批翻譯前言、腳本語法與載入概念、變數與運算子、事件標籤，以及第 1 類基本指令和第 2 類資訊查詢指令的部分內容。
- [x] 本輪已完成 12 批後續正文翻譯，涵蓋租賃物品、物品隨機選項與附魔、物品搜尋／刪除／計數、物品群組、製作與裝備操作、商店搜尋、倉庫、公會倉庫、郵件、拍賣、婚姻／收養、角色控制及怪物生成等說明。
- [ ] 全文仍未完成。最近一輪處理約至第 6,415 行附近；後續必須從該處往後逐段檢查並翻譯剩餘葡萄牙文正文，再進行全檔語言殘留與語法校對。
- [ ] 必須保留腳本指令、函式、事件標籤、變數、常數、參數、設定鍵、路徑及可執行範例；只翻譯自然語言說明，不得將可執行識別碼當成一般文字改寫。
- [ ] 完成後需核對 `doc/script_commands_en.txt` 的引用關係，再決定是否整併或移除英文副本；目前不得先行刪除。

#### `doc/atcommands.txt`

- [x] README 先前記錄的第 1 至第 11 節翻譯工作包含系統、資料庫、玩家資訊、動作、管理、隊伍、公會、寵物、生命體、頻道及氏族指令。
- [ ] 尚須以核心 Fork `main` 的實際檔案為準，完成全檔逐段檢查，確認是否仍有英文說明、重複區塊、標題錯位或翻譯遺漏；在校對完成前不標記為最終驗收完成。
- [ ] 保留所有 `@command` 名稱、參數、權限識別、設定鍵、路徑及輸出格式。

### 分支整理狀態

以上分支清單為先前盤點時的歷史紀錄，已不再代表目前狀態。2026-11-30 最新核對結果：核心 Fork `forever5206526/brHades` 僅有 `main`；正式進度庫 `forever5206526/HadePanda` 僅有 `main`。先前曾建立的 feature／backup 分支已不在目前分支清單中。

### 接續執行順序

1. 從 `doc/script_commands.txt` 約第 6,415 行後續內容繼續翻譯，逐批提交至核心 Fork `main`。
2. 完成腳本指令手冊後，執行全檔語言殘留、章節完整性、識別碼與範例語法校對。
3. 以核心 Fork `main` 的實際檔案完整校對 `doc/atcommands.txt`。
4. 再依序盤點其他 `doc/` 文件、`conf/` 與 `db/` 中可翻譯的自然語言說明及註解；不改動執行時資料、設定鍵或程式識別碼。
5. 在具備分支刪除能力後，核對合併狀態及備份需求，再清理非 `main` 分支。

### 本次同步原則

本節記錄的是截至 2026-11-30 已確認的 GitHub 提交與文件工作狀態。文件翻譯不等於程式功能移植或編譯驗收；本輪沒有新增任何 VS2019／VS2022／VS2026 建置通過紀錄，Visual Studio 12 格驗收仍以實際執行結果為準。

## HadePanda 全面更名補正：Visual Studio 方案檔（2026-11-30）

已依照使用者先前確認的「使用者可見名稱、Visual Studio／開發名稱、原始碼內部識別名稱」全面更名要求，補正核心 Fork 根目錄仍沿用 brHades 品牌名稱的 Visual Studio 方案檔。

### 本次已完成並核對

- [x] 將 `brHades.sln` 更名為 `HadePanda.sln`，保留原方案內容及專案 GUID。
- [x] 將 `brHades.slnLaunch` 更名為 `HadePanda.slnLaunch`，保留原啟動設定及四個伺服器專案啟動項目。
- [x] 更新 `.github/workflows/build_servers_msbuild.yml` 的兩處 MSBuild 方案路徑，改為 `HadePanda.sln`。
- [x] 從核心 Fork `main` 移除舊的 `brHades.sln` 與 `brHades.slnLaunch`。
- [x] 重新讀取新方案檔、新啟動設定及建置工作流程，並檢查 Git tree：新檔案存在、舊檔案不存在，workflow 已使用新方案檔名。

### 核心 Fork 提交

- 新增 `HadePanda.sln`：`77612e3183326518b89f5e39ddc2fea0c270e761`
- 新增 `HadePanda.slnLaunch`：`78f285a0fa64a38287ad56f45a2b0f2eecb95f14`
- 更新 MSBuild workflow：`ea02f438f5a223dd8e6e3f6f73476d9da0710b78`
- 移除舊方案檔：`9099d8f98c015ce43924e0d823bea16bbdfa582e`
- 移除舊啟動設定檔：`b192d5d52cc5bd383a74252ac53c570bb805c00c`

### 尚待驗收

- [ ] 尚未實際使用 Visual Studio 開啟 `HadePanda.sln` 執行建置；檔案存在及路徑更新不等於編譯通過。
- [ ] 繼續盤點各 `.vcxproj` 的顯示名稱、輸出執行檔名稱、啟動黑窗標題及程式內部品牌字串，按全面更名原則逐項處理。
- [ ] 更新 VS2019／VS2022／VS2026 × Debug／Release × PRE／RE 的 12 格驗收紀錄；未實際執行前維持 0/12。

本次僅完成 Visual Studio Solution 與 Launch 設定檔名，以及 MSBuild workflow 路徑更名；不代表所有 Project、執行檔與原始碼識別名稱均已完成更名。

## 最新操作紀錄：腳本指令手冊持續繁體中文化（2026-11-30）

本節為最新實際操作紀錄，優先於本文件較早的行數、分支與工作階段描述。

### 核心 Fork 實際提交

以下修改均直接提交至 `forever5206526/brHades` 的 `main`，沒有建立新分支：

- [x] `88fc2920ae12890329034f6159380c268cd15c78`：翻譯怪物與 NPC 指令並修正範例語法。
- [x] `d22ba6965b49b1fb93613ad10bcd948a6855caa9`：翻譯召喚怪物與 NPC 控制指令。
- [x] `9325e2925a17622cda792adb63299be09e50c0b8`：翻譯 NPC 事件呼叫與計時器指令。

### 本輪完成範圍

- [x] 怪物尺寸常數恢復為實際可用的 `Size_Small`、`Size_Medium`、`Size_Large`；保留 `AI_*` 常數識別碼。
- [x] 翻譯 `monster`、`areamonster`、`areamobuseskill`、`killmonster`、`killmonsterall`、`strmobinfo`、`mobcount`、`clone`、`summon`、`addmonsterdrop`、`delmonsterdrop`、`mob_setidleevent`。
- [x] 翻譯 NPC 啟用／停用、隱藏、卸載、複製、偽裝、事件呼叫、對話訊息、聊天室訊息、顯示設定及計時器相關說明。
- [x] 修正錯誤翻譯的 `permission_add`、`permission_remove` 函式名稱。
- [x] 修正怪物任務範例中事件標籤與變數名稱不一致、座標參數格式錯誤等問題。
- [x] 修正 NPC 事件範例中被翻譯成葡萄牙文的事件標籤／函式名稱，恢復 `OnEmote`、`emotion` 等可執行識別碼。
- [x] 保留程式函式、事件標籤、常數、參數及設定路徑；僅翻譯自然語言說明與範例訊息。

### 分支狀態重新核對

2026-11-30 本輪重新查詢 GitHub 分支清單：

- `forever5206526/HadePanda`：只剩 `main`。
- `forever5206526/brHades`：只剩 `main`。

因此，本文件較早章節中提及核心 Fork 尚有 `feature/*` 或 `backup/*` 分支的描述已過時，以本節最新核對結果為準。後續所有修改繼續直接提交 `main`，不得建立其他分支。

### 尚未完成與下一步

- [ ] `doc/script_commands.txt` 尚有後續章節及參數簽名需要逐段檢查；本輪完成範圍不代表整份手冊已完成。
- [ ] 繼續由 NPC 計時器章節後方逐段翻譯，並同步修正被錯誤翻譯的腳本識別碼。
- [ ] 全檔完成後，檢查葡萄牙文殘留、章節順序、指令簽名、事件標籤、常數、範例語法及引用文件。
- [ ] 之後完整校對 `doc/atcommands.txt`，再依序處理其他文件與設定說明。
- [ ] Visual Studio 12 格 x64 Clean + Rebuild 尚未實際執行；目前仍為 0/12，不得標記通過。

本輪是文件翻譯與範例修正，不代表 Pandas 功能移植、程式編譯或遊戲內回歸測試已完成。

## 追加操作紀錄：進度條、廣播與動態商店指令（2026-11-30）

本次繼續直接修改核心 Fork `forever5206526/brHades` 的 `main`，未建立任何分支。

- [x] 核心提交：`6fc204b82916acdebfc8e4a5171b531c7a066697`（翻譯進度條、廣播與動態商店指令）。
- [x] 翻譯 `progressbar`、`progressbar_npc`、`announce`、`mapannounce`、`areaannounce`、`callshop`、`npcshopitem` 的參數說明。
- [x] 將命令簽名中的葡萄牙文參數名稱改為繁體中文描述，保留所有腳本函式名稱、旗標、常數、變數及可執行語法。
- [x] 移除重複的「5.1 時間相關指令」標題，避免章節重複。
- [x] 確認核心 Fork 分支仍只有 `main`。

### 下一個處理位置

`doc/script_commands.txt` 已完成至動態商店的 `npcshopitem` 說明。下一步從其後方繼續逐段處理剩餘腳本指令，優先翻譯命令簽名中殘留的葡萄牙文參數名稱及自然語言正文，並檢查範例中的函式名稱與事件標籤是否保持可執行。

## 追加操作紀錄：等候室、地圖旗標與公會指令（2026-11-30）

本輪繼續在核心 Fork `forever5206526/brHades` 的 `main` 直接提交，未建立新分支。

- [x] `484b3c766820ab2d3c610bd27e049e3d464c165b`：翻譯 NPC 商店與等候室指令參數。
- [x] `01660b2b8beb035cd41bd0021e5a9fea87021236`：翻譯地圖旗標與公會相關指令參數。
- [x] `d40a002860bac87224c7ba8ff500b23c81592b84`：翻譯公會戰與 NPC 移動指令。

### 本輪完成範圍

- [x] 翻譯 NPC 商店新增／刪除商品、商店附加、商品更新等參數。
- [x] 翻譯等候室建立、刪除、事件啟用／停用、狀態查詢、玩家傳送及踢出等指令參數。
- [x] 翻譯地圖旗標設定／移除／查詢、戰鬥設定旗標、傳送門、地圖傳送及公會復活指令參數。
- [x] 翻譯 GvG、守護者、公會同盟及 NPC 移動相關指令參數與殘留葡萄牙文說明。
- [x] 翻譯除錯訊息指令及其範例輸出文字。
- [x] 保留腳本指令名稱、mapflag 常數、戰鬥設定鍵、事件標籤及其他可執行識別碼。

### 接續位置

`doc/script_commands.txt` 已處理至第 6 類「其他指令」中的 `debugmes`／`errormes` 區段。後續由該位置繼續逐段翻譯，並同步核對命令參數與程式實際註冊名稱。

## 追加操作紀錄：介面、單位與其他指令（2026-11-30）

以下工作均直接提交至核心 Fork `forever5206526/brHades` 的 `main`：

- [x] `d6af997bce2c58d2249e86724d978bb65eeab694`：翻譯其他指令與地圖標記參數。
- [x] `00b6186dc93c042574245493ca38ccaa99da1352`：修正 Laphine 指令名稱並翻譯介面指令。
- [x] `18b7ea5cfce9f6de6e0387d03131f57f6b46379e`：翻譯 Laphine 介面與單位控制指令。

### 本輪完成範圍

- [x] 翻譯 `logmes`、`globalmes`、`rand`、`viewpoint`、`viewpointmap`、`cutin`、`emotion`、`misceffect`、`soundeffect` 等指令參數。
- [x] 修正範例中被誤翻譯的 `viewpoint` 指令名稱。
- [x] 依核心原始碼確認 Laphine 升級函式名稱為 `laphine_upgrade()`，修正文件中錯誤翻譯的 `atualização_laphine()`。
- [x] 翻譯背景音樂、PvP、atcommand／charcommand 綁定、攝影機、精煉、造型師、Laphine 合成與升級等介面指令參數。
- [x] 翻譯銀行、附魔階級、聲望、物品改造、附魔、提示及彈出視窗指令參數。
- [x] 翻譯單位移動、攻擊、傳送及停止移動指令參數。
- [x] 修正 `unitwalk` 範例中座標分隔符號錯誤（`150.150` 改為 `150,150`）。

### 接續位置

`doc/script_commands.txt` 已進入第 6.1 節「單位相關指令」，目前處理至 `unitstopwalk`。下一步繼續檢查單位旗標、單位資訊查詢及後續指令，並逐項核對實際註冊名稱，避免將腳本函式或參數識別碼翻譯成自然語言。

## 追加操作紀錄：單位、字串、地圖、副本、任務與戰場指令（2026-11-30）

以下修改均直接提交至核心 Fork `forever5206526/brHades` 的 `main`，沒有建立其他分支：

- [x] `27abb75b187531959f6f9d546058a60b6fd64574`：翻譯單位技能與資料操作指令。
- [x] `f7da91b8bf2757feb2f2b2cc61a82993ad9a7cac`：翻譯單位資訊與數學輔助指令。
- [x] `225f0dd0a2323f57cfa8e01495ce38cfdb7e0c0f`：翻譯數學、SQL 與物品資料指令。
- [x] `bc99c4a779e44e8d57b9e22333f6d5757b7af8fd`：翻譯字串處理函式參數。
- [x] `4d50924d4c2e54e21d04c2423df40121347b9b30`：翻譯字串搜尋與地圖格子指令。
- [x] `7cc693a94a6ac6a1eec26029a38bf4318138d589`：翻譯副本與地圖工具指令。
- [x] `c93ee46bd285f08f093feab221f984fe402271f7`：翻譯副本條件與任務資訊指令。
- [x] `1013ad75d8c9cd117a821e5bfc4eeba25f56e929`：翻譯任務介面與戰場隊伍指令。
- [x] `3fd527d61cd4d7087cc5bd48fe0332779c8b509b`：翻譯戰場與寵物指令參數。

### 本輪完成範圍

- [x] 單位技能施放、單位資料讀取／設定、元素精靈資訊及 NPC 技能指令參數。
- [x] 單位類型、怪物／生命體／寵物／傭兵／元素精靈／NPC 資料索引清單保留原始常數名稱。
- [x] 數學函式、SQL 查詢、物品資料修改及字串處理函式的參數名稱中文化。
- [x] 修正錯誤翻譯的 Laphine 函式名稱及地圖格子指令範例，保留實際存在的 `CELL_BASILICA`、`CELL_WALKABLE` 常數。
- [x] 翻譯地圖格子、地圖牆壁、自由座標搜尋及相關查詢指令。
- [x] 翻譯副本建立、進入、查詢、條件檢查、變數操作及任務提示指令。
- [x] 翻譯任務接取／完成／刪除／轉換、任務狀態查詢、任務介面及戰場隊伍管理指令。
- [x] 翻譯戰場怪物、隊伍移動、重生座標、地圖預約、隊伍資料及戰場資料庫查詢參數。

### 接續位置

`doc/script_commands.txt` 已處理至第 10 節「寵物指令」開頭。後續從寵物指令繼續翻譯，並持續核對所有函式名稱、常數、事件標籤、參數及範例語法。整份手冊仍未完成全檔校對。

## 追加操作紀錄：寵物、生命體、傭兵、隊伍、頻道與成就指令（2026-11-30）

以下修改均直接提交至核心 Fork `forever5206526/brHades` 的 `main`：

- [x] `5ee35ebc76d6aab2ec3c8830bff5259de74b91d5`：翻譯寵物生命體與傭兵指令。
- [x] `12c1a3aefb1b61bbc5a8191f218a6cab8c776087`：修正隊伍範例並翻譯隊伍管理指令。
- [x] `c6289a485a4bd56aaac3f1980ce5c55ab0332df2`：翻譯隊伍導航與隨機選項指令。
- [x] `855613935e381eebfce8c9ad70c337b946ba14d4`：翻譯隨機選項與頻道指令參數。
- [x] `3b91d34b4272b8ddf9d1866fae3c949726f44ddb`：翻譯頻道與成就管理指令。
- [x] `5182fb7ff2fac57e564c844a77eb9389fe672c3a`：翻譯名望與對話視窗指令參數。

### 本輪完成範圍

- [x] 寵物捕捉、孵化、寵物資訊、寵物 AI 與自動加成指令參數。
- [x] 修正範例中錯誤翻譯的 `makepet` 指令名稱。
- [x] 翻譯生命體進化、變異、資訊查詢及親密度調整指令；保留 `hommutate`、`morphembryo` 等實際指令名稱。
- [x] 翻譯傭兵建立、刪除、治療、狀態及公會忠誠度／召喚次數指令。
- [x] 修正隊伍範例中遭翻譯破壞的 `getpartymember`、`for`、`!=` 等腳本語法。
- [x] 翻譯隊伍管理、導航、隨機選項、頻道、成就、名望、自動拾取及對話視窗指令參數。
- [x] 依核心原始碼核對 `achievementinfo` 回傳行為，補正文件中未完成的說明：未啟用成就回傳 -1、資料庫不存在的成就回傳 0、無效類型回傳 -2。

### 文件初步進度

`doc/script_commands.txt` 目前已從前段持續處理至檔案末端，最新檢查為 10,902 行。這代表第一輪已到達 EOF，不代表整份文件已完成驗收；仍須進行全檔葡萄牙文殘留掃描、腳本識別碼檢查、參數簽名一致性檢查及範例語法校對。

### 下一步

- [ ] 全檔掃描葡萄牙文殘留與未翻譯參數名稱，逐項處理，不可把函式名稱、常數、事件標籤或資料庫路徑翻譯掉。
- [ ] 核對本輪修改過的腳本範例，修正仍存在的語法或變數錯誤。
- [ ] 完成 `doc/script_commands.txt` 驗收後，再依 README 排程處理 `doc/atcommands.txt`。



## 最新操作紀錄：腳本指令手冊殘留翻譯與識別碼補正（2026-11-30）

本輪依核心 Fork `forever5206526/brHades` 的 `main` 實際檔案繼續驗收 `doc/script_commands.txt`。確認前一階段雖已處理至檔案結尾，仍有大量葡萄牙文參數、範例文字及被誤翻譯的可執行識別碼，因此不能將全文標記為完成。

### 本輪直接提交至核心 Fork main

- [x] `45407c9a2b274e9029ef43e86938d34c2317c00b`：翻譯物品指令參數並修正腳本範例。
- [x] `901f9796929f639b834ac704db1c962c303ee0db`：修正物品群組與物品技能文件識別碼。
- [x] `a66f22bf8ac973776ab93ca9625118e662d0a54a`：翻譯製作與裝備管理指令說明。

### 已處理範圍

- [x] 翻譯物品建立、綁定、租賃、地圖掉落、搜尋、刪除、數量查詢及租賃物品查詢等參數。
- [x] 修正範例中被翻譯破壞的 `getnameditem`、`getinventorylist`、`searchitem`、`getmapxy`、`for`、`input` 等腳本識別碼。
- [x] 修正物品群組及綁定物品範例中的 `countbound`、`groupranditem`、`getrandgroupitem`、`getgroupitem` 等識別碼與參數。
- [x] 恢復物品技能範例中的資料庫 YAML 欄位名稱及布林值（例如 `Id`、`AegisName`、`Type`、`Flags`、`Script`、`true`），避免將設定語法翻譯成無效內容。
- [x] 翻譯製作、料理、符文、裝備修復、精煉、卸裝、清空物品欄及裝備指令說明。
- [x] 依核心 `src/map/script.cpp` 核對並恢復 `repair`、`repairall`、`clearitem`、`equip`、`autoequip`、`enable_items`、`disable_items` 等實際指令名稱。

### 尚未完成

- [ ] `doc/script_commands.txt` 仍有其他章節殘留葡萄牙文及被誤翻譯的指令名稱，必須繼續逐段掃描與修正。
- [ ] 本輪只完成上述區段，尚未完成全檔識別碼、參數簽名、範例語法及語言殘留驗收。
- [ ] 完成腳本手冊全檔校對後，再完整校對 `doc/atcommands.txt`。
- [ ] Visual Studio 12 格 x64 Clean + Rebuild 仍未執行；目前仍為 0/12。

本輪所有程式文件修改均直接提交至核心 Fork 的 `main`，未建立其他分支。文件翻譯及識別碼修正不代表 Pandas 功能已移植或編譯測試通過。

## 終端機資訊全面繁體中文化規範（2026-11-30）

### 強制規則

HadePanda 專案所有由專案本身提供、控制或顯示於終端機／命令提示字元／PowerShell／Windows 主控台的使用者可見資訊，一律使用繁體中文（臺灣用語）。不得以英文或其他語言顯示一般操作說明、提示、狀態、進度、成功訊息、警告、錯誤說明、互動選單、確認文字、使用方式、參數說明及專案日誌。

### 適用範圍

- 啟動器、伺服器程式及相關工具的終端機標題、啟動提示、操作選單、輸入提示、狀態訊息與結束訊息。
- Login、Char、Map、Web 等伺服器的啟動、連線、登入、斷線、資料載入、資料儲存、執行狀態及錯誤／警告日誌。
- 設定檔檢查、資料庫連線、資料表初始化、SQL 執行、檔案讀寫、網路服務及權限檢查所輸出的專案訊息。
- PowerShell、批次檔、建置輔助腳本、安裝／更新／備份／還原工具及 GitHub Actions 工作流程中由本專案撰寫的輸出文字。
- 編譯前檢查、建置矩陣、測試、驗收、部署及診斷工具所提供的提示、摘要、錯誤分類與結果報告。
- 所有專案自訂的除錯訊息、例外處理訊息、警告、錯誤代碼說明及使用者操作回饋。

### 翻譯與相容性原則

1. 只翻譯面向使用者的自然語言文字；不得翻譯或任意變更程式識別碼、函式／API 名稱、變數、命令列參數、指令名稱、設定鍵、資料表／欄位名稱、檔名、路徑、環境變數、網路協定、錯誤代碼及其他必要技術字串。
2. 終端機命令、可執行語法、參數順序、輸出格式中供程式解析的固定欄位，以及第三方工具要求的原始字串，必須維持正確，不得為了中文化而破壞相容性。
3. 專案自行產生的錯誤與診斷訊息，應以繁體中文清楚說明原因、影響及可採取的處理方式；必要技術識別碼可在中文說明中原樣附列。
4. 對編譯器、連結器、資料庫客戶端、Git 或其他第三方工具直接產生且無法由本專案控制的原始輸出，不得偽稱已完成翻譯或擅自改寫其原始診斷。應由專案建置／操作腳本提供繁體中文階段提示及結果摘要；若需翻譯診斷，另提供不遮蔽原始內容的繁體中文解說。
5. 統一終端機文字編碼為 UTF-8，並確認 Windows 主控台能正確顯示繁體中文；不得以亂碼、簡體中文或其他語言作為預設輸出。
6. 新增或修改任何終端機輸出時，必須同步遵守本規範；既有輸出則依模組逐步盤點、修正及驗證。
7. 驗收時須實際檢查各伺服器啟動與關閉、成功及失敗情境、資料庫連線成功及失敗、設定錯誤、使用者輸入錯誤、建置與測試摘要，確認專案自有訊息均為繁體中文，並確認技術命令及輸出功能未受影響。

### 執行狀態

- [ ] 全面盤點啟動器及 Login／Char／Map／Web 終端機輸出。
- [ ] 全面盤點原始碼中的專案自有訊息、警告、錯誤與除錯輸出。
- [ ] 全面盤點 PowerShell、批次檔及建置／測試工作流程輸出。
- [ ] 統一並驗證 UTF-8 編碼及 Windows 主控台繁體中文顯示。
- [ ] 逐模組完成中文化與成功／失敗情境驗收。

本規範自加入 README 起即為後續開發的強制要求；目前僅完成規範登記，尚未代表終端機所有輸出已實際完成中文化或驗收。

## Git Commit 歷史訊息繁體中文化重建完成紀錄（2026-11-30）

本節更新先前的 Commit 中文化進度，以下狀態以本次提供並確認的重建結果為準。

### 核心 Fork：`forever5206526/brHades`

- [x] 已將 `feature/hadepanda-full-rename` 相對 brHades 基準新增的 18 個 HadePanda 專案提交，重建為繁體中文 Commit 標題與說明訊息。
- 重建後分支最新提交：`3ed4e3bca8484c854e90a1841582f069ff2c3c17`。
- 重建前已建立備份分支：`backup/pre-commit-translation-20261130`。
- 重建前後最新提交的 Git tree SHA 均為 `0e599fc8209750eca58cfc50ce09a7c18ec9a512`，確認本次只改寫提交歷史訊息，檔案樹內容未因此變更。

### 正式進度庫：`forever5206526/HadePanda`

- [x] 已將 `main` 上初始提交之後的 15 個 HadePanda 專案提交，重建為繁體中文 Commit 標題與說明訊息。
- 重建後 `main` 最新提交：`6a5bfed6d75f16bd378f0e63dbbcf0364fd7a8cb`。
- 重建前已建立備份分支：`backup/pre-commit-translation-20261130`。

### 本項驗收結論與注意事項

- [x] 核心 Fork：18 個專案提交訊息重建完成。
- [x] 正式進度庫：15 個專案提交訊息重建完成。
- [x] 核心 Fork 重建前後 Git tree SHA 相同，確認檔案內容及目錄樹未因訊息重建而改變。
- [x] 本次重建前均已建立備份分支。
- [ ] 尚未據此宣稱所有未來新增提交都會自動翻譯；後續每次提交仍須遵守本 README 的繁體中文 Commit 標題與說明強制規範。

以上是 Git 提交歷史訊息重建紀錄。備份分支建立狀態是重建當時的紀錄，不代表備份分支目前仍存在；目前分支清單須另行以 GitHub 實際狀態核對。



## 最新 GitHub 狀態同步（2026-11-30）

本節為目前狀態的優先依據；若前文歷史紀錄與本節不同，以本節及 GitHub 當下實際內容為準。

### 儲存庫與分支核對

- [x] 核心開發 Fork：`forever5206526/brHades`。
- [x] 正式進度紀錄庫：`forever5206526/HadePanda`。
- [x] 核心 Fork 目前僅有 `main` 分支。
- [x] 正式進度紀錄庫目前僅有 `main` 分支。
- [x] 本輪核對時，兩個儲存庫均未列出先前的 feature／backup 分支。
- [ ] 上游 `AoShinRO/brHades` 尚未合併本 Fork 的 HadePanda 專案變更。

### 核心 Fork 最新提交

截至本次查詢，核心 Fork `main` 最近可見的專案提交如下：

- `a66f22bf8ac973776ab93ca9625118e662d0a54a`：翻譯製作與裝備管理指令說明。
- `901f9796929f639b834ac704db1c962c303ee0db`：修正物品群組與物品技能文件識別碼。
- `45407c9a2b274e9029ef43e86938d34c2317c00b`：翻譯物品指令參數並修正腳本範例。

以上為 GitHub 提交搜尋結果中最近的提交紀錄；後續仍應在每次更新時重新核對 HEAD，不將舊 SHA 當成永久最新版本。

### HadePanda Visual Studio 方案更名

- [x] 核心 Fork `main` 已存在 `HadePanda.sln`。
- [x] 已確認舊的 `brHades.sln` 在核心 Fork `main` 無法讀取（GitHub 回傳 404），與舊檔移除紀錄一致。
- [x] 已讀取 `HadePanda.sln`，確認方案檔可由 GitHub 取得。
- [x] 已記錄 `HadePanda.slnLaunch` 及 MSBuild workflow 路徑更名工作。
- [ ] 尚未以 Visual Studio 實際開啟方案並完成建置；方案檔更名完成不等於編譯驗收完成。

### 文件中文化與 Commit 狀態

- [x] 核心 Fork `main` 已持續提交腳本指令手冊的繁體中文翻譯及識別碼修正；最近提交包含物品、物品群組、物品技能、製作與裝備管理章節。
- [ ] `doc/script_commands.txt` 全檔葡萄牙文殘留、識別碼、參數簽名及範例語法驗收尚未完成。
- [ ] `doc/atcommands.txt` 全檔語言殘留與章節完整性驗收尚未完成。
- [ ] 終端機所有專案自有輸出尚未完成全面中文化及成功／失敗情境驗收。
- [x] 後續專案自有 Git Commit 標題與說明均須使用繁體中文；上游原始歷史及必要技術識別名稱不任意改寫。

### 目前驗收基準

- Pandas 五份官方文件完整讀取：完成。
- 五類功能逐項語意與底層程式碼對照：未完成。
- Pandas 指定功能實際移植：未完成。
- NPC Filter／Express 架構實作：未完成。
- mapflag 與 bonus 擴充實作：未完成。
- Visual Studio 2019／2022／2026 × Debug／Release × PRE／RE：仍為 0/12，除非後續取得實際建置紀錄。
- 終端機全面繁體中文化：已建立規範，實際盤點與驗收未完成。
- 上游整合：未完成。

## 進度即時同步與 README 強制更新規則

本規則為專案最高優先級的維護要求，適用於核心開發 Fork、正式進度紀錄庫及所有後續對話。

1. **任何變動都必須同步更新本文件。** 只要核心 Fork 或正式進度庫發生程式碼、文件、設定、資料庫、建置流程、分支、Commit、測試、驗收、問題狀態或執行順序變動，就必須在同一輪操作中更新本檔 `main/README.md`。
2. **先完成實際操作，再立即記錄。** 每批修改或每個有意義的操作階段完成後，立即更新 README，記錄日期、儲存庫、分支、檔案路徑、Commit SHA、修改內容、驗證結果及尚未完成事項；不得累積多輪工作後才補記。
3. **狀態必須可追溯。** 只記錄已由 GitHub 實際檔案、Commit、Actions 或測試輸出確認的結果。規劃、推測、僅讀取、僅建立規範及尚未執行的項目，必須清楚標示為待辦或未驗證，不得標記完成。
4. **同步核對最新狀態。** 更新前先讀取 GitHub 最新 README 與相關檔案；更新後重新讀取 README，確認新增紀錄、狀態及 Commit 已實際保存。若操作失敗，必須記錄失敗原因與目前阻礙，不得宣稱完成。
5. **維護單一進度入口。** 所有正式進度、決策、完成紀錄、未完成清單及接續位置均集中維護於本 README；不得另以聊天訊息取代正式紀錄，也不得讓舊段落與最新狀態互相矛盾。歷史紀錄可保留，但須明確標示日期及歷史性，並由最新狀態段落說明目前狀況。
6. **Commit 規範。** 本專案自行建立的 Git Commit 標題及說明內文一律使用繁體中文（臺灣用語）。README 更新本身也必須提交至正式進度庫 `main`，不得只在聊天中回報。
7. **不得遺漏跨儲存庫變動。** 核心 Fork 的每次實際提交或重要狀態變更，都要同步記錄到正式進度庫 README；正式進度庫本身的變更亦須在 README 留下可追溯紀錄。
8. **回合結束前檢查。** 每次操作告一段落前，確認 README 已反映本回合所有已完成與未完成工作，並提供最新 README 連結及本次實際提交結果。

若單次操作包含多個彼此獨立的修改批次，應逐批記錄；若 README 更新本身產生新的 Commit，亦應將該 Commit 納入後續最新狀態核對。任何情況都不得以「稍後再更新」作為省略紀錄的理由。

## 恢復工作與核心 Fork 最新核對紀錄（2026-11-30）

本節為本輪重新讀取 GitHub 實際狀態後新增的最新紀錄；若前文接續位置、核心 Fork 權限或 Commit 清單與本節不同，以本節及 GitHub 當下實際狀態為準。

### 儲存庫、權限與分支

- [x] 已重新讀取本正式進度庫 `forever5206526/HadePanda` 的 `main/README.md`，以其實體內容恢復工作。
- [x] 已核對核心開發 Fork：`forever5206526/brHades`，預設分支為 `main`。
- [x] GitHub 回報目前連線對核心 Fork 具有管理及 Push 權限，可直接修改核心 Fork，不再受早期「無法寫入／尚待取得可寫入 Fork」紀錄限制。
- [x] 核心 Fork `forever5206526/brHades` 目前只列出 `main`。
- [x] 正式進度庫 `forever5206526/HadePanda` 目前只列出 `main`。
- [x] 已查詢 Pull Request #1，確認其已合併至核心 Fork `main`；合併時間為 2026-11-30 10:32:08 UTC。這是合併至使用者的 Fork，不代表已合併至上游 `AoShinRO/brHades`。
- [x] 核心 Fork 的 `HadePanda.sln` 可由 GitHub `main` 讀取；尚未因此宣稱 Visual Studio 建置成功。

### 核心 Fork 本輪實際修改

以下均直接提交至 `forever5206526/brHades` 的 `main`，沒有建立新分支：

- [x] `57ac6fdb9d2ef1db1b6db2927acc0ad28a26d82e`：翻譯怪物生成指令參數名稱。
  - 修改 `doc/script_commands.txt` 第 6394–6397 行。
  - 將 `monster`／`areamonster` 四種命令簽名中的葡萄牙文參數，改為「顯示名稱」、「怪物 ID」、「怪物名稱」、「事件標籤」、「體型」及「AI 類型」。
  - 保留指令名稱、參數順序、常數與腳本語法。
- [x] `b372c86495ae7a8294f67d869dc05dcfd394c609`：翻譯 NPC 計時參數與注意事項標題。
  - 修改 `doc/script_commands.txt` 中 `sleep`、`sleep2`、`awake` 的參數名稱，將 `milissegundos` 與 `nome do NPC` 改為繁體中文。
  - 將 `*Observações:` 改為 `*注意事項：`。
  - 保留實際指令名稱及可執行範例。

### 修改後驗證

- [x] 重新讀取第 6390–6402 行，確認四種怪物生成命令簽名已保存為繁體中文。
- [x] 重新讀取第 6978–6992 行，確認 NPC 計時命令參數已保存為繁體中文。
- [x] 重新讀取第 8488–8500 行，確認注意事項標題已保存為繁體中文。
- [x] 核心 Fork 最新可見提交已更新為 `b372c86495ae7a8294f67d869dc05dcfd394c609`，前一筆為 `57ac6fdb9d2ef1db1b6db2927acc0ad28a26d82e`。
- [x] `doc/script_commands.txt` 本次讀取共 10,901 行。
- [ ] 尚未完成整份腳本手冊的葡萄牙文殘留、指令識別碼、參數簽名及範例語法全檔驗收；本輪只處理並驗證上述具體位置。
- [ ] 尚未執行 Visual Studio 12 格 x64 Clean + Rebuild；驗收仍維持 0/12。

### 最新接續位置與執行規則

1. 後續以核心 Fork `main` 的 `doc/script_commands.txt` 實際內容為準，不再沿用過時的「約第 6,415 行」作為唯一定位；本輪已確認第 6,394–6,397 行及第 6,980 行附近的指定參數殘留並完成修正。
2. 繼續由文件實際檢查出的下一批未翻譯自然語言／參數開始，先辨識程式識別碼與語法，再逐批修改及驗證。
3. README 前文「取得可寫入 Fork」及「尚未能修改核心原始碼」等內容屬較早階段的歷史紀錄；目前核心 Fork 已可寫入，後續直接提交 `main`。歷史段落不得再當成目前阻礙。
4. 每一批核心 Fork 修改完成後，立即更新本正式進度庫的 `main/README.md`，記錄 Commit SHA、修改路徑、驗證及下一個接續位置。
5. 文件翻譯不等於 Pandas 功能移植、程式編譯或遊戲內測試；所有驗收狀態維持實際證據所支持的程度。


## HadePanda 品牌、繁體中文與腳本手冊修訂紀錄（2026-11-30）

### 本輪規則確認

- 專案對外暱稱及自有範例名稱使用「HadePanda」；brHades 僅在指向上游核心專案、儲存庫路徑、原始碼識別或必要歷史版本脈絡時保留，不將實際技術來源名稱錯改為品牌名稱。
- 後續由本專案建立的 Commit 標題與說明一律使用繁體中文。
- 專案自有終端機提示、狀態、錯誤及操作說明一律使用繁體中文；技術識別碼、命令列參數、編譯器原始訊息及第三方工具原始輸出不得為了中文化而改寫其語意。終端機輸出仍須逐檔盤點，尚未完成。
- 核心檔案修改直接提交 forever5206526/brHades:main；每批提交後立即更新本 README。

### 腳本指令手冊本輪修改

核心檔案：[doc/script_commands.txt](https://github.com/forever5206526/brHades/blob/main/doc/script_commands.txt)

- 核心 Commit：[e03455cf56bdcfaadf5e45a6c5e048e37b8d5dbd](https://github.com/forever5206526/brHades/commit/e03455cf56bdcfaadf5e45a6c5e048e37b8d5dbd)
- Commit 標題：中文化腳本狀態與技能指令說明並修正範例識別碼
- 本批處理第 5651–6125 行附近的狀態重設、狀態效果、技能效果、能力值、bonus、autobonus、bonus_script、技能授予及抄襲技能說明；並修正部分腳本範例中遭翻譯的指令名稱，例如 freeloop、macro_detector、skill、autobonus、SC_BLESSING。
- 頻道範例中的自有品牌顯示名稱已由 brHades 改為 HadePanda；上游核心專案名稱及必要技術來源敘述保留，避免錯誤改寫來源識別。
- 已核對 SC_BLESSING、resetlvl、resetstatus、resetskill、resetfeel、resethate、skilleffect、skill、freeloop、macro_detector 等實際原始碼定義。
- 原文件中的 ELEMENTO_DE_ARMADURA_SC 未能在核心原始碼找到有效定義，因此本批移除該不可驗證的可執行範例呼叫，保留待確認註記；不得以猜測常數替代。
- 本批已提交至核心 Fork main。完整文件尚有其他葡萄牙文段落及錯誤翻譯識別碼，不能視為全檔完成。

### 待續辦事項

- [ ] 續查第 5660–6400 行殘留葡萄牙文，包含婚姻、收養、角色跟隨、玩家封鎖、權限及 CAPTCHA 範例。
- [ ] 修正所有經原始碼核實的錯誤腳本識別碼；未經核實的名稱不得自行猜測。
- [ ] 全檔掃描剩餘葡萄牙文自然語言、參數名稱及範例註解。
- [ ] 盤點核心程式、啟動器、建置腳本及 GitHub Actions 中的專案自有終端機訊息，逐項中文化並保留技術工具原始輸出。
- [ ] 盤點其他文件、設定及範例中應改為 HadePanda 的品牌暱稱；保留上游專案名稱與實際程式識別碼。
- [ ] 每批核心修改後立即同步本 README，並重新讀取驗證。


### 腳本指令手冊第二批校正（2026-11-30）

- 核心檔案：[doc/script_commands.txt](https://github.com/forever5206526/brHades/blob/main/doc/script_commands.txt)
- 核心 Commit：[1027d76efdac2e1b0fe6d7f2941b42251ab04d1e](https://github.com/forever5206526/brHades/commit/1027d76efdac2e1b0fe6d7f2941b42251ab04d1e)
- Commit 標題：完成角色姿勢與變身指令說明中文化
- 本批清理前一批區段殘留的葡萄牙文，中文化 sit／stand、disguise／undisguise、transform／active_transform 說明，並移除未經核心原始碼證實的錯誤狀態常數範例。
- 同步修正婚姻、婚禮特效、離婚、收養、角色跟隨、玩家移動／技能封鎖及權限檢查範例中的指令識別碼；依 src/map/script.cpp 核對 marriage、wedding_effect、divorce、adopt、permission_check、permission_add、pcblockmove、pcblockskill 等實際函式。
- 核對技能旗標常數後，修正為 SKILL_PERM、SKILL_TEMP、SKILL_TEMPLEVEL、SKILL_PERM_GRANT；不得將自然語言翻譯後的名稱當成腳本常數。
- 此批只涵蓋局部區段，尚未完成 doc/script_commands.txt 全檔中文化及所有腳本範例的靜態／實際執行驗證。



### 腳本指令手冊第三批識別碼與參數校正（2026-11-30）

- 核心檔案：[doc/script_commands.txt](https://github.com/forever5206526/brHades/blob/main/doc/script_commands.txt)
- 核心 Commit：[26282f5b5b8e399c88198a496e2599359a5b7936](https://github.com/forever5206526/brHades/commit/26282f5b5b8e399c88198a496e2599359a5b7936)
- Commit 標題：修正怪物變身與權限驗證腳本範例
- 修正 disguise／undisguise 範例註解、transform／active_transform 說明、婚姻章節標題、角色跟隨參數、setpcblock 參數及 macro_detector 的角色名稱參數。
- 修正 PCBLOCK_IMMUNE、PCBLOCK_COMMANDS 說明文字，並持續將該區段葡萄牙文自然語言改為繁體中文。
- 此批仍屬文件靜態校對，未執行伺服器腳本解析或遊戲內測試；其餘文件段落及全檔掃描仍待完成。


### 腳本指令手冊第四批葡萄牙文清理（2026-11-30）

- 核心檔案：[doc/script_commands.txt](https://github.com/forever5206526/brHades/blob/main/doc/script_commands.txt)
- 核心 Commit：[8ffd39fa38d82b0275c5d723bb2325843417d399](https://github.com/forever5206526/brHades/commit/8ffd39fa38d82b0275c5d723bb2325843417d399)
- Commit 標題：中文化 NPC 移動與任務範例說明
- 本批翻譯 NPC 計時器範例、NPC 移動速度及停止旗標說明、單位資料範例、任務狀態說明與隊伍變更訊息。
- 將 npcstop 旗標說明修正為位元遮罩語意，保留 USW_* 常數與位元 OR 語法；未改動可執行指令名稱。
- 全檔葡萄牙文掃描仍會持續進行；本批不代表整份文件已完成。


### 腳本指令手冊第五批識別碼及文字修正（2026-11-30）

- 核心檔案：[doc/script_commands.txt](https://github.com/forever5206526/brHades/blob/main/doc/script_commands.txt)
- 核心 Commit：[360bd611e4ea0f40fb55b50d00e5d0346bd1f9dc](https://github.com/forever5206526/brHades/commit/360bd611e4ea0f40fb55b50d00e5d0346bd1f9dc)
- Commit 標題：修正商店搜尋與腳本範例中的葡萄牙文識別碼
- 本批處理技能、效果、bonus、autobonus 說明中殘留的葡萄牙文，並將錯誤翻譯的商店搜尋範例修正為 searchstores 及正確的特殊地圖值 all。
- 將搜尋物品範例的區域變數名稱由葡萄牙文 nome 改為 item_name，並同步修改所有引用；區域變數名稱本身雖可自訂，仍統一為清楚的技術命名。
- 本批僅修正已辨識的字串與範例，尚未完成整份腳本手冊的程式解析驗證。


### 腳本指令手冊第六批重複內容清理（2026-11-30）

- 核心檔案：[doc/script_commands.txt](https://github.com/forever5206526/brHades/blob/main/doc/script_commands.txt)
- 核心 Commit：[55807fb178454fee673a63271a7a9873f188dba8](https://github.com/forever5206526/brHades/commit/55807fb178454fee673a63271a7a9873f188dba8)
- Commit 標題：清理腳本手冊重複翻譯與殘留文字
- 本批針對 resetlvl 至 skill／addtoskill 區段清除連續重複的中文翻譯行，移除殘留葡萄牙文片語，並校正悟靈士職業名稱。
- 本批屬文件清理，不等於腳本已通過解析器或執行測試；仍需繼續檢查全檔自然語言、範例及參數識別碼。


### HadePanda 品牌名稱統一（2026-11-30）

- 核心檔案：[doc/script_commands.txt](https://github.com/forever5206526/brHades/blob/main/doc/script_commands.txt)
- 核心 Commit：[9fb9138cff36087db86d476691f437124dadbd34](https://github.com/forever5206526/brHades/commit/9fb9138cff36087db86d476691f437124dadbd34)
- Commit 標題：統一腳本手冊中的 HadePanda 品牌名稱
- 已將腳本手冊內 9 處作為產品／伺服器暱稱使用的 brHades 字樣統一改為 HadePanda；核心來源儲存庫名稱、URL 與程式技術識別碼不作錯誤改名。
- 後續仍須搜尋核心程式、其他文件、啟動器、設定及建置輸出中的品牌暱稱，逐項判斷是否屬於可改名的顯示文字。


## 終端機繁體中文化第一批：核心啟動訊息（2026-11-30）

- 核心檔案：[src/common/core.cpp](https://github.com/forever5206526/brHades/blob/main/src/common/core.cpp)
- 核心 Commit：[27ca65114a96e82e72bddcf47f65ca7d22ecae9b](https://github.com/forever5206526/brHades/commit/27ca65114a96e82e72bddcf47f65ca7d22ecae9b)
- Commit 標題：統一核心啟動訊息並設定 UTF-8 主控台
- 已將核心啟動階段的 SVN／Git 版本資訊、Windows 主控台事件、檔案大小限制、SVN 讀取錯誤、管理員／root 權限警告及工作目錄錯誤訊息改為繁體中文。
- Windows 啟動時加入 SetConsoleOutputCP(CP_UTF8) 與 SetConsoleCP(CP_UTF8)，讓主控台以 UTF-8 顯示及讀取文字；尚未在 Windows 各 Visual Studio 組態實際編譯驗證，需納入後續 12 格建置。
- 此批僅處理 src/common/core.cpp；其他伺服器模組的終端機訊息尚未完成盤點與中文化。


### 終端機繁體中文化第二批：地圖伺服器（2026-11-30）

- 核心檔案：[src/map/map.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/map.cpp)
- 核心 Commit：[cf55a6183718c4560f967045eb890d409b199247](https://github.com/forever5206526/brHades/commit/cf55a6183718c4560f967045eb890d409b199247)
- Commit 標題：中文化地圖伺服器終端訊息與主控台說明
- 本批將地圖區塊／物件錯誤、地圖載入與移除、副本地圖、地圖快取、主控台指令說明、資料庫連線、mapflag 衝突、啟動參數說明、IP 偵測、資料庫讀取時間及 PK 模式等終端訊息改為繁體中文。
- 保留函式名稱、mapflag 名稱、命令列參數、格式化佔位符及控制台色彩標記；此批尚未執行編譯或實際終端輸出驗證。
- 尚未完成其他模組（角色、登入、NPC、管理指令等）的終端訊息盤點與中文化。


### 地圖伺服器終端訊息第二次校驗（2026-11-30）

- 核心檔案：[src/map/map.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/map.cpp)
- 核心 Commit：[3c0cdc583d155295554472513866a1e34a795b49](https://github.com/forever5206526/brHades/commit/3c0cdc583d155295554472513866a1e34a795b49)
- Commit 標題：修正地圖終端訊息參數順序與格式
- 本批複核前一批翻譯後，修正副本地圖建立訊息中的來源／目標參數描述、mapflag 錯誤訊息的格式化參數順序、主控台跨伺服器設定說明及 PK 模式訊息標點。
- 這些修正確保 %s／%d 的型別與原始參數順序一致；尚未完成實際編譯及終端輸出驗證。


### 終端機繁體中文化第三批：角色伺服器（2026-11-30）

- 核心檔案：[src/char/char.cpp](https://github.com/forever5206526/brHades/blob/main/src/char/char.cpp)
- 核心 Commit：[71f70e56ba1a40e78a3a4b806abf5eb2440f38fc](https://github.com/forever5206526/brHades/commit/71f70e56ba1a40e78a3a4b806abf5eb2440f38fc)
- Commit 標題：中文化角色伺服器終端訊息
- 本批中文化角色儲存／載入、資料表操作、角色性別、技能與快捷鍵資料、角色建立／刪除、子網路檢查、LAN 設定、資料庫完整性檢查、角色設定及跨伺服器帳號安全提醒等終端訊息。
- 保留資料庫欄位、設定鍵、PACKETVER、帳號／角色識別碼與格式化參數；尚未執行編譯及實際終端輸出測試。


### 終端機繁體中文化第四批：登入伺服器（2026-11-30）

- 核心檔案：[src/login/login.cpp](https://github.com/forever5206526/brHades/blob/main/src/login/login.cpp)
- 核心 Commit：[3605c2b1942d9483f31e4587189f2c6f85f6611f](https://github.com/forever5206526/brHades/commit/3605c2b1942d9483f31e4587189f2c6f85f6611f)
- Commit 標題：中文化登入伺服器終端訊息
- 本批中文化帳號註冊／建立、DNSBL 封鎖、登入拒絕原因、密碼及客戶端雜湊驗證、帳號 ID、LAN 子網路設定、角色數量限制、VIP 角色數量及設定檔讀取等終端訊息。
- 保留登入狀態值、DNSBL、MD5、設定鍵及格式化佔位符；尚未執行編譯或實際登入測試。


### 終端機繁體中文化第五批：NPC 事件與商店前段訊息（2026-11-30）

- 核心檔案：[src/map/npc.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/npc.cpp)
- 核心 Commit：[3b737c04e80174f85c01f3f8a16123bfe7a1dfb3](https://github.com/forever5206526/brHades/commit/3b737c04e80174f85c01f3f8a16123bfe7a1dfb3)
- Commit 標題：中文化 NPC 事件與商店終端訊息
- 本批中文化以物易物系統、NPC 啟用、事件計時器／佇列、傳送迴圈防護、商店購買錯誤、NPC 載入及部分 NPC／商店解析錯誤訊息。
- 此批訊息仍須逐項核對格式化參數順序；尤其涉及重新排列 %s／%d 的訊息，必須以實際函式參數順序修正後才能視為驗收。


### NPC 終端訊息格式化參數校驗（2026-11-30）

- 核心檔案：[src/map/npc.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/npc.cpp)
- 核心 Commit：[db641d15d2d9a9a7953f3348043b9718cd37a571](https://github.com/forever5206526/brHades/commit/db641d15d2d9a9a7953f3348043b9718cd37a571)
- Commit 標題：校正 NPC 訊息格式化參數順序
- 本批修正 npc_enable、NPC 傳送點／商店座標、NPC 腳本標籤及副本 NPC 複製訊息的 %s／%d 順序，維持與原始函式呼叫參數一致，避免格式錯誤或輸出內容錯置。
- NPC 模組其餘終端訊息仍待續翻譯及完整參數核對。


### NPC 終端訊息中文化第二批：怪物與地圖旗標解析（2026-11-30）

- 核心檔案：[src/map/npc.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/npc.cpp)
- 核心 Commit：[e55fbeb2c6491a10789bae3a684311e890ad1b47](https://github.com/forever5206526/brHades/commit/e55fbeb2c6491a10789bae3a684311e890ad1b47)
- Commit 標題：中文化 NPC 怪物與地圖旗標解析訊息
- 本批中文化 NPC 市集載入、NPC 函式解析、怪物生成定義、地圖旗標、存檔地圖及技能傷害／持續時間旗標的錯誤與警告訊息。
- 保留 mapflag 名稱、資料檔欄位、w1–w4 解析資料及格式化參數；仍須逐項核對所有參數次序與編譯結果。


### NPC 怪物訊息格式化參數複核（2026-11-30）

- 核心檔案：[src/map/npc.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/npc.cpp)
- 核心 Commit：[562e682105036b683db09d4ad200a1129a93b459](https://github.com/forever5206526/brHades/commit/562e682105036b683db09d4ad200a1129a93b459)
- Commit 標題：修正 NPC 怪物訊息參數順序
- 本批將怪物延遲、體型、AI、等級及 X／Y 生成範圍訊息的中文敘述調整為符合原始格式化參數順序，避免 %u、%hd、%d 對應錯誤欄位。


### NPC 終端訊息中文化第三批：來源檔案解析與傳送點警告（2026-11-30）

- 核心檔案：[src/map/npc.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/npc.cpp)
- 核心 Commit：[84535b0560d97f5222d405f8d2de1592ffaa09f3](https://github.com/forever5206526/brHades/commit/84535b0560d97f5222d405f8d2de1592ffaa09f3)
- Commit 標題：中文化 NPC 解析與地圖警告訊息
- 本批中文化 NPC 商店價格警告、來源檔案讀取／編碼／解析錯誤、腳本資料欄位截斷、NPC 複製、事件數量、NPC 重新載入，以及傳送點與區域 NPC／不可行走格衝突訊息。
- 已保留 UTF-8 BOM、TAB、PRIuPTR 等技術標記；格式化參數仍需再做逐項核對。


### NPC 訊息格式化參數第二次複核（2026-11-30）

- 核心檔案：[src/map/npc.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/npc.cpp)
- 核心 Commit：[ee055971b817e4fac19493ca101da1efc7d2c7fc](https://github.com/forever5206526/brHades/commit/ee055971b817e4fac19493ca101da1efc7d2c7fc)
- Commit 標題：修正 NPC 解析與重載訊息參數順序
- 本批修正來源檔案座標、NPC 複製及 NPC 重載訊息中的佔位符順序，確保與實際函式傳入的參數一致。


### 核心啟動錯誤訊息補齊（2026-11-30）

- 核心檔案：[src/common/core.cpp](https://github.com/forever5206526/brHades/blob/main/src/common/core.cpp)
- 核心 Commit：[fe5d64e88fe67ec6d1168ead8e2bae8743d4c7c5](https://github.com/forever5206526/brHades/commit/fe5d64e88fe67ec6d1168ead8e2bae8743d4c7c5)
- Commit 標題：中文化核心重複啟動錯誤訊息
- 將核心重複啟動的致命錯誤訊息改為繁體中文；核心啟動模組的主控台訊息已完成初步翻譯，仍待編譯與 Windows UTF-8 顯示驗證。


### 地圖伺服器致命錯誤與語系訊息補齊（2026-11-30）

- 核心檔案：[src/map/map.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/map.cpp)
- 核心 Commit：[f93504856963fd87f967437fbba5f4168c9ee527](https://github.com/forever5206526/brHades/commit/f93504856963fd87f967437fbba5f4168c9ee527)
- Commit 標題：補齊地圖伺服器致命錯誤與語系訊息中文化
- 補齊地圖伺服器地圖載入狀態、當機時角色儲存警告、跨伺服器設定檔說明，以及訊息語系查找／備援語系提示。


### 角色伺服器終端訊息格式校驗與致命錯誤補齊（2026-11-30）

- 核心檔案：[src/char/char.cpp](https://github.com/forever5206526/brHades/blob/main/src/char/char.cpp)
- 核心 Commit：[9cf193b5cc15d9a6ae0b303b2c3cee97742e2157](https://github.com/forever5206526/brHades/commit/9cf193b5cc15d9a6ae0b303b2c3cee97742e2157)
- Commit 標題：修正角色伺服器訊息參數並補齊錯誤中文化
- 修正角色載入資料摘要、性別代碼、無效技能／快捷鍵、設定解析參數不足及資料表缺失等訊息的繁體中文敘述。
- 依實際參數順序修正性別、技能、快捷鍵及資料表載入訊息的格式化佔位符，避免輸出欄位錯置；補上角色伺服器連接埠繫結錯誤中文化。


### 登入伺服器初始化錯誤訊息補齊（2026-11-30）

- 核心檔案：[src/login/login.cpp](https://github.com/forever5206526/brHades/blob/main/src/login/login.cpp)
- 核心 Commit：[7fbce99484e2431d89fbe5925420bbd5e8a1ad6d](https://github.com/forever5206526/brHades/commit/7fbce99484e2431d89fbe5925420bbd5e8a1ad6d)
- Commit 標題：中文化登入伺服器初始化與連接埠錯誤
- 補齊帳號引擎不存在、初始化失敗及連接埠繫結失敗等登入伺服器致命錯誤訊息。


### 主控台訊息系統內部錯誤中文化（2026-11-30）

- 核心檔案：[src/common/showmsg.cpp](https://github.com/forever5206526/brHades/blob/main/src/common/showmsg.cpp)
- 核心 Commit：[c32061a59b26f327e02490c9e89474ad646470b0](https://github.com/forever5206526/brHades/commit/c32061a59b26f327e02490c9e89474ad646470b0)
- Commit 標題：中文化主控台訊息系統內部錯誤
- 已中文化動態訊息緩衝區提示、空白訊息輸入錯誤及無效訊息旗標錯誤；保留訊息系統函式名稱與參數。


### NPC 動態狀態訊息中文化（2026-11-30）

- 核心檔案：[src/map/npc.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/npc.cpp)
- 核心 Commit：[299cac7acc356d3bc586e7ff4cf3ebaff65e6791](https://github.com/forever5206526/brHades/commit/299cac7acc356d3bc586e7ff4cf3ebaff65e6791)
- Commit 標題：中文化 NPC 顯示與隱藏錯誤狀態
- 將 NPC 顯示／隱藏失敗訊息中的動態狀態值改為「顯示／隱藏」，避免終端訊息殘留英文。


### 管理指令終端除錯訊息中文化（2026-11-30）

- 核心檔案：[src/map/atcommand.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/atcommand.cpp)
- 核心 Commit：[c73c4e67b6861dc93b9d8f3b91072f18a07d7d9b](https://github.com/forever5206526/brHades/commit/c73c4e67b6861dc93b9d8f3b91072f18a07d7d9b)
- Commit 標題：中文化管理指令除錯訊息
- 本批中文化怪物生成追蹤、dropall／stockall／autolootitem 無效物品及重複 ACMD_DEF 的除錯訊息，保留管理指令名稱與識別碼。


### 副本系統終端訊息中文化（2026-11-30）

- 核心檔案：[src/map/instance.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/instance.cpp)
- 核心 Commit：[8da3ca0d93555eab10f3eeaf4691d44a3b0aa06a](https://github.com/forever5206526/brHades/commit/8da3ca0d93555eab10f3eeaf4691d44a3b0aa06a)
- Commit 標題：中文化副本系統終端訊息
- 本批中文化副本建立、擁有者資料、地圖建立、地圖 ID 查詢、副本進入及重新載入錯誤／狀態訊息；格式化參數順序仍須再複核。


### 副本終端訊息參數順序複核（2026-11-30）

- 核心檔案：[src/map/instance.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/instance.cpp)
- 核心 Commit：[0f7e8c5c586788d8cd4043801ebeaec18463378d](https://github.com/forever5206526/brHades/commit/0f7e8c5c586788d8cd4043801ebeaec18463378d)
- Commit 標題：校正副本終端訊息參數順序
- 本批修正副本建立時角色／隊伍／公會／氏族 ID 與副本名稱，以及未知模式訊息的佔位符順序，確保對應原始參數。


### 單位移動與計時器終端訊息中文化（2026-11-30）

- 核心檔案：[src/map/unit.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/unit.cpp)
- 核心 Commit：[833d3d9e4f63ce93fcc81425951134b161adb74a](https://github.com/forever5206526/brHades/commit/833d3d9e4f63ce93fcc81425951134b161adb74a)
- Commit 標題：中文化單位移動與計時器終端訊息
- 本批中文化單位傳送失敗、不可行走目標格、技能計時器刪除錯誤、玩家移除地圖時的異常狀態追蹤及影痕效果上限警告。
- 保留單位 ID、AID／CID、狀態欄位、呼叫位置及格式化參數。


### 狀態系統終端訊息中文化（2026-11-30）

- 核心檔案：[src/map/status.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/status.cpp)
- 核心 Commit：[5ac89501a89340f1743882f41bcd5049b7a61f03](https://github.com/forever5206526/brHades/commit/5ac89501a89340f1743882f41bcd5049b7a61f03)
- Commit 標題：中文化狀態系統終端錯誤與除錯訊息
- 本批中文化外觀資料缺漏、狀態變更、SC_SPIRIT 技能 ID、狀態效果未實作、INFINITE_TICK 套裝 bonus、計時器空指標／不相符及無效狀態常數等訊息。
- 保留 SC_*、INFINITE_TICK、NoWarning 與格式化參數；尚未執行編譯與遊戲內狀態測試。


### 技能系統終端訊息中文化（2026-11-30）

- 核心檔案：[src/map/skill.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/skill.cpp)
- 核心 Commit：[7234c577f999d8d6b61d2d6eb23541db64f11edd](https://github.com/forever5206526/brHades/commit/7234c577f999d8d6b61d2d6eb23541db64f11edd)
- Commit 標題：中文化技能系統終端錯誤與除錯訊息
- 本批中文化技能配置、施放結束、計時器、技能群組、冷卻上限、資料庫容量及技能傷害資料解析等訊息，並翻譯原始碼中已停用的除錯輸出註解。
- 保留技能 ID、配置識別碼、MAX_* 常數與格式化參數；尚待參數順序複核及編譯驗證。


### 技能終端訊息格式化參數複核（2026-11-30）

- 核心檔案：[src/map/skill.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/skill.cpp)
- 核心 Commit：[06f423e8861c02fd8bf158139cc19d0a4628a7ca](https://github.com/forever5206526/brHades/commit/06f423e8861c02fd8bf158139cc19d0a4628a7ca)
- Commit 標題：修正技能訊息格式化參數順序
- 本批修正單位配置、技能傷害資料及武器精煉除錯訊息中的參數順序，確保數值欄位與實際函式引數一致。


### 物品資料庫終端訊息中文化（2026-11-30）

- 核心檔案：[src/map/itemdb.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/itemdb.cpp)
- 核心 Commit：[6d9bc1dc1ed41fa9b4dc9bc5c1764e663b6d59bd](https://github.com/forever5206526/brHades/commit/6d9bc1dc1ed41fa9b4dc9bc5c1764e663b6d59bd)
- Commit 標題：中文化物品資料庫終端警告與錯誤訊息
- 本批中文化物品類型欄位驗證、購買／販售價格、盾牌外觀、物品群組、item_db 查找、不可裝備清單、輪盤資料庫及 itemmoveinfo 產生訊息。
- 此批訊息仍須核對格式化參數順序，尤其物品價格與輪盤等級欄位；完成複核後才可列為驗收。


### 物品資料庫訊息參數順序複核（2026-11-30）

- 核心檔案：[src/map/itemdb.cpp](https://github.com/forever5206526/brHades/blob/main/src/map/itemdb.cpp)
- 核心 Commit：[d983cdf47a80e1f0dd031dac0360f5ad362d0802](https://github.com/forever5206526/brHades/commit/d983cdf47a80e1f0dd031dac0360f5ad362d0802)
- Commit 標題：修正物品資料庫訊息參數順序
- 本批校正物品購買／販售價格及輪盤物品 ID、數量、旗標訊息中的 %d／%u／%hu 對應順序。


### 腳本指令手冊葡萄牙文參數修正（2026-11-30）

- 核心檔案：[doc/script_commands.txt](https://github.com/forever5206526/brHades/blob/main/doc/script_commands.txt)
- 核心 Commit：[1cdb494fc6c180af7369ccefeb82d02224a6d58d](https://github.com/forever5206526/brHades/commit/1cdb494fc6c180af7369ccefeb82d02224a6d58d)
- Commit 標題：修正地圖標記指令的葡萄牙文參數
- 將 `viewpoint` 與 `viewpointmap` 說明中的葡萄牙文參數 `<ação>` 統一修正為 `<動作>`，與兩個指令簽名一致。
- 保留指令名稱、參數順序、數值定義及範例程式碼；重新讀取第 7638–7685 行，確認兩處說明均與簽名一致。
- 本次全檔葡萄牙文重音字元掃描未發現其他命中；此結果不等於已完成所有自然語言、未翻譯英文字串及腳本識別碼的完整人工驗收。
- 全檔參數簽名掃描顯示多數英文項目屬於實際識別碼、API 名稱、語法變數或保留字（例如 `char_id`、`account_id`、`OnClock`、`OnMinute`），不可直接翻譯；後續須逐項依原始碼確認，不可因中文化改動可執行識別碼。
- 「所有暱稱 brHades 改為 HadePanda」仍須對核心 Fork 全部可檢索檔案做完整盤點；目前 GitHub 程式碼搜尋未回傳可用命中，不能據此宣稱全庫已完成更名。核心基底／上游網址及程式碼識別碼不應盲目替換。
- 後續待辦：續查本手冊自然語言說明與參數名稱；比對實際腳本引擎識別碼；盤點啟動器、終端輸出及建置腳本中的產品顯示名稱；完成後再記錄全庫更名驗收結果。


### 腳本指令手冊第二次殘留掃描（2026-11-30）

- 核心檔案：[doc/script_commands.txt](https://github.com/forever5206526/brHades/blob/main/doc/script_commands.txt)，最新檔案共 10,886 行。
- 已確認 `<ação>`、`<nome do mob>`、`<milissegundos>`、`<rótulo do evento>` 均不存在於目前版本。
- 葡萄牙文重音字元掃描結果為 0；針對常見葡萄牙文詞彙及英文說明句型的第二次掃描，未發現可確認的未翻譯自然語言殘留。
- 本次掃描不會把英文技術識別碼、函式名稱、事件標籤、API 參數、C/C++ 型別或範例語法當成翻譯錯誤；例如 `char_id`、`account_id`、`OnClock` 等必須保留原樣。
- 核心 Fork 的 GitHub 程式碼搜尋目前未提供可用索引結果，因此不能宣稱已完成整個儲存庫的 `brHades` 品牌字串盤點。核心 README 已以 HadePanda 作為專案名稱；其中指向 `AoShinRO/brHades` 的上游來源、Fork 路徑及「保留 brHades 原架構」屬來源識別資訊，不應誤改成不存在的網址或抹除來源。
- 本輪沒有更動可執行腳本語法以外的程式碼，也未執行編譯；本手冊後續仍須進行逐段人工語意審查及腳本執行測試。


## GitHub 實際狀態恢復與本輪修正（2026-11-30）

### 恢復依據

- 已重新讀取本 README（正式進度庫 `forever5206526/HadePanda` 的 `main`），並以核心 Fork `forever5206526/brHades` 的 `main` 實際檔案與 Commit 為準恢復工作。
- 正式進度庫與核心 Fork 均只核對到 `main` 分支。
- 核心 Fork 最新原有提交為「修正地圖標記指令的葡萄牙文參數」；正式進度庫最新原有提交為「記錄腳本手冊第二次殘留掃描」。
- 本次重新檢查確認前一輪對話曾提及的三項修改當時並未反映在 GitHub：`obtertempos()` 仍在腳本手冊、`tools/runserver.bat` 輸出仍為英文、MSBuild workflow 名稱仍為英文。故以本節更正先前未經 GitHub 驗證的完成宣稱。

### 本輪已實際提交核心 Fork main

1. `doc/script_commands.txt`：移除第 3072 行錯誤的葡萄牙文識別碼 `obtertempos()` 及其重複說明區塊。原始碼實際註冊名稱為 `getitempos`，不應新增不存在的指令名稱。
   - Commit：`238e56e8ad1a5d8b66f0f490c0aa1c3051c50073`
2. `tools/runserver.bat`：將啟動、停止、狀態及重複啟動提示改為繁體中文，並加入 `chcp 65001 >nul` 以設定 UTF-8 主控台字碼頁；保留 start／stop／watch／status 參數、程序判斷、批次標籤及執行檔名稱。
   - Commit：`916e913a54ec2802fd7cc428993baba415d4c16e`
3. `.github/workflows/build_servers_msbuild.yml`：將 GitHub Actions 工作流程顯示名稱及兩個 Debug 建置步驟名稱改為繁體中文；沒有改動建置矩陣、MSBuild 命令或組態。
   - Commit：`e64cac10538b009b48bf1ebb099a3f1bd1f3b627`

### 本輪寫入後的檔案核對

- `doc/script_commands.txt`：重新讀取後未再找到 `obtertempos`。
- `tools/runserver.bat`：重新讀取後確認 UTF-8 字碼頁設定及繁體中文啟動提示存在。
- MSBuild workflow：重新讀取後確認 Debug PRE 步驟名稱已為繁體中文。
- 以上僅為 GitHub 檔案內容核對；尚未在 Windows 實際執行批次檔，也未執行 Actions 或編譯，因此不能視為執行／編譯通過。

### 恢復後的未完成項目

- [ ] `doc/script_commands.txt` 全檔逐段人工語意驗收（目前 10,886 行；需區分自然語言與不可翻譯的腳本識別碼、API、格式字串及範例）。
- [ ] 全庫自有品牌暱稱盤點；GitHub 程式碼搜尋未提供可用全庫索引，不得以搜尋無結果判定沒有殘留。
- [ ] 啟動器、其他批次檔、PowerShell、CMake／Visual Studio 專案及終端輸出完整盤點；本輪只處理 `tools/runserver.bat` 與 MSBuild workflow 顯示名稱。
- [ ] MSBuild workflow 擴充為 VS2019／VS2022／VS2026 × Debug／Release × PRE／RE 共 12 格，並建立本機 PowerShell 腳本；目前實際建置驗收仍為 0/12。
- [ ] 執行 Windows 批次檔測試、腳本執行測試及完整編譯驗證。
- [ ] NPC Filter／Express、事件標籤、地圖標記、效果調整器及 Pandas 五類功能仍按既有章節逐項分析與實作；目前不能宣稱已移植。

### 下一個工作批次

繼續對 `doc/script_commands.txt` 進行逐段語意審查，優先核對自然語言殘留、重複／錯誤識別碼及參數說明與原始碼註冊是否一致；每批修改後先讀回核心檔案驗證，再更新本 README。終端輸出盤點擴大至登入、角色、地圖、網頁伺服器啟動器及其他自有工具。所有後續自有 Commit 標題與說明均使用繁體中文。


## 再次恢復核對與啟動器補正（2026-11-30）

- 本次重新讀取正式進度庫 `main/README.md`，目前 Blob SHA：`70765b0ecc66316021093645680348ac22a4abfb`；正式進度庫最新原有 Commit：`be806ed084b93b72ac5c194612373651a5489f5d`（記錄 GitHub 實際狀態與本輪修正）。
- 核心 Fork 與正式進度庫均僅核對到 `main` 分支。
- 核心 Fork 最近三筆提交依序為：`e64cac10538b009b48bf1ebb099a3f1bd1f3b627`（中文化 Visual Studio 建置工作流程名稱）、`916e913a54ec2802fd7cc428993baba415d4c16e`（中文化伺服器啟動器終端輸出）、`238e56e8ad1a5d8b66f0f490c0aa1c3051c50073`（移除腳本手冊錯誤的葡萄牙文指令）。
- 重新讀取 `doc/script_commands.txt`：目前 10,874 行，未找到 `obtertempos`；這只是殘留識別碼檢查，不代表完成全檔人工語意驗收。
- 重新讀取 `tools/runserver.bat` 時，發現 `start` 模式仍殘留英文 `Starting all serv`（先前批次只完整替換 watch 模式），已補正為繁體中文。
  - 補正 Commit：`6aac659762afae7165e6ec72f7bda4ce2f5ba4df`
  - 寫入後讀回確認：英文提示不存在，啟動提示共兩處，分別對應 watch 與 start。
- 現有 MSBuild workflow 已中文化顯示名稱，但矩陣仍只有 windows-latest × PRE／RE，僅有 Debug；VS2019／2022／2026 × Debug／Release × PRE／RE 的 12 格矩陣仍未建立，實際驗收仍為 0/12。
- 核心 README Blob SHA：`48769233ef8ca601db4e688fabe1d0d341eb1aea`，產品名稱為 HadePanda，來源與授權識別保留規則已明列。
- 本輪未執行 Windows 批次檔、GitHub Actions、腳本執行或編譯；不得標示為通過。

### 目前接續位置

1. 完成 `doc/script_commands.txt` 逐段語意人工驗收，不能只依關鍵字掃描。
2. 繼續盤點登入、角色、地圖、網頁伺服器啟動器及其他工具的終端輸出與 HadePanda 品牌顯示名稱。
3. 修正並擴充 Visual Studio 三版本 × 四組態的 12 格工作流程及本機 PowerShell 腳本。
4. 依正式 README 既有規劃繼續 NPC Filter／Express、地圖標記、效果調整器及其他 Pandas 功能的底層語意比對與移植。


## 共用工具啟動器繁體中文化（2026-11-30）

### 核心 Fork 實際修改

本批針對 `tools/serv.bat` 共用啟動流程及其呼叫端進行修改，直接提交至 `forever5206526/brHades` 的 `main`：

- `tools/serv.bat`：加入 UTF-8 主控台字碼頁；將重新啟動模式、倒數提示、正常結束、異常終止、直接執行提醒及找不到執行檔等訊息改為繁體中文；同步翻譯批次檔內的維護註解，保留原有流程標籤、程序回傳值判斷、PING／CHOICE 呼叫及重啟邏輯。
  - Commit：`49282fea3ee8d87679d03d8149f89ff6052a3547`
- 四個伺服器啟動器顯示名稱：`charserv.bat`、`logserv.bat`、`mapserv.bat`、`webserv.bat` 分別改為角色伺服器、登入伺服器、地圖伺服器、網頁伺服器；執行檔名稱及 `%*` 參數轉送保持不變。
  - 對應 Commit：`a5505818cebf0375beb28f4bbbf2716ed0448456`、`397aa4badbebcfc9168cf21cb40359e3759caa72`、`2a8b918033d92c6c2d14c077fe3e7f50ae219a39`、`8d15750a355b19bf95264942c38e785af58f151c`
- 工具啟動器顯示名稱：`mapcache.bat`、`csv2yaml.bat`、`yaml2sql.bat`、`yamlupgrade.bat` 改為繁體中文顯示名稱；保留各工具執行檔及功能參數。
  - 對應 Commit：`5def2f37747c3847500172324d3eeaa81b92036c`、`f868d8c07085943f5c08a5264229f4e20d2a2e96`、`26099a577ac5eb8e1ede0bd4c5707c3eefda3253`、`d68e8dca179f481053ba38a1fff64cbb488616fb`
- 額外修正 `csv2yaml.bat` 的顯示名稱參數：改用單一 token `CSV轉YAML`，避免空白將顯示名稱拆成第三個參數而影響共用啟動器的 `restart_mode` 判斷。
  - 修正 Commit：`ad22f737be73c294d9948d54515d71be9c1bce82`

### GitHub 寫入後核對

- [x] 重新讀取 `tools/serv.bat`，確認繁體中文訊息、UTF-8 設定及既有批次標籤仍存在。
- [x] 重新讀取上述八個呼叫端批次檔，確認顯示名稱已更新，執行檔名稱未變。
- [x] 確認所有顯示名稱均使用單一參數 token，避免與共用啟動器第三參數 `restart_mode` 衝突。
- [x] 以 GitHub Actions API 查詢最近執行紀錄，當時回傳 `total_count: 0`；目前沒有可用的 Actions 執行結果可作為測試證據。
- [ ] 尚未在 Windows 實際執行各批次檔；CHOICE、字碼頁、程序重啟及錯誤分支仍待實機測試。
- [ ] 其他根目錄啟動器（例如 `athena-start`、`install.sh`）及工具目錄以外的終端輸出尚未完成盤點。

### 最新接續位置

1. 續查根目錄 `athena-start`、`install.sh`、`uninstall.sh` 及其他啟動／維護工具的使用者可見輸出，保留命令、路徑、參數及上游識別名稱。
2. 回到 `doc/script_commands.txt`，以分段語意驗收方式核對參數說明、範例與實際註冊，不以英文詞彙掃描結果直接判定為翻譯錯誤。
3. 所有本批修改僅屬啟動器顯示文字與註解中文化，未執行 Windows 測試、伺服器啟動或編譯；不得視為功能測試通過。


## Linux 啟動、安裝與維護腳本中文化（2026-11-30）

### 核心 Fork 實際修改

本批處理根目錄 Linux 啟動與安裝維護腳本的使用者可見訊息，直接提交至 `forever5206526/brHades/main`：

- `athena-start`：將啟動標題、啟動檢查、伺服器狀態、重啟監控、記錄檔提示、錯誤提示及 help 說明改為繁體中文；產品啟動顯示名稱改為 HadePanda。保留 `start/stop/restart/status/watch/help/val_runonce/valchk` 命令、參數、PID 檢查、程序管理及 Valgrind 呼叫。
  - 初次中文化 Commit：`15e8b7a07f196ff312f978363c685cac6c42d40d`
  - 補齊記錄檔分支英文訊息 Commit：`6e4a62bb43877b82c5480c1fd1067eedaf5923aa`
- `install.sh`：中文化參數錯誤、安裝目錄、安裝完成訊息及維護註解；保留 GNU getopt、目錄建立、檔案複製及符號連結流程。
  - Commit：`1ddbf17b8363fc43f82bca1d9ec125003d26ba4f`
- `uninstall.sh`：中文化安裝目錄、確認提示、二進位清理、完整解除安裝及用法訊息；保留 `bin`／`all` 參數與刪除目標。
  - Commit：`4b49f159d914bc2412881a7c67cb2a34fd60b4fa`
- `function.sh`：中文化缺少伺服器執行檔及 sudo 權限不足的錯誤提示。
  - Commit：`7d24b99911c048b4daa3533ce7eabf3f7446a6c2`

### 相容性保留

- `function.sh` 的 `PKG=rathena`、預設安裝目錄 `/opt/rathena` 及對應的系統命令名稱暫時保留，因為它們會影響安裝路徑、符號連結及既有安裝相容性；本批沒有擅自更改套件識別碼或既有目錄契約。
- 伺服器執行檔名稱、PID 檔名、log 路徑、shell 命令及 Valgrind 參數均保留原樣；上游版權行保留 brHades 來源識別。

### GitHub 寫入後核對

- [x] 重新讀取 `athena-start`、`install.sh`、`uninstall.sh`、`function.sh`，確認新內容已保存。
- [x] 檢查 `athena-start` 的 `echo`／`read -p` 使用者提示；可見自然語言已中文化，保留命令名稱、路徑、PID、日誌變數及技術識別碼。
- [x] 核對安裝與解除安裝流程中的 shell 命令、路徑、參數及變數仍保留。
- [ ] 尚未在 Linux／Unix 環境執行 `sh -n`、安裝、解除安裝或伺服器啟動測試；目前只有 GitHub 檔案讀回與靜態文字檢查。
- [ ] 尚未全面盤點 `conf/`、`src/`、`db/` 及其他工具中的終端輸出；本批僅處理上述四個根目錄腳本。

### 最新接續位置

1. 繼續盤點 `src/`、`tools/` 及啟動工具中專案自有的終端輸出，優先處理登入、角色、地圖、網頁伺服器啟動錯誤與資料載入訊息。
2. 回到 `doc/script_commands.txt`，逐段核對自然語言、參數語意及原始碼註冊，保留必要的 API／指令識別碼。
3. Linux 腳本本批只完成文字修改及 GitHub 讀回，尚未執行 shell 語法檢查或安裝測試，不得標記為執行通過。


## 登入與角色伺服器主控台中文化（2026-11-30）

### 核心 Fork 實際修改

- `src/login/logincnslif.cpp`：將登入伺服器命令列說明、選項描述、主控台輸入類型、伺服器存活狀態、設定檔重新載入、建立帳號的參數錯誤／失敗／成功訊息及 help 指令說明改為繁體中文；保留 CLI 選項、主控台命令、函式名稱及參數格式。
  - Commit：`e872f4b948d89ee44a428eb1893487ad41f1cc3c`
- `src/char/char_cnslif.cpp`：將角色伺服器命令列說明、選項描述、主控台輸入類型、伺服器存活狀態、設定檔重新載入及 help 指令說明改為繁體中文；保留 CLI 選項、主控台命令、函式名稱及參數格式。
  - 中文化 Commit：`651844051fe77bbcc3605ddc4e482cba39b1936d`
  - 跳脫字元校正 Commit：`1bdde22f821e123c09a41dd8d20ee9fdbe484b20`。重新核對後將 C++ 字串中的換行、定位字元、空字元及引號跳脫恢復為單一正確跳脫層級，避免輸出字面上的 `\\n` 或產生錯誤字元常數。

### GitHub 寫入後核對

- [x] 重新讀取兩個主控台來源檔，確認 Portuguese 提示及說明文字已移除。
- [x] 重新讀取角色伺服器來源檔，確認 C++ 字串中的 `\\n`、`\\t`、`\\0` 與引號跳脫均為正確的單層 C++ 跳脫表示。
- [ ] 尚未執行 C++ 編譯或啟動兩個伺服器檢查主控台輸出；目前只完成 GitHub 內容讀回及靜態檢查。
- [ ] 登入／角色伺服器主程式仍有其他歷史 Portuguese／English 訊息待逐項核對；本批只處理兩個主控台介面檔。

### 最新接續位置

1. 續查 `src/web/web.cpp` 的網頁伺服器資料庫連線、設定載入、啟動與關閉訊息。
2. 再處理 `src/login/login.cpp`、`src/char/char.cpp` 中可確認為自然語言的殘留訊息，逐一檢查格式化參數，不翻譯 API、識別碼、封包欄位或 SQL 欄位。
3. 每批修改後必須重新讀回相關檔案；尚未實際編譯前，不得宣稱通過。


## 網頁伺服器訊息繁體中文化（2026-11-30）

### 核心 Fork 實際修改

- `src/web/web.cpp`：中文化設定檔不存在、設定路徑錯誤、主控台靜音設定、設定載入完成、資料庫連線／失敗／成功、資料庫關閉、網頁伺服器啟動／停止／就緒及命令列用法訊息。
  - 第一批中文化 Commit：`92ad7ed694e6e8bc9a680d8e6bcbda75defc20e0`
  - 補齊重複出現的設定路徑及資料庫連線錯誤訊息 Commit：`d61dc4b73c201bc31971f89f733a7eee29b6aa86`
- 保留 HTTP 存取紀錄格式、資料庫連線參數順序、設定鍵、PACKETVER、連接埠及伺服器內部識別名稱。

### GitHub 寫入後核對

- [x] 重新讀取 `src/web/web.cpp`，確認修改已保存。
- [x] 再次搜尋本檔 ShowInfo／ShowWarning／ShowError／ShowStatus 訊息，確認原先識別出的 Portuguese／English 設定、資料庫連線及啟停提示均已替換。
- [ ] 尚未執行網頁伺服器 C++ 編譯、資料庫連線或 HTTP 請求測試；目前只有 GitHub 檔案讀回及靜態文字檢查。

### 最新接續位置

1. 續查 `src/login/login.cpp` 與 `src/char/char.cpp` 的 Portuguese／English 自然語言訊息，先核對格式化參數及上下文，再分批中文化。
2. 後續擴大至 `src/map/` 的啟動、資料載入、錯誤及終端訊息；不得翻譯函式、設定鍵、封包欄位、SQL 欄位或其他必要識別碼。
3. 本批沒有執行 C++ 編譯或網頁伺服器測試，不得標示為通過。


## 登入與角色伺服器主程式訊息補正（2026-11-30）

### 核心 Fork 實際修改

- `src/login/login.cpp`：中文化子網路資訊讀取、登入伺服器綁定 IP、程序結束及關閉訊息。
  - Commit：`84d89c59ff2c31738831a8a5c0b71fd692e91fe3`
- `src/char/char.cpp`：中文化每帳號角色數量、子網路資訊讀取、登入／角色伺服器 IP 與綁定 IP、程序結束及關閉訊息。
  - Commit：`913f10bb005bab68fa00cf299b1af311ed9ba524`
- 僅替換自然語言字串，保留格式化參數數量與順序（例如 `%d`、`%s`）、伺服器變數、IP 轉換函式及既有控制流程。

### GitHub 寫入後核對

- [x] 重新讀取兩個來源檔，確認本批文字已保存。
- [x] 針對本批發現的 Portuguese／English 訊息再次檢索，確認指定殘留均已消失。
- [ ] 尚未執行登入／角色伺服器編譯或實際啟動；格式化參數及執行輸出仍須透過編譯與執行驗證。
- [ ] 兩個檔案其他模組的訊息仍需持續逐段盤點；本批只處理已確認的自然語言殘留。

### 最新接續位置

1. 繼續盤點 `src/map/` 中的終端輸出，優先從伺服器啟動、設定載入、資料庫讀取、地圖載入及錯誤訊息著手。
2. 之後再擴大至其他 `src/` 模組及 `conf/`、`db/` 工具輸出。
3. 所有中文化修改仍未經 Visual Studio 建置矩陣或實際伺服器測試；VS 12 格驗收維持 0/12。


## 地圖伺服器與 NPC 載入訊息中文化（2026-11-30）

### 以核心 Fork 最新實際提交恢復進度

重新讀取本 README 時，核心 Fork `forever5206526/brHades/main` 已經有四筆尚未記錄於本 README 的地圖／NPC 訊息中文化提交。已逐筆讀取 Commit 差異，並重新讀取兩個最新來源檔確認修改存在。

- `src/map/map.cpp`：
  - [`85c7905387d24f10d24d34eec4855a03b981d216`](https://github.com/forever5206526/brHades/commit/85c7905387d24f10d24d34eec4855a03b981d216)：中文化怪物生成數量、地圖快取／地圖載入進度、快取檔案開啟失敗、翻譯資料載入及檔案建立失敗訊息。
  - [`7191776b9c1408a9cdb8ee52ea0e3eb33fa2fda8`](https://github.com/forever5206526/brHades/commit/7191776b9c1408a9cdb8ee52ea0e3eb33fa2fda8)：中文化怪物移除數量、地圖快取初始化錯誤、地圖資料庫與日誌資料庫連線／關閉訊息、地圖伺服器結束／關閉／就緒訊息及角色資料保存失敗訊息。
- `src/map/npc.cpp`：
  - [`17c8aa46fdaf7ab1d8a5a9e4ac2280f1052e79a3`](https://github.com/forever5206526/brHades/commit/17c8aa46fdaf7ab1d8a5a9e4ac2280f1052e79a3)：中文化 NPC 腳本載入開始訊息。
  - [`1208fff9572b9b41cb86a778107eb164bcbf2c51`](https://github.com/forever5206526/brHades/commit/1208fff9572b9b41cb86a778107eb164bcbf2c51)：中文化全域事件執行結果、NPC 腳本檔案載入進度及 NPC 商店載入統計。

### 最新檔案讀回結果

- [x] `src/map/map.cpp` 已重新讀取，最新 Blob SHA：`68f1192031284466f0f0e922c84471c9c9b50084`，共 5,475 行；確認地圖載入、快取錯誤、資料庫連線／關閉及地圖伺服器就緒訊息均已保存。
- [x] `src/map/npc.cpp` 已重新讀取，最新 Blob SHA：`b29838b0388599d08ae9c58a2c4c0477a2a64b4b`，共 6,381 行；確認 NPC 載入、事件執行結果及商店載入統計訊息均已保存。
- [x] 四筆 Commit 的差異均只替換自然語言顯示字串；格式化參數、顏色控制碼、資料表名稱、函式及控制流程保留。
- [ ] 尚未執行地圖伺服器 C++ 編譯、地圖快取讀取、NPC 腳本解析或遊戲內事件測試；目前只有 GitHub Commit 差異與檔案讀回驗證。

### 最新接續位置

1. 繼續檢查 `src/map/` 其餘檔案的 `ShowInfo`、`ShowNotice`、`ShowWarning`、`ShowError`、`ShowStatus`、`ShowFatalError` 及相關終端輸出，區分自然語言與技術識別碼後逐批中文化。
2. 對 `src/map/map.cpp`、`src/map/npc.cpp` 做全檔 Portuguese／English 訊息盤點；本批只確認已提交的訊息，不代表兩個檔案所有輸出均已中文化。
3. 之後再擴大至 `src/map/skill.cpp`、`src/map/status.cpp`、`src/map/pc.cpp` 等模組，優先處理啟動、資料載入、錯誤與狀態訊息。
4. 每批核心 Fork 修改後立即同步本 README；沒有實際建置或執行證據時，不得標示編譯或功能測試通過。


## 玩家資料與技能資料錯誤訊息中文化（2026-11-30）

### 核心 Fork 實際修改

- `src/map/pc.cpp`：中文化簽到獎勵資料的未知物品、獎勵數量無效／超過上限、缺少日期獎勵、登入角色職業 ID 無效、最後儲存地圖不存在，以及背包／手推車／倉庫移除無效或停用物品的伺服器記錄訊息。
  - 初次中文化 Commit：`5923c59e2888de6ff8a0e4e900f9ba5ac7cb920c`
  - 格式化參數順序校正 Commit：`116259a18ef56cb2f5798e0ef366fec51545f96d`
- `src/map/skill.cpp`：將變更材料技能資料不支援物品 ID 的錯誤訊息完整中文化。
  - Commit：`cacbb372d0c9ef93be7ba72c3f70b7dc6f61186f`

### 參數與相容性檢查

- [x] 每個修改字串均核對原始呼叫的格式化參數數量與順序；尤其簽到獎勵及職業錯誤訊息曾在初次修改後發現參數順序與原始變數不一致，已另行修正並再次讀回。
- [x] 保留 `pc_attendance_load`、`pc_authok`、`skill_parse_row_changematerialdb` 等診斷函式識別前綴、物品 ID、角色 ID、資料庫名稱及程式流程。
- [x] 重新讀取 `src/map/pc.cpp` 與 `src/map/skill.cpp`，確認所有本批中文文字已保存。
- [ ] 尚未執行 C++ 編譯、簽到獎勵載入、角色登入、物品清理或技能資料載入測試；本批只完成 GitHub 檔案讀回及靜態檢查。

### 最新檔案狀態

- `src/map/pc.cpp` 最新 Blob SHA：`32070d662775784d4eca19c489222f69031db776`。
- `src/map/skill.cpp` 最新 Blob SHA：`4b3ace2b6966f24d657bbbb98f75dfd87b4f9dff`。

### 最新接續位置

1. 繼續檢查 `src/map/pc.cpp` 其餘角色登入、技能樹、角色參數、變數登錄、金錢／點數及位置錯誤訊息；保留函式診斷前綴，逐項核對格式化參數。
2. 再盤點 `src/map/skill.cpp` 中其他可見自然語言訊息，英文技能常數、技能名稱、資料表欄位及識別碼不做翻譯。
3. 接續檢查 `src/map/status.cpp`，再擴大其他地圖伺服器模組。
4. 目前所有這些修改仍未經 C++ 編譯或伺服器執行測試；VS 12 格驗收仍維持 0/12。


## 角色技能、租賃與點數診斷訊息第二批中文化（2026-11-30）

### 核心 Fork 實際修改

- `src/map/pc.cpp`：再中文化 18 則伺服器診斷訊息，涵蓋氣球計時器、租賃物品計時器、登入資料庫角色移除、職業技能樹正規化、自動念咒上限、物品掉落加成參數、技能 ID／等級錯誤、負數 Zeny、商城／卡普拉點數不足及點數溢位。
  - Commit：`4a71279b4a2f3d5421ebc2ab1c44469d84ca0c2b`

### 參數與內容驗證

- [x] 修改前逐一確認 18 個原始字串各自只匹配一次。
- [x] 逐字串比較 C/C++ 格式化參數序列（包含 `%d`、`%s`），確認數量、型別與順序完全一致。
- [x] 保留診斷函式前綴、Zeny、商城點數、卡普拉點數、帳號／角色識別碼及既有控制流程。
- [x] 寫入後重新讀取 `src/map/pc.cpp`，確認本批 18 則文字均已保存。
- [ ] 尚未執行 C++ 編譯、角色登入、技能樹載入、計時器、商城點數或物品掉落功能測試。

### 最新檔案狀態

- `src/map/pc.cpp` 最新 Blob SHA：`ae1ce703052fb8a133617c41f3b51ae4a8561bf5`。
- 前一批簽到／物品清理錯誤訊息及參數順序校正仍保留，未被覆蓋。

### 最新接續位置

1. 繼續處理 `src/map/pc.cpp` 其餘技能、角色位置、參數／變數註冊、事件計時器與物品清理訊息。
2. 之後回到 `src/map/skill.cpp`、`src/map/status.cpp`，核對其他自然語言殘留。
3. 每次修改都必須保留格式化參數序列；如有調整參數順序，必須同步調整呼叫參數並額外審查，不得只改字串。
4. 本批仍只有 GitHub 讀回與靜態參數序列檢查，未執行編譯或功能測試；VS 12 格驗收維持 0/12。


## 角色座標、技能與變數診斷訊息第三批中文化（2026-11-30）

### 核心 Fork 實際修改

- `src/map/pc.cpp`：中文化玩家座標設定失敗、技能 ID 無效、技能升級錯誤、未知角色參數、角色變數尚未載入、拒絕設定未同步變數、變數值長度超限、變數作用範圍錯誤及事件計時器不存在等診斷訊息。
  - Commit：`8a657a74c291fe526fad1255d46a9f82a005f373`
- 本批共替換 15 種訊息樣板、17 個實際字串位置（變數作用範圍錯誤訊息各出現兩處）。

### 參數與內容驗證

- [x] 修改前檢查每種字串的出現次數，確認與預期一致。
- [x] 逐一比較格式化參數序列及順序；包含座標、角色名稱、帳號／角色 ID、變數值與長度參數。
- [x] 保留函式診斷前綴、腳本變數名稱、參數識別碼、事件計時器及程式控制流程。
- [x] 寫入後重新讀取 `src/map/pc.cpp`，確認本批所有訊息已保存。
- [ ] 尚未執行 C++ 編譯、玩家傳送、技能查詢、角色變數同步或事件計時器測試。

### 最新檔案狀態

- `src/map/pc.cpp` 最新 Blob SHA：`a736a3f2256cdb1d0455b54abdd362bb1697dcb5`。

### 最新接續位置

1. 繼續盤點 `src/map/pc.cpp` 尚未處理的技能加成上限、狀態效果、角色技能冷卻、角色儲存與其他錯誤輸出。
2. 接續檢查 `src/map/skill.cpp`、`src/map/status.cpp`，並逐步擴展至其他地圖伺服器來源檔。
3. 本批只有 GitHub 讀回及格式化參數靜態比對，未執行編譯或功能測試；VS 12 格驗收維持 0/12。


## 角色效果與獎勵上限訊息第四批中文化（2026-11-30）

### 核心 Fork 實際修改

- `src/map/pc.cpp`：中文化角色名聲值診斷、自動念咒／附加狀態效果／額外掉落／自動效果／屬性傷害加成與抗性效果的數量上限、物品效果機率超出範圍，以及未知角色效果類型等 14 則訊息。
  - Commit：`2cab9dc08a9487a7a7ca441fc465f0bb0b1a2b45`

### 參數與內容驗證

- [x] 每則原始字串均確認只出現一次後才替換。
- [x] 逐一比較格式化參數型別及順序；曾發現未知效果類型訊息的物品 ID 參數原先位於最後，因此保留原始參數順序，沒有移動呼叫端參數。
- [x] 保留 `pc_*` 診斷前綴、物品／群組 ID、職業／種族識別值、效果數值及程式流程。
- [x] 寫入後重新讀取 `src/map/pc.cpp`，確認 14 則訊息均已保存。
- [ ] 尚未執行 C++ 編譯或角色效果、掉落、技能觸發與加成上限測試。

### 最新檔案狀態

- `src/map/pc.cpp` 最新 Blob SHA：`a93cb6727a53a63ace3333d080599047814b0a07`。

### 最新接續位置

1. 繼續處理 `src/map/pc.cpp` 剩餘的 bonus2／bonus3／bonus4／bonus5 上限與未知效果類型訊息，並檢查其他角色狀態輸出。
2. 回頭盤點 `src/map/skill.cpp` 與 `src/map/status.cpp`；目前靜態檢索在 `status.cpp` 未找到符合本次自然語言條件的 Show* 訊息，但仍不代表全檔所有字串已驗收。
3. 本批只有 GitHub 讀回與格式化參數靜態比對，未執行編譯或功能測試；VS 12 格驗收維持 0/12。


## 角色技能加成上限與物品治療訊息第五批中文化（2026-11-30）

### 核心 Fork 實際修改

- `src/map/pc.cpp`：中文化 20 則 `pc_bonus2` 診斷訊息，涵蓋抗性、職業傷害／防禦、技能攻擊／治療／擊退、物品／物品群組治療、SP 消耗、技能延遲、冷卻時間及變動／固定詠唱等效果上限，並處理無效物品與物品群組 ID。
  - Commit：`33767357f470d5515e22993062cf156ba2cda43f`

### 參數與內容驗證

- [x] 20 則原始字串均確認只出現一次。
- [x] 逐一比對格式化參數型別與順序；保留每個技能 ID、數值、百分比及上限參數的原始對應位置。
- [x] 保留 `SP_*` 效果常數及 `pc_bonus2` 診斷識別前綴。
- [x] 寫入後重新讀取 `src/map/pc.cpp`，確認 20 則訊息均已保存。
- [ ] 尚未執行 C++ 編譯或技能效果套用、上限溢位、物品治療及詠唱加成測試。

### 最新檔案狀態

- `src/map/pc.cpp` 最新 Blob SHA：`c5ea2208291a4f998eca3c33a7b0490c22bb4fb7`。

### 最新接續位置

1. 繼續處理 `pc_bonus2` 剩餘技能效果上限及未知效果類型訊息。
2. 接著處理 `pc_bonus3`、`pc_bonus4`、`pc_bonus5` 的未知效果類型訊息，保留效果常數與參數順序。
3. 再回到 `src/map/skill.cpp`、`src/map/status.cpp` 做更完整的自然語言掃描。
4. 本批只有 GitHub 讀回與格式化參數靜態比對，未執行編譯或功能測試；VS 12 格驗收維持 0/12。


## 多層角色效果錯誤與 SP 治療訊息第六批中文化（2026-11-30）

### 核心 Fork 實際修改

- `src/map/pc.cpp`：中文化 `pc_bonus2` 至 `pc_bonus5` 的未知效果類型診斷（包含物品組合、單一物品及未知使用情境），並中文化物品 SP 治療與物品群組 SP 治療的無效 ID／數量上限訊息。
  - Commit：`1599c46f5a1da49b4f9d66a7dd9edcea24b58503`
- 本批共替換 16 則訊息；保留效果數值參數、物品 ID、`SP_*` 常數與各層 `pc_bonusN` 診斷前綴。

### 參數與內容驗證

- [x] 16 則原始字串均確認只出現一次。
- [x] 逐一比對格式化參數型別及順序，確認多層效果參數與物品 ID 的排列未改變。
- [x] 寫入後重新讀取 `src/map/pc.cpp`，確認 16 則訊息均已保存。
- [ ] 尚未執行 C++ 編譯、物品 SP 治療加成或多層角色效果腳本測試。

### 最新檔案狀態

- `src/map/pc.cpp` 最新 Blob SHA：`8d4a991abbe7dc31e3c60d2e2b8e6715f66ad2ac`。

### 最新接續位置

1. 續查 `src/map/pc.cpp` 尚未中文化的獎勵效果、技能冷卻與角色狀態診斷訊息。
2. 對 `src/map/skill.cpp` 及 `src/map/status.cpp` 做下一輪完整掃描；目前 `status.cpp` 尚未發現符合自然語言條件的 Show* 輸出。
3. 之後盤點其他 `src/map/` 檔案，並在有 Windows 建置環境時安排 Visual Studio 矩陣驗收。
4. 本批只有 GitHub 讀回及格式化參數靜態比對，未執行編譯或功能測試；VS 12 格驗收維持 0/12。


## Commit 標題語言規範補正（2026-11-30）

### 發現的英文 Commit 標題

以下兩筆核心 Fork 歷史提交的標題未符合「所有 Commit 標題與說明均使用繁體中文」的專案規範：

- `c4749401f6c261c22a35bb925922bc8e17ef9cd7`：原標題 `docs: translate monster script command section to Traditional Chinese`。
  - 建議繁體中文標題：`中文化怪物腳本指令文件`。
- `9379652a197e145758c6f25e7c31d8cb9906c532`：原標題 `docs: finish dialog and memo command translation`。
  - 建議繁體中文標題：`完成對話與備忘傳送指令文件中文化`。

### 歷史處理說明

- [x] 已讀取兩筆 Commit 的實際標題與差異，確認修改檔案皆為 `doc/script_commands.txt`。
- [x] 已確認兩筆提交都位於目前 `main` 的祖先歷史中；目前 `main` 已在這兩筆提交之後繼續累積大量提交（查核時分別領先 147 與 107 筆）。
- [ ] 這兩筆既有 Commit 的標題不能透過一般檔案更新直接修改。若要讓 GitHub 歷史頁面上的原始標題也變成繁體中文，必須從舊提交開始重寫其後所有相依提交並強制更新 `main`，會改變大量既有 Commit SHA 與歷史連結；本次不擅自重寫正式主分支歷史。
- [x] 自本次補正起，新增 Commit 標題與說明一律使用繁體中文，不再使用 `docs:`、`fix:`、`feat:` 等英文前綴。

### 後續處理原則

1. 新提交標題直接使用繁體中文，明確描述實際修改內容。
2. Commit 說明、README 進度紀錄與文件內容均使用繁體中文；程式識別碼、指令名稱、API、資料欄位及必要的上游相容名稱維持原樣。
3. 不為了改標題而重寫整條 `main` 歷史；除非另行明確決定要重寫歷史，否則保留既有 SHA 與連結。


## Commit 標題歷史重寫完成（2026-11-30）

### 核心 Fork 實際處理結果

已依使用者明確授權，重建核心 Fork `forever5206526/brHades` 的 `main` 歷史，修正從怪物腳本指令文件中文化開始，到目前最新主分支為止的整段提交標題。

- 原始起點 Commit：`c4749401f6c261c22a35bb925922bc8e17ef9cd7`
- 原始終點 Commit：`1599c46f5a1da49b4f9d66a7dd9edcea24b58503`
- 原始起點之後至終點：147 筆提交；包含起點共重建 148 筆。
- 新起點 Commit：[`00141e554a210abbc160e79028d49cd31d6f68f4`](https://github.com/forever5206526/brHades/commit/00141e554a210abbc160e79028d49cd31d6f68f4)，標題「中文化怪物腳本指令文件」。
- 原始對話與備忘傳送提交 `9379652a197e145758c6f25e7c31d8cb9906c532`，新 SHA 為 [`3305f83a5fe727c0060b83343d5259e0cc26b3eb`](https://github.com/forever5206526/brHades/commit/3305f83a5fe727c0060b83343d5259e0cc26b3eb)，標題「完成對話與備忘傳送指令文件中文化」。
- 新 `main` HEAD：[`57a800b3827ca50cbf2bbe302158f1e1dd99fcaf`](https://github.com/forever5206526/brHades/commit/57a800b3827ca50cbf2bbe302158f1e1dd99fcaf)。

### 重建方式與驗證

- [x] 148 筆提交逐筆重建，保留每筆原始檔案樹 SHA 與線性父提交順序；已是繁體中文的標題保留原文，原英文標題改為繁體中文。
- [x] 新舊主分支 HEAD 的 Git tree SHA 完全相同：`9dec2f5d967548a2f085c84d8966ee4632c073c3`。這表示重寫只改變提交歷史與訊息，沒有改變最新版本的檔案內容。
- [x] 已使用預期舊 HEAD 作為更新條件，成功強制更新 `main` 至新 HEAD。
- [x] 更新後重新查詢 GitHub：新起點至 `main` 共 147 筆提交；逐筆檢查標題，未發現英文標題殘留。
- [ ] 尚未執行 C++ 編譯、伺服器啟動或 Visual Studio 建置矩陣；本次只處理 Git 歷史，不代表建置或功能測試通過。

### 舊 SHA 與連結注意事項

這次重寫使原本 148 筆提交的 SHA 全部改變，舊 Commit 網址不再代表新歷史。請以新 `main` 與上述新 Commit 連結為準。核心 Fork 的最新檔案內容保持不變。

### 後續規範

所有新 Commit 標題及說明一律使用繁體中文；不得使用英文分類前綴。程式識別碼、API、腳本指令、資料欄位及必要的相容性名稱維持原樣。後續不再為同一段歷史重複重寫。


## 全部 Commit 標題與說明繁體中文化稽核（2026-11-30）

### 本輪實際檢查範圍

- 核心 Fork：`forever5206526/brHades` 的 `main` 完整提交歷史。
- 正式進度庫：`forever5206526/HadePanda` 的 `main` 提交歷史。
- 核心 Fork 透過 GitHub 提交 API 分頁讀取，共取得 448 筆可達提交；最舊提交為 `52062576ca83e0247133862ae4fd5b63f0d3d3f6`。
- 核心 Fork 最近的專案中文化提交標題已符合繁體中文規範；但更早的繼承歷史仍有英文、葡萄牙文、縮寫及無意義標題。
- 已確認的舊標題例子包括：`Initial commit`、`starting point`、`updates and introducing hades_cast`、`Fix badge links in README.md (#239)`、`feat: Add EP21 NPC scripts (#228)`、`Update README.md (#218)`。
- 核心 Fork 早期提交說明也有英文／葡萄牙文段落、英文 PR 範本及自動化協作者註記；不能只改標題就宣稱說明已完成中文化。
- 正式進度庫目前只有初始提交 `Initial commit`，也未符合標題繁體中文規範。

### 必須採用的文字規則

1. 所有新提交的標題與說明一律使用繁體中文，不得使用英文或葡萄牙文敘述。
2. 舊提交標題與說明均列入稽核範圍，不能只處理最近一段提交。
3. 程式符號、API 名稱、檔名、路徑、版本號、PR 編號、網址、必要的協作者身分及 Git 標準 trailer 保留原文，避免破壞追溯資訊。
4. 對舊提交進行改寫時，必須保留每筆提交的 tree、父提交順序及合併拓樸；改寫前先保存完整 SHA 對照表，完成後逐筆比對 tree，確認檔案內容未被改動。
5. 不能把無意義標題（例如單一標點、`test`、`...`）直接翻譯成另一種無意義文字；應依該提交的差異內容命名，並以繁體中文撰寫說明。
6. 不得把上游原始提交誤寫成 HadePanda 新開發；中文化時仍須保留原始變更意圖、PR 編號及來源脈絡。
7. 歷史改寫會改變提交 SHA，並可能影響既有分支、Fork 同步及外部引用；在重寫整段歷史前，必須先完成完整訊息盤點及備份／對照資料。

### 本輪結果與未完成事項

- [x] 讀取核心 Fork `main` 的完整 448 筆提交清單。
- [x] 確認近期已中文化提交與更早繼承歷史仍有不符合規範的訊息。
- [x] 確認正式進度庫初始提交標題仍為英文。
- [ ] 逐筆讀取 448 筆提交的完整標題與說明，建立原 SHA／新訊息／新 SHA 對照表。
- [ ] 依提交差異內容翻譯所有舊標題及說明，保留必要的 Git trailer 與來源資訊。
- [ ] 在不改動任何 tree 的前提下，依父子拓樸重建提交歷史。
- [ ] 對核心 Fork 與正式進度庫完成歷史改寫及逐筆驗證。
- [ ] 確認改寫後分支只有預期的 `main`，並更新本文件中的最終 SHA 與驗證結果。

**目前狀態：本輪完成完整歷史範圍盤點，尚未開始重寫 448 筆歷史。** 不得將本輪稽核記錄描述為全部中文化完成。


## 歷史重寫再次核查與安全修正（2026-11-30）

本節為本輪重新讀取 GitHub 實際資料後的最新狀態，優先於上方較早的歷史盤點文字。

### 實際分支與版本

- 核心 Fork 正式分支 `main` HEAD：`57a800b3827ca50cbf2bbe302158f1e1dd99fcaf`。
- 備份分支 `backup/pre-zh-history-rewrite-20261130` 與目前 `main` 完全相同；比較結果為 0 ahead／0 behind。
- 工作分支 `work/commit-message-zh-rewrite-20261130` 領先 `main` 12 筆，尚未合併。
- 工作分支目前包含歷史重寫工作流程、驗證腳本、訊息對照表及稽核文件；尚未建立 `READY` 標記，重寫工作流程未被觸發。

### 448 筆訊息盤點更正

- 重新透過 GitHub Commit API 分頁讀取核心 Fork `main`，確認可達歷史共 448 筆，HEAD 與最舊提交 SHA 均符合本專案盤點基準。
- 工作分支的 `messages.json` 實際包含 405 筆 SHA 對照，尚缺 43 筆；舊稽核文件所記錄的 230 筆已過時，應以本次讀取的 405 筆為準。
- 448 筆中有 78 筆原始 Commit 訊息包含第二行以後的內文。部分內文含英文／葡萄牙文自然語言、PR 範本或 Git 標準署名 trailer。
- 現有 `rewrite_message.py` 會以對照表字串取代整段 Commit 訊息；目前對照表多數只有標題，若直接執行會刪除原始內文及可能需要保留的 trailer。此程式目前不符合「標題與說明均使用繁體中文」及保留追溯資訊的要求。

### 本輪安全處置

- [x] 重新核對 448 筆提交清單及目前 HEAD。
- [x] 重新核對 main、備份分支及工作分支的實際差異。
- [x] 確認對照表實際數量為 405／448，尚缺 43 筆。
- [x] 發現並確認現有訊息重寫器會丟失原始 Commit 內文；因此沒有建立 `READY`、沒有觸發 Actions、沒有重寫或強制更新 `main`。
- [ ] 補齊 43 筆標題與完整說明的繁體中文對照。
- [ ] 翻譯／整理 78 筆有內文的提交訊息；保留 URL、PR 編號、程式識別碼及必要 Git trailer。
- [ ] 修改重寫器，使其明確處理標題、內文及 trailer，並在任何自然語言內文未完成時拒絕執行。
- [ ] 完成 448 筆逐筆訊息稽核、SHA 對照及 tree／父提交／合併拓樸驗證後，才可觸發歷史重建。

**目前狀態：448 筆歷史重寫尚未執行。main 未被改寫；備份分支仍保留。作者與提交者資訊可依使用者最新授權變更，不再列為必須保留條件；檔案樹與提交關係仍須驗證。**


## 448 筆歷史訊息對照完成與重建前驗證（2026-11-30）

### 完整訊息對照

- [x] 核心 Fork `main` 實際提交清單 448 筆，HEAD 為 `57a800b3827ca50cbf2bbe302158f1e1dd99fcaf`，最舊提交為 `52062576ca83e0247133862ae4fd5b63f0d3d3f6`。
- [x] `messages.json` 已完整涵蓋 448／448 筆提交，沒有缺少或多餘 SHA。
- [x] 78 筆原始提交含標題以外的內文，對照表已全部提供完整訊息，沒有以單一標題覆蓋原始內文。
- [x] 逐行初步掃描訊息，未發現未翻譯的自然語言英文／葡萄牙文；保留的英文僅為程式識別碼、技術符號及必要 Git trailer。
- [x] 4 筆合併提交已從 GitHub API 確認，均為雙親提交。

### 重寫器與驗證器

- [x] 重寫器以 SHA 對照表輸出完整提交訊息，保留內文與必要 trailer。
- [x] 驗證器已強化：確認來源 HEAD、448 筆總數、4 筆合併提交、對照表完整性及每筆原始內文都有對應內容。
- [x] 重建後逐筆比對原始與新提交的 tree SHA、父提交順序、合併拓樸及完整訊息，任何不一致即停止。
- [ ] 尚未建立 `READY`，尚未觸發 GitHub Actions 歷史重建。
- [ ] 尚未取得重建後的 448 筆新 SHA 清單，亦未更新正式 `main`。

### 執行順序

1. 先以 `READY` 觸發 Actions，在獨立的 `rewrite/historical-commits-zh` 分支產生候選歷史。
2. 讀回候選分支，逐筆核對 448 筆提交、tree SHA、父提交順序、4 筆合併提交與繁體中文完整訊息。
3. 所有驗證通過後才更新正式 `main`；若 Actions 失敗或任何一筆不符，保留原始 `main` 及備份分支，不進行強制更新。
4. 歷史正式更新後才開始處理 brHades／Pandas 合併問題。

**目前狀態：448 筆完整訊息對照已完成，重寫器驗證已加強；尚未執行歷史重建，正式 main 未變動。**


## 448 筆 Commit 歷史繁體中文化正式完成（2026-11-30）

### 正式分支結果

- [x] GitHub Actions 執行成功：Run #3，執行紀錄：https://github.com/forever5206526/brHades/actions/runs/46452926038。
- [x] 核心 Fork `main` 已更新為新 HEAD：`e7fa100980f0cda66feabef46ff78a8b57d5b820`。
- [x] 448 筆提交全部重建；4 筆合併提交全部保留。
- [x] 448 筆提交標題與完整說明均已對照繁體中文；78 筆原本含內文的提交均保留完整內文。
- [x] GitHub Actions 驗證器逐筆確認 448 筆 tree SHA、父提交順序、合併拓樸及完整訊息一致。
- [x] 新舊 HEAD 的 tree SHA 相同：`9dec2f5d967548a2f085c84d8966ee4632c073c3`，核心程式與資料檔案內容未因歷史重寫而變動。
- [x] 正式更新後再次透過 GitHub API 讀取 `main`：448 筆提交、4 筆合併提交、未發現缺少繁體中文字的訊息。

### 備份與舊 SHA

- 原始 HEAD：`57a800b3827ca50cbf2bbe302158f1e1dd99fcaf`。
- 原始歷史備份分支：`backup/pre-zh-history-rewrite-20261130`，仍指向原始 HEAD，未刪除。
- 新正式 HEAD：`e7fa100980f0cda66feabef46ff78a8b57d5b820`。
- 本次接受依使用者最新授權統一作者／提交者身分，因此 448 筆舊 SHA 均已改變；原始歷史仍可由備份分支追溯。
- 候選分支 `rewrite/historical-commits-zh` 已成功建立，內容與正式 `main` HEAD 相同。

### 後續工作

1. 歷史重寫已完成，接續處理 brHades／Pandas 合併問題；仍以 brHades 架構為核心，不整份覆蓋成 Pandas。
2. 先重新讀取核心 `main` 與 Pandas develop 的實際差異，列出功能／檔案衝突與依賴，再分批整合。
3. 每批整合後執行靜態檢查與可用的 Windows Visual Studio 建置驗證；未實際執行的測試不得標示通過。

**目前狀態：448 筆 Commit 歷史繁體中文化已正式完成並驗證；開始進入合併問題處理階段。**


## 文件翻譯優先階段（2026-12-01）

### 使用者最新指示

- **暫停所有 Pandas 功能移植、合併及底層功能實作。**
- 第一優先完成核心 Fork `forever5206526/brHades` 的文件翻譯、語意校對及語言一致性驗收。
- 文件翻譯全部完成並經全庫掃描確認後，才恢復功能移植。
- 核心檔案修改直接提交 `main`；新增 Commit 標題與完整說明一律使用繁體中文。
- 不得將連線中斷前未完成的工作標示為完成；每一批完成後立即提交核心檔案並同步本 README。

### 連線中斷的工作恢復方式

- 以 GitHub `main` 實際檔案、Commit 與本 README 為恢復依據。
- 每批限定明確檔案及行數，完成後立即提交，避免單次回覆或單次修改過大。
- 每批記錄來源 Blob SHA、修改後 Blob SHA、Commit SHA、翻譯範圍及未完成行數。
- 只標記已讀回核對的內容；沒有實際編譯或執行證據，不得標記測試通過。
- 這是工作切分與進度保存措施，不能保證平台網路連線本身不再中斷。

### 核心 Fork 最新實際狀態

- 核心 Fork：`forever5206526/brHades`，分支 `main`。
- 本次讀取時 `main` HEAD：`e7fa100980f0cda66feabef46ff78a8b57d5b820`。
- 最新提交標題：`中文化多層角色效果錯誤訊息`。
- 本次遞迴檔案樹掃描：2,557 個檔案；文件、設定、範本及工作流程候選共 234 個路徑。此數量是盤點範圍，不代表 234 個檔案都需要改寫。
- 本次實際確認的翻譯缺口：
  - `doc/mapflags.txt`：927 行，正文仍有葡萄牙文自然語言，需完整翻譯及語意校對。
  - `doc/item_bonus.txt`：868 行，正文仍有葡萄牙文自然語言，需完整翻譯及語意校對。
  - `doc/script_commands_en.txt`：11,557 行英文文件副本；需檢查引用關係及與繁體中文主文件差異，再依「移除其他語言」規範處理，不可未檢查就刪除。
  - `doc/script_commands.txt`：10,874 行，主文件已有大量繁體中文內容，仍須全檔掃描英文／葡萄牙文自然語言殘留、範例註解及章節一致性。
  - `doc/atcommands.txt`：1,929 行，主要說明已是繁體中文；仍須檢查技術參數、範例文字及術語一致性。
  - `conf/`：存在多語系訊息範本與匯入檔（包含英文、法文、德文、印尼文、馬來文、葡萄牙文、俄文、西班牙文及泰文）；需檢查載入設定與實際引用後，才決定轉成繁體中文或移除非指定語言檔，避免破壞訊息載入。
- 上述盤點僅為第一輪已確認缺口；尚未完成全庫逐檔翻譯稽核。

### 翻譯工作順序

1. [ ] 翻譯 `doc/mapflags.txt` 全文葡萄牙文，保留 mapflag 名稱、腳本指令、常數、檔案路徑及數值。
2. [ ] 翻譯 `doc/item_bonus.txt` 全文葡萄牙文，保留 bonus 名稱、常數、參數、程式識別碼及範例。
3. [ ] 逐段核對 `doc/script_commands.txt` 全文，完成自然語言殘留掃描及術語統一。
4. [ ] 檢查 `doc/script_commands_en.txt` 的引用與差異，依專案語言規範安全移除英文重複文件或轉換為單一繁體中文文件。
5. [ ] 檢查 `doc/atcommands.txt`、`doc/item_db.txt`、`doc/mob_db.txt`、`doc/quest_db.txt`、`doc/status*.txt`、`doc/permissions.txt` 等文件的自然語言內容。
6. [ ] 盤點 `doc/sample/` 所有範例說明與註解，保留可執行腳本語法及識別碼。
7. [ ] 盤點根目錄、`.github/`、`conf/` 的 README、指南、範本、設定註解及訊息檔；先檢查載入關係再處理多語系檔案。
8. [ ] 盤點 `db/`、`npc/`、`sql-files/` 內的自然語言註解、提示文字及說明；資料鍵、NPC 腳本標籤、SQL 欄位及程式識別碼不得翻譯。
9. [ ] 全庫搜尋英文／葡萄牙文自然語言、錯誤翻譯、簡體中文及混合語言；逐筆排除程式碼、API、檔名、常數、遊戲專有名詞及必要上游相容字串。
10. [ ] 檢查所有新增 Commit 標題與完整內文為繁體中文；已完成的 448 筆歷史中文化紀錄維持不變。
11. [ ] 文件翻譯全部完成後，更新本節驗收結果，才解除移植暫停狀態。

### 本階段目前狀態

- [x] 已讀取核心 Fork `main` 最新 HEAD。
- [x] 已重新掃描完整 Git tree 並取得文件／設定候選路徑。
- [x] 已確認 `doc/mapflags.txt`、`doc/item_bonus.txt` 存在葡萄牙文正文。
- [x] 已確認英文腳本指令文件副本仍存在。
- [ ] 尚未開始本階段的文件正文修改。
- [ ] 尚未完成 234 個候選路徑的逐檔語言稽核。
- [ ] Pandas 功能移植保持暫停，尚未恢復。

**目前接續位置：先從 `doc/mapflags.txt` 第一段開始，分段翻譯葡萄牙文正文並保留全部技術語法；完成讀回驗證後再處理 `doc/item_bonus.txt`。**


### 地圖標記文件翻譯進度（2026-12-01）

- [x] 第一批：文件標頭、用途說明、章節索引及限制章節前半（`noreturn` 至 `restricted`）已翻譯並讀回。
  - Commit：`da87b6a49e1476b2a462e10fb4d2b7b3cc401f68`
  - 修改前 Blob：`9243dab94fc9c86d64cdac4689e602b1a47ba280`
  - 修改後 Blob：`0a41d5478be63e3d5646cc6c21dd558cfacad521`
- [x] 第二批：限制區域清單、怪物傳送限制、召喚怪物道具、技能限制、PvP／GvG／戰場及隊伍／公會鎖定說明已翻譯並讀回。
  - Commit：`10e019e4f14847d5a61ac80ae20ca7d1129ab5a5`
  - 修改後 Blob：`95ac93882a15f5079523170e46ee3fd4fc355dbb`
- [ ] `doc/mapflags.txt` 後續章節仍有葡萄牙文，尚未完成全檔翻譯。
- [ ] 尚未對整份文件執行葡萄牙文殘留掃描及地圖標記語意核對。

**下一個接續位置：** `doc/mapflags.txt` 的 `guildlock` 後續說明與 `skill_damage` 章節。


### 地圖標記文件完整翻譯完成（2026-12-01）

- [x] `doc/mapflags.txt` 原始 927 行文件的葡萄牙文內容已分三批翻譯為繁體中文。
- [x] 原檔尾端另附一份英文完整副本；比對兩份文件的地圖標記名稱，葡萄牙文段落與英文段落均為 70 項，雙向差異皆為 0，確認是重複內容後已移除英文副本，避免同一文件混雜多種語言。
- [x] 保留 70 個地圖標記名稱、技能常數、管理指令、腳本標籤、參數、設定路徑、範例及數值。
- [x] 完成讀回檢查；目前文件 446 行，未發現葡萄牙文自然語言殘留。英文候選僅有地圖專有名稱 `Aldebaran Turbo Track` 及程式識別碼／必要技術術語。
- [x] 校正 `BL_HOM` 的中文術語為「生命體」。
- 最終 Blob SHA：`e0dddd36246066e6baa7000cad6564710e67f84d`（術語校正後另有更新，以下一筆提交的檔案讀回值為準）。
- 本階段相關 Commit：
  - `da87b6a49e1476b2a462e10fb4d2b7b3cc401f68`
  - `10e019e4f14847d5a61ac80ae20ca7d1129ab5a5`
  - `53491919adc79566be7e7eb94049e374312e68a1`
  - `06506ae83c31cecda97ffc1edc117576dc376b0f`
- [ ] 尚未進行地圖標記行為測試；本次只完成文件翻譯、重複語言段落核對及文字讀回。

**下一個接續位置：** `doc/item_bonus.txt`（868 行葡萄牙文文件）；移植工作仍暫停。


### 物品效果加成文件翻譯進度（2026-12-01）

- [x] 第一批：文件標頭、常數、觸發條件、資料庫參照、加成分類、基本能力值、特性能力值、HP／SP／AP、攻擊／防禦及其他能力值說明已翻譯。
  - 核心 Commit：`10cb22356461d96b51c973fa564a6ae8b0ee7687`
- [x] 已讀回檢查，保留 bonus 指令、常數名稱、參數、技能識別碼及資料庫路徑。
- [ ] `doc/item_bonus.txt` 第二章以後仍有葡萄牙文，尚未完成全檔翻譯。
- [ ] 尚未執行全檔外語殘留掃描及 bonus 語意核對。

**下一個接續位置：** `doc/item_bonus.txt` 的「2. 擴充加成」之 HP／SP、攻擊／防禦及治療加成段落。移植工作仍暫停。


### 物品效果加成文件翻譯進度更新（2026-12-01）

- [x] 已完成 `doc/item_bonus.txt` 原始葡萄牙文段落的常數、基本加成、擴充加成及特定群組加成翻譯。
- [x] 已翻譯原文件後半部英文版本的擴充加成、群組加成、狀態加成、自動念咒及其他加成內容。
- [x] 比對兩份版本的基本加成簽章，確認 68 項完全一致，因此移除重複的英文標頭、常數及基本加成副本。
- [x] 保留兩份版本中不相同的加成簽章與描述；葡萄牙文版本獨有項目不刪除，英文版本新增的施法、狀態、吸收傷害、經驗、掉落等項目也已保留並翻譯。
- [x] 完成讀回檢查；文件由原始 868 行整理為 688 行，未發現英文或葡萄牙文自然語言句子殘留。保留的英文僅為程式常數、技能／地圖名稱、公式及必要技術識別碼。
- 核心翻譯與整理 Commit：
  - `10cb22356461d96b51c973fa564a6ae8b0ee7687`
  - `9c81d3a029a9f5a403873ead9719e43ffce748a8`
  - `ef0fcec21bca59a1097a48c32e8d00d99bdf6334`
  - `88b3b50e7505a37e8b8511e2b791e59d18d933d1`
  - `1d5543bc99ac41d5974c42139fe333071f5748be`
  - `ce45452d7045aef758953f3116055c2c3a11275`
- [ ] 尚未完成 bonus 條目逐項對照原始程式實作及數值語意驗收；文件翻譯完成不代表功能測試通過。
- [ ] 章節 2、3 中有部分重複簽章仍待整理；目前先保留內容，避免誤刪不同版本的參數形式。

**下一個接續位置：** 全檔掃描 `doc/script_commands.txt` 的英文／葡萄牙文自然語言殘留，再處理 `doc/script_commands_en.txt` 英文副本與參照關係。移植工作仍暫停。


### 腳本指令文件核對與英文副本處理（2026-12-01）

- [x] 比對 `doc/script_commands.txt` 與 `doc/script_commands_en.txt` 的指令名稱及出現次數。
- [x] 補齊繁中主文件原先缺少的 7 個指令：`pushpc`、`recalculatestat`、`needed_status_point`、`jobcanentermap`、`get_revision`、`get_githash`、`nude`。
- [x] 修正三個繁中主文件的錯誤識別碼：`armazenamentodeguildopens` → `guildopenstorage`、`wedding_effect` → `wedding`、`bg_getareusers` → `bg_getareausers`；並校正公會倉庫說明。
- [x] 再次比對後，兩份文件的實際指令名稱與出現次數一致；英文副本額外命中的 `Name` 與 `Notes` 是文件標籤，不是腳本指令。
- [x] 搜尋儲存庫內對 `script_commands_en` 的文字引用，未找到其他檔案引用。
- [x] 已依「只保留繁體中文文件」規範，刪除英文副本 `doc/script_commands_en.txt`。
- 繁中主文件修改 Commit：`03d012131aceb9b500a703127d406ad736e19fd2`
- 英文副本刪除 Commit：`7830fea5c8caaf3383dae99b036c37cd19f45031`
- [ ] 尚未逐項比對 666 個指令的完整參數簽章、範例程式碼與敘述語意；指令名稱一致不等於所有段落已完成語意驗收。
- [ ] `doc/script_commands.txt` 全檔仍需逐段校對及外語殘留掃描。

**下一個接續位置：** 先校對腳本指令文件的自然語言殘留與參數說明，再翻譯 `doc/achievements.txt`、`doc/captcha_db.txt`、`doc/ea_job_system.txt` 等尚未中文化的文件。移植工作仍暫停。


### 成就資料庫文件翻譯完成（2026-12-01）

- [x] `doc/achievements.txt` 已統一為繁體中文，保留成就群組識別碼、欄位名稱、腳本指令、常數、ARGX 參數及 YAML 範例。
- [x] 原檔包含葡萄牙文與英文兩份重複說明；已整併為單一繁體中文版本，避免重複與混合語言。
- [x] 重新讀回 117 行檔案，確認自然語言說明已中文化；保留的英文僅為欄位鍵、群組識別碼、腳本識別碼及範例資料。
- Commit：`93b29e1606da7d1bca3e6d9ea42c42111817958c`
- [ ] 尚未執行成就資料庫 YAML 載入測試。

**下一個接續位置：** `doc/captcha_db.txt`（83 行），接著處理其他資料庫結構文件。移植工作仍暫停。


### 驗證碼資料庫文件翻譯完成（2026-12-01）

- [x] `doc/captcha_db.txt` 已將葡萄牙文與英文重複內容整併為單一繁體中文說明。
- [x] 保留 YAML 欄位 `Id`、`Filename`、`Answer`、`Bonus`、玩家變數 `@captcha_retries`、設定鍵 `macro_detection_retry` 及腳本範例語法。
- [x] 重新讀回 47 行文件，確認自然語言說明與範例註解均已繁體中文化。
- Commit：`d647da609f1b5d0ae4e4683575c3889a66484a32`
- [ ] 尚未執行 captcha_db.yml 載入測試。

**下一個接續位置：** `doc/ea_job_system.txt`、`doc/effect_list.md`、`doc/item_db.txt`、`doc/item_group.txt` 等混合語言文件。移植工作仍暫停。


### eAthena 職業系統文件翻譯完成（2026-12-01）

- [x] `doc/ea_job_system.txt` 已整合原始葡萄牙文與英文兩份內容，統一翻譯為繁體中文。
- [x] 保留 EAJ／EAJL 常數、位元運算、腳本指令 `eaclass()`／`roclass()`、範例程式碼及職業樹對照。
- [x] 已讀回核對 225 行文件，並校正 EAJ_THIRDMASK 範例的原始變數及 Novice 中文名稱。
- 核心翻譯 Commit：`a7a5b6e823f7d99b62eeb9d7229a3bcca2ad2ec1`
- 術語與範例校正 Commit：`3714e67fb278f6c84ae65e3eeda81c2ccdfe4f90`
- [ ] 尚未執行 eaclass／roclass 腳本範例測試。

**下一個接續位置：** `doc/effect_list.md`（977 行，葡萄牙文前言與英文效果說明混合），再處理其他文件。移植工作仍暫停。


### 成就資料庫 Markdown 文件翻譯完成（2026-12-01）

- [x] `doc/achievements.md` 已將標題、目錄、群組說明、欄位解說、範例敘述及程式註解翻譯為繁體中文。
- [x] 保留錨點、成就群組識別碼、YAML 欄位、腳本指令、常數及程式範例。
- [x] 修正獎勵範例中的 Amount 欄位格式，維持有效的 YAML 範例形式。
- 核心翻譯 Commit：`c7d5146a135ef9d8a085abd75d7335f5580e9396`
- YAML 範例修正 Commit：`a88b293bc551fadeaa81b48ca2555270d03d72c0`
- [ ] 尚未驗證文件範例與實際成就資料庫載入流程。

**下一個接續位置：** `doc/effect_list.md` 的效果名稱與說明表格。移植工作仍暫停。


### 怪物外觀資料庫文件翻譯完成（2026-12-01）

- [x] `doc/mob_avail.txt` 已整併葡萄牙文與英文重複版本，統一為繁體中文。
- [x] 修正原葡萄牙文版本將 YAML 欄位名稱翻譯掉的問題；保留正確欄位鍵 `Mob`、`Sprite`、`Sex`、`HairStyle`、`HairColor`、`ClothColor`、`Weapon`、`Shield`、`HeadTop`、`HeadMid`、`HeadLow`、`PetEquip`、`Options`。
- [x] 保留性別值與外觀選項常數、AEGIS 名稱、NPC／怪物識別碼及設定路徑。
- [x] 重新讀回 109 行文件。
- Commit：`36ea69566414ae4bc91e5b0c22231478f13ff891`
- [ ] 尚未驗證 mob_avail.yml 載入及外觀套用功能。

**下一個接續位置：** `doc/item_group.txt` 與 `doc/effect_list.md`。移植工作仍暫停。


### 道具群組資料庫文件翻譯完成（2026-12-01）

- [x] `doc/item_group.txt` 已以較完整的英文原始版本為基準，整併並移除前段葡萄牙文舊版重複內容。
- [x] 全文翻譯為繁體中文，保留正確 YAML 欄位鍵、腳本指令、IG_* 常數、AEGIS 道具名稱及資料庫路徑。
- [x] 完整保留 Random、All、SharedPool 三種抽選演算法與 SharedPool 數量遞減／補滿流程。
- [x] 校正必定取得 SubGroup 使用 `groupranditem` 時的等機率說明，並保留 Box 廣播範例中的識別字。
- [x] 讀回核對 251 行文件。
- 核心翻譯 Commit：`15069ad0b1d47e6f564cd545c8b77ed3029f3c5b`
- 範例校正 Commit：`da4068810b3b8d92633b66087bd02bb3301bc384`
- [ ] 尚未執行 item_group.yml 載入及 SharedPool 實際抽選測試。

**下一個接續位置：** `doc/effect_list.md`（視覺／音效常數表），以及 `doc/item_db.txt`。移植工作仍暫停。


### 怪物與伺服器資料庫文件翻譯完成（2026-12-01）

- [x] `doc/md5_hashcheck.txt`：整併葡萄牙文／英文重複內容，翻譯驗證說明與設定檔註解，保留 MD5 雜湊、設定鍵、群組 ID、工具名稱及 URL。
  - Commit：`2bc2590980a2732a24187afc4bd2243c60ccd30e`
- [x] `doc/mob_item_ratio.txt`：整併外語版本，翻譯掉落倍率規則、範例及注意事項，保留 YAML 欄位、怪物識別碼與設定鍵。
  - Commit：`721eb455680364d167bf8b5af4b8501e78c01ff4`
- [x] `doc/mob_skill_db_powerskill.txt`：整併外語版本，翻譯怪物強化技能說明與表格，保留技能常數、等級、倍率及設定路徑。
  - Commit：`0cdaa4e0a9637b88871b1cf3bac21ef8195b99d1`
- [ ] 上述三份文件尚未執行設定載入或遊戲內技能／掉落測試。

**下一個接續位置：** `doc/mob_db_mode_list.txt`（367 行，包含模式位元、Aegis 類型與屬性對照）；再處理 `doc/effect_list.md`。移植工作仍暫停。


### 怪物模式參考文件翻譯完成（2026-12-01）

- [x] `doc/mob_db_mode_list.txt` 已整併原葡萄牙文與英文版本，翻譯模式位元、行為說明、Aegis 怪物類型、職業類型及模式屬性對照。
- [x] 保留所有 MD_* 常數、十六進位／十進位遮罩值、Aegis 類型編號及原始對照數值。
- [x] 額外保留葡萄牙文版本中獨有的元素／種族屬性位元表，標示為舊版參考，避免遺失原有資料。
- [x] 讀回核對 226 行文件。
- Commit：`c9501b4739ea5145d21ad349b4a04083795e11f3`
- [ ] 尚未將模式位元表與 mob_db.yml 實際載入結果逐項交叉驗證。

**下一個接續位置：** `doc/effect_list.md`、`doc/item_db.txt`、`doc/mob_db.txt` 等仍含外語說明的資料庫文件。移植工作仍暫停。


### 玩家群組權限文件翻譯完成（2026-12-01）

- [x] `doc/permissions.txt` 已整併葡萄牙文與英文重複版本，翻譯全部基本、擴充及指令相關權限。
- [x] 保留權限識別碼、管理指令、客戶端指令、地圖標記、設定路徑及群組設定鍵。
- [x] 修正原文件葡萄牙文版本中的 `/maco_register` 拼字錯誤，統一使用 `/macro_register`。
- [x] 讀回核對 217 行文件。
- Commit：`d1070a954a13312d46d1e8bc14c3c4cd479eef3b`
- [ ] 尚未逐項驗證所有權限旗標在伺服器端的實際行為。

**下一個接續位置：** `doc/quest_db.txt`、`doc/quest_variables.txt`。移植工作仍暫停。


### 任務資料庫與任務變數文件翻譯完成（2026-12-01）

- [x] `doc/quest_db.txt`：整併葡萄牙文／英文版本，翻譯任務欄位、時間格式、目標條件、種族／體型／屬性限制及掉落設定。
  - Commit：`7c884ad4d7e6e0e884ad0b7efe7fd7d5b364e728`
- [x] `doc/quest_variables.txt`：整併外語版本，翻譯永久任務變數與各任務位元用途，保留 MISC_QUEST／MISC_QUEST2、位元值及腳本設定／檢查範例。
  - Commit：`bea348b534c65194745538bd30b5ccce221e6c5d`
- [ ] 尚未執行 quest_db.yml 載入測試或任務變數腳本測試。

**下一個接續位置：** `doc/status.txt`、`doc/status_change.txt`、`doc/packet_client.txt`、`doc/packet_interserv.txt`。移植工作仍暫停。


### 狀態變更資料庫結構文件翻譯完成（2026-12-01）

- [x] `doc/status.txt` 已完成繁體中文化，涵蓋 Status、Icon、DurationLookup、States、CalcFlags、Opt1／Opt2／Opt3、Options、Flags、MinDuration、MinRate、Fail、EndOnStart、EndReturn、EndOnEnd、Script 與 Notes。
- [x] 保留 SC_*、EFST_*、SCS_*、技能常數、狀態旗標、函式名稱、設定鍵及原始碼註解中的參照網址。
- [x] 讀回核對 320 行文件。
- Commit：`80e1b5d7910ecedd2b461eb0d510aad96235b375`
- [ ] 尚未逐項與 status.yml、status.cpp 的列舉及狀態行為交叉驗證。

**下一個接續位置：** `doc/status_change.txt`（狀態清單與 val1／val2／val3 說明）。移植工作仍暫停。


### 狀態變更清單翻譯進度（2026-12-01）

- [x] 第一批：文件說明、SC_STONE 至 SC_GLORIA。
  - Commit：`9244dfdbc871339a448a265fa60a5acd4a6238a1`
- [x] 第二批：SC_AETERNA 至 SC_MAGICROD。
  - Commit：`e0f2b1d278073e3be0375ce70ddbf962ebe239c0`
- [x] 第三批：SC_SPELLBREAKER 至 SC_EDP。
  - Commit：`1cee332946584bebe9fd990c538e9e519372dc46`
- [x] 第四批：SC_TRUESIGHT、SC_WINDWALK、SC_MELTDOWN 的說明與 val 欄位；並將 Quagmire 說明中的技能專有名稱改回原始識別名稱。
  - Commit：`4468501f43d7aa8e4984604e1fc206e77ea32751`
- [ ] `doc/status_change.txt` 全檔共 2,860 行，目前仍有大量狀態說明尚未翻譯。
- [ ] 後續需逐項核對 val1～val4 語意，避免只翻譯文字而改變參數用途。

**下一個接續位置：** `doc/status_change.txt` 的 `SC_CARTBOOST` 之後；繼續分批翻譯，移植工作保持暫停。


### 狀態變更清單翻譯進度更新（2026-12-01）

- [x] 第五批：SC_CLOSECONFINE 至 SC_INCFLEE。
  - Commit：`d754d2834c46bda802ba170102338b3236b3c82d`
- [x] 第六批：SC_INCFLEERATE 至 SC_GATLINGFEVER。
  - Commit：`dc4d9372cfe756c0e3a377e7106a26513286dcd6`
- [x] 第七批：SC_AVOID 至 SC_AUTOTRADE。
  - Commit：`32cc1dae2930015ca3923a3bf2408dee910128ac`
- [x] 第八批：SC_ARMOR_RESIST 至 SC_FOOD_INT_CASH。
  - Commit：`c74906ff58ec13f49e445efd15a46a112311eaf1`
- [x] 第九批：SC_FOOD_LUK_CASH、SC_FEAR、SC_BURNING。
- [x] 曾發現一次區塊定位錯誤造成文件暫時縮短；已從前一筆有效 Commit 還原完整原文，再以完整狀態名稱行作為邊界重新套用翻譯。
  - 修復 Commit：`86bc033523d8c1caa813da02ccdeb6c56547012c`
  - 修復後讀回確認仍為 2,860 行，原始後續狀態條目均已恢復。
- [ ] 尚有大量狀態說明及 val 欄位未翻譯。
- [ ] 後續修改一律使用完整行首標記定位（例如 `\nSC_NAME\t(`），避免命中其他狀態說明中的識別碼引用。

**下一個接續位置：** `doc/status_change.txt` 的 `SC_FREEZING`；繼續掃描所有尚未中文化的 desc／val 行。移植工作仍暫停。


### 狀態變更清單完整翻譯完成（2026-12-01）

- [x] `doc/status_change.txt` 已完成全檔繁體中文化，涵蓋所有狀態變更的 `desc` 與 `val1`～`val4` 說明。
- [x] 保留全部 SC_*、EFST_*、技能／屬性識別碼、數值公式、計時器欄位及原始狀態順序。
- [x] 分批翻譯 14 次並持續讀回核對；最後文件維持 2,861 行，未刪除原始狀態區塊。
- [x] 全檔掃描後，剩餘英文僅為必要的程式識別碼、數值縮寫（ATK、MATK、FLEE、ASPD、CRIT 等）、公式及數字，未發現英文自然語言說明殘留。
- 最後一批翻譯 Commit：`0ab5be67af0fd2fa3c64b57c4474403c63687d6c`
- [ ] 尚未逐項對照 status_db.yml、status.cpp 與客戶端 EFST 定義驗證所有 val 參數語意；本階段完成的是文件翻譯，不代表狀態功能測試通過。

**下一個接續位置：** `doc/effect_list.md`、`doc/item_db.txt`、`doc/mob_db.txt`、`doc/packet_client.txt` 等尚未完成翻譯的文件。移植工作仍暫停。


## 文件優先階段進度（2026-12-01，連線恢復後核對）

### 工作順序
- [x] 確認目前階段先完成文件翻譯與語言稽核。
- [x] Pandas 功能移植、NPC Filter／Express 後續實作與功能整合暫停；不得在文件階段擅自合併移植 PR。
- [ ] 文件翻譯、術語核對、外語殘留掃描及 README 記錄完成後，才恢復移植工作。

### 本輪已完成的文件
- [x] `doc/map_cache.txt`：將葡萄牙文與重複英文版本整併為單一繁體中文文件；保留工具參數、路徑、格式欄位、端序及原始技術識別碼。
  - Commit：`3dc16dcc8949f2e1933f98ca83759445e90849c7`
  - 讀回：56 行。
- [x] `doc/packet_client.txt`：翻譯文件標頭及封包用途說明，保留伺服器代碼 A／H／Z 與參照檔名。
  - Commit：`3f816ede83b8d8f9856f5ea2c0876b4c6af8ebfd`
  - 讀回：12 行。
- [x] `doc/status_change.txt`：重新掃描 2,861 行；非空 desc／val 欄位中未發現整句英文或葡萄牙文說明，剩餘英文均為 ASPD、FLEE、WATK、MATK、CRIT、數值或識別碼等必要技術字串；並將 `tick/val4` 翻譯為「計時值／val4」。
  - 本次補充 Commit：`a9a2f432fc2387afa92eb88eca6482b9ff5665bb`
  - 仍需檢查空白 desc／val 欄位是否因原始碼定義而刻意留空，不可自行補造內容。

### 文件稽核發現：仍待翻譯／校對
- [ ] `doc/effect_list.md`：仍有大量葡萄牙文效果說明，約 977 行。
- [ ] `doc/item_db.txt`：仍有葡萄牙文文件標頭與說明，約 707 行。
- [ ] `doc/map_cache.txt`：本輪已完成翻譯。
- [ ] `doc/mob_db.txt`：仍有葡萄牙文／英文混合標頭及說明，約 483 行。
- [ ] `doc/packet_client.txt`：本輪已完成翻譯。
- [ ] `doc/packet_interserv.txt`：仍有大量英文封包欄位說明，約 3,069 行。
- [ ] `doc/skill_db.txt`：仍有英文欄位說明，約 934 行。
- [ ] `doc/source_doc.txt`：仍有英文原始碼架構說明，約 433 行。
- [ ] `doc/script_commands.txt`：仍需逐段檢查自然語言、參數語意、範例與識別碼，不能只依指令名稱比對。
- [ ] 其餘文件需繼續掃描；上述清單不是全部未翻譯文件的最終清單。

### 分支與合併核對
- [x] 正式進度庫 `forever5206526/HadePanda` 目前只有 `main`，且沒有開啟中的 PR。
- [x] 核心開發庫 `forever5206526/brHades` 目前實際存在分支：`backup/pre-zh-history-rewrite-20261130`、`feature/npc-express-foundation-20261130`、`main`、`rewrite/historical-commits-zh`、`work/commit-message-zh-rewrite-20261130`。
- [x] 核心庫 PR #2（`feature/npc-express-foundation-20261130`）仍為開啟中的草稿 PR，內容屬於 NPC Express 移植；依目前工作順序暫不合併。
- [x] 已確認歷史重寫分支與目前 main 落後／無共同祖先，不能直接合併。
- [ ] 目前 GitHub 連線可讀取分支及 PR，但未提供刪除分支的動作；因此不能宣稱核心庫已完成「只保留 main」。正式進度庫則已符合只保留 main。
- [ ] 待有可用的分支刪除權限後，先保存未合併移植 PR 的提交 SHA 與差異，再依文件優先規則整理核心庫分支；不把未驗證移植內容混入 main。

**下一個文件處理順序：** `doc/effect_list.md` → `doc/item_db.txt` → `doc/mob_db.txt` → `doc/skill_db.txt` → `doc/source_doc.txt` → `doc/packet_interserv.txt`。移植工作保持暫停。


## 文件翻譯階段進度追加（2026-12-01）

### 本輪完成
- [x] `doc/item_db.txt`：移除重複的葡萄牙文／英文雙版本，保留完整欄位結構並統一為繁體中文；保留 YAML 欄位鍵、AegisName、職業識別碼、裝備位置與腳本欄位名稱。
  - Commit：`faff2183c34d44baa48ae621736be32cd4137f78`
  - 術語校正 Commit：`d508b42282c279a2ff36f5312b8b81ff3cf06b01`
  - 讀回：412 行；掃描未發現葡萄牙文描述殘留。
- [x] `doc/mob_db.txt`：以英文原始欄位版本為基準，刪除重複葡萄牙文區塊並翻譯為繁體中文；保留種族、屬性、群組、欄位鍵及數值識別碼。
  - Commit：`a25152b17cf5da29c3512e13f4ccfda7cb44fe80`
  - 欄位補正 Commit：`2814a7278485de59f6cd088a5c97cc1fa7c03026`
  - 讀回：240 行。
- [x] `doc/skill_db.txt`：翻譯技能資料庫欄位、技能類型、傷害旗標、施放條件、技能單位及狀態說明。
  - Commit：`76446de32ad0fcbbd391e50f13ba8fa2cd4f686f`
  - 讀回：934 行；自然語言說明已翻譯，保留技能鍵、列舉值、公式與 YAML 範例。
- [ ] `doc/source_doc.txt`：已開始翻譯並將建置章節收斂為 Visual Studio 說明；仍需逐節檢查殘留英文及修正章節目錄標題。
  - Commit：`50998043f9f64fcd9cb7017cc7c7d3807797aeef`
  - 讀回：415 行，尚未列為完成。

### 文件待辦更新
- [ ] `doc/effect_list.md`：前段已是繁體中文，後段仍有英文效果說明，需逐項翻譯；保留 EF_* 識別碼。
- [ ] `doc/source_doc.txt`：持續翻譯模組、資料表、變數及腳本 API 說明，確認全檔無自然語言英文殘留。
- [ ] `doc/packet_interserv.txt`：3,069 行封包欄位及用途說明仍待分批翻譯；封包代碼、結構格式、欄位名稱及伺服器代碼不可翻譯。
- [ ] `doc/script_commands.txt`：逐段檢查參數說明、自然語言及範例；不得更動腳本指令識別碼或語法。
- [ ] 持續掃描其他 doc、conf、README 與專案說明文件，不以本清單視為完整清單。

### 分支整理狀態（本次重新讀取 GitHub）
- [x] `forever5206526/HadePanda`：目前僅有 `main`，沒有開啟中的 PR。
- [ ] `forever5206526/brHades`：目前仍有 5 個分支：`main`、`backup/pre-zh-history-rewrite-20261130`、`feature/npc-express-foundation-20261130`、`rewrite/historical-commits-zh`、`work/commit-message-zh-rewrite-20261130`。
- [x] 核心庫 PR #1 已合併。
- [ ] 核心庫 PR #2（NPC Express 移植）仍開啟且為草稿；依使用者最新指示，移植後續暫停，不合併至 main。
- [x] 比對確認：備份分支及 commit 訊息重寫分支與 main 無共同祖先；歷史重寫分支落後 main 53 筆；NPC Express 分支與 main 分歧（分支領先 15 筆、落後 53 筆）。
- [ ] 目前可用的 GitHub 連線工具沒有分支刪除操作，且歷史重寫／備份分支並非可安全直接合併的快轉分支。因此本次不強行合併或重設 main，也不宣稱已完成核心庫只保留 main。待具備分支刪除權限後，保留必要提交資訊並刪除其餘分支；PR #2 暫存，待文件階段完成後再處理。

**目前工作焦點：** 繼續完成所有文件翻譯與稽核；移植維持暫停。正式進度庫維持只保留 main。


### 文件翻譯追加進度（2026-12-01）

- [x] `doc/effect_list.md`：翻譯後段剩餘英文效果說明，保留 EF_* 常數及效果編號。
  - Commit：`4674db8dbcecd34a0748a8cb8ff696f02e0adb84`
  - 讀回：975 行；英文描述掃描未發現自然語言殘留。
- [x] `doc/source_doc.txt`：完成主要章節與模組說明翻譯，將編譯方式統一為 Visual Studio；校正章節目錄及術語表。
  - 編譯方式與初次翻譯 Commit：`50998043f9f64fcd9cb7017cc7c7d3807797aeef`
  - 章節與術語校正 Commit：`7ae69ac4c096c28283e21935d902396631429bcc`
  - 讀回：415 行；目前掃描剩餘英文為命令／函式識別碼、封包代碼及必要技術名稱。
- [ ] `doc/packet_interserv.txt`：已翻譯文件標頭、目錄、注意事項及登入伺服器封包 0x2712～0x2743 的主要說明與欄位描述。
  - 第一批 Commit：`166aad92d3eb98a2b0b7ab71c4a7b608c28e42e3`
  - 欄位補正 Commit：`8b113f038769200cc6164a06f90c9463dff38d26`
  - 全檔 3,069 行，仍有大量封包欄位說明及封包用途待分批翻譯，尚未完成。


### 封包文件翻譯進度（2026-12-01）

- [x] `doc/packet_interserv.txt`：已完成全檔 3,069 行的主要自然語言說明翻譯，涵蓋登入／角色／地圖伺服器、Inter-Map、Char-Map、隊伍、公會、郵件、拍賣、寵物、生命體、傭兵、元素精靈、氏族及角色同步封包。
  - 標頭與登入封包第一批：`166aad92d3eb98a2b0b7ab71c4a7b608c28e42e3`
  - 登入欄位補正：`8b113f038769200cc6164a06f90c9463dff38d26`
  - Inter-Map／公會／隊伍／郵件／拍賣：`bb8f5209d33ad63ef46b8b1fa7f6c35a4a0d9780`
  - 傭兵／寵物／生命體／氏族：`f0ec32aa84e28305e10af02b4c13996782491358`
  - 角色同步與倉庫／成就欄位：`b9ec99657a41c99dcfcb39b296a1d50627a230a9`
  - 最後英文欄位補正：`1ea5a894068bf86d341c50bf0ffd9c1f202386c7`
  - 讀回：3,069 行；封包代碼、結構格式、欄位識別碼及常數維持原樣，英文自然語言說明已逐批翻譯。
- [ ] 後續需針對封包結構、index／len／Type 等欄位逐項對照原始碼確認語意；本輪完成文件翻譯，不代表封包執行測試已通過。

**下一階段文件工作：** 全面盤點 `doc/`、`conf/`、專案根目錄與 Visual Studio 專案文件，依實際英文／葡萄牙文殘留排序處理；特別逐段審查 `doc/script_commands.txt` 與 `doc/atcommands.txt`。移植仍暫停。


### 管理指令與腳本手冊翻譯稽核（2026-12-01）

- [x] `doc/atcommands.txt`：翻譯管理指令參數佔位文字及英文輸出範例；保留 @ 指令名稱、參數識別碼、設定鍵、檔名及程式常數。
  - 輸出範例與訊息翻譯 Commit：`bf28040b07ea8ae1c0968ac8661e40909255c55e`
  - 參數佔位文字統一 Commit：`9823024d80030104a6416fe913e5107010407eaf`
  - 讀回：1,929 行。
- [x] `doc/script_commands.txt`：全檔 10,937 行掃描，文件標頭、章節及自然語言說明已使用繁體中文；本輪掃描到的英文內容主要是腳本語法、NPC 名稱、函式／變數／指令識別碼及範例程式碼，未發現葡萄牙文自然語言說明。
  - 尚待進行參數語意與腳本識別碼的逐段人工核對；不得翻譯或改寫腳本指令名稱、變數、函式、標籤與範例語法。
- [x] 已抽查 `doc/status.txt`、`doc/quest_db.txt`、`doc/mapflags.txt`、`doc/permissions.txt`、`doc/mob_db_mode_list.txt`、`doc/item_bonus.txt`、`doc/achievements.md`、`doc/achievements.txt`、`doc/quest_variables.txt`、`doc/woe_time_explanation.txt`、`doc/ea_job_system.txt`、`doc/packet_struct_notation.md`；目前未發現需整份重翻的英文／葡萄牙文自然語言段落，程式碼及識別碼維持原樣。
- [ ] 尚需繼續檢查其餘 doc 範例、conf 設定檔與訊息檔；目前盤點到 214 個文件／設定相關檔案，不能將已抽查項目視為全庫翻譯完成。

### 分支與合併決策補充

- 正式進度庫 `HadePanda` 已確認只有 `main`。
- 核心庫 `brHades` 的其他分支仍存在；其中 NPC Express 分支屬於移植，依使用者指示暫不合併。歷史重寫與備份分支與 main 無共同祖先或已落後，不可直接合併。
- 本次 GitHub 連線工具未提供刪除分支的操作，因此尚不能實際刪除核心庫的其餘分支；也沒有強制把不相容分支合併或覆寫 main。
- 後續需要具備 GitHub 分支刪除權限的操作方式，才能將核心庫整理成真正只保留 main。此限制已明確記錄，不會把「只有 HadePanda 進度庫保留 main」誤報為「核心庫也已完成」。

**目前下一步：** 繼續盤點 doc 範例與 conf 設定／訊息檔，逐項完成翻譯與一致性檢查；移植仍暫停。


### 腳本範例文件翻譯進度（2026-12-01）

- [x] 已盤點並處理 `doc/sample/` 全部 31 個範例檔案的英文標頭、說明註解及可翻譯的玩家對話文字。
- [x] 範例涵蓋銀行、職業常數、道具／怪物資訊、陣列、地圖導航、副本、動態商店、隊伍聊天室、NPC 複製、函式、計時器、任務、道具腳本、地圖標記、技能、時間、隨機選項、即時對話及在地化 NPC。
- [x] `doc/sample/npc_test_pcre.txt` 翻譯對話與註解後，另外讀回檢查並恢復原始 42 條 `defpattern` 正規表示式，確認未改動 PCRE 比對語法。
  - 翻譯 Commit：`2533c7dae920962f13b73ccbd8878f9bf6c32cda`
  - 語法修復 Commit：`020856e7efb334a010df804dcb57fc06ae82ce23`
- [ ] 範例程式碼仍需做語意審查；NPC 名稱、變數、函式、標籤、正規表示式、腳本命令及資料庫鍵值均保留為程式識別內容，不應翻譯。

**下一個工作範圍：** `conf/` 設定檔、訊息檔及專案根目錄文件。逐檔檢查註解與使用者可見文字，保留設定鍵、欄位名稱、常數、路徑及格式。


## 文件繁體中文化與分支整理進度（2026-12-01）

依使用者最新指示，本階段優先完成文件翻譯與品牌名稱整理；Pandas 功能移植暫停，待文件工作完成後再恢復。

### 本輪已提交至核心 Fork `forever5206526/brHades` 的 `main`

- [x] 完成 `conf/battle/monster.conf` 怪物設定註解第一輪繁體中文化。
- [x] 完成 `conf/battle/player.conf` 玩家設定註解第一輪繁體中文化。
- [x] 完成 `conf/battle/skill.conf` 技能設定註解第一輪繁體中文化。
- [x] 完成 `conf/char_athena.conf`、`conf/login_athena.conf`、`conf/map_athena.conf`、`conf/web_athena.conf`、`conf/packet_athena.conf`、`conf/inter_athena.conf`、`conf/script_athena.conf` 的第一輪設定說明翻譯。
- [x] 完成 `conf/battle_athena.conf`、`conf/channels.conf`、`conf/maps_athena.conf` 的第一輪說明翻譯。
- [x] 將 Character 伺服器設定中的預設顯示名稱 `server_name` 從 `brHades` 改為 `HadePanda`；設定鍵、程式識別碼及上游來源網址均保留。
- [x] 核對 `doc/atcommands.txt`、`doc/script_commands.txt`、`doc/mapflags.txt`、`doc/item_bonus.txt` 的主要章節內容已是繁體中文；本輪未對這些文件做不必要的重複改寫。



### 分支差異比對（2026-12-01）

| 分支 | 與 main 的差異 | 處理決策 |
|---|---|---|
| `feature/npc-express-foundation-20261130` | 領先 15、落後 143；有 12 個變更檔案 | 屬於移植工作，暫緩合併 |
| `rewrite/historical-commits-zh` | 領先 0、落後 143 | 無新增提交；待確認後清除 |
| `backup/pre-zh-history-rewrite-20261130` | 無共同祖先 | 保留待查，不直接合併／刪除 |
| `work/commit-message-zh-rewrite-20261130` | 無共同祖先 | 保留待查，不直接合併／刪除 |

分支刪除功能未出現在目前可用的 GitHub 工具權限中；此項明確列為工具權限阻礙，而非宣稱已完成。

### 本輪主要提交紀錄

| 檔案 | Commit |
|---|---|
| `conf/battle/monster.conf` | `44b1778c3d5d6e9a7c28838e84ef4cd61d336d7a` |
| `conf/battle/player.conf` | `e09a99883083e6930552487e48c81a2caf4e3a6a` |
| `conf/battle/skill.conf` | `0cf4218435af280ecf000c1c26d436ec891525a5` |
| `conf/char_athena.conf` | `7cbc78bab82b8259477656cd20b36d5c3486dd40` |
| `conf/login_athena.conf` | `ab433c55b5e4df33faef6a5021edfcd3694eb854` |
| `conf/map_athena.conf` | `1b704ecd326179619efcd60f4ea74704eb2a9892` |
| `conf/web_athena.conf` | `623fbe37ace4f1d05d20d85be9eea73b5f869623` |
| `conf/packet_athena.conf` | `397575da066009edbfaa47cd0530314b7d0f332e` |
| `conf/inter_athena.conf` | `a76b35f0bfd4fd692d381dc79dd94ae67571ad24` |
| `conf/script_athena.conf` | `509f43beb0abccf0dd281a201203b3fb4c83d2cf` |
| `conf/battle_athena.conf` | `0510420b55e5eb03731fc3852ea4c0b1fbd66ed9` |
| `conf/channels.conf` | `f99be0d8a04613fcd8b4ca031bf36be8dec07d3f` |
| `conf/maps_athena.conf` | `0427851a029c3de1bba6afa34ad08c0cf42ad6d3` |

### 尚未完成的文件工作

- [ ] 對 `conf/` 全目錄逐檔檢查註解、說明文字、預設訊息及範例文字；不能只以檔名或抽樣結果宣稱完成。
- [ ] 繼續處理 `db/`、`npc/`、`sql-files/`、`tools/`、`doc/` 中可翻譯的說明文字；保留資料鍵、腳本語法、SQL 欄位、常數、封包欄位及外部來源名稱。
- [ ] 檢查 `doc/script_commands.txt` 全文的葡萄牙文殘留、自然語言錯譯及被誤改的腳本識別碼；目前僅確認抽樣片段及整體文件已有繁體中文說明，不能標記全文驗收完成。
- [ ] 檢查終端機輸出、錯誤訊息及啟動訊息的繁體中文化範圍。
- [ ] 文件翻譯完成後，再恢復 Pandas 功能移植與編譯驗收。

### 分支現況與限制

- 正式進度庫 `forever5206526/HadePanda`：目前只查到 `main`。
- 核心開發 Fork `forever5206526/brHades`：目前查到 `main` 以外仍有四個分支，尚未清除。
- `feature/npc-express-foundation-20261130`：相對 `main` 領先 15 個提交、落後 143 個提交，狀態為分歧；變更涉及 NPC／腳本引擎與事件基礎架構，屬於功能移植範圍，依使用者指示暫不合併。
- `rewrite/historical-commits-zh`：相對 `main` 落後 143 個提交、沒有領先提交；目前看起來沒有獨有提交，但仍須確認分支用途後再刪除。
- `backup/pre-zh-history-rewrite-20261130` 與 `work/commit-message-zh-rewrite-20261130`：GitHub 比對回報與 `main` 沒有共同祖先，不能直接合併；在確認其備份／歷史資料已安全保存前，不應刪除。
- 目前未查到 HadePanda 儲存庫的開啟中 PR。
- 現有 GitHub 連線沒有提供刪除分支的操作，因此無法在本次連線中完成刪除；也不能以強制更新 ref 取代刪除，否則只會改動分支指向，並不會移除分支。
- 因此目前採取安全策略：不合併移植分支、不刪除可能含唯一歷史資料的分支；待文件翻譯完成後，使用具備刪除分支權限的 GitHub 管理介面，完成最後清理，只保留 `main`。

### 階段狀態

- 文件翻譯：進行中，尚未完成全儲存庫逐檔驗收。
- Pandas 功能移植：依使用者指示暫緩。
- 分支整合：待比對四個非 main 分支後處理；最終目標只保留 `main`。
- 建置驗收：尚未執行，本輪文件提交不代表編譯通過。


### 文件稽核補充（2026-12-01）

- [x] `doc/source_doc.txt`：修正原始碼文件中被錯譯的函式識別碼 `script_is字串`，還原為程式實際使用的 `script_isstring`；並修正同段落英文說明及參數型別描述。實際符號已對照 `src/map/script.hpp` 的巨集定義。
- [x] `doc/map_server_generator.md`：移除 Linux／Makefile 建置操作說明，統一為 Visual Studio 2019／2022／2026 的 x64 建置說明，並指向實際專案檔 `src/map/map-server-generator.vcxproj`。
- [x] `doc/atcommands.txt`：將氏族監聽指令參數 `<clan name>` 改為繁體中文 `<氏族名稱>`，保留指令本身。
- [x] 已抽查 `doc/achievements.md`、`doc/effect_list.md`、`doc/packet_struct_notation.md`、`doc/item_db.txt`、`doc/mob_db.txt`、`doc/mob_item_ratio.txt`、`doc/mob_skill_db_powerskill.txt`、`doc/quest_variables.txt`、`doc/md5_hashcheck.txt`、`doc/map_cache.txt`、`doc/whisper_sys.txt`、`doc/woe_time_explanation.txt`，目前抽樣章節的自然語言說明大多已是繁體中文；仍需逐檔完整掃描，不能據此宣稱整個 doc/ 已驗收。
- [ ] `conf/` 仍有大量設定檔、範例與訊息檔待逐檔檢查；多語言訊息檔需保留其語言用途，不可把英文模板或其他語言檔案盲目覆寫成中文。
- [ ] `doc/script_commands.txt` 尚未完成全文葡萄牙文與語意錯譯稽核；目前抽樣未發現明確葡萄牙文句子，但仍需針對全文與程式符號交叉驗證。

### 連線中斷的處理方式

本次工作改採「逐檔讀取、逐檔修改、逐檔提交、README 記錄」的短批次方式；不再一次輸出數千行文件或同時處理大量完整檔案，以降低單次回覆過長造成等待、截斷或連線中斷的風險。這是工作流程上的緩解措施，不能保證排除平台或網路本身的中斷。


### 本輪文件翻譯追加（2026-12-01）

- [x] `conf/charhelp.txt`：將角色管理指令說明翻譯為繁體中文，保留 # 指令名稱與參數順序。
- [x] `conf/grf-files.txt`：翻譯 GRF 檔案及資料目錄設定註解。
- [x] `conf/motd.txt`：將葡萄牙文歡迎訊息改為繁體中文，並將產品名稱統一為 HadePanda。
- [x] `conf/groups.yml`：翻譯玩家群組資料庫欄位說明及一般註解；GNU GPL 法律授權文字與來源網址保留原文。
- [x] `conf/atcommands.yml`：已翻譯資料庫欄位說明及多批常用管理指令的遊戲內說明；仍有地圖名稱、職業名稱、技能名稱及部分選項清單待人工確認是否需要本地化，不可翻譯實際指令名稱或識別碼。
- [x] `doc/source_doc.txt`：修正誤譯的函式識別碼，並將 `script_isstring` 與其他腳本 API 說明對照原始碼確認。
- [x] `doc/map_server_generator.md`：只保留 Visual Studio 建置流程，並使用實際專案路徑 `src/map/map-server-generator.vcxproj`。
- [x] `doc/atcommands.txt`：修正氏族指令的參數說明。





### 戰鬥設定文件第一輪翻譯（2026-12-01）

- [x] 已逐檔掃描 `conf/battle/` 及 `conf/battle_athena.conf` 的註解。
- [x] 補齊 `battle.conf`、`client.conf`、`drops.conf`、`feature.conf`、`misc.conf`、`monster.conf`、`player.conf`、`skill.conf` 等檔案中可辨識的英文自然語言說明。
- [x] 其他戰鬥設定檔的主要說明已是繁體中文；重新掃描後剩餘英文片段主要為公式、設定鍵、註解中的範例設定、列舉常數及官方技能／卡片名稱，保留原文以避免破壞設定或識別碼。
- [x] `conf/charhelp.txt`、`conf/grf-files.txt`、`conf/groups.yml`、`conf/motd.txt` 已完成第一輪可翻譯文字整理。
- [ ] `conf/atcommands.yml` 的遊戲內說明已翻譯多批常用指令，但仍需針對所有 Help 區塊逐項核對，特別是地圖、職業、技能名稱與少數未處理的自然語言文字。

### YAML 資料庫結構文件翻譯進度（2026-12-01）

已在核心 Fork `main` 對 `doc/yaml/db/` 中 36 份結構說明檔進行第一輪繁體中文註解翻譯；剩餘 `license.yml` 僅含 GPL 法律授權文字，刻意保留原文。只修改註解文字，保留 YAML 欄位鍵、資料型別、常數、預設值、路徑及程式識別碼：

- [x] `achievement_db.yml`、`attr_fix.yml`、`castle_db.yml`、`elemental_db.yml`、`enchantgrade.yml`、`instance_db.yml`、`item_db.yml`、`mob_db.yml`。
- [x] `pet_db.yml`、`skill_db.yml`、`homunculus_db.yml`、`mercenary_db.yml`、`job_exp.yml`、`job_stats.yml`、`statpoint.yml`、`item_group_db.yml`。
- [x] `abra_db.yml`、`item_cash.yml`、`item_combos.yml`、`item_randomopt_db.yml`、`item_randomopt_group.yml`、`job_basepoints.yml`、`level_penalty.yml`、`mob_avail.yml`。
- [x] `mob_chat_db.yml`、`mob_item_ratio.yml`、`mob_summon.yml`、`spellbook_db.yml`、`magicmushroom_db.yml`、`guild_skill_tree.yml`、`exp_homun.yml`。
- [x] `const.yml`、`create_arrow_db.yml`、`exp_guild.yml`、`quest_db.yml`、`skill_tree.yml`。

注意：這是上述 31 份檔案的註解翻譯第一輪，不代表所有 YAML 範例資料或整個 `doc/yaml/` 已完成校對。法律授權文字（例如 GPL 條款）及來源網址保留原文，避免改動法律文字或來源資訊。

### 最新核心分支狀態核對

- 核心 Fork `main` 最新 HEAD：`81ca01903d1a255aeec555630983c3029ad14179`（翻譯管理指令資料庫欄位說明）。
- 核心 Fork 目前仍有 4 個非 main 分支：`backup/pre-zh-history-rewrite-20261130`、`feature/npc-express-foundation-20261130`、`rewrite/historical-commits-zh`、`work/commit-message-zh-rewrite-20261130`。
- 目前 GitHub 連線沒有分支刪除操作；不會用強制更新分支指標冒充刪除，也不會把尚未核對的獨立歷史直接合併。
- 依使用者指示，NPC Express 功能分支先不合併，避免在文件翻譯階段提前進入功能移植。

### 下一批文件檢查目標

1. 完成 `conf/atcommands.yml` 剩餘 Help 文字及所有設定檔註解檢查。
2. 檢查 `conf/msg_conf/` 中各語言檔案的用途與繁體中文主檔，保留多語言檔案，不做跨語言覆寫。
3. 逐檔檢查 `doc/` 剩餘文件與 `doc/yaml/` 資料庫結構說明。
4. 之後再檢查 `db/`、`npc/`、`sql-files/`、`tools/` 的自然語言說明與啟動／終端訊息。


### 腳本指令文件符號稽核（2026-12-01）

- [x] 對 `doc/script_commands.txt` 全文 10,937 行執行葡萄牙文常見詞彙掃描，未找到命中項目。
- [x] 對文件中的英文自然語句進行掃描；剩餘命中主要為腳本程式碼、變數、NPC／怪物名稱、技能名稱、URL 及範例字串，不能當成可翻譯的一般說明文字。
- [x] 依照 `src/map/npc.cpp` 確認 `@bought_quantity` 是實際使用的變數，修正文件中誤譯的 `@bought_成員數量`。
- [x] 將事件標籤範例中的中文識別名稱 `NPC名稱::OnIdle` 改為 ASCII 範例名稱 `ExampleNPC::OnIdle`，避免把自然語言翻譯混入腳本識別項。
- [ ] 尚未完成 10,937 行逐段人工語意校對；後續仍需針對範例語意、參數描述與程式碼一致性抽查。

### 最新核心提交

- 核心 Fork `main` 最新 HEAD：`d50e6973b872e558e27a460955d065dd52b1961e`。
- 本階段只處理文件、設定註解與識別碼誤譯；Pandas 功能移植尚未開始。


### 地圖快取工具文件修正（2026-12-01）

- [x] `doc/map_cache.txt`: 移除 Makefile／make tools 建置指示，改為使用 `brHades.sln` 中的 Visual Studio `mapcache` 專案；保留命令列參數及地圖快取格式說明。
  - 核心 Fork Commit：`e1103e178fff224387d805f96c179f1f04ea5cb7`。
- [x] 已核對專案實體檔案 `src/tool/mapcache.vcxproj` 存在，文件中的 Visual Studio 專案名稱有實際檔案依據。
- [ ] 其餘 `doc/` 文件仍須逐檔完成全量掃描；抽查結果不代表整個目錄已驗收。


### 道具資料庫文件語意修正（2026-12-01）

- [x] `doc/item_db.txt`: 將 `Name` 欄位說明中不準確的「英文名稱」修正為「道具名稱」，避免誤導使用者認為此欄位只能填英文；`AegisName` 識別用途說明維持不變。
  - 核心 Fork Commit：`6c2129520250289194084787fa94fa4a68ace68f`。
- [ ] `doc/item_bonus.txt` 的英文命中主要是 bonus 常數／列舉識別碼，仍須以程式定義核對，不作字面翻譯。
- [ ] `doc/` 其他檔案持續逐批稽核，尚未宣告整個目錄完成。


### 核心分支重新比對（2026-12-01）

已重新讀取 GitHub 分支清單及以 `main` 為基準的比較結果：

| 分支 | 最新比對 | 決策 |
|---|---|---|
| `feature/npc-express-foundation-20261130` | 領先 15、落後 210，分歧；涉及 12 個檔案 | 屬於功能移植，依指示暫不合併 |
| `rewrite/historical-commits-zh` | 領先 0、落後 210，無獨有提交 | 可列為清理候選，但目前連線沒有刪除分支操作 |
| `backup/pre-zh-history-rewrite-20261130` | GitHub 回報與 main 無共同祖先 | 不合併、不刪除，避免遺失唯一歷史 |
| `work/commit-message-zh-rewrite-20261130` | GitHub 回報與 main 無共同祖先 | 不合併、不刪除，避免遺失唯一歷史 |

- 核心 Fork `main` 最新 HEAD：`6c2129520250289194084787fa94fa4a68ace68f`。
- 核心 Fork 目前仍是 5 個分支（`main` 加 4 個非 main 分支）；HadePanda 進度庫只有 `main`。
- 本輪再次確認可用 GitHub 連線工具沒有刪除分支／刪除 ref 動作。不得以更新 ref 或重設分支指標冒充刪除。
- 歷史重寫及備份分支仍保留，待可安全保存並具備刪除權限後再處理；功能移植分支繼續暫停。


### 技能與狀態資料文件抽查（2026-12-01）

- [x] `doc/status_change.txt`：抽查 2,861 行，狀態描述已使用繁體中文；英文命中主要為 `SC_*`／`EFST_*` 識別碼、`desc`／`val*` 欄位名稱、數值公式及必要技術縮寫，未作字面翻譯。
- [x] `doc/skill_db.txt`：抽查 934 行，欄位用途及技能分類說明為繁體中文；英文命中主要為 YAML 欄位鍵、技能類型／目標類型／傷害旗標常數及 Aegis 名稱，保留以維持資料庫相容性。
- [ ] 本次為內容抽查及識別碼分類，尚未完成兩份文件逐行對照原始碼的語意驗收；其他 `doc/` 檔案仍需繼續檢查。


### 管理指令資料庫說明翻譯（2026-12-01）

- [x] 核心 Fork `conf/atcommands.yml`：翻譯 `@whomap`、`@whogm`、`@guildspy`、`@partyspy`、`@mapinfo` 等管理指令中殘留的英文功能說明。
- [x] 翻譯角色外觀／體型參數說明、髮色調色盤參數標籤，以及封鎖指令範例標籤；保留管理指令名稱、參數語法、地圖／職業／技能正式名稱及時間單位格式。
- [x] 已提交至核心 Fork `main`：`bec54e8432ce27c623e5e1dbea85253db40920d4`（`翻譯管理指令資料庫剩餘英文說明`）。
- [ ] `conf/atcommands.yml` 仍需對全部 Help 區塊做逐項語意檢查；本次僅處理明確的英文自然語句，不代表整份設定資料庫已完成驗收。

**下一步：** 繼續掃描 `conf/` 其餘設定檔與訊息檔的自然語言文字，保留各語言檔案用途、設定鍵、常數及資料格式。


### 城市傳送指令文字補譯（2026-12-01）

- [x] 核心 Fork `conf/atcommands.yml`：將城市傳送清單中的 `Memo point`、`start point`、`prison/jail` 等一般英文位置說明翻譯為繁體中文。
- [x] 保留城市地圖代碼、傳送指令名稱及數值索引，不改動遊戲資料識別內容。
- [x] 核心 Fork `main` 提交：`3625fcdb51110d0771ef1f563c48166ceeef8ecd`（`翻譯城市傳送指令的英文位置說明`）。
- [ ] 職業名稱與任務技能名稱目前以遊戲正式名稱／識別名稱保留；需另行對照客戶端語系資料確認後，才可決定是否本地化，避免名稱對應錯誤。


### conf 設定檔註解翻譯（2026-12-01）

- [x] `conf/map_athena.conf`：翻譯網路介面／對外 IP 說明、自動儲存與最短儲存間隔、事件觸發儲存條件、每日公告及 GM 說明檔用途、頻道設定載入註解；未變更任何設定鍵或設定值。
- [x] `conf/battle/monster.conf`：修正怪物生成、從屬怪物模式／速度及召喚怪物反擊相關的中英混雜註解；保留設定值、數字選項與程式識別名稱。
- [x] 核心 Fork `main` 提交：`c98039cd564e8517e55293e2e1bdd2e9d41a9fd9`（翻譯 Map 伺服器設定檔英文註解）、`2f695db480f040c2c1a5aed147834e312aa376b7`（修正怪物戰鬥設定檔中英混雜註解）。
- [ ] `conf/map_athena.conf`、`conf/battle/monster.conf` 仍須全檔掃描；本次僅完成已定位的英文／中英混雜註解，不代表整個 conf 目錄驗收完成。

**下一步：** 繼續檢查其他戰鬥設定檔及伺服器設定檔，僅處理自然語言註解，保留設定語法與實際值。


### conf 戰鬥設定註解複查（2026-12-01）

- [x] 複查 `conf/battle/skill.conf`：本次掃描到的英文片段主要為程式識別符、資料庫欄位、技能／模式正式名稱、協定旗標及來源連結；未發現可在不影響識別意義下直接替換的完整英文操作句，因此未修改該檔。
- [x] 複查 `conf/battle/player.conf`：一般說明已為繁體中文；保留 Renewal、Base Level、ASPD、DEF／MDEF、Zeny、技能識別符及資料欄位名稱。
- [x] 已完成 `conf/map_athena.conf` 與 `conf/battle/monster.conf` 本輪已定位英文註解翻譯；設定鍵、數值、預設值及啟用狀態均未更動。
- [ ] `conf/` 目錄其他子目錄與匯入設定仍待逐檔盤點；目前不可宣稱整個設定目錄已完成中文化。

### conf/import 匯入設定註解翻譯（2026-12-01）

- [x] 核心 Fork `conf/import/atcommands.yml`：翻譯管理指令資料庫的檔案用途、欄位及選填說明；保留 YAML 欄位名稱與資料結構。
  - Commit：`b2386a23e15ba72f0816e8ec4401d16b58ee5c41`。
- [x] 核心 Fork `conf/import/groups.yml`：翻譯玩家群組資料庫欄位說明，包含群組等級、指令、角色指令、權限及繼承規則。
  - Commit：`e167d62845f1bfee94f86244063006cf5e96443e`。
- [x] 核心 Fork `conf/import/inter_server.yml`：翻譯跨伺服器儲存資料庫欄位與 VIP 儲存空間使用說明；保留 `openstorage2`、SQL 資料表名稱及設定識別碼。
  - Commit：`ebeab3c777a38e7a703b7bcd10c6df765a330377`。
- [x] 盤點 `conf/import/`：其餘多份 `*_conf.txt` 為空白匯入範本（檔案大小為 0），沒有可翻譯內容，因此不新增文字、不改變空檔。
- [ ] `conf/import-tmpl/` 尚未檢查；`conf/msg_conf/` 各語言訊息檔仍待逐檔分類及翻譯主語系文字。
- [ ] `conf/battle/` 其他設定檔與 `conf/` 根目錄檔案仍須持續逐檔掃描；本批不代表整個設定目錄完成驗收。

### conf 匯入及伺服器設定註解補譯（2026-12-01）

- [x] 核心 Fork `conf/import/atcommands.yml`：翻譯管理指令資料庫欄位說明。Commit：`b2386a23e15ba72f0816e8ec4401d16b58ee5c41`。
- [x] 核心 Fork `conf/import/groups.yml`：翻譯玩家群組、管理指令、角色指令、權限及繼承欄位說明。Commit：`e167d62845f1bfee94f86244063006cf5e96443e`。
- [x] 核心 Fork `conf/import/inter_server.yml`：翻譯跨伺服器儲存資料庫欄位及 VIP 儲存空間註解。Commit：`ebeab3c777a38e7a703b7bcd10c6df765a330377`。
- [x] 核心 Fork `conf/subnet_athena.conf`：翻譯子網路設定檔格式及比對規則。Commit：`1b441539ceaad61429d2344c14f4f912d65ae156`。
- [x] 核心 Fork `conf/char_athena.conf`：翻譯角色建立、連線人數、起始位置／道具、角色名稱規則、刪除限制、PIN 碼、角色欄位移動、氏族及郵件保留期限等註解。Commit：`c2e33d7d79d70f91d7fde6b18aa12788b44e5160`。
- [x] 核心 Fork `conf/inter_athena.conf`：翻譯資料庫資料表區段說明及資料表配置警告。Commit：`05df7b22474959ad40f8acfcb5c83deced25a39d`。
- [x] 核心 Fork `conf/login_athena.conf`：翻譯 VIP 群組、帳號角色數量、限時帳號、IP 封鎖、DNS 黑名單、客戶端雜湊檢查及 Web 驗證權杖等註解。Commit：`0c55f661a3f8b92b53ad7fea9b8824621201542b`。
- [x] 核心 Fork `conf/log_athena.conf`：翻譯記錄類型位元、道具篩選、聊天／餵食記錄及時間戳記格式說明。Commit：`847cfb8d8cdc44f442153ac16e2045a795329a78`。
- [x] 核心 Fork `conf/battle/misc.conf`：翻譯郵件費用／限制的客戶端同步提醒、手續費選項及道具掉落格規則。Commit：`7bda23e3afbec9a42269799de1b9988952822080`。
- [x] 核心 Fork `conf/battle/monster.conf`：翻譯怪物掉落 Zeny 及 WoE 守護者適用範圍註解，並清除一處混入英文的註解尾字。Commit：`14478615a40774cac57554efe29cf935895221bc`。
- [ ] 上述檔案仍需逐檔讀回核對；本批只記錄已替換的英文自然語句，不代表 `conf/` 全目錄完成驗收。
- [ ] `conf/log_athena.conf`、`conf/char_athena.conf` 仍可能有技術名稱、欄位名稱、正式產品名稱及未被本批替換的英文註解，後續需再掃描。
- [ ] `conf/msg_conf/` 的多語言訊息檔仍需逐一辨識語言用途；不會把葡萄牙文、法文、德文等語言檔直接覆寫成繁體中文，以免破壞語系用途。
- [ ] `conf/import-tmpl/` 及 `conf/battle/` 其他檔案仍待檢查。

### 訊息檔第一輪盤點與登入訊息翻譯（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/login_msg.conf`：將登入失敗、帳號狀態、封鎖原因及調查狀態等 23 筆訊息翻譯為繁體中文；保留訊息編號與檔案格式。
  - Commit：`b8d7e8b442a48fb1a94cce2aab644f2951bd931d`。
- [x] 盤點 `conf/msg_conf/char_msg.conf`：主要內容為職業／活動名稱及少量伺服器訊息；職業名稱屬遊戲正式名稱，需依客戶端語系逐項對照後再本地化，暫不任意直譯。
- [x] 盤點 `conf/msg_conf/map_msg.conf`：目前是大量英文 Map 伺服器訊息（約 1,835 行），是後續主要翻譯工作；不能用其他語言檔直接覆蓋，以免遺失訊息編號或語系差異。
- [x] 盤點 `conf/msg_conf/map_msg_chn.conf`：此檔已有部分中文翻譯，但混有簡體字、繁體字及未翻譯英文註解；需要逐條校對，不能視為已完成繁體中文。
- [x] `conf/msg_conf/web_msg.conf` 目前只有檔案標頭註解，沒有訊息項目。
- [ ] `conf/msg_conf/map_msg.conf` 的大量玩家可見訊息、`char_msg.conf` 職業名稱及 `map_msg_chn.conf` 混合語系內容仍待處理。
- [ ] `conf/import-tmpl/` 已盤點出管理指令、戰鬥、角色、群組、跨伺服器、記錄、登入、地圖、封包、腳本及 Web 匯入範本，尚未逐檔檢查註解。
- [ ] `conf/` 根目錄的伺服器設定檔仍需複查是否有殘留英文註解；本輪只完成已明確定位的內容。

### 伺服器設定檔殘留標題複查（2026-12-01）

- [x] 再次掃描 `conf/char_athena.conf`、`conf/log_athena.conf`、`conf/login_athena.conf`、`conf/inter_athena.conf`、`conf/subnet_athena.conf` 及 `conf/packet_athena.conf`。
- [x] 將角色伺服器的 `Addon system` 區段標題翻譯為繁體中文。Commit：`4a84da1e97190fc4d153d9f49d72505882ec1604`。
- [x] 將記錄伺服器的 `LOGGING FILTERS` 標題翻譯為繁體中文。Commit：`b111e866e5cd408906e9009013a9b12b9286f413`。
- [x] 將封包設定中的 `Maximum Supported Connections` 註解翻譯為繁體中文。Commit：`616a2b805b181efd49a639c77aa2ccd7981be45a`。
- [x] 複查後剩餘英文命中多為客戶端差異修補的正式名稱、DNS 網域、程式識別碼、設定鍵或協定術語，保留原文。
- [ ] `conf/msg_conf/map_msg.conf` 大量玩家可見訊息尚未翻譯；`map_msg_chn.conf` 仍有簡體／繁體混用及英文註解，需獨立校對。
- [ ] `conf/import-tmpl/` 範本檔案仍待逐一檢查；本次沒有將範本內容當成實際執行設定而直接改寫。

### Map 伺服器管理訊息繁體中文化（第一階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯檔案用途、格式及 GM 管理指令訊息編號 0～167（共三批提交）；保留訊息編號、格式化參數（如 `%s`、`%d`、`%u`）、指令名稱及地圖／怪物識別名稱。
- [x] 第一批 Commit：`3ccf353fe70d64275ff44e9ea6492c62fceee3d9`（訊息標頭及 0～60）。
- [x] 第二批 Commit：`6bed8f8a4ab0f6f65913c9d89a462a1dab800de5`（61～120）。
- [x] 第三批 Commit：`9d75732daa053d248e7519f4caec5a5462fd7f96`（121～167）。
- [ ] `map_msg.conf` 後續編號及非 GM 訊息尚未翻譯；全檔共約 1,835 行，需分批處理並保留所有訊息編號。
- [ ] `map_msg_chn.conf` 目前混有簡體字、繁體字及英文註解，需獨立整理為一致的繁體中文；不可直接覆蓋主訊息檔。
- [ ] `char_msg.conf` 的職業／活動名稱需依正式客戶端繁中名稱表確認；`login_msg.conf` 已完成第一輪訊息翻譯。

### Map 伺服器管理訊息繁體中文化（第二階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：完成訊息編號 168～257 的繁體中文化，涵蓋道具精鍊、寵物、公會、技能點數、坐騎、遊戲時間、地圖權限及設定重新載入訊息。
- [x] 本批 Commit：`66a3187cd1fa13158ef8c6b5735ec163df69d304`。
- [x] 保留所有訊息編號、格式化參數、變數佔位符及程式識別名稱；未修改伺服器程式碼。
- [ ] `map_msg.conf` 仍有 258 之後的大量訊息尚未翻譯，需繼續分批處理；目前不可宣稱整份訊息檔已完成。

### Map 伺服器管理訊息繁體中文化（第三階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯訊息編號 258～387，涵蓋封包／腳本狀態、道具交易限制、隊伍及綁定系統、城堡數量、戰場隊列、@who 輸出、決鬥、道具冷卻及公會徽章檢查。
- [x] 第五批 Commit：`bc86011ebcba9134b6224a38c87bdf9f0c352325`。
- [x] 城堡數量訊息編號 299～334 已另行翻譯，保留原編號及停用的註解項目。Commit：`a4f853e23dfb77d5301b4479d5746181d18644a0`。
- [x] 保留指令名稱、格式化佔位符、封包代碼、變數及訊息編號。
- [ ] `map_msg.conf` 後續訊息編號仍未完成，將繼續按編號分批翻譯。

### Map 伺服器一般訊息繁體中文化（第四階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯訊息編號 388～530，涵蓋自動拒絕邀請、監禁、WoE SE、帳號與角色封鎖、VIP、生命體、語言切換、`@mapinfo`、商城點數、郵件、副本及服飾／影子裝備分類文字。
- [x] 本批 Commit：`f11dc1048e4f25b6a55ad5ca994bce0996f53a9a`。
- [x] 保留訊息編號、格式化參數、指令語法及必要產品／功能名稱。
- [ ] `map_msg.conf` 仍有後續訊息尚未翻譯，需持續按編號分批處理；已完成範圍不代表全檔完成。

### Map 伺服器一般訊息繁體中文化（第五階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯訊息編號 531～671 中可翻譯的道具分類、商店狀態、BOT 偵測、交易異常、稀有道具公告、MVP 墓碑及一般系統訊息。
- [x] 本批 Commit：`b98cde1b81b59503e7861122832026321e1d488c`。
- [x] 職業名稱（550～655）屬遊戲正式職業名稱，暫時保留原文，避免未經客戶端繁中資料核對而錯配名稱。
- [x] 保留訊息編號、格式化參數、色彩控制碼、指令名稱及資料識別內容。
- [ ] `map_msg.conf` 仍有 672 之後的訊息及後續章節待翻譯。

### Map 伺服器一般訊息繁體中文化（第六階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯訊息編號 672～769，涵蓋好友、郵件頻率、公會同盟、VIP 時效、商城點數、MVP 經驗值、服飾外觀、怪物變身、角色收養、WoE TE 及頻道系統。
- [x] 本批 Commit：`820f87f73cc70bb6a6697f3d57a1551d0da3801a`。
- [x] 保留職業正式名稱、時間參數縮寫、格式化參數、指令名稱及訊息編號。
- [ ] `map_msg.conf` 後續訊息仍待翻譯；接續處理 770 之後的訊息。

### Map 伺服器一般訊息繁體中文化（第七階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯訊息編號 770～829，涵蓋頻道解除封鎖、成就、精鍊介面、公會倉庫、出席獎勵、私人飛空艇、造型師、AP、技能顯示及附魔提示。
- [x] 本批 Commit：`22992551b4b8431752cf153fef86f46897c8524c`。
- [x] 保留職業正式名稱、訊息編號、封包版本、技能／單位識別碼、格式化參數及郵件模板標籤。
- [ ] `map_msg.conf` 後續訊息仍待翻譯；接續從 830 之後繼續。

### Map 伺服器管理指令訊息繁體中文化（第八階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯訊息編號 830～923 及 980～982，涵蓋以物易物資料庫、銀行地圖限制、商城資料庫、封包傳送指令、地圖／玩家查詢、GM 清單、倉庫、轉職及公告訊息。
- [x] 本批 Commit：`f7962c92e86ec2b2796590ec3fab079b93d0a1d6`。
- [x] 保留封包格式、指令名稱、數值類型、角色／帳號識別碼、格式化參數及職業正式名稱。
- [ ] `map_msg.conf` 尚有 983 之後的訊息及其他區段待翻譯，持續按區段處理。

### Map 伺服器管理指令訊息繁體中文化（第九階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯訊息編號 983～1040，涵蓋道具建立、等級調整、指令說明、角色外觀、精鍊位置、能力點數、寵物、公會／隊伍召回、停權、掉落倍率及地圖資訊。
- [x] 本批 Commit：`3d0a3c3ba08b58580df618b6241524c7a89dd164`。
- [x] 保留管理指令、屬性參數識別碼、數值範圍、格式化參數及地圖資料欄位。
- [ ] `map_msg.conf` 1041 之後的訊息仍待翻譯。

### Map 伺服器地圖旗標與管理訊息繁體中文化（第十階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯地圖旗標、技能傷害調整、地圖儲存規則、騎乘坐騎、@guildspy／@partyspy、NPC 管理及監禁訊息（1041～1070、1119～1139）。
- [x] 本批 Commit：`da24519ea6b770532ffab0d8876d51e4fcf36c41`。
- [x] 保留訊息編號、格式化參數、指令名稱、Mapflag 名稱及程式識別內容。
- [ ] `map_msg.conf` 仍有未翻譯區段；下一批將接續 1140 之後，並回頭核對目前已翻譯訊息的語意及格式。

### Map 伺服器管理訊息繁體中文化（第十一階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯訊息編號 1140～1188，涵蓋監禁狀態、變身、經驗值、公告、電子郵件、NPC 移動／傳送點、技能查詢、結婚／離婚、外觀欄位、公會會長、隊伍設定及自動拾取。
- [x] 本批 Commit：`bcbc00216f566aebb6f24c262aa74fec17851dc0`。
- [x] 保留管理指令名稱、技能／職業識別碼、封包參數、格式化佔位符及 yes/no 設定值。
- [ ] `map_msg.conf` 1189 之後的訊息仍待翻譯。

### Map 伺服器一般訊息繁體中文化（第十二階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯訊息編號 1189～1223，涵蓋指定道具自動拾取清單、天氣效果、音效、怪物搜尋、地圖掉落物清除及 NPC 對話廣播。
- [x] 本批 Commit：`5e3034a6a562ec04a13e5105c995aedf7d55293b`。
- [x] 保留 `@alootid` 等實際指令名稱、道具識別碼、格式化參數及參數順序。
- [ ] `map_msg.conf` 1224 之後的訊息仍待翻譯。

### Map 伺服器管理訊息繁體中文化（第十三階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯訊息編號 1224～1245，涵蓋寵物對話、怪物召喚、群組切換、玩家交易、戰鬥旗標、禁言／解除禁言、道具鑑定及怪物資訊輸出。
- [x] 本批 Commit：`0c0da4b982f38dd173dc2a717d146c1cf120ec3a`。
- [x] 保留 `group_id`、`battle_config`、怪物能力值欄位、格式化參數與指令名稱。
- [ ] `map_msg.conf` 1246 之後的訊息仍待翻譯。

### Map 伺服器怪物、生命體及地圖管理訊息繁體中文化（第十四階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯訊息編號 1246～1331，涵蓋怪物掉落與 MVP 獎勵、生命體狀態、道具資訊／掉落來源、怪物出現地點、收養、倍率、體型、假名稱、地圖旗標、經驗值／Zeny 顯示及搶怪保護。
- [x] 本批 Commit：`ba839a92d41598b369f742fedb7fd8f36d4398bd`。
- [x] 保留能力值縮寫、怪物／道具識別碼、技能名稱、指令名稱、地圖旗標及格式化參數。
- [ ] `map_msg.conf` 1332 之後的訊息仍待翻譯。

### Map 伺服器道具清單與頻道系統訊息繁體中文化（第十五階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯訊息編號 1332～1447，涵蓋道具裝備位置、道具來源資料、字型、坐騎、帳號資訊、變數設定、權限、NPC 檔案卸載、手推車／倉庫清理及完整頻道管理說明。
- [x] 本批 Commit：`848571ed1730ae5c2608b35443b8a5b94e614038`。
- [x] 保留頻道指令名稱、`#` 頻道識別格式、變數名稱、道具欄位、格式化參數及程式識別碼。
- [ ] `map_msg.conf` 1448 之後的訊息仍待翻譯。

### Map 伺服器頻道、自動拾取與管理訊息繁體中文化（第十六階段）（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：翻譯訊息編號 1448～1540，涵蓋頻道刪除與選項、頻道封鎖管理、自動拾取類型、道具丟棄、銀行／輪盤、氏族監視、PK 區域、任務、名聲、裝備階級、影子裝備、卡片插槽及外觀設定。
- [x] 本批 Commit：`d1a694b15b5e7cb48b51f9243a838fd8b4712e11`。
- [x] 保留 `healing`、`usable`、`weapon` 等程式使用的類型值、頻道指令、任務識別碼及格式化參數。
- [ ] `map_msg.conf` 1541 之後的訊息仍待翻譯。

### Map 伺服器主訊息檔第一輪翻譯收尾（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf`：完成所有已使用的管理及一般訊息編號 0～1540 的第一輪繁體中文化；包含先前各批次翻譯及封包傳送指令參數補譯。
- [x] 最後補譯 `@send` 的封包十六進位編號及數值參數說明。Commit：`a585830dc19653242384fb4859c2a32fd02e8786`。
- [x] `conf/msg_conf/import/` 盤點結果：英文、簡體中文、法文、德文、印尼文、馬來文、葡萄牙文、俄文、西班牙文及泰文匯入範本目前皆為 0 位元組空檔；不需翻譯，也不應任意填入資料。
- [x] `conf/msg_conf/import/map_msg_eng_conf.txt` 為主訊息檔引用的空白匯入範本；不含額外訊息。
- [ ] `map_msg.conf` 中仍保留正式職業名稱、技能／封包／設定識別名稱、指令語法及範例程式字串；這些內容需依客戶端正式繁中名稱表或程式定義判斷，不應全部作字面翻譯。
- [ ] `conf/msg_conf/map_msg_chn.conf` 是另一份獨立的中文語系檔，仍需處理其中簡體字、繁體字混用及英文註解；不以主訊息檔已完成第一輪翻譯為由，宣稱該檔已完成。
- [ ] `conf/msg_conf/char_msg.conf` 的職業名稱仍待對照正式客戶端繁中資料；`login_msg.conf` 已翻譯；`web_msg.conf` 無訊息項目。

### 中文語系訊息檔統一繁體中文（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg_chn.conf`：以已完成第一輪繁體中文化的 `map_msg.conf` 為基準同步訊息內容，補齊原中文語系檔缺少的訊息編號，並保留中文語系專用匯入路徑 `conf/msg_conf/import/map_msg_chn_conf.txt`。
- [x] 核心 Fork Commit：`f91551ef6003e0c71dff936fb051f289ae7c90ac`。
- [x] 更新前比對訊息編號：原中文語系檔 1,064 個訊息 ID，主訊息檔 1,280 個訊息 ID；原中文語系檔沒有主檔以外的獨有訊息 ID，因此可用完整繁中主檔補齊，不會遺失獨有編號。
- [ ] `conf/msg_conf/char_msg.conf` 仍有正式職業／活動名稱需要對照客戶端繁中名稱表；未經核對不任意翻譯。
- [ ] 後續需讀回比對 `map_msg_chn.conf` 與 `map_msg.conf` 的訊息編號、匯入路徑及內容一致性。

### Character 伺服器訊息繁體中文化（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/char_msg.conf`：翻譯拍賣系統、帳號查詢、登入紀錄、角色詳細資料及成就獎勵訊息；保留訊息編號及格式化參數。
- [x] 本批 Commit：`0881b05ba6305f3f31961eab1a4d845f10f4160e`。
- [x] 檔案中職業名稱及活動名稱屬客戶端顯示名稱，尚未取得完整正式繁中名稱對照表，因此保留原名稱，不以臆測翻譯。

### 匯入範本註解繁體中文化（2026-12-01）

- [x] 核心 Fork `conf/import-tmpl/atcommands.yml`：同步繁體中文管理指令資料庫欄位說明。Commit：`4e0e50f4d1a78b664a6ed380cee2dcb677e14087`。
- [x] 核心 Fork `conf/import-tmpl/groups.yml`：同步繁體中文玩家群組、指令、權限及繼承欄位說明。Commit：`4936900beac3bc796e4a3f8b62b56cd7c68390ce`。
- [x] 核心 Fork `conf/import-tmpl/inter_server.yml`：同步繁體中文跨伺服器儲存資料庫欄位說明。Commit：`e4b394b7768642871bf512ad64b5e0a62fb6b17a`。
- [x] `conf/import-tmpl/` 其餘 battle、char、inter、log、login、map、packet、script、web 範本均為 0 位元組空檔，沒有可翻譯的註解或資料。

### 地圖資料庫章節註解繁體中文化（2026-12-01）

- [x] 核心 Fork `conf/maps_athena.conf`：翻譯 20 個章節標題，涵蓋神器任務、施瓦茲瓦德、賽道競技場、艾音布羅克／拉赫、朱佩羅斯、赫格爾、死神之塔、拍賣市場、阿盧納貝茲、維恩斯及無名島等地圖分類。
- [x] 本批 Commit：`0585c809d59b189a4a85308bc74e223021b7d74b`。
- [x] 保留地圖內部名稱、資源檔版本日期、地圖識別碼及原有地圖順序。
- [ ] 其餘地圖分類註解仍需逐段掃描；客戶端資源檔名稱與地圖識別碼不翻譯。

### 頻道與跨伺服器設定檔註解繁體中文化（2026-12-01）

- [x] 核心 Fork `conf/channels.conf`：翻譯頻道顏色、私人頻道、頻道結構、成員通知、管理權限及公會／地圖頻道設定註解；保留設定鍵、顏色名稱、頻道型別常數及預設值。Commit：`9bd87e4c87b64db86c3c541d71a00fa92af0d007`。
- [x] 核心 Fork `conf/inter_server.yml`：翻譯儲存空間欄位、SQL 資料表及 VIP 儲存空間使用說明。Commit：`dfef9e6d1989c45f345e88c8726f63038ff105e3`。
- [x] 複查 `conf/battle_athena.conf`、`conf/web_athena.conf`、`conf/readme.md`、`conf/grf-files.txt`：主要說明已為繁體中文。
- [ ] `conf/maps_athena.conf` 仍需掃描其他地圖區段標題；上游資源檔版本及正式地圖名稱保留原文。

### 地圖資源版本與章節註解第二輪繁體中文化（2026-12-01）

- [x] 核心 Fork `conf/maps_athena.conf`：再翻譯 125 個地圖章節、版本說明及副本分類註解，涵蓋各集地圖、戰場、紀念副本、幻影副本、轉職地圖、等級上限擴充及活動地圖。
- [x] 本批 Commit：`37bd6deaf81b86a672fcc1b0a900b639c9be01c0`。
- [x] 保留地圖識別碼、客戶端資源檔名稱、版本日期及正式技術名稱。
- [ ] 尚有少數 kRO／Sakray 資源版本需求註解與英文資源名稱，需再掃描；不翻譯地圖 ID 或資源檔名。

### 頻道與 Web 訊息標頭補譯（2026-12-01）

- [x] 核心 Fork `conf/channels.conf`：補齊頻道結構參照註解。Commit：`2da9da6f061f962d464907861c24d17699bb5664`。
- [x] 核心 Fork `conf/msg_conf/web_msg.conf`：翻譯 Web 伺服器訊息設定標頭。Commit：`8db6101ffe2759cdc8c1de20e33038f15e91cd4b`。

### 分支狀態複查（2026-12-01）

- [x] 正式進度庫 `forever5206526/HadePanda`：目前僅有 `main` 分支。
- [ ] 核心 Fork `forever5206526/brHades`：目前仍有 `main` 以外的四個分支：`backup/pre-zh-history-rewrite-20261130`、`feature/npc-express-foundation-20261130`、`rewrite/historical-commits-zh`、`work/commit-message-zh-rewrite-20261130`。
- [ ] 目前可用的 GitHub 連線工具提供分支讀取、建立及更新功能，但沒有刪除分支的操作；因此尚未刪除上述四個分支，也不會假稱核心 Fork 已達成 main-only。

### 設定檔顯示名稱繁體中文化（2026-12-01）

- [x] 核心 Fork `conf/groups.yml`：將玩家、超級玩家、支援人員、腳本管理員、活動管理員、執法人員及管理員群組名稱改為繁體中文，並同步更新所有 `Inherit` 參照；群組 ID、權限鍵及指令鍵不變。
  - 群組名稱 Commit：`79e3ac1ee657e26cb655e7f39b04455542a350e2`；繼承參照修正 Commit：`291baa868a88a9fbb1cce00ef4b9ff5086bb5b7b`。
- [x] 核心 Fork `conf/channels.conf`：將預設頻道顯示別名改為全域、支援、交易、同盟及地圖；頻道識別名稱與類型常數維持不變。Commit：`951febd00b1779d7f4c1768c7c4e4c8ef5f0cccd`。
- [x] 核心 Fork `conf/inter_server.yml`：將預設儲存空間顯示名稱改為「倉庫」，不變更 SQL 資料表名稱。Commit：`84677bd51821d3ca808644c683260714935d8386`。

- [x] 同步翻譯 `conf/import/inter_server.yml` 與 `conf/import-tmpl/inter_server.yml` 中的 VIP 儲存空間範例名稱，維持兩份範本一致。Commits：`2773538313a81d028460fb2f83615c9708c9b9ac`、`3658b5326b36b20c2e01c531b5ca793dc658a236`。

### 設定目錄文字檔複查（2026-12-01）

- [x] 核心 Fork `conf/charhelp.txt`：確認角色管理指令說明已使用繁體中文，指令名稱、參數語法及 Base／Job 等級術語保留。
- [x] 核心 Fork `conf/motd.txt`：確認預設公告已使用繁體中文，並保留 128 行限制與原始碼定義參照。
- [x] `conf/battle/` 18 份戰鬥設定檔均已完成第一輪掃描；目前已處理 `misc.conf` 與 `monster.conf` 找到的自然語句，其他檔案的英文命中主要為技能名稱、欄位、正式術語或程式識別內容。
- [ ] `conf/msg_conf/char_msg.conf` 職業／活動名稱仍需正式繁中名稱對照；不以猜測取代客戶端正式名稱。
- [ ] `conf/` 目錄仍需做一次完整讀回與設定解析檢查；本輪翻譯尚未進行實際伺服器啟動測試。

### 本輪讀回核對（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/map_msg.conf` 與 `conf/msg_conf/map_msg_chn.conf` 讀回比對一致；兩者僅檔頭名稱及最後的語系匯入路徑不同，訊息編號均為 1,280 個，內容一致。
- [x] 核對 `conf/groups.yml`：所有已翻譯群組名稱及 `Inherit` 參照一致，群組 ID、權限鍵與指令鍵未變更。
- [x] 核對 `conf/channels.conf`：頻道顯示別名已繁中化，頻道名稱、色彩鍵及類型常數保留。
- [x] 核對 `conf/inter_server.yml`：預設倉庫顯示名稱為繁體中文，SQL 資料表仍使用原名稱。
- [x] 核心 Fork `main` 目前 HEAD：`3658b5326b36b20c2e01c531b5ca793dc658a236`。
- [ ] 尚未執行 YAML／設定檔解析、伺服器啟動或 Visual Studio 編譯測試；不可將本輪文字翻譯視為執行驗證完成。

### 角色伺服器職業名稱繁體中文化（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/char_msg.conf`：翻譯 146 個職業及活動顯示名稱，涵蓋初心者、一轉／二轉、轉生、三轉、擴充職業、四轉及幼年職業。
- [x] 同步將檔案標頭與 iRO 名稱註解改為繁體中文。
- [x] 另行修正 46 個幼年職業名稱，統一採用「小＋職業名稱」表達，避免將 Baby 誤譯為跆拳道。
- [x] 保留所有訊息編號、空白保留編號、註解狀態及程式格式。
- [x] 翻譯 Commit：`fc09f7caab16c06d72a33ec441e9e94d83f4a188`；幼年職業名稱修正 Commit：`c7b834f10befbb45f93d343d3de602400dce9c52`。
- [ ] 尚需依照台灣客戶端實際顯示名稱逐項校對部分三轉／四轉正式譯名；目前為一致性繁中名稱整理，尚未經客戶端畫面驗證。

### 管理指令職業與狀態清單繁體中文化（2026-12-01）

- [x] 核心 Fork `conf/atcommands.yml`：翻譯 `@jobchange` 說明中的初心者、一轉／二轉、轉生、三轉、四轉、擴充及幼年職業清單。
- [x] 翻譯 `@option` 說明中的狀態、騎乘、手推車及視覺效果名稱；保留數值 ID、管理指令名稱、參數格式及 YAML 結構。
- [x] 本批 Commit：`6dd591911241cb4062a5c72937ce8cd0abe3211c`；讀回修正 Commit：`0d59c33b4bda80515c1001b3d4d60b801f2d1e8c`。
- [x] 核心 Fork `doc/atcommands.txt`：將 `@item2`、`@itembound2`、`@produce` 等參數佔位名稱翻譯為繁體中文，保留指令語法及實際參數順序。Commit：`de5151671c921c0aec416b7ff09eb1c0d8830738`。
- [x] 複查 `doc/script_commands.txt`：10,937 行中未發現大量未翻譯的純英文敘述；英文命中多為腳本指令、函式、識別碼、資料表、範例字串及正式技能名稱，避免誤翻。
- [ ] 職業與技能正式名稱仍應以台灣客戶端實際顯示名稱校對；本輪沒有執行客戶端語系驗證。

### 文件目錄第二輪補充翻譯（2026-12-01）

- [x] 核心 Fork `doc/packet_interserv.txt`：翻譯跨伺服器封包中的帳號／角色註冊資料類型及欄位說明，保留封包 ID、結構欄位、變數名稱及伺服器名稱。Commit：`cb511bd9a8407bba240d7924200b15253fb8cd3a`。
- [x] 核心 Fork `doc/effect_list.md`：翻譯 10 筆迴旋刀刃效果的旋轉次數補充說明，保留效果 ID 與常數名稱。Commit：`c4d77aff5f075ad2006037d5e31febf557b278a5`。
- [x] 複查 `doc/` 目錄多份說明檔：`achievements.md`、`achievements.txt`、`captcha_db.txt`、`ea_job_system.txt`、`map_server_generator.md`、`mob_avail.txt`、`mob_db_mode_list.txt`、`mob_item_ratio.txt`、`permissions.txt`、`quest_variables.txt`、`status.txt`、`source_doc.txt`、`skill_db.txt`、`status_change.txt` 等未發現純英文自然語句段落；保留程式識別碼、技能名稱、欄位及封包格式。
- [ ] `doc/packet_interserv.txt` 其餘英文命中仍需再分辨欄位識別碼與自然語句；封包結構本身不翻譯。

### 道具資料文件葡萄牙文殘留修正（2026-12-01）

- [x] 核心 Fork `doc/item_db.txt`：移除 Shadow 裝備說明中殘留的葡萄牙文 `Sombria`、`Sombrios`、`Brinco`、`Pingente`，改為繁體中文影子裝備名稱及部位說明。
- [x] 同步翻譯武器類型說明中的 Katar、Rifle、Huuma Shuriken，保留資料庫列舉鍵不變。
- [x] 本批 Commit：`f7d8d601f4d823b278ce02c9e51ab1bbf3af19bf`。
- [x] 複查 `doc/script_commands.txt`：未找到葡萄牙文重音字元殘留；英文命中主要是腳本語法、函式、識別碼及範例字串。
- [ ] 尚未完成整個儲存庫所有檔案的葡萄牙文掃描；目前結論僅限本輪已檢查的文件。

- [x] 核心 Fork `doc/mapflags.txt`：將區域限制清單中的 `Aldebaran Turbo Track` 翻譯為「艾爾帕蘭渦輪賽道」，保留區域編號及其他地圖標記。Commit：`994069e26a1081c4fd0584c484d166eeaf13e054`。

### 設定檔英文註解複查補充（2026-12-01）

- [x] 核心 Fork `conf/battle/` 全部 18 份設定檔再次掃描：除作者／授權資訊、技能正式名稱、技術欄位、協定縮寫及設定鍵外，未發現可安全翻譯的完整英文操作說明。
- [x] 核心 Fork `conf/` 根目錄其餘設定檔再次掃描：主要註解已為繁體中文；`login_athena.conf` 中的 IRC 封鎖清單網域名稱保留原文。
- [x] `conf/battle/monster.conf`：將註解中的技能說明 `Blind Attack` 翻譯為「盲目攻擊」。Commit：`5999d3ce1bd48c8d0f5a7c05f8e1d6422b407cc3`。
- [ ] 設定檔翻譯仍需透過實際解析器及伺服器啟動驗證；文字掃描不等於設定格式驗證。

### 範例腳本文件複查（2026-12-01）

- [x] 核心 Fork `doc/sample/`：逐批複查 30 份範例腳本的英文註解；未發現其他完整英文說明段落，僅保留作者署名、腳本識別碼、範例地圖／NPC 名稱及必要程式碼。
- [x] `doc/sample/localized_npc.txt`：翻譯補充說明標題及在地化文字設定註解；保留函式名稱、參數、語言 ID、變數與腳本語法。Commit：`e9cb1ec60f21c9c520d18d902624c67811a23e13`。
- [ ] 範例腳本仍未逐一執行；本輪僅檢查註解與文件文字，不代表腳本執行測試通過。

### 匯入設定與語系範本一致性核對（2026-12-01）

- [x] 核對 `conf/import/` 與 `conf/import-tmpl/`：`atcommands.yml`、`groups.yml`、`inter_server.yml` 三組檔案內容逐位元一致。
- [x] 其餘匯入設定範本均為 0 位元組空檔，沒有可翻譯內容。
- [x] `conf/msg_conf/import/` 與 `conf/msg_conf/import-tmpl/` 的語系匯入範本均為 0 位元組空檔；保留各語系檔名及匯入架構，不刪除其他語系資源。

- [x] 核心 Fork `doc/atcommands.txt`：補譯 `@mount`、`@model`、`@duel` 的外觀及決鬥參數佔位名稱，保留管理指令、路徑及範例名稱。Commit：`8c7caaa23c347c10dd2209412ec9cbe4cb509754`。
- [x] 再次複查主要文件：`packet_interserv.txt`、`packet_client.txt`、`packet_struct_notation.md`、`item_db.txt`、`item_group.txt`、`mapflags.txt` 的純英文候選主要為程式欄位、封包格式、技能／道具正式名稱及範例資料。

### 本輪最新提交狀態（2026-12-01）

- [x] 核心 Fork `main` 最新 HEAD：`8c7caaa23c347c10dd2209412ec9cbe4cb509754`。
- [x] 正式進度庫 `main` 最新 HEAD：`8883c0e7ebdceb328c83b241eff1b52e84c21ddc`。
- [x] 本輪新增核心提交訊息均使用繁體中文。
- [ ] 核心 Fork 仍有 4 個非 `main` 分支；本次可用工具沒有刪除分支端點，尚不能完成 main-only。

### 儲存庫根目錄文件複查（2026-12-01）

- [x] 核心 Fork `README.md`：已使用繁體中文說明 HadePanda 專案定位、原則、文件語言及提交訊息規範。
- [x] 核心 Fork `CODE_OF_CONDUCT.md`：已為繁體中文版本。
- [x] 核心 Fork `AUTHORS`：將英文開頭說明翻譯為繁體中文，完整保留所有貢獻者及社群名稱。Commit：`cad332f26619c0ba5962fb19826b59bac436d90e`。
- [x] `LICENSE` 保留 GNU GPL 授權原文，不翻譯法律授權條款，以免改變授權文本效力。

### 最新雲端讀回狀態（2026-12-01）

- [x] 核心 Fork `main` 最新 HEAD：`cad332f26619c0ba5962fb19826b59bac436d90e`。
- [x] 正式進度庫 `main` 最新 HEAD：`1efa785e21908e0016aac9c0992b63f0d6a379a1`。
- [x] 核心 Fork 根目錄 `README.md`、`CODE_OF_CONDUCT.md` 已確認為繁體中文；`AUTHORS` 開頭說明已翻譯。
- [ ] 核心 Fork 仍保留 4 個非 `main` 分支：`backup/pre-zh-history-rewrite-20261130`、`feature/npc-express-foundation-20261130`、`rewrite/historical-commits-zh`、`work/commit-message-zh-rewrite-20261130`。目前 GitHub 工具沒有刪除分支操作。

### 腳本指令文件外語範例修正（2026-12-01）

- [x] 核心 Fork `doc/script_commands.txt`：將範例對話中的葡萄牙文 `Ok, podemos conversar agora` 翻譯為繁體中文；同步將範例 NPC 顯示名稱 `Homem` 改為「男子」。
- [x] 將兩處範例歡迎訊息改為繁體中文，保留產品名稱 `rAthena` 及 `get_githash()` 程式呼叫。
- [x] 本批 Commit：`dbeb6314b43ec10e6cb0086aa46c00800d8d0377`。
- [x] 重新掃描 `doc/script_commands.txt` 常見葡萄牙文詞彙，未再找到本輪目標字詞。
- [ ] 文件內其他英文字串多為字串處理函式的測試輸入、正式物品／技能名稱或腳本語法範例，需依上下文判斷，不可一律翻譯。

### 文件說明第二輪抽查（2026-12-01）

- [x] 抽查 `doc/mapflags.txt`、`doc/permissions.txt`、`doc/item_bonus.txt`、`doc/achievements.md`、`doc/achievements.txt`、`doc/whisper_sys.txt`、`doc/woe_time_explanation.txt`、`doc/ea_job_system.txt`、`doc/quest_variables.txt`：未發現可直接翻譯的英文自然語句；英文命中屬於設定語法、識別碼、函式名稱或正式術語。
- [x] 抽查 `doc/source_doc.txt`：模組名稱、結構縮寫與資料型別說明已使用繁體中文；保留 login-serv、map-serv、file descriptor 等必要技術名稱。
- [x] 抽查 `doc/atcommands.txt` 頻道指令章節：說明文字已為繁體中文；保留指令名稱、參數名稱、設定鍵及顏色代碼。
- [x] `doc/script_commands.txt` 本輪已修正葡萄牙文範例對話，並完成指定葡萄牙文詞彙複查。
- [ ] 文件整體仍需進行完整差異審查；本輪為抽查，不代表所有 `doc/` 文件已完成逐行驗收。

### 戰鬥設定檔英文註解補譯（2026-12-01）

- [x] 核心 Fork `conf/battle/drops.conf`：翻譯傭兵閒置計時器及獨立拾取選項說明。Commit：`31aa761d8e9702a60a7f6bbf5d82a7ec56e908fc`。
- [x] 核心 Fork `conf/battle/homunc.conf`：翻譯生命體閒置計時器選項說明。Commit：`ab3a672d01bb387c0c99a9ed6db6ef9557c8f44f`。
- [x] 核心 Fork `conf/battle/monster.conf`：翻譯 Emperium 城堡歸屬及冰牆脫困說明，保留 Emperium 正式術語。Commits：`d47ed720897a151d532256da7c5c9079e657e4ef`、`b78a4cc87a954bcfe7a4e9fb2a4f779061ff009b`。
- [x] 核心 Fork `conf/battle/misc.conf`：將 No／Yes／No fee 選項註解改為「否／是／不收取費用」。Commit：`d8fbec0f6ce8418aa8ecb79562386419e5541307`。
- [x] 核心 Fork `conf/battle/instance.conf`：將 Official 標籤改為「官方設定」。Commit：`ee7e08c376235d3ba32454b42685a3a397c102b4`。
- [x] 核心 Fork `conf/battle/battle.conf`：將 No／Yes 選項註解改為繁體中文。Commit：`7aee190ac5b92b0c0f318a0b4a04d80ab5002e13`。
- [x] 以上六份檔案已重新讀回，確認本輪目標英文句子及標籤已更新；設定鍵與設定值未更動。

- [x] 核心 Fork `conf/login_athena.conf`：為客戶端差異修補名稱補上繁體中文釋義，保留可供搜尋的原始修補名稱。Commit：`821adebc3ebd0609b5f1f71d55ba5482369b7ae6`。

### 文件技術說明第三輪抽查（2026-12-01）

- [x] 抽查 `doc/captcha_db.txt`、`doc/map_server_generator.md`、`doc/effect_list.md`、`doc/status.txt`、`doc/status_change.txt`、`doc/packet_struct_notation.md`、`doc/md5_hashcheck.txt`、`doc/packet_client.txt`、`doc/packet_interserv.txt`、`doc/mob_db_mode_list.txt`。
- [x] 上述檔案的自然語言說明已使用繁體中文；保留封包欄位、資料型別、狀態名稱、Aegis／rAthena 正式術語及協定識別碼。
- [ ] 封包與狀態資料表包含大量程式欄位及正式名稱，後續只處理可確認為自然語句的文字，不批次翻譯識別碼。
- [x] 核心 Fork 本輪最新 `main` HEAD：`821adebc3ebd0609b5f1f71d55ba5482369b7ae6`。
- [x] 正式進度庫本輪 README 更新後仍以 `main` 為唯一分支；核心 Fork 仍有四個非 `main` 分支，尚未刪除。

### 伺服器訊息語系檔複查（2026-12-01）

- [x] 核心 Fork `conf/msg_conf/login_msg.conf`、`web_msg.conf`、`char_msg.conf`：逐行抽查訊息值，未發現英文自然語句殘留。
- [x] `char_msg.conf` 的職業、活動、拍賣、帳號資訊及成就訊息均已使用繁體中文；保留訊息編號與格式化參數（例如 `%s`、`%d`）。
- [x] 多語系 `map_msg_frn/grm/idn/mal/por/rus/spn/tha.conf` 與對應匯入檔屬於上游語系資源，保留原樣，不將其錯誤當成繁中主語系文件。

### 核心入口文件與授權文件核對（2026-12-01）

- [x] 核心 Fork 根目錄 `README.md`：專案名稱、開發原則、來源說明、建置規範、文件語言及 Commit 規範均已使用繁體中文。
- [x] 核心 Fork `LICENSE`：保留 GNU GPL v3 授權原文，不進行翻譯或改寫，以免破壞授權文件效力及原文完整性。

### SQL 與工具文件繁體中文化（2026-12-01）

- [x] 核心 Fork `sql-files/README.md`：完整翻譯 SQL 初次安裝、資料表匯入、更新、相容性檢視表、轉換工具及資料庫權限說明；保留 SQL 檔名、資料表名稱、設定鍵及官方連結。Commit：`fcd24261a791a2e9f6be860cb65793dc698531fd`。
- [x] 核心 Fork `src/tool/readme.md`：將葡萄牙文地圖快取說明翻譯為繁體中文，並將產品標題由 brHades Tool 統一為 HadePanda 工具。Commit：`78f7ed651681b8b71776bdecafa4433674612127`。
- [ ] `db/translated/` 內含多語系資料庫資源及葡萄牙文檔案清單，尚待確認是否為執行時依賴或歷史翻譯追蹤資料；未確認用途前保留原檔，不刪除、不改名。

- [x] 核心 Fork `3rdparty/README.txt`：翻譯第三方函式庫索引說明，保留 CMake、httplib、libconfig、MySQL、PCRE、zlib、JSON、yaml-cpp 名稱及原始來源網址。Commit：`006bae6aba27ea472c8b972a8ff0862f261828c2`。

- [x] 核心 Fork `tools/docker/README.md`：移除 Docker 建置、啟動及資料庫初始化步驟，改為繁體中文備註，明確說明 HadePanda 正式建置與驗證僅以 Visual Studio 為支援方式；Docker 檔案僅保留上游相容性用途。Commit：`9f3a1b9f6aa3c27f172d1bb6df07326529f0ec56`。

### 多語系翻譯資料用途確認（2026-12-01）

- [x] 已追查 `db/translated/database_*.lua` 的來源提交與程式引用：這些檔案供選用的 `TRANSLATION_API` 功能載入及儲存 NPC 對話翻譯，`src/map/map.cpp` 會依語系代碼讀取對應檔案。
- [x] `TRANSLATION_API` 在 `src/config/core.hpp` 目前為未啟用的選用編譯旗標；仍保留多語系資料，避免刪除後破壞此功能的可選用性。
- [x] `db/translated/arquivos_processados_pt.txt` 是巴西葡萄牙文翻譯作業的檔案追蹤清單，與該翻譯功能的歷史提交相關；不屬於一般操作文件。
- [ ] 多語系資料是否要改為僅支援繁體中文，屬於功能與資料遷移決策；本輪不擅自刪除語系資料或變更翻譯 API。

- [x] 核心 Fork `3rdparty/README.txt`：補充 CMake 僅為上游第三方工具及其指令碼的註記，明確排除為 HadePanda 正式建置方式。Commit：`3402e344560d503b7e3c4ca62b61ca5c3a3b76ef`。
- [x] 複查 `doc/map_server_generator.md`：已明確採用 Visual Studio 2019／2022／2026、x64、Debug／Release 建置說明，沒有其他建置系統步驟。

### 本輪最終讀回狀態（2026-12-01）

- [x] 核心 Fork `main` 最新 HEAD：`3402e344560d503b7e3c4ca62b61ca5c3a3b76ef`。
- [x] 正式進度庫 `HadePanda` 僅有 `main` 分支。
- [ ] 核心 Fork 仍有四個非 `main` 分支：`backup/pre-zh-history-rewrite-20261130`、`feature/npc-express-foundation-20261130`、`rewrite/historical-commits-zh`、`work/commit-message-zh-rewrite-20261130`；目前可用 GitHub 工具沒有刪除分支的操作，尚未刪除。
- [x] 讀回確認 `sql-files/README.md`、`src/tool/readme.md`、`tools/docker/README.md`、`3rdparty/README.txt` 已套用本輪繁體中文內容。
- [ ] 尚未執行編譯、伺服器啟動、YAML／SQL 解析或腳本執行測試。

### 角色與登入伺服器設定註解補譯（2026-12-01）

- [x] 核心 Fork `conf/char_athena.conf`：翻譯 PIN 碼系統、角色欄位移動、杜蘭族起始道具格式及客戶端版本需求等英文註解；保留設定鍵、預設值、客戶端版本字串及程式格式。Commit：`531f663c6f2d2b680c4c7ce4aa4ea42182d42ee3`。
- [x] 核心 Fork `conf/login_athena.conf`：翻譯密碼加密相容性及 MD5 雜湊檢查文件參照的英文註解；保留設定鍵與客戶端標籤。Commit：`a146639e68e00c9bd52b81b77a8d3a761e9d1037`。
- [x] 複查 `conf/import/` 與 `conf/import-tmpl/`：`atcommands.yml`、`groups.yml`、`inter_server.yml` 的正式檔與範本均為繁體中文且內容一致；空白匯入檔維持原狀。
- [ ] 尚需繼續逐檔檢查 `conf/` 其餘設定檔，並以實際設定解析及伺服器啟動驗證語法；本批僅完成文字註解翻譯，未執行編譯或啟動測試。

### 設定資料庫與地圖清單註解補譯（2026-12-01）

- [x] 核心 Fork `conf/groups.yml`：將檔頭中的英文授權說明改為繁體中文，保留 rAthena 著作權資訊、授權版本意義及官方授權網址；群組設定鍵與資料內容不變。Commit：`6be98779b43de6bafbd80fd11d04a5a0ac32adf4`。
- [x] 核心 Fork `conf/inter_server.yml`：將檔頭中的英文授權說明改為繁體中文，保留著作權資訊及授權網址。Commit：`d8be41f88b5b685480a3812efb1f5cd5ce18df77`。
- [x] 核心 Fork `conf/maps_athena.conf`：翻譯 kRO Sakray 地圖版本需求註解，保留客戶端版本識別字串及所有地圖 ID。Commit：`7b0e35d8d3223d7dc718e34ac7d01a0586bbd53c`。
- [x] 核心 Fork `conf/` 根目錄複查：`log_athena.conf`、`packet_athena.conf`、`script_athena.conf`、`web_athena.conf`、`valkyrie_sample.cfg` 未發現可確認的英文自然語句候選；`map_athena.conf`、`subnet_athena.conf` 的英文命中屬於伺服器名稱、網路術語或設定識別內容。
- [ ] `conf/maps_athena.conf` 其餘英文命中主要是地圖 ID、客戶端資源檔名、正式活動名稱及版本檔案名稱；仍需逐項判斷，不能直接批次翻譯。
- [ ] 本批未執行設定解析、編譯或伺服器啟動測試。

### 本批雲端讀回核對（2026-12-01）

- [x] 重新讀回 `conf/char_athena.conf`、`conf/login_athena.conf`、`conf/groups.yml`、`conf/inter_server.yml`、`conf/maps_athena.conf`，確認本批目標英文註解均已翻譯。
- [x] 確認設定鍵、設定值、客戶端版本字串、地圖 ID、資料表名稱及匯入路徑未因翻譯而變更。
- [x] 核心 Fork `forever5206526/brHades` 的 `main` 最新提交：`7b0e35d8d3223d7dc718e34ac7d01a0586bbd53c`。
- [x] 正式進度庫 `forever5206526/HadePanda` 的本批紀錄已寫入 `main/README.md`。
- [ ] 尚未執行 YAML／設定檔解析、Visual Studio 編譯或伺服器啟動測試。


### 頻道設定註解補譯（2026-12-01）

- [x] 核心 Fork `conf/channels.conf`：將公會同盟及地圖頻道的 `DO NOT CHANGE THIS VALUE` 註解翻譯為「請勿變更此值」，保留 `CHAN_TYPE_ALLY`、`CHAN_TYPE_MAP` 類型常數及設定值不變。Commit：a06549cc992d4119334ef8bd045d06d11bcf2d10。
- [x] 複查 `conf/import/atcommands.yml`、`conf/import/groups.yml`、`conf/import/inter_server.yml`：欄位說明已使用繁體中文；保留 YAML 欄位名稱及資料結構。
- [x] 複查 `conf/battle_athena.conf`、`conf/charhelp.txt`、`conf/grf-files.txt`：可見說明文字已使用繁體中文；保留管理指令、路徑格式及設定語法。
- [ ] 本批僅完成文字檢查與註解翻譯，尚未執行設定解析或伺服器啟動測試。


### 頻道設定補譯與匯入檔目錄核對（2026-12-01）

- [x] 核心 Fork `conf/channels.conf`：重新核對地圖頻道設定，將殘留的 `DO NOT CHANGE THIS VALUE` 註解翻譯為「請勿變更此值」，保留 `CHAN_TYPE_MAP` 常數及設定值不變。Commit：`ef2f924b9c68c73892f455d3b746dd50149ee464`。
- [x] 重新讀取 `conf/import/` 目錄：確認 `atcommands.yml`、`groups.yml`、`inter_server.yml` 的欄位說明已為繁體中文；其餘 `*_conf.txt` 匯入檔目前為空白，未加入無必要的文字。
- [x] 抽查 `conf/channels.conf`、`conf/charhelp.txt`、`conf/grf-files.txt`、`conf/packet_athena.conf`、`conf/script_athena.conf`、`conf/subnet_athena.conf`：可見自然語言說明已為繁體中文；保留 Socket、Epoll、DDoS、IP、GRF 等技術名稱及設定語法。
- [ ] `conf/valkyrie_sample.cfg` 是第三方 Valgrind／Valkyrie 工具設定範例，內容為工具選項與路徑，不作一般中文化；`conf/maps_athena.conf` 仍需逐項判斷剩餘地圖版本註記與專有名稱。
- [ ] 本批只完成文字核對及註解翻譯，尚未執行 YAML／設定檔解析、Visual Studio 編譯或伺服器啟動測試。


### 戰鬥設定剩餘文字補譯（2026-12-01）

- [x] 核心 Fork `conf/battle/client.conf`：將巨集偵測處罰類型的選項說明 `Ban`／`Jail` 翻譯為「封鎖」／「監禁」，保留數值 0／1、設定鍵及預設值不變。Commit：`5c138f6f04bdfb3d307b26968695fc57a75f9951`。
- [x] 掃描 `conf/battle/` 全部設定檔的註解候選：本輪可確認的英文命中多為技能／道具／怪物正式名稱、程式識別碼、客戶端版本字串、Renewal／Pre-Renewal 模式名稱及技術縮寫；不將其誤判為可翻譯自然語句。
- [ ] `conf/battle/` 尚待逐段語意複核，特別是包含英文專有名稱與混合語句的說明；本輪掃描不等於整個目錄已完成翻譯驗收。
- [ ] 尚未執行設定解析、Visual Studio 編譯或伺服器啟動測試。


### 角色伺服器預設顯示名稱中文化（2026-12-01）

- [x] 核心 Fork `forever5206526/brHades` 的 `conf/char_athena.conf`：將密語伺服器名稱預設值 `Server` 改為「伺服器」，將未知角色名稱 `Unknown` 改為「未知角色」。
- [x] 僅調整玩家可見的預設顯示文字；設定鍵、連線參數、資料庫名稱、伺服器協定及其他設定值均未變更。
- [x] Commit：`241d979e97ad5aea662efab218f8372d091003a4`（翻譯角色伺服器預設顯示名稱）。
- [x] 複查 `conf/battle_athena.conf`、`conf/channels.conf`、`conf/charhelp.txt`、`conf/grf-files.txt`、`conf/inter_athena.conf` 及 `conf/import/` 三份非空 YAML：目前可見說明均已使用繁體中文；上游署名、網址、授權名稱、程式識別碼及資料庫欄位保留原樣。
- [ ] 尚未執行設定解析器或伺服器啟動測試；此批僅完成文字內容修改與讀回核對。


### 設定檔授權註解與地圖資源說明補譯（2026-12-01）

- [x] 核心 Fork `conf/atcommands.yml`：將檔頭 GNU GPL 授權說明翻譯為繁體中文，保留 rAthena 來源、版權資訊及授權網址。Commit：`eea97776bcb13c44088661d7048b5cc0543848b4`。
- [x] 核心 Fork `conf/maps_athena.conf`：翻譯 Akaru's SuperGRF 版本需求、Episode 6.7／6.8 標題、Einbroch／Einbech 地區標題及機場／飛機資源複製說明；保留地圖 ID、資源檔名、版本號及產品名稱。Commit：`2e540d2d6d7f11d963b16ef1b808ec24f5355577`。
- [x] 重新掃描 `conf/` 根目錄設定檔：`log_athena.conf`、`login_athena.conf`、`map_athena.conf`、`packet_athena.conf`、`script_athena.conf`、`subnet_athena.conf`、`web_athena.conf` 的說明文字已為繁體中文；英文命中主要為函式名稱、設定鍵、網域、協定名稱、地圖識別碼及技術術語。
- [ ] `conf/maps_athena.conf` 尚有部分舊版客戶端資源日期與地圖正式名稱需要逐段核對；不翻譯地圖 ID、GRF 資源檔名或客戶端版本識別碼。
- [ ] 本批尚未執行設定解析、YAML 驗證或伺服器啟動測試。


### 登入設定修補名稱中文釋義補充（2026-12-01）

- [x] 核心 Fork `conf/login_athena.conf`：為客戶端差異修補名稱 `Remove 4/6 letter User Name limit` 補上「移除 4／6 字元使用者名稱長度限制」中文釋義，保留原始英文名稱以利搜尋及對照客戶端修補。
- [x] Commit：`59580a41500531b275a6f84b00e43b5fa5411b19`。
- [x] 重新讀取 `conf/maps_athena.conf`：已確認本輪處理的 Akaru's SuperGRF 版本註記、地區標題及資源說明已更新；其餘英文內容主要為地圖識別碼、客戶端資源檔名、版本日期及正式名稱。
- [ ] 尚未執行設定解析器或伺服器啟動測試。
