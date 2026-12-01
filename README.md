# photo-agent

繁體中文 | [English](README.en.md)

讓 AI agent 幫你修 RAW，但不讓它弄壞照片庫。photo-agent 把照片轉成可追蹤的
`analyze → plan → apply → render` 工作流程；所有自動調整只寫在驗證過身分的
Lightroom 虛擬複本上，來源檔與 Master 不動。

## TL;DR

`photo-agent` 是與後端無關的 AI 攝影工作流程代理。它負責工作流程以及安全、恢復
邊界；Lightroom 透過外部的 [`lightroom-mcp`](https://github.com/John-owo/lightroom-mcp)
當作其中一個 backend，用來套用調整、讀回與輸出 render，不是定義整個 agent 的核心。
目前版本 `0.3.0-alpha.0` 在可恢復的單張流程上，已加入：

- 有上限的 closed-loop 編修：套用 → render → 評估 → 小步微調。
- 整場索引、選片與光線 review、代表照片編排，以及受保護的 propagation。
- 幾何局部遮罩（放射狀、線性漸層）：寫入前先讀回既有遮罩再合併。
- 過夜批次 `batch`：由 Claude Code 或 Codex 在本機看圖判斷，早上看晨間報告。
- RAW 與相機 JPG 跨資料夾配對、只修留用或高星等照片、副本命名 v1／v2、尼康配方描述檔。

實機執行紀錄見[目前狀態](#目前狀態)。這仍是 alpha：第一次請先跑合成範例，或使用不重要的照片。

**第一次使用？先看[合成範例與常見問題（英文）](docs/first-run.md)**，不需要 Lightroom、API key 或自己的照片，就能觀察工作流程及中斷恢復。

## 目錄

- [功能總覽](#功能總覽)
- [架構與 repository 邊界](#架構與-repository-邊界)
- [名詞對照](#名詞對照)
- [目前狀態](#目前狀態)
- [快速開始](#快速開始)
- [平台與環境需求](#平台與環境需求)
- [安全保證](#安全保證)
- [CLI 旗標](#cli-旗標)
- [編修與整場指令](#編修與整場指令)
- [Codex 本機流程](#codex-本機流程預設)
- [局部遮罩與過夜批次](#局部遮罩與過夜批次)
- [恢復中斷的 session](#恢復中斷的-session)
- [XMP fallback](#xmp-fallback)
- [參考連結](#參考連結)

## 功能總覽

| 功能               | 作用                                                                                  |
| ------------------ | ------------------------------------------------------------------------------------- |
| 可恢復 session     | 保存 plan、operation、checkpoint、讀回結果、render 與 recovery 證據                   |
| Provider 選擇      | 預設建立本機交接給 Codex／Claude Code，也支援 mock，以及明確選用的 OpenAI、Claude API |
| Backend 選擇       | 可使用 deterministic mock，或先做 capability handshake 的 Lightroom MCP               |
| Closed-loop 編修   | 小步套用、render、評估，並以最大迭代次數限制流程                                      |
| 整場工作流程       | 建立 RAW／預覽配對索引、記錄選片與光線 review、安排代表照片                           |
| 局部遮罩           | 放射狀與線性漸層遮罩；保留使用者原有遮罩，後端做不到時降級為全域調整                  |
| 過夜批次           | `batch` 逐張建立 session，agent 看圖判斷，可中斷續跑，最後輸出晨間報告                |
| 整場前處理         | RAW／相機 JPG 跨資料夾配對、留用與星等篩選、副本命名、尼康配方描述檔                  |
| Workflow Copy 安全 | Master Develop 狀態保持不動，只操作一份驗證過的 Virtual Copy                          |
| 中斷恢復           | 讀回 backend 狀態；證據不足時停在 `REVIEW_REQUIRED`，不盲目重試                       |
| XMP fallback       | 對支援的全域設定建立新 sidecar，目的檔已存在就拒絕寫入                                |

## 架構與 repository 邊界

```text
RAW + 預覽圖
      │
      ▼
┌──────────────────────────────────────────────────────────┐
│ photo-agent                                              │
│ session 狀態 · 安全／恢復 · analyze → plan              │
│                          │                               │
│                     apply → render → 讀回／評估           │
└───────────────┬──────────────────────────┬───────────────┘
                │ provider                 │ backend
                ▼                          ▼
  Codex・Claude Code / mock /     mock / lightroom-mcp
     OpenAI / Claude API
                                             │
                                             ▼
                                  Lightroom catalog / Develop
```

### 與 `lightroom-mcp` 的關係

| Repository                                                            | 負責                                                                                                                | 不負責                                                     |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| [`John-owo/photo-agent`](https://github.com/John-owo/photo-agent)     | 工作流程狀態、安全／恢復政策、語意調色計畫、closed-loop 評估、選片、分群與整場拍攝編排。                            | Lightroom catalog 傳輸與 Lightroom Classic 外掛。          |
| [`John-owo/lightroom-mcp`](https://github.com/John-owo/lightroom-mcp) | 可獨立使用的 MCP server 與 Lightroom Classic Lua 外掛：catalog 讀寫、Develop settings、checkpoint、render／export。 | PhotoAgent 的迭代政策、選片判斷、場景分群或批次 job 狀態。 |

v0.1 工作把 PhotoAgent 從原本合併在 Lightroom fork 的流程程式抽成獨立
repository。依賴是單向的：PhotoAgent 可以把 Lightroom MCP 當成其中一個
backend；Lightroom MCP 可由任何 MCP client 獨立使用，不依賴 PhotoAgent。舊 fork
內的 `raw-photo-lightroom-preset` 是歷史工作流程指引；新的 workflow engine
功能在本 repository 開發。

## 名詞對照

| 名詞                 | 白話解釋                                                                       |
| -------------------- | ------------------------------------------------------------------------------ |
| closed-loop editing  | 每次調整後都讀回或 render，再依結果決定下一輪，不假設指令已成功                |
| Workflow Copy        | 自動流程實際編修的一份 Lightroom Virtual Copy；Master 保持不動                 |
| `REVIEW_REQUIRED`    | 證據不足或互相矛盾時停止自動化，交給人檢查                                     |
| capability handshake | 操作前核對 backend 版本、工具、信任邊界與 operation semantics                  |
| provider             | 負責看預覽並提出調色意圖的元件：Codex／Claude Code、mock、OpenAI 或 Claude API |
| backend              | 實際執行或模擬編修的元件：Lightroom MCP 或 mock                                |
| checkpoint           | Develop mutation 前保存的版本化恢復證據；它不是 Lightroom undo                 |

## 目前狀態

> **Alpha／僅供測試。** package version 為 `0.3.0-alpha.0`。自動化測試使用 mock
> backend 與記憶體內 fake MCP server；下表是目前有紀錄的實機 Lightroom 執行，
> 每一筆只代表該次的環境與照片，不代表所有流程或其他環境都已通過驗證。

| 日期           | 範圍                          | 結果                                                                                                                                                                                                                                                                                                                                                   |
| -------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 2026-08-30     | 單張（T09）                   | 實際編修、讀回與輸出、受控中斷恢復，使用者 `render PASS`。見 [T09 驗收紀錄](docs/acceptance/t09-clean-clone-and-live-evidence.md)。                                                                                                                                                                                                                    |
| 2026-11-27     | `batch --limit 3`（3 張 NEF） | 遮罩寫入與讀回、副本改名 v1／v2、尼康配方預設、agent 評估交接都跑通，3 張由評估流程判為 `ACCEPTED`；過程中找到並修正兩個問題，見 [WORKLOG](WORKLOG.md)。                                                                                                                                                                                               |
| 2026-11-28～29 | 旅行照片，114 張、9 個系列    | 由 Claude Code 依本專案的安全規則，直接透過 lightroom-mcp 操作（不是 `batch` 指令）。每張都先建立並驗證 Workflow Copy；最後一輪 85 張全量讀回 0 筆不符，所有 Master 與修改前快照一致。中途一次讀回不符被判為 `REVIEW_REQUIRED` 並停止重試，查出是臨時腳本把負數寫成字串，修正後重新套用。使用者於 2026-12-01 看過這 114 張的輸出，給了 `render PASS`。 |

仍待驗收：`batch` 指令在大量照片上的完整過夜執行、主觀選片品質、AI 評估與人工
判斷的一致性，以及非 Windows 環境。先跑合成範例，確認自己的環境後，再使用不重要的
照片測試。

## 快速開始

最短且安全的路徑使用 mock provider 與 backend，不會連線 OpenAI 或 Lightroom：

```powershell
git clone https://github.com/John-owo/photo-agent.git
Set-Location .\photo-agent
npm.cmd install
npm.cmd run build
node dist\src\cli.js edit-one `
  --raw 'C:\path\to\photo.NEF' `
  --preview 'C:\path\to\photo.JPG' `
  --backend mock `
  --provider mock
```

請使用你有權處理、而且已確認配對的 RAW 與 JPEG。這個指令只建立 session artifacts；若要讓 mock backend 走完 apply 路徑，再加上 `--apply`。repository 內建 fixture 指令放在 [`examples/README.md`](examples/README.md)。

## 平台與環境需求

| 項目                      | 要求                          | 備註                                                              |
| ------------------------- | ----------------------------- | ----------------------------------------------------------------- |
| Node.js                   | 24 以上                       | 與 `package.json`、CI 一致                                        |
| Package manager           | npm                           | Windows 範例使用 `npm.cmd`                                        |
| 作業系統                  | 已驗證的 alpha 環境是 Windows | CLI／mock 可能可在其他平台執行；其他平台的 Lightroom 整合未驗證   |
| Lightroom Classic         | 選用                          | 只有 `--backend lightroom` 需要；第一次請用非關鍵照片             |
| OpenAI／Anthropic API key | 選用                          | 只有明確選取 OpenAI 或 Claude API 路徑並允許 cloud preview 才需要 |

以下所有指令範例均以 Windows PowerShell 撰寫；`npm.cmd`、反斜線路徑、PowerShell 環境變數語法，以及以反引號換行都是刻意採用的寫法。Node.js CLI 本身沒有刻意限制為 Windows，但本 alpha 尚未驗證非 Windows 的 Lightroom 整合，因此目前以 Windows + PowerShell 為支援設定。若只在其他平台執行 CLI／Mock，可將 `npm.cmd` 改為 `npm`、改用該平台的環境變數語法與路徑分隔符，並將 `PHOTO_AGENT_LIGHTROOM_MCP_ENTRY` 設為對應平台的 executable；其他平台的 Lightroom 使用仍視為未驗證。

## 安全保證

- 絕不刪除、重新命名或覆寫任何來源照片、RAW、sidecar、預覽圖或匯出檔。
- RAW 檔案與 EXIF/GPS metadata 絕不上傳。除非明確提供 `--allow-cloud-preview`，否則不會傳送雲端預覽；即使允許，也只有本機清理過的預覽圖可傳送。
- 預設的 `--provider codex` 路徑只建立本機交接資料，不會呼叫視覺模型 API；OpenAI 與 Claude API provider 都必須明確選取才會啟用。
- 局部遮罩只寫在 Workflow Copy 上。寫入前先讀回並保留使用者自己的遮罩，寫入前後的遮罩集合都會存檔，可用 `restore-masks` 還原；讀不回或遇到筆刷、AI 遮罩時改為只做全域調整。
- Lightroom mutation 發生 timeout 後絕不盲目重試；會先讀回 backend 狀態，若無法確定是否已套用，就停在 `REVIEW_REQUIRED`。
- 中斷後使用 `recover` 只會讀回狀態並 reconcile session，不會自動重試 mutation。
  已知 Workflow Copy 身分時會鎖定記錄的 catalog ID／UUID；每次 recovery 另存一份
  report，保留原有 operation 與 Checkpoint 證據。
- 單張 apply 會先唯讀並驗證 Master；只有明確允許 apply 且計畫含可執行調整時，
  才建立一份帶 session 標記的 Workflow Copy。checkpoint、Develop mutation、讀回與
  render 只會指向已驗證的 Copy。dry-run／no-op 不會建立 Copy；輸入已是 Virtual
  Copy 或身分不確定時會停在 `REVIEW_REQUIRED`。
- 在 apply／recover／propagation 路徑進行任何 backend 讀取、checkpoint、mutation
  或 render 前，PhotoAgent 會先執行有版本的 MCP capability handshake。它從連線的
  server 真實取得版本、工具、信任邊界與 operation-semantics metadata；major 不相容、
  identity／trust 不符、manifest 格式錯誤或該路徑缺少必要 operation 時會 fail closed。
  自動化測試使用 Mock 與記憶體內 fake MCP server；真實 Lightroom 的 handshake 驗收仍未驗證。
- XMP fallback 只會建立新的 sidecar，並拒絕覆寫既有 sidecar 或來源檔案。
- `lightroom-mcp-john` 是外部 backend checkout；照片工作流程不會修改該 checkout。實際執行 Lightroom 時仍應使用非關鍵測試照片。

## 安裝與驗證

需要 Node.js 24 以上：

```powershell
npm.cmd ci
npm.cmd run check
npm.cmd run lint
npm.cmd test
npm.cmd run build
npm.cmd run example
```

`npm.cmd run example` 是 clean clone 的 smoke 測試：它會在本工作區
`_agent_workspace` 底下的 per-run scratch 目錄建立合成 RAW／預覽圖，使用 mock
provider/backend 執行文件中記載的單張流程，恢復一個模擬中斷的 session，確認結果為
`ACCEPTED`、render 與 recovery report 都存在，驗證兩個來源 fixture 仍逐 byte 相同，
最後保留該次執行目錄供檢查。Hosted CI 會透過 `PHOTO_AGENT_EXAMPLE_ROOT` 提供 ephemeral
runner 目錄作為 CI 專用等價路徑。

## 環境變數

前四個變數也列在 `.env.example`：

| 變數                              | 用途                                                                                       | 預設值                                             |
| --------------------------------- | ------------------------------------------------------------------------------------------ | -------------------------------------------------- |
| `OPENAI_API_KEY`                  | 明確選用 OpenAI provider、evaluator 或 shoot analyzer，且允許雲端預覽時使用的 credential。 | 未設定（空值）                                     |
| `PHOTO_AGENT_OPENAI_MODEL`        | OpenAI 分析與評估路徑使用的模型名稱。                                                      | `gpt-5.6-terra`                                    |
| `PHOTO_AGENT_LIGHTROOM_MCP_ENTRY` | 本機 `lightroom-mcp-john` MCP server 的 executable entry。                                 | `D:\photo\lightroom-mcp-john\server\dist\index.js` |
| `PHOTO_AGENT_SESSION_ROOT`        | 產生 session 狀態與 render 的根目錄。                                                      | `.photo-agent\sessions`                            |
| `PHOTO_AGENT_BATCH_ROOT`          | `batch` 的根目錄（worklist、晨間報告、每張照片的 session）。                               | `.photo-agent\batches`                             |
| `PHOTO_AGENT_CLAUDE_MODEL`        | 選用的 Claude API provider／evaluator 使用的模型（認證走 Anthropic SDK 預設來源）。        | `claude-opus-5-5`                                  |

## CLI 旗標

| Flag                                     | 作用                                         | 備註                                            |
| ---------------------------------------- | -------------------------------------------- | ----------------------------------------------- |
| `--backend mock\|lightroom`              | 選擇實際執行編修的目標                       | 預設為 `mock`                                   |
| `--provider codex\|mock\|openai\|claude` | 選擇提出調色意圖的元件                       | 預設為本機 `codex`；OpenAI、Claude 必須明確選用 |
| `--evaluator none\|mock\|openai\|claude` | 選擇 closed-loop evaluator                   | 雲端 evaluator 也需要 `--allow-cloud-preview`   |
| `--allow-cloud-preview`                  | 允許選定的雲端路徑接收已清理的 session JPEG  | 不傳 RAW 或 EXIF/GPS metadata                   |
| `--apply`                                | 允許 backend 執行通過驗證的 plan             | 不加時只做規劃／dry run                         |
| `--max-iterations 1-10`                  | 限制 closed-loop 最大迭代次數                | 用於 edit／resume 流程                          |
| `--analysis-file <JSON>`                 | 提供通過 schema 驗證的選片與光線決策         | 不能和 `--analyzer openai` 同時使用             |
| `--analyzer openai`                      | 使用選擇性的雲端 shoot analyzer              | 需要 `--allow-cloud-preview`                    |
| `--evaluator handoff`                    | 每次渲染後暫停，等 agent 寫評估 JSON         | 用 `continue` 或 `batch --resume` 接續          |
| `--mode interactive\|unattended`         | 遮罩策略：擱置主觀遮罩，或照樣套用（有上限） | `batch` 預設 `unattended`                       |
| `--approve-masks <ids\|all>`             | 核准擱置中的主觀遮罩                         | 只用於互動模式                                  |
| `--allow-mask-replace`                   | 無法讀回既有遮罩時仍允許寫入                 | 只寫 Workflow Copy；`unattended` 隱含           |
| `--only-picked`／`--min-rating 0-5`      | `batch` 只修標為留用或達到星等的照片         | 標為排除的照片一律跳過                          |
| `--limit <N>`                            | `batch` 只處理前 N 張                        | 第一次實測建議先用小數量                        |
| `--no-recipe`／`--no-version-names`      | 關閉尼康配方預設或副本 v1／v2 命名           | 預設都開啟                                      |

## 編修與整場指令

使用 fixtures 或非關鍵測試配對執行 deterministic closed loop：

```powershell
node dist\src\cli.js edit-one --raw <RAW> --preview <JPEG> --backend mock --provider mock --apply --evaluator mock --max-iterations 3
```

使用 `--evaluator openai --allow-cloud-preview` 可將 mock evaluator 換成需明確
選用、回傳結構化結果的視覺 evaluator；在 `resume` 選用 OpenAI evaluator 時也
必須提供相同同意旗標。只有新建立、已清理的 session JPEG 可傳送；預設與 mock
路徑都不會呼叫 OpenAI。

建立保守、唯讀的整場報告，並從同一組 durable jobs 繼續：

```powershell
node dist\src\cli.js shoot --root <SHOOT_DIR> --session-root .photo-agent\shoots --analysis-file <REVIEW_JSON>
node dist\src\cli.js shoot --resume <SESSION_DIR> --analysis-file <REVIEW_JSON>
node dist\src\cli.js shoot --root <SHOOT_DIR> --session-root .photo-agent\shoots --analyzer openai --allow-cloud-preview
```

選填的 review file 保存通過 schema 驗證、由使用者或 Codex 提供的選片與光線
判斷，且不能與 `--analyzer openai` 同時使用。兩者都未明確選用時，所有照片
都保持 `review`。OpenAI analyzer 每個有預覽的 asset 只送出一次結構化請求，
而且只使用清理過的 session 副本。shoot 指令不會寫入星等、色標、調色或來源
檔。詳見 [v0.2 實作紀錄](docs/implementation/v0.2.md)與
[v0.3 實作紀錄](docs/implementation/v0.3.md)。

T09 clean-clone 與 live evidence 的驗收邊界，請見 [T09 evidence pack](docs/acceptance/t09-clean-clone-and-live-evidence.md)。

## Codex 本機流程（預設）

預設 provider 不會呼叫視覺模型 API，也不會啟動另一個 Codex 程序。它會在本機建立交接資料，讓目前的 Codex 工作階段讀取已清理的預覽圖，依照 `raw-photo-lightroom-preset` skill 檢查 RAW/Lightroom 流程，並寫出通過 schema 驗證的意圖檔案。

使用明確配對的 RAW/JPEG 啟動交接：

```powershell
node dist/src/cli.js edit-one `
  --raw 'C:\path\photo.NEF' `
  --preview 'C:\path\photo.JPG' `
  --backend mock `
  --provider codex
```

讀取產生的 `codex-analysis-request.md`，在目前的 Codex 工作階段檢查其中指定的本機圖片，然後在同一個 session 目錄寫入 `codex-intent.json`。接著執行驗證過的計畫：

```powershell
node dist/src/cli.js resume `
  --session 'C:\path\to\.photo-agent\sessions\<session-id>' `
  --intent-file 'C:\path\to\.photo-agent\sessions\<session-id>\codex-intent.json' `
  --backend mock `
  --apply
```

只有在確認本機 MCP 連線、且使用非關鍵測試照片時，才使用 `--backend lightroom`。交接流程不會上傳 RAW 或 EXIF/GPS 資料。

## 局部遮罩與過夜批次

photo-agent 每張照片最多可以加三個放射狀或線性漸層的局部遮罩。模型只描述意圖，
由確定性 translator 寫成 Lightroom 的 `MaskGroupBasedCorrections`：寫入前先和
Workflow Copy 上既有的遮罩合併、限制強度；後端畫不了或讀不回遮罩時，降級為全域
調整並記錄原因。`restore-masks` 可以把遮罩還原。

`batch --root <DIR>` 可以過夜修整個資料夾。預設由 Claude Code 或 Codex 擔任視覺
判斷：讀 `worklist.md`、看每張預覽或渲染、寫出要求的 JSON，再執行
`batch --resume`，直到沒有待辦；`report.md` 就是晨間報告。

`batch` 也會處理整場前置工作：RAW 與相機 JPG 不在同一個資料夾也能配對，Lightroom
匯出的 JPG 不會被當成修圖前參考；可以只修留用或高星等的照片；副本建立後改名成
v1、v2；尼康 NEF 會先套用相符的配方描述檔，讓起點接近相機 JPG。

遮罩與副本改名需要安裝 lightroom-mcp main 版本的外掛（遮罩寫入、讀回與
`rename_virtual_copy` 已在 2026-11-26～27 合併，見
[lightroom-mcp#15](https://github.com/John-owo/lightroom-mcp/pull/15)、
[#16](https://github.com/John-owo/lightroom-mcp/pull/16)、
[#17](https://github.com/John-owo/lightroom-mcp/pull/17)）；舊版後端會自動降級為
全域調整並保留原本的副本名稱。完整說明見
[docs/masks-and-overnight.zh-TW.md](docs/masks-and-overnight.zh-TW.md)。

## Mock 流程

Mock 路徑供測試使用，不會連線 OpenAI 或 Lightroom。請只處理你有權使用、且明確配對的 RAW/JPEG：

```powershell
node dist/src/cli.js edit-one --raw 'C:\path\photo.NEF' --preview 'C:\path\photo.JPG' --backend mock --provider mock
```

## 選擇性 API provider/backend

OpenAI provider 只有在明確指定 `--provider openai` 時才會啟用。請使用已匯入 Lightroom 的非關鍵照片。預覽圖會先在本機清理，RAW 永遠不會上傳；若要傳送雲端預覽與執行變更，必須明確加上對應旗標：

```powershell
$env:OPENAI_API_KEY = '...'
node dist/src/cli.js edit-one `
  --raw 'C:\path\photo.NEF' `
  --preview 'C:\path\photo.JPG' `
  --backend lightroom `
  --provider openai `
  --allow-cloud-preview `
  --apply
```

若 MCP entry 不在預設位置，請設定 `PHOTO_AGENT_LIGHTROOM_MCP_ENTRY`。所有產生的狀態與 render 都會寫在 session 根目錄；程式不會寫入交付資料夾或來源照片。

## 恢復中斷的 session

如果程式在 backend 操作期間中斷，請先 reconcile session，再重新執行任何操作。
`recover` 只會讀回目前 backend 狀態並將 session 移到 `REVIEW_REQUIRED`，不會自動重試 mutation：

```powershell
node dist/src/cli.js recover `
  --session 'C:\path\to\.photo-agent\sessions\<session-id>' `
  --backend lightroom
```

若 Copy 可能已建立、但回應中斷前尚未持久化 Copy 身分，recovery 會保留相同的
operation intent，先讀回記錄的 Master，再以相同 operation ID 呼叫明確標示為唯讀的
`reconcile_workflow_copy` 查詢，並驗證只得到同一份 persistent Copy。若 backend 沒有
這項唯讀能力，或讀回證據不足，就停在 `REVIEW_REQUIRED`，不會再呼叫
`create_virtual_copy`。若已有記錄，則只讀該 catalog ID，核對 Copy UUID 與 Master 關係。Develop mutation 與 Checkpoint
不會重送。每次執行會在 `recovery/` 新增獨立 JSON report，不覆寫原本的 Copy、
operation、Checkpoint、read-back 或錯誤證據。report 會解析每輪 operation intent、
Checkpoint 與已保存的 read-back，再把最後完成狀態和實際 Copy 比對；缺少證據標為
`insufficient`，互相衝突則標為 `contradictory`。

## XMP fallback

對支援的全域調色參數，可以用已驗證的 intent 與目前設定快照輸出新的 XMP sidecar。
既有檔案不會被覆寫：

```powershell
node dist/src/cli.js export-xmp `
  --raw 'C:\path\photo.NEF' `
  --intent-file examples\sample-intent.json `
  --current-settings examples\current-settings.json `
  --output .photo-agent\exports\photo.xmp
```

## 參考連結

- [AGENTS.md](AGENTS.md) — repository 安全與開發規範。
- [ROADMAP.md](ROADMAP.md) — 專案目標與里程碑。
- [v0.1 實作紀錄](docs/implementation/v0.1.md)。
- [v0.1–v0.3 後續方向](docs/implementation/v0.1-v0.3-direction.zh-TW.md)。
- [Codex 交接契約](docs/codex-provider.zh-TW.md)。
- [局部遮罩與過夜批次](docs/masks-and-overnight.zh-TW.md)。
- [合成範例與常見問題（英文）](docs/first-run.md)。
- [CHANGELOG.md](CHANGELOG.md) — 版本變更。
- [Examples](examples/README.md) — 可重現的 fixture 指令。
- [MIT License](LICENSE)。
- [NOTICE.md](NOTICE.md) — `lightroom-mcp-john` 第三方 provenance 說明。
- 英文版：[README.en.md](README.en.md)。
