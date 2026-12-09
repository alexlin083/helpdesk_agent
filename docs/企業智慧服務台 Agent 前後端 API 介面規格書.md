---
title: 企業智慧服務台 Agent 前後端 API 介面規格書
tags: [中原資管碩, 人工智慧與流程自動化實務研討]

---

# 企業智慧服務台 Agent 前後端 API 介面規格書

本規格書為成員 A（後端與架構主導）與成員 B（前端與 UI/UX 設計）之間的標準介面合約（API Contract），規範同站點靜態前端與 Node.js Express 後端的通訊協定、JSON 資料綱要、分流邏輯與錯誤處理；現行部署方式為單台 Lightsail 主機上的 Docker Compose 與 Caddy，操作步驟見 [Docker 與 Lightsail 部署操作手冊](Docker與Lightsail部署操作手冊.md)

---

## 文件適用範圍與實作狀態

前端各頁與後端功能的總覽見[專案 README](../README.md)；提出需求單頁的「自動生成」對話由 AI 判斷需求類型與處理部門（主要供應商預設 Gemini，這一回合不論因為什麼失敗，都改用有設定金鑰的另一家，預設的備援為 Claude Sonnet 5.5，見第 1 節「AI 供應商」），依需要呼叫工具查詢公司資料，並在對話視窗右側（窄畫面為下方）登記需求內容；提出需求單頁只以「自動生成」套用的結果送單，後端的 AI 判斷部門與只指定處理人的送單方式仍保留給 API 用戶端（第 3.3 節）；需求類型由設定檔驅動，設定檔格式與現有類型見[需求類型與 AI 資料來源規範](需求類型與AI資料來源規範.md)，API 合約見第 3.15 節；請假的假別時數存在 SQLite，人資可查詢與調整（第 3.17 節）；舊對話 API 已移除，紀錄見下表

| 項目 | 狀態 |
| --- | --- |
| 登入、使用者代號（含所屬部門）、配額與錯誤格式 | 已實作 |
| 部門設定檔、帳號（SQLite `accounts` 資料表）、`GET /api/departments`、`POST /api/tickets` | 已實作（第 3 節） |
| 需求單 SQLite 儲存（`DATABASE_FILE`）、啟動時一次性匯入舊版 `tickets.json`、備份／還原／回滾匯出維護腳本 | 已實作（第 3.4、3.13 節）；需求單 API 請求與回應結構不變 |
| AWS 資料庫 SDK、表格參數及資料庫權限需求 | 已移除；程式不建立任何雲端資源，也不需要 AWS Access Key（AWS 資源與公開 HTTPS 依部署操作手冊自行建立並驗收） |
| 管理監測回應新增 `ticketStore` 需求單資料庫摘要（各狀態筆數、結構版本、檔案大小），管理頁新增「待簽核需求單」卡片與「需求單資料庫」區塊 | 已實作（第 3.14 節）；合約新增欄位，前端要求必須存在，因此這次 backend 與 web image 都要更新 |
| `GET /api/tickets/mine`、`GET /api/tickets/department`、`POST /api/tickets/{id}/decision` | 已實作（第 3.5～3.7 節） |
| 轉單、取消、已完成查詢（`POST /api/tickets/{id}/transfer`、`POST /api/tickets/{id}/cancel`、`GET /api/tickets/completed`） | 已實作（第 3.9～3.11 節） |
| 非 HttpError 用戶端錯誤保留 4xx 狀態（415 `UNSUPPORTED_MEDIA_TYPE`、413 `PAYLOAD_TOO_LARGE`、其他 4xx 保留原狀態碼並使用 `INVALID_PAYLOAD`），`comment` 與已完成查詢參數的嚴格型別驗證 | 已實作（第 1、3.7～3.11、4 節） |
| 管理重置與監測（`POST /api/admin/reset`、`GET /api/admin/metrics`）、管理路由先 IP 限流再解析 JSON、`TRUST_PROXY` 啟動驗證（拒絕 true／false 與無法解析的值） | 已實作（第 2.2、3.12～3.14 節）；2026-11-14 監測回應新增 `draft` 與 `users[].draft`（自動生成用量，本機已實作，尚待部署驗收），其餘結構不變；關機流程見 [backend/README.md](../backend/README.md) |
| 專案目錄調整：後端程式移至 `backend/src/`（入口 `node src/index.js`），前端頁面與各頁專屬樣式移至 `frontend/pages/{propose,tickets,admin}/`、共用樣式移至 `frontend/styles/`，文件移至 `docs/`；舊路徑（根目錄的 `propose.html`、`tickets/tickets.html`、`admin/admin.html`）已移除，書籤需更新，從登入頁進入時會依角色自動跳轉到正確位置 | 已實作；API 路徑、請求與回應結構不變，公開頁面網址改變（見第 1 節） |
| 一般帳號擴充為 16 組（新增 kevin.ho、lisa.kao、mike.su、nina.lo、oscar.wei、paula.hsu，讓每個部門都有兩個一般帳號），假資料員工與額度 | 已實作（第 2.1、3.6 節）；名冊已改為程式內示範名冊，見下一列 |
| SQLite 結構版本 3：人員資料（帳號、所屬部門、角色、啟用狀態、員工資料與假別額度）只存 SQLite，刪除 `data/accounts.json`、`data/employees.json`（修改 `data/` 底下的檔案不會改變帳號或員工，人員調整一律用 `scripts/personnel.js`，用法見 [backend/README.md](../backend/README.md)）；全新資料庫寫入一次程式內示範名冊（`src/services/personnel/demoPersonnel.js`，假資料），之後永不重寫；v1／v2 資料庫就地升級 | 已實作（第 3.4、3.6 節）；API 請求與回應結構不變；只支援版本 1、2 的 image 無法開啟 v3 資料庫 |
| SQLite 結構版本 2：`employees`、`leave_entitlements`、`leave_adjustments`；v1 資料庫第一次啟動時就地升級（每一步在一筆交易內完成，失敗整步回滾，既有需求單不變；當時以員工設定檔寫入，已由結構版本 3 取代） | 已實作（第 3.4 節）；舊版 image 無法開啟 v2 資料庫 |
| 設定驅動的需求類型：`data/requestTypes/_catalog.json`（類型目錄、AI 共通指示、AI 工具與存取規則）與每種類型一個定義檔；現有類型、檔名與版本，以及啟動驗證與通用引擎的說明見[需求類型與 AI 資料來源規範](需求類型與AI資料來源規範.md) | 已實作（第 3.15 節）；取代原本的 `data/requestForms.json`、`data/leavePolicy.json` 與 `formDrafter.js`、`formEvaluation.js`、`requestFormService.js`、`leavePolicy.js`（皆已刪除） |
| 「自動生成」對話 `POST /api/tickets/draft`：第一回合由 AI 依類型摘要與部門名錄分類；之後各回合讀取目前類型的完整定義，並以供應商原生的工具呼叫（Gemini function calling、Claude tool use）呼叫類型允許的工具（伺服器依目錄存取規則執行，每回合最多 3 次）查詢公司資料（RAG），再以一次結構化輸出整理欄位；伺服器驗證欄位、執行計算與檢查並渲染內容；無 AI 時關鍵字備援與手動填寫；無備援整回合 60 秒期限（有備援時分段計算，見第 1 節「AI 供應商」）；獨立的 HTTP 與每日 AI 額度；無狀態，不保存需求單；分類與整理兩個階段都由主要供應商（預設 Gemini）執行，失敗時改由備援（預設 Claude）執行 | 已實作（第 2.2、3.16 節）；實測紀錄見 [Docker 與 Lightsail 部署操作手冊](Docker與Lightsail部署操作手冊.md) 的驗收紀錄 |
| 舊的對話 API（`POST /api/agent/chat`、`GET /api/agent/usage`）、知識庫向量檢索與來源卡片擴充契約，以及舊的獨立對話頁 | 已移除，相關的空檔也已刪除；「自動生成」是新的 `POST /api/tickets/draft`（第 3.16 節），在提出需求單頁內以視窗呈現，不是恢復舊的對話 API |
| 自動生成回應改為通用形狀：`type`（取代 `form`）、`field_options`（取代 `agent_options`）、`computed`、`summaries`（取代 `leave`）、`tools_used`；請求的 `state.type_id`（舊名 `form_id` 仍接受） | 已實作（第 3.16 節）；前端已同步 |
| `POST /api/tickets` 的選填 `form`（`{ id, version, fields }`，依類型定義的 `workflow.route` 送達：`FORM` 為類型固定部門，`DEPARTMENT` 為同時帶的 `department_id`）與只帶 `department_id`（對話確認部門，route `DEPARTMENT`、`judgement.source: 'draft'`），不帶時行為不變 | 已實作（第 3.3 節） |
| 定義檔驅動的規則：送出與核准時在同一筆交易內執行定義的 `checks`（請假為剩餘時數與期間重疊）；依 `workflow.approver.not_requester` 禁止提單人簽核或退回自己的單（目前所有類型都禁止）；依 `workflow.transfer` 決定能否轉單（請假不能轉出，409 `FORM_TICKET_LOCKED`「請假單不能轉出人資部」；設備申請可以轉單） | 已實作（第 3.3、3.7、3.9 節） |
| `GET /api/me/leave-balance`、人資專用 `GET /api/leave/balances`，改由通用額度帳（ledger）計算 | 已實作（第 3.17 節）；原本的人資調整 `POST /api/leave/adjustments` 已在 2026-11-04 移除（見下方「額度不再隨需求單自動變動」一列） |
| 提出需求單頁「自動生成」按鈕與 ChatBox 視窗（依 `type.fields` 的欄位型別產生面板，沒有任何請假專屬畫面）、套用後的送達標籤、結果視窗與狀態追蹤卡片的通用表單欄位 | 已實作（第 3.8、3.18 節） |
| 提出需求單頁只透過「自動生成」送單：移除頁面層級的指定處理人可搜尋選單（`src/components/handlerPicker.js` 與其測試已刪除）；當時處理人改在視窗內的 `#draft-handler` 指定，2026-11-02 起視窗內的指定處理人也已移除（見下方「視窗精簡」一列），提出需求單頁不能指定處理人，`handler_id` 一律不送；需求內容套用前唯讀、套用後可做最後編輯；帶 `form` 時需求內容必須保留固定格式文字（前端阻擋送出，後端 400）；未套用就送出時阻擋；套用後編輯不再解除套用，「移除」按鈕已移除；「重新提出」帶入的內容唯讀，套用時選擇取代或附加在後；送單方式改為三步驟 | 已實作（第 3.2、3.3、3.8、3.18 節）；API 請求與回應結構不變；頁面不再送出 AI 判斷部門（不帶 `form`、`department_id`、`handler_id`）或只指定處理人（`HANDLER`）的需求單，這兩條後端路徑仍存在，API 用戶端照常可用 |
| 「自動生成」視窗寬於 960px 時左右排列（左側對話、右側需求內容，各自捲動，寬度 `min(96vw, 1280px)`；2026-11-02 再放大為 `min(94vw, 1760px)`、高度 `min(92dvh, 1200px)`），960px 以下改為上下排列；前後端提示文字由「下方欄位」改為「右側欄位」；「各部門業務範圍」視窗加寬為 `min(94vw, 1080px)`，寬畫面兩欄卡片、960px 以下一欄（結果視窗文案與部門卡片由 `src/components/propose/dialogs.js` 繪製） | 已實作（第 3.16、3.18 節） |
| 本機未設定 `AUTH_SECRET` 時，登入簽章金鑰第一次使用時隨機產生並保存在 SQLite `meta` 表（`local_auth_secret`），後端重新啟動（含 `npm run dev` 的 node --watch）後登入仍有效；啟動警告事件由 `server.auth.ephemeral` 改名為 `server.auth.local_secret`；production 仍必須設定 `AUTH_SECRET` | 已實作（第 2.1 節）；API 不變 |
| 提單人不能簽核或退回自己的單（所有需求單）：`workflow.approver.not_requester` 省略時一律為 true（原本只有 `FORM` 預設 true）；一般需求 `general.json` 明確設定 `not_requester: true`（「不能簽核自己提出的需求單」）與 `transfer: true`；以 `form` 送出的 `DEPARTMENT` 單（類型定義的送達部門為 null，由對話確認）不保存 `form`，另保存 `request_type: { id, version }`，簽核與轉單規則依該類型定義判斷，回應與只帶 `department_id` 的單形狀相同，兩者都不呼叫 AI、不扣額度；定義的 `workflow.judgement` 為選填，目前只接受 `{ source: 'draft' }`，表示送達部門由自動生成對話確認；沒有需求類型的舊流程單（只帶 `department_id`、指定處理人、AI 判斷）也不能由本人簽核；沒有定義時的預設訊息由「不能簽核自己提出的表單需求單」改為「不能簽核自己提出的需求單」；狀態追蹤卡片對自己提出的這些單不顯示簽核、退回與轉單，需由同部門其他人簽核，仍可取消；`GET /api/forms` 的 `workflow` 也帶 `not_requester` 與 `transfer`，前端以 `formFormatters.js` 的 `describeFormPolicy` 依此決定卡片能否轉單與本人能否簽核，實際授權一律由後端判斷 | 已實作（第 3.3、3.6、3.7、3.9、3.15、3.18 節）；需求單記錄新增 `request_type`，其他請求與回應結構不變；2026-11-02 依使用者決定調整 |
| 新增四種需求類型（只加 JSON 定義檔與目錄項目，沒有改引擎）：打卡補登 `attendance`（人力資源部）、VPN 申請 `vpn`（資訊管理一部）、報修 `repair`（總務與硬體組）、採購申請 `purchase`（採購部）；目錄的類型摘要與 `equipment.json`、`general.json` 的 AI 說明加上類型之間的分界（一般需求的範例「會議室投影機故障」改為「Outlook 收不到信」）；目錄順序（也是關鍵字備援的比對順序）為 leave、attendance、vpn、repair、equipment、purchase、general；各類型目前的內容見[需求類型與 AI 資料來源規範](需求類型與AI資料來源規範.md) | 已實作（第 3.15 節）；`GET /api/forms` 多出四個類型，回應結構不變；2026-11-02 |
| Claude 作為 Gemini 的備援：`AI_PROVIDER`（主要供應商，`gemini` 預設、`anthropic`）、`ANTHROPIC_API_KEY`、`ANTHROPIC_MODEL`（預設 `claude-sonnet-5-5`）；新增 Claude 版自動生成助手與 AI 判斷部門（`claudeAssistant.js`、`ticketJudgeClaude.js`）；`aiProviders.js` 先用主要供應商，當時只在回 429 額度或流量已滿且另一家有金鑰時改用另一家（60 秒冷卻；之後擴大為任何失敗都切換，見下兩列與第 1 節）；production 只要求主要供應商的金鑰；分類評測與服務相同，另可用 `--provider` 只測一家 | 已實作（第 1、2.2、3.3、3.16 節）；API 請求與回應結構不變；驗證與實測紀錄見 [Docker 與 Lightsail 部署操作手冊](Docker與Lightsail部署操作手冊.md)；2026-11-02 |
| 「自動生成」視窗精簡：不顯示判斷結果、需求內容預覽與指定處理人；處理部門只在類型沒有固定部門（一般需求）時顯示；需求類型定義同步移除指定處理人相關的設定與工具（內容見[需求類型與 AI 資料來源規範](需求類型與AI資料來源規範.md)）；帶 `form` 送出時有 `handler_id` 回 400「「{類型名稱}」不提供指定處理人」：類型沒有 `handler` 設定就不接受 `handler_id`，目前所有類型都沒有這項設定（有設定時 `handler_id` 必須是送達部門的成員，`handler.not_self` 為 true 時不能是提單人本人）；只帶 `handler_id`（route `HANDLER`）的 API 用戶端送單不變 | 已實作（第 3.3、3.15、3.16、3.18 節）；`handler`、`handler_options` 欄位仍在回應中（一律為 null 與空陣列）；2026-11-02 |
| 備援切換納入服務過載：主要供應商回 503、529 時也改用備援；當時時限改為自動生成 8 秒、AI 判斷部門 4 秒（原本一律 3 秒；已由下一列的 10＋15 秒、6＋12 秒取代）；Gemini 輸出上限調高（分類 4096、工具 2048、整理 4096、判斷部門 2048） | 已實作（第 1、3.3、3.16 節）；API 不變；2026-11-02 |
| 備援改為「主要供應商任何 AI 失敗都切換」（限流、過載、上游錯誤、格式異常、逾時），有備援時兩段期限為自動生成 10＋15 秒、AI 判斷部門 6＋12 秒；`ai.fallback.used` 另記 `reason` | 已實作（第 1 節）；API 不變；實測紀錄見 [Docker 與 Lightsail 部署操作手冊](Docker與Lightsail部署操作手冊.md)；2026-11-02 |
| AI 輸出的共用標點規範：不使用句號「。」，句子之間改用「；」串接，句尾不加句號（問號、驚嘆號照常使用）；目錄 `assistant.instructions` 與 AI 判斷部門的系統指示都加上這條規範，伺服器另以 `src/utils/punctuation.js` 的 `removeFullStops` 整理自動生成的 `reply`、`intent`、欄位值（`updates`）與判斷部門的 `basis`，Gemini 與 Claude 的輸出都經過這道整理；所有需求類型與兩家供應商都適用，不必在各類型的定義檔另外寫 | 已實作（第 3.3、3.16 節）；API 結構不變，只改變 AI 產生的文字；當時不在範圍內的文字（定義檔的招呼語 `ai.greeting`、`fallback_greeting`，後端產生的檢核清單 `prompt` 與 `ai_error.message`）2026-11-04 起已納入（見下一列）；2026-11-03 |
| 共用標點規範擴大到「自動生成」回應的 `reply`、`prompt` 與 `ai_error.message`：三者在回應出口（`src/services/requestTypes/draftEngine.js`）一律經過 `removeFullStops`，不論文字來自 AI 回覆、定義檔的招呼語（`ai.greeting`、`fallback_greeting`）或後端產生的文字；原始文字也同步改掉：檢核清單 `prompt` 各段改以「；」串接、句尾不加句號，`ai_error.message`、之後各回合的預設回覆、處理人提醒與各定義檔的招呼語去掉「。」 | 已實作（第 3.16 節）；API 結構不變，只改變顯示文字；`invalid` 訊息、`summaries`、`computed` 文字不另外整理，來源文字沒有「。」；管理頁的文字（監測說明與狀態、重置確認）仍保留「。」，不在範圍內；2026-11-04 |
| 後端程式依職責分資料夾：`src/services/` 新增 `storage/`（`dataStore.js`、`database.js`、`limitStore.js`）、`personnel/`（帳號、員工、人員資料與示範名冊）、`ai/`（`providers.js`、`claudeShared.js`、AI 判斷部門）、`admin/`（管理重置與監測），`requestTypes/` 與其他服務檔不動；改名：`dataStore.js`（原 `ticketStore.js`）、`database.js`（原 `ticketDatabase.js`）、`providers.js`（原 `aiProviders.js`）、`taskTracker.js`（原 `chatTasks.js`）、`requestTypeController.js`／`requestTypeRoutes.js`（原 `formController.js`／`formRoutes.js`），部門名單的處理函式 `listDepartments` 移到 `departmentController.js`；本機 SQLite 預設路徑由 `backend/data/` 改為 `backend/storage/`（與容器的 `/app/storage` 同名；`backend/data/` 只放提交 Git 的規則設定檔）；後端測試的共用環境參數集中到 `backend/tests/helpers/testEnv.js` | 已實作；API 路徑、請求與回應結構不變（管理監測的 `ticketStore` 欄位名稱不變）；本機已有資料庫時，先停止服務，再把 `helpdesk.db` 連同 `-wal`、`-shm` 一起移到 `backend/storage/`，或以 `DATABASE_FILE` 指向原路徑；2026-11-04 |
| 前端元件依頁面分資料夾：`src/components/` 新增 `propose/`（`dialogs.js`、`draftDialog.js`）、`tickets/`（追蹤清單、卡片、操作表單、卡片動作狀態、已完成面板、共用文案）、`admin/`（監測、重置），多頁共用的 `account.js`、`dom.js` 留在 `src/components/`；各頁組裝入口 `login.js`、`propose.js`、`tickets.js`、`admin.js` 移到 `src/pages/`，`config.js`、`pageUrls.js` 留在 `src/` | 已實作；API 與公開頁面網址不變，只改 HTML 引用的腳本路徑；2026-11-04 |
| 狀態追蹤頁的需求單卡片改版：展開後分左右兩欄，左欄為申請內容（帶 `form` 的單只顯示表單欄位表，表格標題為「{類型名稱}表單」，不再重複列出由欄位產生的需求內容文字；沒有 `form` 的單顯示「需求內容」文字），右欄「處理資訊」（方式、判斷依據、提單人、簽核／退回／取消紀錄、轉單）與「歷程」時間軸；表單欄位表補上樣式（標題靠左、欄位名稱在寬畫面固定寬度、列間細線、計算結果的值加粗）；摘要列的單號移到最後並改用等寬字；兩欄在寬度 760px 以下改為上下排列，簽核與退回按鈕並排 | 已實作（第 3.8 節）；API 不變，只改前端畫面；2026-11-04 |
| 「自動生成」視窗的日期時間欄位改版：`datetime` 欄位不再使用原生 `datetime-local`（時、分兩欄捲動且依系統顯示上午／下午），改為原生日期輸入加 24 小時制時間輸入，時間可直接打字或從每 30 分鐘一筆的建議清單挑選，離開欄位時把看得懂的時間整理成 `HH:mm` | 已由下一列的日期時間選擇器取代；2026-11-04 |
| 「自動生成」視窗的日期時間選擇器：`date`、`datetime` 欄位改用自訂選擇器（月曆＋時間按鈕＋其他時間輸入），`rules.after` 互相對應的起訖欄位合併成一個期間欄位，有工作日曆時只列上班時段、停用非工作日與假日，並提供整天與各上班時段的快捷；「自動生成」回應的 `type` 新增 `calendars`（工作日曆摘要），`type.fields` 的日期類欄位另帶 `rules` | 已實作（第 3.15、3.16、3.18 節）；送出與驗證的值仍為 `YYYY-MM-DDTHH:mm`／`YYYY-MM-DD`，`GET /api/forms` 不變；2026-11-04 |
| 請假額度異動紀錄 `leave_log`（SQLite 結構版本 4）：每次送出、簽核、退回、取消、人資調整與年度額度變更各記一列，含員工、假別、年度、本次分鐘數、請假起訖、異動前後的剩餘分鐘數、單號或調整編號、操作者與備註；與觸發它的寫入在同一筆交易內提交；升級時以既有請假單的歷程與人資調整依時間重播回填（`source` 為 `backfill`）；新增唯讀腳本 `scripts/leave-log.js` 列出紀錄 | 已由下一列移除（結構版本 5 刪除 `leave_log` 與 `scripts/leave-log.js`）；2026-11-04 |
| 額度不再隨需求單自動變動，AI 與需求單流程都不寫入額度資料：剩餘改為年度額度（`leave_entitlements`），送出、簽核、退回、取消只改變需求單本身（已核准、待簽核的數量仍以唯讀查詢列為參考）；額度的扣除與調整由人資在公司既有的系統處理，不在本系統；額度檢查 `ledger_balance` 在送出與核准時都以「剩餘減本次不小於 0」判斷；SQLite 結構版本 5 刪除 `leave_log`、版本 6 刪除人資調整紀錄 `leave_adjustments`（版本 4 升級上來時先建立再刪除，需求單與年度額度保留）；版本 7 在 `accounts` 加上部門的中文名稱 `department_name`（只供直接檢視資料庫）；版本 8 改以員工編號關聯人員資料（`employees` 以 `employee_no` 為主鍵、`accounts.employee_no` 參照員工、`leave_entitlements` 以員工編號為主鍵）；移除 `scripts/leave-log.js`、`POST /api/leave/adjustments` 與 `scripts/personnel.js grant` 的紀錄寫入 | 已實作（第 3.4、3.6、3.12、3.13、3.15、3.17 節）；`balances` 的 `remaining_minutes` 計算方式改變並移除 `adjusted_minutes`；升級後舊版 image 會以 `SCHEMA_TOO_NEW` 拒絕開啟，回滾需還原升級前的備份；2026-11-04 依使用者決定調整 |
| 狀態追蹤頁改為三個分頁：「申請表單」（本人提出的單，可切換「待簽核」——含被退回、可重新提出——與「已完成」——已簽核、已取消）、「待辦表單」（送達本部門的待簽核單，含本人送到本部門的單）、「已完成表單」（本部門已結案的單，可查詢）；`GET /api/tickets/completed` 新增 `scope`（`mine`、`department`，省略為兩者合併，與舊版相同）；網址 `#mine`、`#todo`、`#done`，舊網址 `#completed` 開啟「已完成表單」 | 已實作（第 3.8、3.11 節）；2026-11-04 |
| 外部服務連接（Google 行事曆）：`GET /api/connectors`、`POST /api/connectors/{id}/connect`、`POST /api/connectors/{id}/disconnect`、完成連接 `POST /api/connectors/google/complete`（Google 導回前端頁後由本人送出）、管理設定 `GET`／`POST /api/admin/connectors/google`；資料存在既有的 `meta` 表，不升資料庫結構版本 | 已實作（第 3.19 節；AI 讀行事曆的工具見下一列） |
| AI 工具：行事曆 `calendar_busy`、`calendar_events`（後端內部用官方 MCP SDK 呼叫自寫的唯讀行事曆 MCP 伺服器，沒有開放給外部的 MCP client）與規章查詢 `policy_lookup`（`backend/src/services/knowledge/knowledge-base.json`，課堂模擬資料），請假類型開放這三個工具；每回合工具上限：目錄新增共用預設 `assistant.max_tool_calls`（省略為 3），需求類型可用 `ai.max_tool_calls` 另外設定（請假為 5，其他類型照目錄）；有備援時自動生成的期限放寬為主要 40 秒、備援 25 秒；「自動生成」回應新增 `proposals`（AI 整理的方案，後端逐一驗證）與 `connections`（這個類型用到的外部服務連接狀態） | 已實作（第 3.15、3.16 節）；後端完成，前端的方案卡片與連接提示見下一列；`GET /api/forms` 不變 |
| 請假定義版本 3：目標導向的招呼語；`notice_workdays` 檢查（事假、特休要在請假日 3 個工作日前提出，病假不受限，`LEAVE_NOTICE_TOO_LATE`）；核准時依 `workflow.notify` 在歷程寫一筆 `NOTIFIED` 模擬通知（事假通知「薪資系統」，不呼叫外部系統，只代表已通知，不寫金額或扣薪結論）；目錄工具加顯示名稱 `label`，「自動生成」回應的 `proposals` 加 `basis_labels`、`connections` 加 `name`；前端方案卡片與連接提示 | 已實作（第 3.3、3.4、3.7、3.8、3.16、3.18 節）；不升資料庫版本，通知跟著需求單的 document 備份、還原與重置；舊版前端的歷程把 `NOTIFIED` 顯示成原始代碼；版本 2 的草稿送出時回 409 `FORM_VERSION_CHANGED`，重新按「自動生成」即可 |
| 提出需求單頁改成對話優先（2026-11-16）：一打開就是服務台助理的對話區，第一句話當主題；常見需求按鈕依需求類型目錄產生；「確認並送出」在套用後才出現；後端 API 不變 | 已實作（第 3.18 節） |
| 打字送出的第一句話由 AI 直接回答（2026-11-16）：第一次呼叫判斷完類型後，前端接著把同一句話當第一則對話送出，不再先顯示類型的招呼語、要使用者再說一次；常見需求按鈕照舊只送第一次呼叫；後端 API 與需求類型定義不變 | 已實作（第 3.18 節）；第一句話最多呼叫兩次 AI，每日額度也最多扣兩次 |
| 請假定義版本 4（2026-11-16）：提早提出從強制規定改成建議，拿掉 `notice_workdays` 檢查，不再回 `LEAVE_NOTICE_TOO_LATE`；請假的 AI 說明、招呼語、知識庫 `KB-HR-004`（`enforcement` 改為 `INFO`）與規章範例第 11 條改成「事假與特休建議至少提早 1 個工作天提出」；`notice_workdays` 能力本身保留，要改回強制規定時照《需求類型與 AI 資料來源規範》第 7.3 節加回 | 已實作（第 3.3、3.15 節）；欄位與資料庫不變；版本 3 的草稿送出時回 409 `FORM_VERSION_CHANGED`，重新跟助理確認即可；已送出的版本 3 單照常簽核 |
| 選了請假方案後由 AI 接著回答（2026-11-16）：按「用這個方案」後，前端把方案的欄位填進右側並顯示在欄位上（原本鎖定的欄位沒有寫進畫面上的選擇器，右側看起來是空的），再把「我選擇方案「{標題}」」當一則對話送給 AI，由 AI 接著回覆；AI 整理中或倒數中時照原本只驗證；後端 API 不變 | 已實作（第 3.18 節）；每選一次方案多一次 AI 呼叫，扣一次自動生成每日額度 |
| 提出需求單頁的寬度隨視窗延展（2026-11-16）：拿掉 1440px 的最大寬度，寬螢幕不再兩側留白；對話泡泡另設最寬 760px | 已實作（第 3.18 節）；視窗寬 1440px 以下（不含捲軸）的畫面和原本相同 |
| 狀態追蹤、連接帳號、管理頁的寬度也隨視窗延展（2026-11-16）：拿掉狀態追蹤與連接帳號的 1120px、管理頁的 1240px 最大寬度，四頁左右留白都和頂欄對齊 | 已實作；只改各頁 CSS，視窗寬 1120px（管理頁 1240px）以下（不含捲軸）的畫面和原本相同 |
| 需求單主題改用 AI 整理的需求摘要（2026-11-16）：AI 的 `intent` 寫成需求單主題（一句話、30 字以內，不照抄原話）；前端只採用 `ai_available` 為 true 的回合寫的 `intent`，AI 沒寫過時用第一句話；套用時主題欄空白、或還是上次自動帶入的值就換成這次整理的主題，使用者改過的保留 | 已實作（第 3.16、3.18 節）；回應形狀不變，只改提示詞與前端；AI 無法使用時後端的 `intent` 仍是類型名稱（第 3.16 節回應表），前端不拿來當主題 |
| 「確認並送出」改成彈出視窗（2026-11-16）：套用後彈出 `#confirm-dialog`，「返回修改」與 × 只關視窗、資料保留，送出中不能關，送出成功後改開結果視窗；重新提出時開頁就彈出 | 已實作（第 3.18 節）；後端 API 不變 |
| 請假以外的類型也由助理主動協助（2026-11-16）：打卡補登、VPN 申請、報修、設備申請、採購申請、一般需求開放規章查詢 `policy_lookup`，打卡補登與 VPN 申請另開放行事曆工具（使用者有連接時 AI 才看得到）；`assistant.instructions` 改成先回應使用者這次說的話、主動提醒會影響這張單的事、不重問講過的資料、大約的值先填再請使用者確認；填寫回合的 `reply` 改成一到四句話，先回應再問缺的資料，使用者自己給的數字可以簡單換算；規章查詢的提醒改成只引用相關條文，查不到時使用者沒問就不提 | 已實作（第 3.15 節工具表、第 3.16 節）；回應形狀與 API 不變；六種類型的版本升為 2，只改 `ai` 說明與工具，欄位與規則不變；更新時還沒送出的版本 1 草稿，送出會回 409 `FORM_VERSION_CHANGED`，重新跟助理確認即可，已送出的單不受影響 |
| AI 回覆附建議選項（2026-11-17）：填寫回合的輸出新增 `suggestions`，要求 AI 每次給 1～3 個讓使用者直接點的選項；後端驗證後回應多一個 `suggestions` 欄位（驗證不過的選項不列，最多 3 個），前端在回覆下方列成按鈕，點了就填欄位並把選項文字當成回覆送出，能用選的就不用打字 | 已實作（第 3.16、3.18 節）；回應只多一個欄位，舊前端會忽略，其他 API 不變 |
| 請假定義版本 5（2026-11-19）：工作日曆 `holidays` 補上 2026 年 11～12 月與 2027 年 1～3 月的國定假日與補假（2026-12-25、2027-01-01、2027-02-04～02-05、2027-02-08～02-10、2027-03-01，依人事行政總處辦公日曆表，2027 年無補班日），這些日期不計入請假時數、選擇器停用；交給 AI 的工作日曆摘要（不是 API 回應）另列 `holidays`，讓方案避開假日 | 已實作（第 3.16、3.18 節）；API 形狀不變，`calendars[].holidays` 由空陣列變成上述日期；其他月份尚未補（2026 年 1～10 月、2027 年 4 月以後仍當工作日計算），系統也還不支援週末補班日；版本 4 的草稿送出時回 409 `FORM_VERSION_CHANGED`，重新按「自動生成」即可 |
| 管理頁同步假日（2026-11-19）：新增 `GET /api/admin/holidays`、`POST /api/admin/holidays/check`、`POST /api/admin/holidays/apply`、`POST /api/admin/holidays/revert`；管理員從外部來源（政府辦公日曆表的 JSON 版）檢查某一年的假日差異，確認後套用，存在 `meta` 表 `holiday_calendar`，套用後所有工作日曆立即使用（時數計算、提前工作日、選擇器、AI 摘要），不需重新啟動；管理頁新增「假日資料」區塊 | 已實作（第 3.20 節）；不升資料庫結構版本（維持 8）；其他 API 形狀不變；排程自動同步未實作 |
| AI 工具「我的待辦需求單」（2026-11-19）：新增能力 `department_queue`（目錄工具 `my_pending_tickets`，`same_department`，沒有參數），回傳本人部門待簽核、不是本人提出的需求單摘要（主旨、類型、送出日期、等待天數、是否指定給本人），不含內容與提單人；請假的 `ai.tools`、AI 說明與招呼語加入這個工具 | 已實作（第 3.15 節）；API 形狀不變（`tools_used`、`proposals[].basis` 可能出現 `my_pending_tickets`，`basis_labels` 為「我的待辦需求單」）；請假定義版本維持 5（欄位與規則不變） |
| 規章知識庫納入自動生成（2026-12-09）：規章知識庫擴充為六個部門 98 筆（人資、資訊、總務、財務、採購、法務）；之後各回合在呼叫 AI 前先用這次的訊息查目前類型的規章，結果以 `policies` 交給 AI（不占工具上限），方案可以把它當成 `policy_lookup` 依據；知識庫讀不到時略過，不影響回應；第一回合分類不使用規章（曾試過把依主題查到的規章類型與權責部門交給分類參考，分類評測 78 題中「這個月的薪資單金額好像有誤」穩定改判為財務部，原因是 `KB-FIN-002` 以「薪資」為關鍵字表示不屬財務範圍，已移除） | 已實作（第 3.16 節）；API 請求與回應形狀不變，`tools_used` 不含預先查詢；`proposals[].basis` 可能在 AI 沒有呼叫工具時出現 `policy_lookup`；日誌 `ticket.draft.evaluated` 新增 `policyCount`，知識庫讀不到時記錄 warn `ticket.draft.policy_unavailable`；知識庫的關鍵字若用來表示「不屬本規章」（例如 `KB-FIN-002` 的「薪資」）會造成誤命中，待組員調整；查詢仍是關鍵字與相鄰兩字比對（例如「螢幕壞了」查不到「故障」相關條文），回應附規章來源給前端顯示尚未實作 |
| 管理監測顯示自動生成額度、串流回覆 | 未實作（監測的 `ai` 只含需求單判斷額度） |
| 人員管理 API 或管理頁畫面（新增、停用、調整部門、設定額度） | 未實作；目前只有維運腳本 `scripts/personnel.js`（第 3.6 節），沒有對應的 HTTP 端點 |
| 「送達」實際通知處理人或部門、Email 或即時通知 | 未實作，不在本次範圍 |

需求類型本身的變更紀錄（`GET /api/forms` 改為 `{ types }`、目錄工具 `request_type_definition`、請假定義版本由 1 升為 2 的相容規則、分類評測、啟動驗證與通用引擎）見[需求類型與 AI 資料來源規範](需求類型與AI資料來源規範.md)

## 1. 系統概觀與傳輸規範

前後端通訊採用 RESTful API；正式部署架構（單台 Lightsail、Docker Compose 與 Caddy，同站點 `/helpdesk/api` 轉送至單一 Node.js 22 後端程序）見 [backend/README.md](../backend/README.md)；需求單與人員資料（帳號、所屬部門、角色、啟用狀態、員工資料、假別額度與人資調整）保存在後端程序內嵌的單一 SQLite 檔（better-sqlite3，不是獨立的資料庫伺服器或雲端資料庫服務；本機預設 `backend/storage/helpdesk.db`，Docker 為 tickets volume 內的 `/app/storage/helpdesk.db`，同目錄的舊版 `tickets.json` 只供首次匯入與回滾，見 3.4 節），前端不直接存取；限流與配額計數仍只在記憶體

* **基礎 API 網址**：正式 `https://alex-lin-lab.com/helpdesk`；Docker 本機 `http://localhost:8080/helpdesk`；分開啟動的本機後端 `http://localhost:3000`；前端在 localhost:5173 使用 localhost:3000，其餘網站由設定模組 `src/config.js` 的位置推導 API 網址，保留專案前綴；下表及後文列出的 `/api/...` 為 Express 內部路徑，Docker／正式公開網址須加 `/helpdesk`，例如公開健康端點為 `/helpdesk/api/health`
* **前端頁面網址**：各頁的路徑、公開網址與樣式、模組的位置見 [frontend/README.md](../frontend/README.md)
* **資料格式**：`application/json; charset=utf-8`。請求須帶 `Content-Type: application/json`（未帶時本文不解析，依欄位驗證回 400）；JSON 本文上限 16 KB，超過回 413 `PAYLOAD_TOO_LARGE`（「請求內容超過大小限制」）；本文不是有效 JSON 回 400 `INVALID_PAYLOAD`（「請提供有效的 JSON」）；charset 不是 UTF 系列（例如 `charset=latin1`）或 Content-Encoding 不支援回 415 `UNSUPPORTED_MEDIA_TYPE`（「不支援的請求內容格式或編碼，請使用 UTF-8 JSON」）；其他用戶端錯誤（例如單號路徑參數含無法解碼的百分比編碼，如 `/api/tickets/%E0%A4%A/cancel`）回 400 `INVALID_PAYLOAD`（「請求內容或網址格式無效」）。本文在 HTTP IP 限流之後才解析，因此格式錯誤、過大或不支援格式的請求也會先被計數。
* **認證**：登入與健康檢查以外的端點都需 `Authorization: Bearer <token>`，缺少或格式不符回 401 `UNAUTHORIZED`。
* **CORS**：只允許 `CORS_ORIGIN` 設定的單一來源；方法 GET、POST、OPTIONS；允許標頭 Content-Type、Accept、Authorization；公開標頭 Retry-After、X-User-Remaining、X-Global-Remaining；預檢請求回 204。
* **環境變數管理**：AI 金鑰（`ANTHROPIC_API_KEY`、`GEMINI_API_KEY`）嚴禁包含於前端代碼或程式庫中，由 Compose 將專案根目錄未追蹤的 `.env`（或 `HELPDESK_ENV_FILE` 指定的檔案）注入後端容器，production 後端不讀磁碟 `.env`；image、前端及 Git 不包含實際秘密。

2026-11-05 已實作（本機，尚待部署驗收）：無備援的自動生成整回合期限改為 60 秒，前端等待改為 70 秒，關機等待下限改為 70 秒；有備援仍為主要 10 秒＋備援 15 秒（主要期限於 2026-11-14 放寬為 30 秒，見本節「AI 供應商」）。並行租約改為 90 秒以涵蓋回合及清理緩衝；請求與回應結構、每日額度、並行上限與工具次數不變，不新增應用層重試；延長期限不會消除上游 503。

2026-11-07 已實作（本機，尚待部署驗收）：Gemini 預設模型由 `gemini-3.5-flash` 改為 `gemini-3.5-flash-lite`，所有 Gemini 呼叫（自動生成的分類、工具與整理階段，以及 AI 判斷部門）一律送 `thinkingConfig: { thinkingLevel: LOW }`（`src/services/requestTypes/aiAssistant.js` 的 `GEMINI_THINKING_CONFIG`）；原因：同一組 3 段對話（7 回合，無備援）實測 `gemini-3.5-flash` 單次請求 3～59 秒，只有 2 回合正常，其餘遇到 503、504 或 429，`gemini-3.5-flash-lite` 7 回合全部成功、每次請求 1.2～2.0 秒、每回合最多 4.4 秒。請求與回應結構、期限、額度與備援規則不變；已在 `.env` 設定 `GEMINI_MODEL` 的環境以設定值為準，正式站須自行確認或改為 `gemini-3.5-flash-lite`。

**AI 供應商**（2026-11-02 起）：需求單的 AI 判斷部門（第 3.3 節）與「自動生成」（第 3.16 節）共用同一套供應商設定；API 的請求與回應結構與供應商無關；主要供應商預設 Gemini（`AI_PROVIDER` 為 `gemini` 或 `anthropic`，未設定時為 `gemini`），另一家有設定金鑰時作為備援，主要供應商這一回合失敗（不論原因）時接手；原本只設定 `GEMINI_API_KEY` 的環境不必改設定，行為與加入備援前相同

2026-11-14 部署設定與期限調整（本機已實作，尚待部署驗收）：依使用者決定，正式站改為 Claude 為主、Gemini 備援，`.env.example` 與 `backend/.env.example` 範本改填 `AI_PROVIDER=anthropic`；程式在 `AI_PROVIDER` 未設定時的預設仍為 `gemini`。同日本機以 Claude 為主實測，Sonnet 與 Haiku 在含工具的自動生成回合（工具階段 2～3 次請求＋整理 1 次）都在主要期限 10 秒到時被取消、交給 Gemini，因此有備援時自動生成的主要期限放寬為 30 秒（主要 30＋備援 15＝45 秒，仍在前端 70 秒等待與 90 秒並行租約內）；AI 判斷部門只呼叫一次且受送單 20 秒等待限制，維持主要 6 秒＋備援 12 秒；請求與回應結構、切換條件、冷卻時間與錯誤對應不變。Lightsail 的設定步驟見 [Docker 與 Lightsail 部署操作手冊](Docker與Lightsail部署操作手冊.md)第 5.13 節；尚未在正式站驗收

| 供應商 | 金鑰 | 模型（未設定時的預設） | 實作 |
| --- | --- | --- | --- |
| `gemini`（預設的主要供應商） | `GEMINI_API_KEY` | `GEMINI_MODEL`（`gemini-3.5-flash-lite`，2026-11-07 起；原預設 `gemini-3.5-flash` 實測單次請求 3～59 秒且常回 503／504，見本節 2026-11-07 說明；`gemini-2.5-flash` 已回 404 `MODEL_NOT_FOUND`） | `src/services/requestTypes/aiAssistant.js`、`src/services/ai/ticketJudge.js`，SDK `@google/genai` |
| `anthropic`（預設的備援） | `ANTHROPIC_API_KEY` | `ANTHROPIC_MODEL`（`claude-sonnet-5-5`） | `src/services/requestTypes/claudeAssistant.js`、`src/services/ai/ticketJudgeClaude.js`，官方 SDK `@anthropic-ai/sdk` |

- 選擇與切換（`src/services/ai/providers.js`）：先呼叫主要供應商；主要供應商這一回合不論因為什麼失敗（自動生成：`RATE_LIMIT_EXCEEDED`、`AI_UPSTREAM_ERROR`（含 503 過載、404 模型名稱錯誤）、`AI_INVALID_RESPONSE`、`AI_TIMEOUT`；AI 判斷部門：429 或 500），而且另一家有金鑰時，同一個請求都改由備援處理，使用者看不到主要供應商的錯誤；只有備援也失敗時才回錯誤；切換時記錄 `ai.fallback.used`（`from`、`to`、`purpose`、`reason`、`upstreamStatus`），之後 60 秒內（`FALLBACK_COOLDOWN_MS`）的請求直接交給備援，冷卻結束再先試主要供應商；不是 AI 的錯誤（例如資料庫無法讀取）不切換；有備援時兩段各有期限，加起來仍在前端等待上限內：自動生成主要 40 秒（`PRIMARY_DRAFT_TIMEOUT_MS`，2026-11-14 由 10 秒放寬為 30 秒，2026-11-15 依每回合工具上限再放寬）＋備援 25 秒（`FALLBACK_DRAFT_TIMEOUT_MS`，2026-11-15 由 15 秒放寬）＝65 秒＜前端等待 70 秒；AI 判斷部門主要 6 秒＋備援 12 秒＜送單的 20 秒；主要供應商較慢、超過期限時也交給備援；沒有備援時的期限（自動生成 60 秒、判斷部門 15 秒；自動生成期限於 2026-11-05 由 20 秒調整為 60 秒）；2026-11-02 依使用者要求改為「任何失敗都切換」：原本只有 429（之後加上 503、529）會切換，Gemini 以其他方式失敗時畫面仍顯示「AI 助手暫時無法回應」；切換狀態只存在目前程序的記憶體，重啟後從主要供應商開始；自動生成的對話不在伺服器保存，每回合都帶完整狀態，所以同一段對話中途換供應商不影響後續回合；一回合只扣一次自動生成額度，不論是否切換
- 主要供應商沒有金鑰而另一家有時，直接使用另一家（啟動記錄 `server.credentials.missing` 警告）；兩家都沒有金鑰時，自動生成回 `ai_error.code` `AI_UNAVAILABLE`，AI 判斷部門回 500 `SERVER_ERROR`「尚未設定 Gemini API 金鑰」（主要供應商為 Claude 時是「尚未設定 Anthropic API 金鑰」）；此時自動生成仍回 200（`ai_available: false`），以目錄的主題關鍵字選擇需求類型，使用者可直接在視窗右側的欄位手動填寫，各類型的單都能完整送出與簽核；健康檢查、登入、部門名單與指定處理人的需求單也照常可用
- 金鑰設定：`GEMINI_API_KEY` 在本機只測「自動生成」的手動填寫時可留空（自動生成顯示 AI 尚未啟用），測 AI 與正式啟動（主要供應商為 Gemini 時）都須填入有效金鑰；`ANTHROPIC_API_KEY` 為選填，有填時 Gemini 這一回合失敗（額度、過載、逾時或回應異常）會自動改用 Claude，不填就沒有備援；`AI_PROVIDER` 的允許值與 production 的金鑰要求見 [backend/README.md](../backend/README.md)
- 模型需求：「自動生成」需要模型支援結構化輸出與工具呼叫（function calling），工具階段與整理階段分開呼叫，不要求兩者同時使用；`GEMINI_MODEL` 要填入你的金鑰已驗證可使用、且支援 function calling 的模型，範本的模型不保證在你的專案可用
- Claude 的呼叫方式：適應式思考（不送 `thinking`）、`output_config.effort` 為 `low`；結構化輸出用 `output_config.format`（`json_schema`，所有物件 `additionalProperties: false`，分數範圍等數值限制不送給模型，由後端驗證）；不送 `temperature` 與強制的 `tool_choice`（Sonnet 5.5 會拒絕）；模型為 `claude-sonnet-5-5`、`claude-opus-5-5`、`claude-opus-5`、`claude-fable-5-1` 時另送伺服器端 fallback（beta `server-side-fallback-2026-07-01`、`fallbacks: "default"`，安全分類器拒絕時由 API 依類別改用其他 Claude 模型重跑，與上面的 Gemini／Claude 切換無關）；`stop_reason` 為 `refusal` 時，自動生成視為 `AI_UPSTREAM_ERROR`、AI 判斷部門視為輸出格式異常（500）；`max_tokens` 截斷視為格式異常；SDK 對 429、5xx 與連線錯誤最多自動重試 1 次，重試仍在 Claude 這一段的期限內（Claude 作為備援時判斷 12 秒、自動生成 15 秒；Claude 是唯一可用的供應商時判斷 15 秒、自動生成 60 秒）
- AI 呼叫的日誌事件（`claude.generate.*`、`gemini.generate.*`、`ai.fallback.used`、`server.started` 的供應商欄位）與金鑰遮蔽規則見 [backend/README.md](../backend/README.md)
- AI 工具（資料來源）的撰寫守則（工具清單與存取規則見[需求類型與 AI 資料來源規範](需求類型與AI資料來源規範.md)第 9 節，能力合約見第 3.15 節）：
  - 目錄工具的 `capability`、`params`、`access` 必須符合該能力的合約，否則啟動失敗；工具 id 是給 AI 看的名稱，可以命名得很具體（例如 `my_leave_balance`），能力名稱則是通用的（例如 `my_ledger_balance`），同一個能力可以定義多個工具，只是說明文字不同
  - 工具的 `description`、`returns` 與參數的 `description` 都會原文交給 AI，要清楚寫出用途、格式與限制；只開放這個類型真的需要的工具，工具越少，AI 越不容易用錯，也越省時間；新的資料來源（例如查設備庫存）需要新增能力，也就是要改程式
  - 存取規則的意義：`all` 不限，用於本身就公開給所有登入者的資料（例如部門名錄、類型定義）；`self_only` 只能是本人，查詢對象固定為目前登入者，模型提供的任何帳號參數都被忽略；`same_department` 只能是本人部門，部門固定為目前登入者的部門；`names_only` 輸出只保留帳號名稱 `{ id, name }`（與可否選擇的 `available`、`reason`），不含其他個人資料
  - AI 看不到：`render`、`workflow`、`ledger`、`checks` 的設定、`keywords`、其他人的額度，以及任何工具規則以外的個人資料


| 方法 | 路徑 | 認證 | 用途 |
| --- | --- | --- | --- |
| GET | `/api/health` | 不需要 | 健康檢查，說明見 [backend/README.md](../backend/README.md) |
| POST | `/api/auth/login` | 不需要 | 驗證 16 組一般帳號或獨立管理員，取得憑證 |
| GET | `/api/departments` | Bearer | 部門與處理人名單，取自部門設定檔，不呼叫 AI、不扣額度 |
| GET | `/api/forms` | Bearer | 需求類型清單，說明見[需求類型與 AI 資料來源規範](需求類型與AI資料來源規範.md) |
| POST | `/api/tickets/draft` | Bearer | 「自動生成」對話：判斷需求類型與部門、AI 依需要以工具呼叫（function calling／tool use）呼叫工具、登記欄位，伺服器依定義驗證、計算與檢查（第 3.16 節）；無狀態，不保存需求單 |
| POST | `/api/tickets` | Bearer | 送出需求單；帶 `form` 依需求類型定義的流程送達、只帶 `department_id` 送達對話確認的部門、指定處理人直接送達，都沒有時呼叫 AI 判斷部門；一律保存為「待簽核」。提出需求單頁只送帶 `form` 的請求，其他方式保留給 API 用戶端 |
| GET | `/api/tickets/mine` | Bearer | 我提出的需求單（最新在前） |
| GET | `/api/tickets/department` | Bearer | 送達我所屬部門的需求單（待簽核在前） |
| GET | `/api/tickets/completed` | Bearer | 我提出且已結案的需求單，加上我所屬部門已簽核、已退回、已取消的需求單，預設最新 100 筆，可篩選；`scope=department` 只看本部門、`scope=mine` 只看本人（狀態追蹤頁的「已完成表單」使用 `scope=department`，只顯示最後一次查詢的結果） |
| POST | `/api/tickets/{id}/decision` | Bearer | 簽核或退回一張送達我所屬部門、狀態為待簽核的需求單 |
| POST | `/api/tickets/{id}/transfer` | Bearer | 把一張送達我所屬部門、待簽核的需求單轉到其他部門（可指定處理人） |
| POST | `/api/tickets/{id}/cancel` | Bearer | 取消一張待簽核的需求單：提單人可取消自己的單，送達部門的成員替提單人取消時必須填原因 |
| GET | `/api/me/leave-balance` | Bearer | 本人三種假別的額度、調整、已核准、待簽核與剩餘分鐘數（`?year=` 選填，預設台北今天的年度；第 3.17 節） |
| GET | `/api/leave/balances` | Bearer（人資） | 人資部門成員查詢某位員工的假別時數 |
| GET | `/api/admin/metrics` | Bearer ADMIN | 取得設定、即時取樣用量與需求單資料庫筆數摘要（第 3.14 節） |
| POST | `/api/admin/reset` | Bearer ADMIN | 清空全部工作單並重置一般限量限流（第 3.12 節） |
| GET | `/api/admin/holidays` | Bearer ADMIN | 假日資料摘要：來源與各年度目前使用的假日（第 3.20 節） |
| POST | `/api/admin/holidays/check` | Bearer ADMIN | 從外部來源抓取某一年的假日並列出差異，不寫入（第 3.20 節） |
| POST | `/api/admin/holidays/apply` | Bearer ADMIN | 套用檢查過的某一年假日（第 3.20 節） |
| POST | `/api/admin/holidays/revert` | Bearer ADMIN | 刪掉某一年的同步資料，改回定義檔的假日（第 3.20 節） |

未知路由與方法不符（例如對 `/api/tickets` 發 GET、對 `/api/tickets/{id}/decision` 發 PUT）一律回 404 `NOT_FOUND`。

## 2. 登入、使用者代號與配額

### 2.1 課堂展示登入與 userID

前端首頁為登入頁 `index.html`，後端驗證成功後一般帳號導向提出需求單頁 `pages/propose/propose.html`，管理員導向 `pages/admin/admin.html`；登入頁左側為說明、右側為登入表單，提供必填檢查、密碼顯示切換與 429 倒數，帳號輸入框提示「員工英文姓名（例如 alex.huang）」；一般帳號限定下表 16 組英文姓名帳號（全小寫、格式為「名.姓」、區分大小寫；都是課堂用的假帳號），每個帳號屬於一個部門，每個部門都有兩個一般帳號；登入密碼是後端的 `DEMO_PASSWORD`（16 個一般帳號共用，必填），沒有內建預設值，只能由未追蹤的 `.env` 或平台環境參數設定；文件不記錄實際密碼，由授課者私下告知使用者；其他帳號顯示「查無使用者」，已知帳號密碼不符顯示「密碼錯誤」

| 帳號 | 固定 userID | 所屬部門 |
| --- | --- | --- |
| `racky.huang` | `user-racky.huang` | 資訊管理一部（dept-it-1） |
| `cindy.wang` | `user-cindy.wang` | 資訊管理二部（dept-it-2） |
| `emily.wu` | `user-emily.wu` | 人力資源部（dept-hr-1） |
| `frank.liu` | `user-frank.liu` | 人力資源部（dept-hr-1） |
| `grace.tsai` | `user-grace.tsai` | 總務與硬體組（dept-ga-1） |
| `henry.yang` | `user-henry.yang` | 總務與硬體組（dept-ga-1） |
| `amy.chen` | `user-amy.chen` | 財務部（dept-fin-1） |
| `brian.lin` | `user-brian.lin` | 採購部（dept-pur-1） |
| `david.lee` | `user-david.lee` | 法務部（dept-legal-1） |
| `ivy.chang` | `user-ivy.chang` | 資訊管理三部（dept-it-3） |
| `kevin.ho` | `user-kevin.ho` | 資訊管理一部（dept-it-1） |
| `lisa.kao` | `user-lisa.kao` | 資訊管理二部（dept-it-2） |
| `mike.su` | `user-mike.su` | 資訊管理三部（dept-it-3） |
| `nina.lo` | `user-nina.lo` | 財務部（dept-fin-1） |
| `oscar.wei` | `user-oscar.wei` | 採購部（dept-pur-1） |
| `paula.hsu` | `user-paula.hsu` | 法務部（dept-legal-1） |
| `alex.admin`（ADMIN） | `user-alex.admin` | 資訊管理一部（dept-it-1）；僅管理維護 |

後 6 組帳號是為了請假的「代理人必須是同部門的其他同事」與「簽核人不能是提單人本人」而補上，讓每個部門都至少有一位可選的同事；與其他一般帳號共用 `DEMO_PASSWORD`。

管理員使用獨立的 `ADMIN_PASSWORD`（同樣必填），不得與 `DEMO_PASSWORD` 相同，兩者皆無內建預設值；管理員沒有工作單功能、不列入處理人名單，不因部門相同而取得簽核權限；此帳號與 AWS IAM user 是不同系統的身分，不能共用密碼；`alex.admin`（`dept-it-1`）只可使用管理頁與管理 API（`GET /api/admin/metrics`、`POST /api/admin/reset`），登入回應的 `user.role` 為 `ADMIN`（一般帳號為 `USER`）；帳號的角色只看資料庫的 `accounts.role`（只接受 USER 或 ADMIN，預設 USER），授權不由請求本文或前端的角色決定

帳號與所屬部門只存在後端 SQLite 的 `accounts` 資料表（見 3.6 節），前端不保存帳號名單，只檢查 `user-<名.姓>` 的格式；以 `scripts/personnel.js` 調整後不需重啟後端；啟用中的一般帳號同時就是「可指定的處理人」：指定處理人時選的是同事的帳號，處理人 id 即帳號名稱；送達對象顯示為「帳號（部門）」；人員資料不在 image 內，只存在 volume 內的資料庫

`POST /api/auth/login` 接收 `{ "username": "racky.huang", "password": "<PASSWORD>" }`（`username` 去除首尾空白後比對，長度不得超過 100；`password` 長度不得超過 200），成功回 HTTP 200（帶 `Cache-Control: no-store`）：

```json
{ "token": "<JWT>", "expiresAt": 1790000000000, "user": { "username": "racky.huang", "userID": "user-racky.huang", "role": "USER", "department": { "id": "dept-it-1", "name": "資訊管理一部" } } }
```

`expiresAt` 是憑證到期的 epoch 毫秒，範例數值僅示意；JWT 以 HS256 簽署，含 username、sub（userID）、iat、exp（預設 7200 秒即兩小時後，`AUTH_TTL_SECONDS`）、iss（helpdesk）與 aud（helpdesk-chat）；部門與角色不寫入憑證，每次驗證時依資料庫目前的帳號查詢；驗證時檢查演算法、簽章、期限、iss、aud、必要欄位與 username 對應 userID，憑證字串超過 2048 字元、帳號已停用（`active = 0`）或所屬部門已不在部門設定檔都視為無效（停用後既有憑證立即失效）；簽章金鑰為 `AUTH_SECRET`（production 必填）；本機未設定時，第一次簽發或驗證憑證才產生 32 bytes 隨機金鑰並保存在 SQLite `meta` 表的 `local_auth_secret`（值不寫入日誌），後端重新啟動後既有憑證仍有效，換用新的資料庫檔則需重新登入；資料庫無法使用時退回只存在記憶體的隨機金鑰；`AUTH_SECRET` 至少 32 bytes，多個 instance 必須相同，更新部署時維持不變；Docker 重建後端容器後登入同樣仍有效（設定固定的 `AUTH_SECRET`，或本機未設定時金鑰保存在 volume 內的資料庫），只有換用新的 volume 或資料庫檔才需重新登入

登入失敗：

| HTTP | 錯誤代碼 | 觸發條件與訊息 |
| --- | --- | --- |
| 400 | `INVALID_PAYLOAD` | 帳號或密碼不是字串、超過長度上限或缺漏（「請提供有效帳號與密碼」） |
| 401 | `USER_NOT_FOUND` | 帳號不在後端設定名單內（「查無使用者」） |
| 401 | `INVALID_CREDENTIALS` | 帳號存在但密碼不符（「密碼錯誤」） |
| 429 | `LOGIN_RATE_LIMITED` | 來源或帳號＋來源的失敗次數已達上限（「登入失敗次數過多，請稍後再試」） |
| 503 | `SERVICE_BUSY` | 同時追蹤的登入狀態已達 512 筆（「登入服務忙碌，請稍後再試」） |

前端只在 sessionStorage 保存後端核發的憑證、期限及身分，不保存密碼、不在前端比對密碼。需求單本文不帶 `userID`，提單人由後端依憑證決定。登入頁遇 429 非額度錯誤（例如 `LOGIN_RATE_LIMITED`、`RATE_LIMIT_EXCEEDED`）且 `retry_after` 為 1～300 秒時，登入鈕停用並顯示「請等 N 秒」倒數，倒數中再次送出會被忽略；超過 300 秒或沒有秒數時只顯示提示。前端登出（含 401 導回登入頁）清除本分頁憑證與「重新提出」草稿，不代表伺服器撤銷；舊憑證在期限內仍有效。變更簽章金鑰會使既有憑證失效。

前端登入與工作階段的其他規則：

- sessionStorage 的工作階段（含所屬部門）只在本分頁有效，關閉分頁即失效（`src/services/authService.js`）；登入錯誤帶狀態碼、代碼與等待秒數（`retry_after`，缺漏時用 `Retry-After` 標頭）
- 帳號與密碼只含空白字元時視為未填，顯示「請輸入帳號與密碼」；登入請求結束後（成功、失敗或連線失敗）一律清空密碼
- 頂欄帳號選單（`src/components/account.js`，一般頁與管理頁共用）顯示帳號、使用者代號、所屬部門與登出，並負責登入守門，角色不符時導回對應的首頁；登出時一併清除「重新提出」草稿，換帳號登入不會帶入上一位的內容
- 修改 `DEMO_PASSWORD` 不會撤銷已簽發的憑證；需要使全部憑證失效時，更換 `AUTH_SECRET` 並重新部署所有 instance

### 2.2 限流與配額

| 項目 | 預設限制 | 環境參數 | 超過時的回應 |
| --- | --- | --- | --- |
| 帳號冷卻 | AI 判斷部門獲准後 10 秒 | `CHAT_COOLDOWN_SECONDS` | 429 `RATE_LIMIT_EXCEEDED`，retry_after 為剩餘秒數 |
| 帳號並行 | 同時 1 筆 | 固定 | 429 `REQUEST_IN_PROGRESS`，retry_after 2 秒 |
| 全站並行 | 同時 2 筆 | `GLOBAL_CONCURRENCY` | 503 `SERVICE_BUSY`，retry_after 2 秒 |
| 帳號每日 | 30 次 | `USER_DAILY_LIMIT` | 429 `DAILY_QUOTA_EXCEEDED`，retry_after 為距台北午夜的秒數 |
| 全站每日 | 100 次，所有一般帳號共用 | `GLOBAL_DAILY_LIMIT` | 429 `GLOBAL_QUOTA_EXCEEDED`，retry_after 同上 |
| 自動生成：帳號每日 | 60 回合 AI（一回合可能含工具階段與整理階段的數次 AI 呼叫，只扣一次），與上方需求單判斷分開計算、沒有冷卻 | `DRAFT_USER_DAILY_LIMIT` | 不回 429：草稿照常回 200，`ai_error.code` 為 `DAILY_QUOTA_EXCEEDED`（第 3.16 節） |
| 自動生成：全站每日 | 300 回合 AI | `DRAFT_GLOBAL_DAILY_LIMIT` | 草稿回 200，`ai_error.code` 為 `GLOBAL_QUOTA_EXCEEDED` |
| 自動生成：帳號並行 | 同時 1 筆（租約鍵 `draft:<userID>`，不會擋住自己的需求單判斷）；全站並行與需求單判斷共用 `GLOBAL_CONCURRENCY` | 固定／`GLOBAL_CONCURRENCY` | 草稿回 200，`ai_error.code` 為 `REQUEST_IN_PROGRESS`（retry_after 2）或 `SERVICE_BUSY`（retry_after 2） |
| 登入失敗（來源整體） | 每 IP／IPv6 /64 每 15 分鐘 100 次（成功登入不清除；達上限後即使帳密正確也需等待） | `LOGIN_FAILURE_LIMIT`、`LOGIN_WINDOW_SECONDS` | 429 `LOGIN_RATE_LIMITED` |
| 登入失敗（已知帳號＋來源） | 每組合每 5 分鐘 5 次（達上限只封鎖該組合，除非來源整體也超限） | `LOGIN_ACCOUNT_FAILURE_LIMIT`、`LOGIN_ACCOUNT_WINDOW_SECONDS` | 429 `LOGIN_RATE_LIMITED` |
| HTTP API 入口 | 每 IP／IPv6 /64 每 60 秒 300 次；不含健康檢查（`GET /api/health`，含尾斜線）及 OPTIONS | `HTTP_API_LIMIT`、`HTTP_RATE_WINDOW_SECONDS` | 429 `RATE_LIMIT_EXCEEDED` |
| HTTP 登入總請求 | 每 IP／IPv6 /64 每 60 秒 120 次 | `HTTP_LOGIN_LIMIT` | 429 `RATE_LIMIT_EXCEEDED` |
| HTTP 需求單送出、簽核／退回、轉單、取消 | 每個驗證後 userID 每 60 秒 12 次（被業務規則拒絕的請求也計入） | `HTTP_TICKET_LIMIT` | 429 `RATE_LIMIT_EXCEEDED` |
| HTTP 部門名單與需求類型清單 | 每個驗證後 userID 每 60 秒 30 次（`GET /api/departments` 與 `GET /api/forms` 共用） | `HTTP_DEPARTMENTS_LIMIT` | 429 `RATE_LIMIT_EXCEEDED` |
| HTTP 需求單與假別時數查詢 | 每個驗證後 userID 每 60 秒 60 次（我的需求單、部門需求單、已完成，以及 `GET /api/me/leave-balance`、`GET /api/leave/balances`） | `HTTP_QUERY_LIMIT` | 429 `RATE_LIMIT_EXCEEDED` |
| HTTP 自動生成 | 每個驗證後 userID 每 60 秒 30 次；手動編輯的驗證呼叫（不帶 message、不呼叫 AI）也計入 | `HTTP_DRAFT_LIMIT` | 429 `RATE_LIMIT_EXCEEDED` |

- 只有沒指定處理人、沒帶 `form` 或 `department_id`、需要呼叫 AI 的需求單才檢查並預扣冷卻、並行與每日配額；檢查順序為處理中租約 → 冷卻 → 帳號每日 → 全站每日 → 全站並行，在同一次原子操作內完成，通過才扣帳號與全站各一次並取得 180 秒租約；管理頁顯示的 AI 用量（監測的 `ai`）只計這條 AI 判斷部門的路徑，提出需求單頁已不使用它，所以頁面上的操作不會改變這個用量
- 表中環境參數的預設值都已列在 `.env` 範本，通常不需修改；`HTTP_RATE_WINDOW_SECONDS`（預設 60）是各 HTTP 限流共用的視窗秒數
- 登入失敗以 `LIMIT_STORE` 原子保存「來源整體」與「已知帳號＋來源」兩種視窗，未知帳號只累積來源整體；同時追蹤的登入狀態最多 512 筆，滿載回 503，IPv6 以 /64 分組
- 被拒絕的請求（含輸入、身分驗證失敗）不扣額；獲准後的任何失敗（AI 上游錯誤、未設金鑰、輸出格式異常、需求單保存失敗）仍計入用量且不退還；後端不自動重送。
- 自動生成的 AI 額度只在「第一次開啟（沒有 `state`）或帶 `message`」且主要或備援供應商有金鑰（`GEMINI_API_KEY` 或 `ANTHROPIC_API_KEY`，見第 1 節「AI 供應商」）時預扣，檢查順序為租約 → 帳號每日 → 全站每日 → 全站並行；獲准後取得 90 秒租約（一回合的總期限沒有備援時為 60 秒，有備援時為主要 40 秒＋備援 25 秒，其餘為故障復原緩衝），無論成功或失敗都在回應前釋放，已扣的次數不退還；一回合內的工具階段與整理階段只扣一次；沒有金鑰、手動編輯的驗證呼叫與後端驗證失敗都不扣額；自動生成回應不帶 `X-User-Remaining`／`X-Global-Remaining`；額度或並行被拒時請求仍回 200，原因放在 `ai_error`，只有 HTTP 自動生成限流（`HTTP_DRAFT_LIMIT`）會回 429
- 每日計數以台北時間（UTC+8）00:00 重置；跨午夜仍保留冷卻與執行中的租約；自動生成額度用盡時，可在後端日誌 `ticket.draft.evaluated` 的 `aiError` 與 `ticket.draft.ai.failed` 查看原因
- 配額、冷卻、租約、登入失敗與 HTTP 計數在 local 與 production 都只使用單程序記憶體（LIMIT_STORE 預設且只接受 memory），不寫入需求單的 SQLite 檔；重啟或管理重置後配額及登入失敗計數歸零，不能作為永久費用上限；重建後端容器或換機同樣會清空這些計數；不要用反覆重啟作為課堂清額的操作
- HTTP 層限制各自使用有界單程序記憶體（`HTTP_RATE_MAX_KEYS`，預設 2048），滿載回 503 `SERVICE_BUSY`；被 HTTP 限流拒絕的請求不扣額度，也不呼叫 AI；多個 instance 各自計數；`src/middleware/rateLimiter.js` 以 express-rate-limit 建立六個一般 middleware，各有獨立的有界記憶體儲存：`/api` 入口 IP 限流、登入總請求限流、需求單送出／簽核／轉單／取消（與人資假別調整）的帳號限流、部門名單（與需求類型清單）的帳號限流、需求單查詢（含已完成與假別時數）的帳號限流、自動生成的帳號限流
- IP 層限制（一般入口、登入總請求、管理路由的獨立 IP 視窗）都在 JSON 本文解析之前執行，本文格式錯誤（400）、過大（413）或格式不支援（415）的請求同樣計數；帳號層限制在憑證驗證之後執行；需求單、部門、需求類型、`/api/me` 與 `/api/leave` 的路由先驗證憑證與 USER 角色，再套用各自的帳號限流，最後才呼叫處理器；帳號層只採用驗證後的 `req.user.userID`
- 來源 IP 一律採 Express 判定的 `req.ip`（IP 登入保護只相信它），由 `TRUST_PROXY` 決定信任幾層代理，格式與啟動驗證見 [backend/README.md](../backend/README.md)；目前只有 Caddy 一層代理且後端不發布 port，Compose 使用 `TRUST_PROXY=1`，更換拓撲須重新驗證
- 獲准後的成功回應帶 `X-User-Remaining` 與 `X-Global-Remaining` 標頭；任何帶等待時間的拒絕帶 `Retry-After` 標頭，值與 `error.retry_after` 相同，都是實際剩餘的整數秒；HTTP 超限維持 429 `RATE_LIMIT_EXCEEDED` 與既有的 JSON 格式

## 3. 需求單 API（已實作）

本節依《開發規格書 v1.0.3》的「部門設定檔」與「需求單 API」實作，並依後續需求加入帳號（SQLite）、需求單 SQLite 儲存、查詢與簽核端點，以及「自動生成」對話、設定驅動的需求類型（請假申請、設備申請、一般需求）與假別時數 API（第 3.15～3.18 節）。所有端點都需要 `Authorization: Bearer <token>`；部門、需求類型、工作單、自動生成與假別時數 API 只允許 USER，ADMIN 一律回 403，錯誤格式見第 4 節。「送達」不會實際通知任何人；送達部門的成員可在狀態追蹤頁看到待簽核的需求單並簽核或退回，提單人可追蹤狀態。

### 3.1 部門設定檔 `backend/data/departments.json`

部門陣列，每個部門一筆，欄位一律用英文；後端啟動時一次讀入並驗證，修改後須重啟；目前定義八個部門：資訊管理一部（預設部門）、資訊管理二部、人力資源部、總務與硬體組、財務部、採購部、法務部、資訊管理三部（AI 宣導、部署、教育訓練與發展）；每個部門至少要有一個一般帳號，AI 判斷送達的需求單才有人能簽核，目前每個部門都有兩個一般帳號，請假也都有同部門的代理人可選：

| 欄位 | 型別 | 必填 | 規則 |
| --- | --- | --- | --- |
| `id` | string | 是 | 部門的穩定識別碼，全檔唯一；AI 回覆時（需求單判斷與自動生成）也用它指定部門 |
| `name` | string | 是 | 部門名稱，是需求單最後要送到的業務單位 |
| `type` | string | 否 | 部門屬性標籤；缺漏時視為空字串，前端不顯示標籤 |
| `duty` | string | 是 | 一段話說明部門處理哪些事；交給 AI，也顯示在「各部門業務範圍」視窗 |
| `business` | string[] | 是 | 代表部門業務的關鍵字詞；AI 用來比對主題與內容 |

處理人不寫在部門設定檔：每個部門可被指定的處理人就是該部門啟用中的一般帳號（見 3.6 節），`GET /api/departments` 會自動合併；設定檔若仍含 `handlers` 欄位會啟動失敗，提示改由資料庫的帳號決定；預設部門：`business` 含「IT資訊服務台」的部門，接收對不到部門的需求單；設定檔必須恰有一個預設部門，否則啟動失敗；JSON 語法錯誤、必填欄位缺漏或型別不符、id 重複時啟動失敗，錯誤訊息只列出位置與原因；Docker 部署時的現象是 backend 一啟動就結束、日誌沒有 `storage.ready`、訊息提到部門設定檔；排查 image 內的 `data/departments.json` 是否存在且格式正確，修正後重新建置 backend image

### 3.2 `GET /api/departments`

取得部門與處理人名單，不呼叫 AI、不扣額度、不計入冷卻。成功回 HTTP 200（帶 `Cache-Control: no-store`），內容直接取自部門設定檔：

```json
{
  "departments": [
    {
      "id": "dept-it-1",
      "name": "資訊管理一部",
      "type": "資訊",
      "duty": "處理各部門有關網路連線相關、VPN 連線申請等，並擔任 IT資訊服務台",
      "business": ["VPN", "防火牆", "IT資訊服務台"],
      "handlers": [
        { "id": "racky.huang", "name": "racky.huang" }
      ]
    }
  ]
}
```

範例的 `duty`、`business` 為節錄；資訊管理一部的 ADMIN 帳號 `alex.admin` 不列入 `handlers`；`handlers` 是該部門 role 為 USER 的登入帳號（`id` 與 `name` 都是帳號名稱，沒有職稱欄位），沒有一般帳號的部門回空陣列；`type` 缺漏時回空字串；前端：部門或處理人缺少 `id` 或 `name` 時整份名單視為格式不正確；`business` 中不是文字的項目略過；提出需求單頁在進入頁面時載入這份名單，只用來產生「各部門業務範圍」視窗的卡片，沒有處理人的部門也列出；視窗寬度、載入失敗時的提示，以及提出需求單頁不能指定處理人（頁面層級的選單與視窗內的指定處理人都已移除）見第 3.18 節

### 3.3 `POST /api/tickets`

請求欄位：

| 欄位 | 型別 | 必填 | 規則 |
| --- | --- | --- | --- |
| `subject` | string | 是 | 去除首尾空白後 1～100 個 Unicode code points；不合規定回 400 `INVALID_PAYLOAD`（「subject 必須是 1 到 100 字元的非空白字串」） |
| `content` | string | 是 | 去除首尾空白後 1～2000 個 Unicode code points（「content 必須是 1 到 2000 字元的非空白字串」） |
| `handler_id` | string 或 null | 否 | 指定處理人的 id，即同事的帳號名稱（取自 GET /api/departments 的 handlers[].id）；null、省略或空字串代表不指定；有值但不是啟用中且所屬部門存在的 USER 帳號（包含指定 ADMIN）回 400（「指定的處理人不存在」）；不是字串或 null 回 400（「handler_id 必須是字串或 null」）；只帶 `department_id`（沒有 `form`）時必須屬於送達部門（「指定的處理人不屬於「{部門}」」）；帶 `form` 時依需求類型定義的 `handler` 設定：沒有這項設定就不接受 `handler_id`，有值一律回 400「「{類型名稱}」不提供指定處理人」，目前所有類型都沒有這項設定（`src/services/requestTypes/workflow.js` 的 `submissionHandler`）；有設定時必須屬於送達部門，`handler.not_self` 為 true 時另不能是提單人本人（「指定處理人不能是提單人本人」） |
| `form` | object 或 null | 否 | 「自動生成」確認的需求類型表單 `{ id, version, fields }`（第 3.15、3.16 節）；null 或省略代表沒有。有值時依類型定義的 `workflow.route` 處理：`FORM`（類型有固定部門，忽略 `department_id`）或 `DEPARTMENT`（類型沒有固定部門，必須同時帶 `department_id`） |
| `department_id` | string 或 null | 否 | 「自動生成」對話確認的處理部門（類型沒有固定部門時）；null、省略或空字串代表沒有；不是字串或 null 回 400（「department_id 必須是字串或 null」），部門不存在回 400（「指定的部門不存在」）；帶 `form` 且類型沒有固定部門卻缺少時回 400（「這個需求類型需要指定處理部門（department_id）」） |

提單人由後端依憑證決定，本文不帶 `userID`；多餘欄位忽略；本文上限 16 KB。

前端使用方式（已實作）：提出需求單頁一律以「自動生成」套用的結果送出，帶 `form`，類型沒有固定部門時另帶 `department_id`；2026-11-02 起提出需求單頁不能指定處理人，`handler_id` 一律不送；沒有套用就不能送出；送出前主題與需求內容一起檢查（長度規則同上表），錯誤顯示在欄位下方，並把焦點移到第一個有錯的欄位；頁面不再送出只有 `subject`、`content`（AI 判斷部門）或只帶 `handler_id`（route `HANDLER`）的請求，這兩條路徑在後端仍保留、規則如下文，API 用戶端照常可用

帶 `form` 時的驗證（`src/services/requestTypes/workflow.js`，依序；規則全部來自需求類型定義檔，程式不認得特定類型）：

1. `form` 不是物件回 400（「form 必須是物件」）；`form.id` 不是現有需求類型回 400（「找不到指定的需求類型」）；`form.version` 與目前定義版本不同回 409 `FORM_VERSION_CHANGED`（「需求類型的定義已更新，請重新按「自動生成」確認」）。
2. `form.fields` 可省略；有值時必須是物件，鍵只能是這個類型的欄位、值必須是字串，長度上限為 500 字（text 欄位的 `max_length` 較大時以它為準）（400「form.fields 只能包含這個需求類型的欄位」「form.fields 的值必須是字串」「form.fields.{key} 最多 N 字元」）；`self` 欄位（例如請假人、申請人）一律由後端填入目前帳號，請求帶的值忽略。
3. 送達部門：類型有固定部門時為該部門；否則必須帶存在的 `department_id`（見上表）；接著驗證 `handler_id`（見上表）；類型定義的 `department_id` 是固定送達部門的 id（必須存在於部門設定檔），寫 null 表示由對話決定部門，此時定義必須有 `department: { options_tool, min_confidence }`：部門候選來源（必須是能提供部門選項的工具，目前為 `department_directory`）與 AI 信心分數門檻（0～100 的整數，達到才採用 AI 判斷的部門，否則請使用者選）；`department_id` 有值時不可出現 `department`（定義格式見第 3.15 節）
4. 在同一筆 IMMEDIATE 寫入交易內以 `submit` 階段重新驗證（規則與自動生成相同，第 3.16 節）：缺必填回 400「表單還缺少：{欄位名稱}」；格式或規則不符回 400 並附第一個錯誤訊息（例如「代理人必須與請假人同部門」「這位同事在此期間也有請假，不能擔任代理人」「請假期間不可跨年度，請分開申請」「數量不可大於 50」「需要日期不可早於今天」）。
5. 後端依定義的 `render.lines` 重新產生固定文字（`rendered_content`），`content` 必須包含這段文字（換行統一為 `\n` 後比對），否則回 400「需求內容與表單資料不一致，請重新按「自動生成」確認」；使用者可在固定文字前後補充說明；這條規則適用所有類型（包含一般需求）；送出時若頁面提示需求內容必須保留固定格式文字，或得到「需求內容與表單資料不一致」或 409，先確認套用後是否改動了固定文字，重新按「自動生成」確認後再套用
6. 執行定義中 `on` 含 `submit` 的檢查，依 `checks` 的順序取第一個失敗，以定義的 `error.code` 與 `error.message` 回 409（請假：先 `LEAVE_BALANCE_INSUFFICIENT`「假別剩餘時數不足」，再 `LEAVE_OVERLAP`「這段時間已有請假單」；2026-11-16 起請假不再檢查提早提出，事假、特休改成建議至少提早 1 個工作天提出，不擋送出），通過才寫入；送出不改變剩餘時數（剩餘只由年度額度與人資調整決定），因此同一人的多張待簽核請假單各自只和目前剩餘比較；定義的 `error` 為 `{ code, message }`（代碼為大寫英數與底線），送出或核准失敗時以它回 409，自動生成畫面也顯示這段訊息

成功一律回 HTTP 200：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `ticket_id` | string | `TK-` 加 UUID，由後端每次產生 |
| `route` | string | `FORM`（帶 `form` 且類型 `workflow.route` 為 `FORM`，送達類型固定部門；目前為請假、打卡補登、VPN 申請、報修、設備申請、採購申請）、`HANDLER`（有指定處理人）、`DEPARTMENT`（AI 判斷出部門且信心分數達 75；或帶 `department_id`、或帶 `workflow.route` 為 `DEPARTMENT` 的 `form`，部門由自動生成對話確認）、`FALLBACK`（對不到部門，送預設部門） |
| `department` | string | 送達的部門名稱；`FORM` 為類型固定部門，`HANDLER` 為處理人所屬部門，`FALLBACK` 為預設部門 |
| `handler` | object | `HANDLER` 一定出現；`FORM` 與帶 `department_id` 的 `DEPARTMENT` 有指定處理人時出現：`{ name }`，name 為處理人的帳號名稱 |
| `basis` | string | 判斷依據，只有 `DEPARTMENT` 與 `FALLBACK` 出現；去空白並依共用標點規範把「。」改為「；」或刪除（見第 3.16 節「輸出整理」）後最多 200 字，空字串時省略；帶 `department_id` 時固定為「依 AI 對話確認送達」 |
| `source` | string | 只有自動生成確認部門的 `DEPARTMENT`（帶 `department_id`）出現，固定為 `draft` |
| `form` | object | 只有 `FORM` 出現：`{ id, version, name, computed }`；`computed` 為定義 `computations` 的結果物件（請假為 `{ minutes }`，例如 `{ "minutes": 420 }`；沒有計算的類型如設備申請為 `{}`）。舊版回應的 `year` 已移除 |
| `status` | string | 新單一律為 `PENDING`（待簽核） |

範例一（指定處理人）：

```json
// 請求
{ "subject": "VPN 帳號申請", "content": "新進同仁需要 VPN 連線權限", "handler_id": "racky.huang" }
// 回應
{ "ticket_id": "TK-123e4567-e89b-42d3-a456-426614174000", "route": "HANDLER", "department": "資訊管理一部", "handler": { "name": "racky.huang" }, "status": "PENDING" }
```

範例二（由 AI 判斷）：

```json
// 請求
{ "subject": "ERP 報表權限", "content": "財務部需要新增 ERP 報表的檢視權限", "handler_id": null }
// 回應
{ "ticket_id": "TK-9b2f6c1e-5d3a-4e8b-8f21-0a7c4d9e1b35", "route": "DEPARTMENT", "department": "資訊管理二部", "basis": "需求提到 ERP 報表權限，屬於資訊管理二部的 ERP 業務", "status": "PENDING" }
```

範例三（自動生成確認的請假單；`content` 為自動生成套用的固定文字，數值僅示意）：

```json
// 請求
{
  "subject": "12/1 請特休",
  "content": "[請假人]: racky.huang\n[請假日期]: 2026-12-01（週二）\n[請假起始時間]: 09:30\n[請假截止時間]: 17:30\n[假別]: 特休\n[請假時數]: 7 小時 0 分鐘\n[代理人]: kevin.ho\n[備註]: 無",
  "handler_id": null,
  "form": { "id": "leave", "version": 2, "fields": { "leave_type": "特休", "start_at": "2026-12-01T09:30", "end_at": "2026-12-01T17:30", "agent": "kevin.ho", "note": "" } }
}
// 回應
{ "ticket_id": "TK-…", "route": "FORM", "department": "人力資源部", "form": { "id": "leave", "version": 2, "name": "請假申請", "computed": { "minutes": 420 } }, "status": "PENDING" }
```

範例四（自動生成確認的一般需求：`general` 的 `workflow.route` 為 `DEPARTMENT`，`form` 與 `department_id` 一起送出；後端比對固定文字後保存為 route `DEPARTMENT`，不保存 `form`，只保存 `request_type: { "id": "general", "version": 2 }` 供簽核與轉單規則使用）：

```json
// 請求
{ "subject": "座位調整", "content": "[需求說明]: 想把座位從 3F 走道旁調到靠窗的位置\n[處理部門]: 總務與硬體組", "handler_id": null,
  "form": { "id": "general", "version": 2, "fields": { "description": "想把座位從 3F 走道旁調到靠窗的位置" } }, "department_id": "dept-ga-1" }
// 回應
{ "ticket_id": "TK-…", "route": "DEPARTMENT", "department": "總務與硬體組", "basis": "依 AI 對話確認送達", "source": "draft", "status": "PENDING" }
```

範例五（舊的寫法：只帶 `department_id`、沒有 `form`，仍然接受，但不比對固定文字）：

```json
// 請求
{ "subject": "座位調整", "content": "[需求說明]: 想把座位從 3F 走道旁調到靠窗的位置\n[處理部門]: 總務與硬體組", "handler_id": null, "department_id": "dept-ga-1" }
// 回應
{ "ticket_id": "TK-…", "route": "DEPARTMENT", "department": "總務與硬體組", "basis": "依 AI 對話確認送達", "source": "draft", "status": "PENDING" }
```

處理順序：HTTP IP 限流 → 解析 JSON → ① 驗證憑證（並確認為 USER，之後套用帳號 HTTP 限流 `HTTP_TICKET_LIMIT`）→ ② 檢查 `subject`、`content`、`handler_id` 型別 → 帶 `form` 時依上方規則驗證並保存（route 依類型定義為 `FORM` 或 `DEPARTMENT`，不呼叫 AI、不扣額度）；否則檢查 `department_id` 型別，有值時驗證部門與處理人並保存（route `DEPARTMENT`，`judgement` 為 `{ source: 'draft', ai_department_id, confidence_score: null, basis: '依 AI 對話確認送達', model: null }`；後端不保存對話，不採信用戶端送來的分數與模型，不呼叫 AI、不扣判斷額度）→ ③ 查指定處理人（找到即保存為待簽核並回傳 `HANDLER`，不扣額度、不呼叫 AI）；沒有指定處理人時 → ④ 預扣用量與租約（見 2.2，成功時回應帶 `X-User-Remaining`、`X-Global-Remaining`）→ ⑤ 由 `src/services/ai/providers.js` 選定的判斷器（`ticketJudge.js` 或 `ticketJudgeClaude.js`）呼叫 AI 一次（期限：沒有備援時 15 秒；有備援時主要供應商 6 秒＋備援 12 秒，見第 1 節「AI 供應商」；Gemini 為 temperature 0.2、thinkingLevel LOW、maxOutputTokens 2048，Claude 為適應式思考、effort low、max_tokens 2048；輸入為 `{ ticket: { subject, content }, departments: [{ id, name, duty, business }] }`，不送處理人；結構化輸出 `department_id`（字串或 null）、`confidence_score`（0～100 整數）、`basis`（字串））→ ⑥ 驗證與分流（`department_id` 在設定檔內且分數 >= 75 為 `DEPARTMENT`，否則 `FALLBACK`；格式異常回 500「AI 回應格式異常，請稍後再試」）→ ⑦ 保存需求單（失敗回 503 `TICKET_STORE_UNAVAILABLE`）→ ⑧ 回應並釋放租約；上游 429 轉成 429 `RATE_LIMIT_EXCEEDED`，其他上游錯誤與逾時轉成 500 `SERVER_ERROR`；已扣的額度不退還；這條流程不使用向量檢索

### 3.4 需求單儲存 SQLite `backend/storage/helpdesk.db`（`DATABASE_FILE`）

所有需求單（指定處理人與 AI 判斷都包含）保存在單一 SQLite 檔（better-sqlite3 13.0.3；預設 `backend/storage/helpdesk.db`，可用 `DATABASE_FILE` 指定其他絕對路徑），同目錄另有 `-wal`、`-shm` 檔；上層目錄必須已存在，服務不會自動建立（否則 `DIRECTORY_MISSING`）；新資料庫檔在 SQLite 開啟前先以 600 權限建立，之後產生的 `-wal`、`-shm` 從一開始就沿用 600；每張需求單以完整 JSON 文件存成一列，含狀態與簽核紀錄，讀取依建立順序還原，欄位與順序和下表相同；API 請求、回應結構與驗證規則不因改用 SQLite 而改變；`backend/data/` 底下提交 Git 的只有規則設定檔（部門 `departments.json` 與需求類型資料夾 `requestTypes/`）；執行後產生的資料庫、`-wal`、`-shm` 檔，以及還原保留的 `*.db.before-restore-*`、還原暫存檔 `*.db.restore-tmp`、匯出的 `tickets*.json` 與舊版 `tickets.json` 都含需求單原文，預設放在 `backend/storage/`（匯出時輸出路徑也指定到這裡），不得提交 Git，也排除於 Docker build context 與 image（`.gitignore` 的 `backend/storage/*` 只保留 `.gitkeep`，根目錄的 `.dockerignore` 與 `backend/.dockerignore` 排除整個 storage 目錄）

- 寫入資料庫的只有使用者或維運人員的操作：提單人送出（`tickets` 新增一列）、送達部門的簽核、退回、轉單與取消（改寫那一列需求單）、管理員的全站清除，以及維運腳本；「自動生成」與 AI 判斷部門、AI 工具（`colleagues`、`my_leave_balance`、`department_directory`）都只讀取（SELECT），`calendar_busy`、`calendar_events` 只讀 Google 行事曆，`policy_lookup` 只讀規章檔，AI 的輸出只會填進畫面上的欄位，不會寫入任何資料表；簽核也只改變需求單本身，不會改動額度資料；本系統沒有寫入額度的 API，額度的扣除與調整由人資在公司既有的系統處理，不在本系統
- 結構版本 8（目前版本，`SCHEMA_VERSION = 8`）：以 `PRAGMA user_version` 依序遷移，`application_id` 為 `HDK1`，每一步遷移與版本更新在同一筆 IMMEDIATE 交易內，失敗整步回滾；已發布的遷移不再修改，只能往後新增；版本 1～7 的資料庫在啟動時依序就地升級到目前版本；改為設定驅動需求類型時沒有改變結構版本（仍為 3，沒有遷移，既有需求單不變）
  - 版本 1：`tickets(seq INTEGER PRIMARY KEY, ticket_id TEXT UNIQUE, document TEXT CHECK (json_valid(document)))` 與 `meta(name, value)`，皆為 STRICT。
  - 版本 2：`employees(username PRIMARY KEY, display_name, employee_no UNIQUE, hire_date, active DEFAULT 1)`、`leave_entitlements(username REFERENCES employees, leave_type CHECK IN ('事假','病假','特休'), year, granted_minutes CHECK >= 0, PRIMARY KEY (username, leave_type, year))`、`leave_adjustments(id INTEGER PRIMARY KEY, username, leave_type, year, delta_minutes, reason, by_user_id, at)` 與索引 `leave_adjustments_lookup(username, year, leave_type)`，皆為 STRICT
  - 版本 3：`accounts(username TEXT PRIMARY KEY CHECK 全小寫「名.姓」, department_id TEXT NOT NULL, role TEXT NOT NULL CHECK IN ('USER','ADMIN') DEFAULT 'USER', active INTEGER NOT NULL DEFAULT 1, created_at, updated_at)` STRICT、索引 `accounts_department(department_id, role, active)`、禁止刪除帳號的觸發器；`employees` 依 SQLite 建議步驟重建為 `employees(username PRIMARY KEY REFERENCES accounts, display_name, employee_no UNIQUE, hire_date)`（移除 `active`，啟用狀態只看 `accounts.active`），並以觸發器拒絕替管理員建立員工資料；重建時在交易外暫時關閉 `foreign_keys`，提交前以 `foreign_key_check` 確認；版本 2 已有員工時，依示範名冊替每位員工建立帳號（部門取名冊同名帳號、沿用 `employees.active`）並補上名冊的管理員；有員工不在名冊時整步回滾，以 `PERSONNEL_UNMAPPED` 拒絕啟動並記錄 `storage.failed`（reason `PERSONNEL_UNMAPPED`）；升級到版本 3 時額度、人資調整與需求單都不變
  - 版本 4（已由版本 5 移除，升級時仍會先經過這一步）：`leave_log(id INTEGER PRIMARY KEY, at, event CHECK IN ('SUBMITTED','APPROVED','REJECTED','CANCELLED','ADJUSTED','GRANTED'), username, leave_type CHECK IN ('事假','病假','特休'), year, minutes, start_at, end_at, remaining_before_minutes, remaining_after_minutes, ticket_id, type_id, adjustment_id, by_username, comment, source CHECK IN ('live','backfill'))` STRICT 與索引 `leave_log_employee(username, year, leave_type, id)`、`leave_log_ticket(ticket_id)`，為請假額度異動紀錄，每次送出、簽核、退回、取消、人資調整與年度額度變更各記一列：
    - 欄位：`at` 為異動時間（UTC ISO）；`minutes` 為本次分鐘數（請假為請假時數，`ADJUSTED`、`GRANTED` 為增減的額度，可為負）；`remaining_before_minutes`／`remaining_after_minutes` 為異動前後的剩餘（額度＋調整－已核准－待簽核）；需求單事件另有 `ticket_id`、`type_id` 與請假起訖 `start_at`／`end_at`（沒有 `form.ledger` 快照的版本 1 舊單在服務中簽核、退回或取消時，起訖為空），人資調整另有 `adjustment_id`；`by_username` 為操作者，`comment` 為簽核備註、退回或取消原因、調整原因，`GRANTED` 則是「年度額度 X → Y 分鐘」
    - 事件：送出（`SUBMITTED`，剩餘減少）、簽核（`APPROVED`，待簽核轉為已使用，前後相同）、退回與取消（`REJECTED`、`CANCELLED`，時數還回去）由 `dataStore` 的 `insert`／`update` 與需求單寫入在同一筆交易內記錄；人資調整（`ADJUSTED`）由 `addLedgerAdjustment` 記錄；`scripts/personnel.js grant` 改年度額度時記 `GRANTED`（操作者為 `scripts/personnel.js`，前後剩餘在同一筆交易內即時計算）；轉單不改變時數，不記錄；示範名冊寫入的額度不另記一列
    - 升級回填：升級到版本 4 時，依時間順序重播既有請假單的歷程與 `leave_adjustments` 回填（`source` 為 `backfill`；沒有 `form.ledger` 快照的版本 1 請假單依 `leave_type`、`computed.minutes`、年度（`computed.year`，沒有時取 `start_at` 的年度）與起訖 `start_at`／`end_at` 回填）；年度額度沒有變更歷史，重播全程以目前的額度計算，升級前曾以 `grant` 改過額度時，回填列的前後剩餘以目前額度為準；需求單、額度與人資調整都不變
  - 版本 5：`DROP TABLE leave_log`（連同兩個索引）；需求單的送出與簽核不再寫入任何額度相關資料表，額度只由人資登錄；需求單、額度與人資調整都不變；`scripts/leave-log.js` 已刪除
  - 版本 6：`DROP TABLE leave_adjustments`（連同索引 `leave_adjustments_lookup`）；額度的扣除與調整由人資在公司既有的系統處理，不在本系統，本系統只保留年度額度 `leave_entitlements`；需求單與年度額度都不變
  - 版本 7：`ALTER TABLE accounts ADD COLUMN department_name TEXT NOT NULL DEFAULT ''`，在 `accounts` 加上所屬部門的中文名稱（版本 8 移到 `department_id` 旁邊），方便直接檢視資料庫；這個欄位只供顯示，程式判斷部門一律用 `department_id`。每次開啟資料庫時（寫入示範名冊之後）在一筆 IMMEDIATE 交易內依部門設定檔同步（`personnel.js` 的 `syncAccountDepartmentNames`：名稱不同才更新、不改 `updated_at`，部門已不在設定檔時為空字串；有更新時記錄 `storage.department_names.synced`（`accounts` 筆數）），`scripts/personnel.js` 的 `add`、`set-department` 也在同一筆交易內同步，因此部門設定檔改名後重新啟動服務即更新
  - 版本 8：人員資料改以員工編號 `employee_no` 關聯（`username` 只是登入名稱，可能因同名或改名而變動，員工編號才是人資的穩定識別碼）。依 SQLite 建議步驟在交易外暫時關閉 `foreign_keys` 後重建三張表、維持原本的寫入順序，提交前以 `foreign_key_check` 確認：`employees(employee_no TEXT PRIMARY KEY, display_name, hire_date)`（不再存 `username`）；`accounts(username PRIMARY KEY, employee_no UNIQUE REFERENCES employees, department_id, department_name, role, active, created_at, updated_at, CHECK (role = 'USER' OR employee_no IS NULL))`，一般帳號以 `employee_no` 連到自己的員工資料、管理員必須為 NULL，`department_name` 移到 `department_id` 旁邊，並重建索引 `accounts_department` 與禁止刪除帳號的觸發器（原本的 `employees_not_admin` 觸發器由上述 CHECK 取代）；`leave_entitlements(employee_no REFERENCES employees, leave_type, year, granted_minutes, PRIMARY KEY (employee_no, leave_type, year))`。程式仍以帳號辨識使用者：查詢員工資料與額度時以 `accounts.employee_no` 串回帳號（額度表允許清單的 `ownerByUsername` 子查詢）；已送出的需求單仍以帳號記錄提單人，不改寫
  - `meta` 另存外部服務連接資料，不升版（仍是版本 8）：名稱 `connector_user:{帳號}:{連接器 id}` 與 `connector_setting:{連接器 id}`，值的格式、讀取規則與降版測試見第 3.19 節
  - `meta` 另存管理員同步的假日，不升版：固定名稱 `holiday_calendar`，全部年度放在同一筆 JSON，格式見第 3.20 節
  - 人員名冊寫入：開啟資料庫時，只有 `accounts` 為空（全新資料庫、版本 1 升級或版本 2 沒有員工）才在同一筆 IMMEDIATE 交易內寫入一次示範名冊（依序寫入員工、帳號（一般帳號帶員工編號）與 2026／2027 額度）；因此全新資料庫第一次啟動時（本機為 `backend/storage/helpdesk.db`，Docker 為 volume 內的 `/app/storage/helpdesk.db`）會建立結構版本 8，並寫入 16 組一般帳號、管理員、假員工與假別額度；已有任何帳號時永遠不再寫入；之後的人員調整與年度額度用 `scripts/personnel.js`（第 3.6 節）
  - 剩餘額度不另存使用量，每次由通用額度帳（ledger，`dataStore` 的 `withLedger`、`ledgerBalances` 與交易內的 `ledgerOverlaps`、`ledgerBusy`）以唯讀查詢計算：某員工某類別某期間的剩餘 = 定義 `ledger.entitlement_table` 指定的額度表（只能是 `database.js` 的程式允許清單 `LEDGER_TABLES` 內的表，目前只有 `leave_entitlements`；額度表的欄位寫死在程式，新增一種額度表需要改程式）的年度額度；需求單不從剩餘扣除，額度的扣除與調整由人資在公司既有的系統處理，不在本系統；另列出該員工同一需求類型（`form.id` 相同）的需求單中狀態為 `PENDING`（pending）與 `APPROVED`（used）、同類別同期間的數量總和作為參考；已退回與已取消的單不計；需求單的類別、數量與期間優先取自送出時保存的 `form.ledger`（`{ category, amount, period, start, end }`）；沒有這份快照的舊版請假單（版本 1）改取 `form.fields` 的類別欄位（`leave_type`）、`form.computed` 的數量（`minutes`）與期間欄位（`start_at`）的年度；以請假為例：剩餘 = `granted_minutes`，同假別同年度待簽核與已核准請假單的分鐘數只列為參考；期間重疊以既有單的起點 < 新終點且終點 > 新起點判定（起訖同樣優先取 `form.ledger.start`／`end`），只看待簽核與已核准
- 開啟時先檢查檔案身分與結構版本，通過後才寫入任何 PRAGMA 或套用遷移：`application_id` 不是 `HDK1` 的檔案，除非是完全空白的新檔（application_id 0、user_version 0、沒有任何結構物件），一律以 `FOREIGN_DATABASE` 拒絕，因此 `DATABASE_FILE` 誤指到其他程式的 SQLite 檔時不會被改動；結構版本比自身支援的新則以 `SCHEMA_TOO_NEW` 拒絕，因此舊版 image 無法開啟新版結構；通過後連線設定 `journal_mode=WAL`、`synchronous=NORMAL`、`foreign_keys=ON`、busy timeout 5000 ms、`secure_delete=ON`
- 並行設計：前端不直接接觸 SQLite，所有讀寫都經由後端 HTTP API，進入單一後端程序內 `dataStore` 單例持有的唯一連線（啟動時於監聽前開啟）；better-sqlite3 為同步 API，每個操作在事件迴圈上以一筆完整交易執行完畢，彼此不會交錯，因此只有一個寫入者，不需要另外排隊；WAL 模式讓維護腳本（`db-backup.js`、`export-tickets-json.js`）以各自的唯讀連線同時讀取，不阻擋 API；還原（`db-restore.js`）必須先停止後端；查詢、簽核、轉單與取消都經 `dataStore.js` 讀寫這個資料庫，簽核與轉單的類型規則由 `workflow.js` 依定義判斷；只適用單一程序，不支援多副本或 PM2 cluster 等多程序部署，多個 instance 不會共用資料，因此主機更新、Docker 更新與應用程式部署可能短暫中斷，安排在課後
- 每個操作都是完整交易；更新在同一交易內讀取、修改並寫回，修改被拒絕（例如 409、403）時整筆回滾；新增寫入失敗不會留下該筆，呼叫端重送不會出現重複的需求單；資料庫無法開啟或 SQLite 錯誤回 503 `TICKET_STORE_UNAVAILABLE`，日誌 `tickets.store.unavailable`（error）只記錄 operation（load／persist）與 errorCode（SQLite 代碼，或開啟時的固定代碼如 `FOREIGN_DATABASE`、`SCHEMA_TOO_NEW`），不記錄需求單內容或底層錯誤訊息；排查 503 時看這兩個欄位，檢查 `/app/storage` 與 `helpdesk.db`、`-wal`、`-shm` 是否屬於 `node`、磁碟是否已滿，不要手動修改或刪除資料庫檔；管理頁「需求單資料庫」顯示無法讀取時，監測其餘部分仍會更新，依同樣方式排查
- 啟動時在開始監聽前開啟資料庫並套用遷移，再依 `meta` 的匯入紀錄（marker）檢查舊版 JSON 檔 `TICKETS_FILE`（預設 `backend/storage/tickets.json`；現在只代表匯入來源，執行中的服務不寫入）；匯入在單一交易內依原陣列順序寫入、讀回逐筆比對，並在 `meta` 記錄 sha256 與筆數；容許 UTF-8 BOM，原檔不修改、不刪除，保留作為回滾來源；讀取匯入紀錄、判斷與寫入都在同一筆 IMMEDIATE 交易內；匯入前的任何失敗都記錄 `storage.failed` 並以結束碼 1 結束，不會以空資料或部分資料提供服務；判斷規則：
  - 只有完全沒有匯入紀錄（marker 不存在）時，啟動才會自動匯入存在的舊檔（`imported`）；此時資料庫已有需求單則以 `LEGACY_CONFLICT` 拒絕啟動（見下方匯入前驗證），不是略過
  - 沒有舊檔：沒有任何紀錄（新主機或新 volume 第一次啟動）時寫入 `{ source: 'none' }` 紀錄並回報 `no-legacy-file`；之後的啟動因已有紀錄而回報 `already-imported`；新主機第一次啟動的 `storage.ready` 為 `no-legacy-file`、`seededAccounts` 17、`seededEmployees` 16、`seededEntitlements` 96，之後的啟動為 `already-imported`、三個 seeded 欄位為 0；Docker volume 內沒有舊檔時同樣如此，不會自動搬入本機既有的需求單；升級前在舊版容器找不到 `tickets.json`（例如 `cp` 提示找不到檔案）表示舊版從未寫入需求單，升級後記為 `no-legacy-file`
  - 舊檔存在但無法讀取（例如 EACCES、EISDIR）：已有任何紀錄（含 `none`）時回報 `legacy-unreadable`，只警告、服務照常啟動；沒有任何紀錄時以 `LEGACY_UNREADABLE` 拒絕啟動。
  - 已實際匯入過（紀錄來源為 tickets.json）：原檔內容相同為 `already-imported`；原檔被修改為 `legacy-changed`（警告、不合併）；原檔已移除為 `already-imported`；因此匯入後不要修改或刪除 volume 內的 `tickets.json`，改動後啟動只記錄 `storage.legacy_warning` 並沿用資料庫；回滾到 JSON 版 image 之後再升級回 SQLite 版時同理，資料庫已有匯入紀錄，只記錄 `storage.legacy_warning`（`legacy-changed`；原本沒有舊檔、紀錄為 `none` 時為 `legacy-appeared`）並沿用資料庫，不會自動合併回滾期間的資料
  - 紀錄為 `none` 之後才出現的 `tickets.json`：不論資料庫是否已有需求單，啟動一律回報 `legacy-appeared` 並發出警告，不自動匯入也不合併（避免管理重置清空後重啟又把過期的舊單匯回）；確認要匯入時只能執行 `node scripts/import-legacy-tickets.js --import-late`：先驗證舊檔（不符時以 `LEGACY_INVALID` 拒絕），通過後需求單資料表為空時才匯入，並在同一筆交易內以 tickets.json 紀錄取代 `none` 紀錄；資料表不是空的時以 `LEGACY_CONFLICT` 拒絕；拒絕時不改動資料；正式匯入在單一 IMMEDIATE 交易內完成，建議在維護時段執行（指令見第 3.13 節）
  - 匯入前驗證（自動匯入與 `--import-late` 相同），不符時以 `LEGACY_INVALID` 拒絕，錯誤只指出索引與欄位名稱、不輸出欄位值：不是有效 JSON、不是陣列、某筆不是物件；`ticket_id` 缺少、不是非空白字串、前後含空白或重複；`created_at`、`updated_at`、`subject`、`department_id`、`department_name` 不是非空白字串；`status` 不是 `PENDING`／`APPROVED`／`REJECTED`／`CANCELLED`；`requester` 不是物件或 `requester.user_id` 不是非空白字串；`history` 不是陣列；`decision` 不是 null 或物件（物件含 `at` 時 `at` 必須是非空白字串，缺少 `decision` 欄位也視為不符）。舊檔存在、沒有任何匯入紀錄，但資料庫已有需求單時以 `LEGACY_CONFLICT` 拒絕啟動，不合併。
- 成功時記錄 `storage.ready`，legacy-changed、legacy-appeared、legacy-unreadable 另記錄警告 `storage.legacy_warning`，兩者的欄位見 [backend/README.md](../backend/README.md)；任何失敗記錄 `storage.failed` 並以結束碼 1 停止，不開始監聽：`reason` 為固定代碼 `NODE_TOO_OLD`、`DIRECTORY_MISSING`、`FOREIGN_DATABASE`、`SCHEMA_TOO_NEW`、`LEGACY_UNREADABLE`、`LEGACY_INVALID`、`LEGACY_CONFLICT`、`PERSONNEL_UNMAPPED`（版本 2 員工不在示範名冊）、`PERSONNEL_INVALID`（名冊驗證失敗）、`FOREIGN_KEY_VIOLATION`，或 SQLite 代碼（例如 `SQLITE_CANTOPEN`、`SQLITE_NOTADB`），沒有代碼的錯誤記為 `PREPARE_FAILED`；`detail` 為不含需求單內容的說明訊息（最多 200 字），另附排查用的 `hint`；關機時關閉資料庫的流程見 [backend/README.md](../backend/README.md)
  - 各代碼的成因與排查：Docker 部署時後端以結束碼 1 結束並被 Compose 反覆重啟，不會變成 healthy，先記下 `reason` 與 `detail`，不要刪除資料檔，需要時依[部署操作手冊](Docker與Lightsail部署操作手冊.md)第 5.5 節換回舊版 image；`NODE_TOO_OLD` 檢查 Node 版本；`DIRECTORY_MISSING`、`EACCES` 或 `SQLITE_CANTOPEN` 檢查主機的 compose.yaml 是否含 `DATABASE_FILE=/app/storage/helpdesk.db`（缺少時後端改用 image 內 root 擁有的 `/app/data`，reason 為 `EACCES`），以及目錄與檔案能否由 `node` 寫入；`FOREIGN_DATABASE` 表示 `DATABASE_FILE` 指到不是本服務的 SQLite 檔（`application_id` 不是 `HDK1` 且不是全新空檔），服務在任何寫入前就拒絕，不會改動該檔；`SCHEMA_TOO_NEW` 表示資料庫已升級為較新的結構版本（目前為 3），例如換回舊 image 後出現，改用對應版本的 image，或依部署操作手冊第 5.6、5.7 節以升級前的備份還原；`LEGACY_UNREADABLE` 為舊檔無法讀取、`LEGACY_INVALID` 為舊檔不是有效 JSON、不是陣列或內容不符、`LEGACY_CONFLICT` 為舊檔存在且尚未匯入但資料庫已有需求單，檢查 tickets.json 的權限與格式；`SQLITE_NOTADB` 等 SQLite 代碼表示檔案無法當資料庫開啟

每筆需求單文件的欄位如下（與改用 SQLite 前 `tickets.json` 的記錄相同）：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `ticket_id` | string | 單號，`TK-` 加 UUID |
| `created_at`、`updated_at` | string | UTC ISO 8601；簽核、退回、轉單或取消時更新 `updated_at` |
| `requester` | object | 提單人 `{ user_id, username, department_id, department_name }`，取自憑證 |
| `subject`、`content` | string | 去除首尾空白後的原文 |
| `route` | string | `HANDLER`、`DEPARTMENT`、`FALLBACK`、`FORM` |
| `department_id`、`department_name` | string | 送達部門；簽核權限以 `department_id` 判定 |
| `handler` | object 或 null | 指定處理人 `{ id, name }`（都是帳號名稱）；AI 判斷的單為 null；`FORM` 與自動生成確認部門的單可有或沒有 |
| `judgement` | object 或 null | AI 判斷 `{ ai_department_id, confidence_score, basis, model }`；自動生成確認部門的單為 `{ source: 'draft', ai_department_id, confidence_score: null, basis: '依 AI 對話確認送達', model: null }`；指定處理人與 `FORM` 的單為 null |
| `request_type` | object | 只有以 `form` 送出、類型 `workflow.route` 為 `DEPARTMENT` 的單（例如一般需求）才有：`{ id, version }`。這類單不保存欄位，簽核（本人能否簽核）與轉單規則依這個類型的定義判斷；其他單沒有這個欄位 |
| `form` | object | 只有 `FORM` 的單才有：`{ id, version, name, fields, computed, labels, ledger? }`；`fields` 是後端驗證整理後的全部欄位值（含 `self` 欄位為提單人帳號，空白的選填欄位為空字串）；`computed` 為計算結果物件（請假 `{ minutes }`，沒有計算的類型為 `{}`；版本 1 的舊請假單為 `{ minutes, year }`）；`labels` 為送出當時欄位與計算的名稱快照（`{ key: label }`），定義改版後舊單仍能顯示；有 `ledger` 定義的類型另存 `ledger: { category, amount, period, start?, end? }`（類別、數量、期間與起訖），剩餘額度與期間重疊依這份快照計算。舊單保存的版本不會被改寫，顯示時沿用自己的版本 |
| `status` | string | `PENDING`（待簽核）、`APPROVED`（已簽核）、`REJECTED`（已退回）、`CANCELLED`（已取消） |
| `decision` | object 或 null | 簽核或取消結果 `{ by_user_id, by_username, at, comment }`，取消時另含 `cancelled_by`（`REQUESTER` 或 `DEPARTMENT`）；待簽核時 null |
| `history` | object[] | 歷程，每筆 `{ at, event, by_user_id, by_username, comment? }`，event 為 `SUBMITTED`、`APPROVED`、`REJECTED`、`TRANSFERRED`、`CANCELLED`、`NOTIFIED`（核准時依需求類型 `workflow.notify` 寫的模擬通知：`by_user_id`、`by_username` 為 `system`，另含 `target`、`comment`「已通知{target}（模擬）」與 `simulated: true`，每張單最多一筆）；轉單另含 `from_department_id`、`from_department_name`、`to_department_id`、`to_department_name`、`to_handler_name?`；取消另含 `cancelled_by` |

轉單只改變 `department_id`、`department_name` 與 `handler`，`route` 與 `judgement` 保留原始判斷；簽核權限以目前的 `department_id` 判定。帶 `form` 的需求單能否轉單由其需求類型定義的 `workflow.transfer` 決定（第 3.9 節）。

### 3.5 `GET /api/tickets/mine` 與 `GET /api/tickets/department`

- `GET /api/tickets/mine`：回 `{ "tickets": [ ...需求單 ] }`，只含提單人為憑證身分的需求單，依 `created_at` 由新到舊；帶 `Cache-Control: no-store`。
- `GET /api/tickets/department`：回 `{ "department": { "id", "name" }, "tickets": [ ...需求單 ] }`，只含 `department_id` 等於憑證身分所屬部門的需求單；待簽核的在前（最早的優先），其餘依 `updated_at` 由新到舊。
- 兩者都不呼叫 AI、不扣額度；需求單的欄位見 3.4 節。前端整理時缺少 `ticket_id`、`subject`、`status`、`department_name` 或 `created_at` 視為格式不正確。

### 3.6 人員資料（SQLite `accounts`、`employees`、`leave_entitlements`）

帳號、所屬部門、角色、啟用狀態、員工資料與假別額度只存在資料庫（第 3.4 節的版本 3 結構），沒有 JSON 設定檔；`data/` 只保留規則設定檔（部門 `departments.json` 與需求類型資料夾 `requestTypes/`）；後端每次請求都同步查詢資料庫目前內容（共用 `ticketStore` 的唯一連線，不快取），因此另一個程序（`scripts/personnel.js`）提交的變更下一個請求就生效，不需重啟；Docker 部署時在執行中的 backend 容器內執行腳本即可；修改主機或 image 內的任何 JSON 檔都不會改變人員資料

- 帳號規則：`username` 全小寫、格式為「名.姓」、唯一；`role` 只接受 USER 或 ADMIN，預設 USER；帳號不可刪除，只能停用（需求單保留歷史）；只有 `active = 1` 且 `department_id` 仍存在於部門設定檔的帳號可以登入、被指定為處理人、列入代理人候選或簽核；不符合時登入回 401（與未知帳號相同）、既有憑證失效、不出現在處理人名單與自動生成的帳號候選（`field_options`）；所屬部門已不存在的帳號在啟動時記錄警告 `storage.account_department_missing`（欄位見 [backend/README.md](../backend/README.md)）；修正部門設定檔，或以 `node scripts/personnel.js set-department <帳號> <部門 id>` 調整；帳號與密碼無關：所有一般帳號共用 `DEMO_PASSWORD`、管理員共用 `ADMIN_PASSWORD`，新增帳號不需要也不接受密碼參數
- 一般帳號（USER）同時是可指定的處理人，ADMIN 不可指定（下拉選單依部門分組顯示帳號），同部門的所有啟用中 USER 帳號都可以看到並簽核送達該部門的需求單（需求類型定義 `workflow.approver.not_requester` 為 true 的單不能由提單人本人簽核，見 3.7 節）。每個 USER 有一筆 `employees`（以 `employee_no` 為主鍵，另有 `display_name`、`hire_date` 為實際存在的 `YYYY-MM-DD`），帳號以 `accounts.employee_no` 連到自己的員工資料（一個員工編號只能對應一個帳號）；ADMIN 沒有員工資料，`employee_no` 必須為 NULL。`leave_entitlements` 以員工編號、年度、假別（特休、事假、病假）保存非負整數分鐘數（結構版本 8 起）。
- 示範名冊（`backend/src/services/personnel/demoPersonnel.js`，假資料）：16 組一般帳號與 `alex.admin`（對應見 2.1 節），員工 T-0001～T-0016，每位 2026、2027 年度特休 6720（112 小時）、事假 6720（112 小時）、病假 14400（240 小時）。只在帳號表為空時寫入一次（第 3.4 節），並作為版本 2 升級時決定部門的依據。
- 維運腳本 `node scripts/personnel.js`（使用後端環境參數與 `DATABASE_FILE`，WAL 與 busy timeout 5000 ms，可在服務執行中使用）：`list [--department <id>]`、`add <username> --department <id> [--role USER|ADMIN] [--name <顯示名稱> --employee-no <編號> --hire-date YYYY-MM-DD]`（USER 必須提供三個員工欄位，ADMIN 不可提供）、`set-department <username> <department_id>`、`deactivate <username>`、`activate <username>`、`grant <username> <假別> <年度> <分鐘>`（設定年度額度，不是增減；本系統不記錄增減）；新增的員工沒有任何額度，接著以 `grant` 設定；每個子指令可加 `--dry-run` 先預覽（輸出格式與日誌見 [backend/README.md](../backend/README.md)「人員資料」）；指令中的 `<...>` 換成實際值時要一併拿掉角括號，不要讓 shell 把 `<`、`>` 當成重新導向
- 腳本的結果與錯誤（已實作）：結果以 JSON 寫到 stdout（一行 JSON，`list` 為多行 JSON 陣列），另有一行 info 日誌也寫到 stdout；參數錯誤（子指令或參數數量不符）結束碼 2，stderr 會印出用法；驗證或資料庫錯誤結束碼 1，原因看日誌 `storage.personnel.failed` 的 `reason`：`PERSONNEL_INVALID`（格式、部門、假別、年度或分鐘數不符，例如帳號不是全小寫「名.姓」、部門不在 `data/departments.json`、一般帳號缺員工欄位或管理員帶了員工欄位）、`PERSONNEL_NOT_FOUND`（帳號或員工資料不存在，例如管理員沒有額度，或 `list`／`--dry-run` 時資料庫檔不存在）、`PERSONNEL_CONFLICT`（帳號或員工編號已存在；已停用的帳號改用 `activate`）、`PERSONNEL_SCHEMA_OLD`（`list`／`--dry-run` 時資料庫尚未升級到版本 3，先啟動新版 backend 一次）
- 調整的效果（已實作）：`set-department` 的部門必須存在於 `data/departments.json`，不改寫已送出的需求單（`requester` 與送達部門保留送出當時的值），下一個請求起處理人名單、代理人候選與簽核權限依帳號目前的部門判斷；`deactivate` 後不能登入、既有憑證立即失效、不再是處理人或代理人候選，但不刪除任何資料（需求單、員工資料與額度都保留，`activate` 可恢復），離職人員一律用停用；已停用的員工在 `GET /api/leave/balances` 仍會列出（第 3.17 節）；`grant` 取代年度額度，只用在設定新員工或新年度的額度；額度的扣除與調整由人資在公司既有的系統處理，不在本系統
- 執行方式：本機在 `backend/` 以 `node scripts/personnel.js` 執行；Docker 部署以 `docker compose exec -T backend node scripts/personnel.js ...`（服務執行中）或 `docker compose run --rm --no-deps backend ...`（backend 已停止）執行，一律使用 image 預設的 `node` 使用者（1000:1000），不可加 `--user 0:0`：以 root 寫入可能讓 helpdesk.db 或 -wal／-shm 變成 root 擁有，backend 之後啟動失敗或回 503（修正方式見第 3.13 節）；容器內的 `DATABASE_FILE` 由 compose.yaml 固定為 `/app/storage/helpdesk.db`，不需另外指定；指令範例與操作步驟見 [backend/README.md](../backend/README.md)「人員資料」與[部署操作手冊](Docker與Lightsail部署操作手冊.md)第 5.7 節

### 3.7 `POST /api/tickets/{id}/decision`

簽核或退回一張需求單；只有送達部門的成員可以操作，且需求單狀態必須是待簽核。

| 欄位 | 型別 | 必填 | 規則 |
| --- | --- | --- | --- |
| `action` | string | 是 | `APPROVE`（簽核）或 `REJECT`（退回）；其他值回 400「action 必須是 APPROVE 或 REJECT」 |
| `comment` | string | 否 | 備註，可省略；有提供時必須是字串（`null`、數字、物件等一律回 400「comment 必須是字串」），去除首尾空白後最多 200 個 Unicode code points，超過回 400「comment 最多 200 字元」 |

欄位錯誤（400）在查詢需求單之前檢查；之後在同一筆交易內依序檢查 404 → 403（不是送達部門）→ 409（已結案）→ 403（依需求類型定義，提單人本人簽核或退回）→ 409（核准時定義的 `approve` 檢查未通過，例如請假剩餘時數不足）。成功回 HTTP 200 `{ "ticket": { ...更新後的需求單 } }`：`status` 變為 `APPROVED` 或 `REJECTED`，`decision` 填入簽核人與備註（省略時為空字串），`history` 追加一筆（備註非空時才含 `comment`）。失敗：404 `TICKET_NOT_FOUND`（「找不到這張需求單」）、403 `FORBIDDEN`（「只有送達部門的成員可以簽核這張需求單」）、409 `TICKET_ALREADY_DECIDED`（「這張需求單已經簽核過」或「這張需求單已經取消」）、503 `TICKET_STORE_UNAVAILABLE`。

本機範例（`<TICKET_ID>` 為送出需求單回應的單號，`<TOKEN>` 為送達部門帳號登入取得的憑證；換成實際值時一併拿掉角括號）：

```bash
curl -X POST http://localhost:3000/api/tickets/<TICKET_ID>/decision \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"action":"APPROVE","comment":"已安排"}'
```

需求單另依其需求類型（帶 `form` 的單取 `form.id`，一般需求等 `DEPARTMENT` 單取 `request_type.id`）定義的 `workflow` 與 `checks`（`src/services/requestTypes/workflow.js` 的 `assertApproval`）：

- 定義的 `approver.department` 目前唯一的值為 `definition`：由送達部門的成員簽核（與其他需求單相同）
- `workflow.approver.not_requester` 為 true 時（省略時預設為 true；目前七種類型：請假、打卡補登、VPN 申請、報修、設備申請、採購申請與一般需求都是 true），簽核人不能是提單人本人，簽核與退回都適用：403 `FORBIDDEN`，訊息為定義的 `approver.message`（請假「不能簽核自己提出的請假單」、一般需求「不能簽核自己提出的需求單」），沒有設定時為「不能簽核自己提出的需求單」；需求類型已不在目錄，或單本身沒有需求類型（只帶 `department_id`、指定處理人或 AI 判斷建立的舊流程單）時，也視為不能由本人簽核；人資部門成員的請假單由另一位人資成員簽核，提單人送到自己部門的一般需求由同部門其他成員簽核；既有資料庫中在一般需求開始保存 `request_type` 之前送出的一般需求單沒有這個欄位，依「沒有需求類型」的規則處理：不能由本人簽核，但可以轉單（轉單只有帶 `form` 的單會被擋，見第 3.9 節）
- 定義的 `approve` 檢查只對帶 `form` 的單執行。
- `APPROVE` 時在同一筆交易內執行定義中 `on` 含 `approve` 的檢查（請假只有 `ledger_balance`）：重新查詢該假別剩餘時數（年度額度），剩餘減去這張單的時數小於 0（例如送出後年度額度被調低）時回 409 `LEAVE_BALANCE_INSUFFICIENT`（「假別剩餘時數不足」），不改變狀態；類別、數量與期間取自保存的 `form.ledger`，版本 1 的舊請假單改取欄位與計算結果，因此舊單也能核准；退回不執行檢查；核准時另依需求類型的 `workflow.notify` 在同一筆交易內於歷程加一筆 `NOTIFIED`（請假：假別為事假時通知「薪資系統」；模擬，不呼叫外部系統，只代表「已通知」，不寫金額或扣薪結論）：歷程已有這筆時不再寫，退回與取消不寫，記錄者是系統（`system`），不冒用核准人；舊版前端會把這筆顯示成原始代碼 `NOTIFIED`；核准、退回與取消都只改變需求單本身，不會扣除或回補額度；額度的扣除與調整由人資在公司既有的系統處理，不在本系統

### 3.9 `POST /api/tickets/{id}/transfer`

AI 判斷錯誤或指定錯處理人時，送達部門的成員可把「待簽核」的需求單轉到其他部門；狀態維持待簽核，轉單後只有新部門的成員可以簽核、退回、轉單或替提單人取消。

| 欄位 | 型別 | 必填 | 規則 |
| --- | --- | --- | --- |
| `department_id` | string | 是 | 目標部門 id，必須存在且不同於目前送達部門（缺少、不是字串或不存在回「轉單的目標部門不存在」；與目前部門相同回「轉單的目標部門必須不同於目前部門」） |
| `handler_id` | string 或 null | 否 | 目標部門的處理人 id（帳號名稱）；不是字串或 null 回「handler_id 必須是字串或 null」，不存在回「指定的處理人不存在」，不屬於目標部門回「指定的處理人不屬於目標部門」；省略、null 或空字串代表不指定（轉單後 `handler` 為 null） |
| `comment` | string | 否 | 備註，規則同 3.7 節：可省略，有提供時必須是字串（`null` 回 400「comment 必須是字串」），去除首尾空白後最多 200 字；非空時寫入 `TRANSFERRED` 歷程 |

上表欄位錯誤皆為 400 `INVALID_PAYLOAD`，依 department_id → handler_id → comment 的順序在查詢需求單之前檢查，「目標部門必須不同於目前部門」則在 404、403、409 之後檢查；成功回 HTTP 200 `{ "ticket": { ...更新後的需求單 } }`，`history` 追加 `TRANSFERRED`；失敗：400、403 `FORBIDDEN`（「只有送達部門的成員可以轉這張需求單」）、404 `TICKET_NOT_FOUND`、409 `TICKET_ALREADY_DECIDED`（「這張需求單已經簽核過」或「這張需求單已經取消」）、409 不能轉單、503；不能轉單的檢查在已結案檢查之後、目標部門相同檢查之前：有需求類型的單（`form.id` 或 `request_type.id`）依其定義的 `workflow.transfer`，`transfer` 省略時 `FORM` 為 false、`DEPARTMENT` 為 true；false 時回定義的 `transfer_error`（選填 `{ code, message }`）：請假、打卡補登、VPN 申請與採購申請不能轉單，代碼都是 `FORM_TICKET_LOCKED`，訊息取自各自的定義，例如請假「請假單不能轉出人資部」、打卡補登「打卡補登由人力資源部處理，不能轉單」、VPN 申請「VPN 申請由資訊管理一部處理，不能轉單」、採購申請「採購申請由採購部處理，不能轉單」；定義沒有設定 `transfer_error` 或帶 `form` 的單其 `form.id` 已不在目錄時為 `FORM_TICKET_LOCKED`「固定表單的需求單由「{部門}」處理，不能轉單」；報修、設備申請與一般需求為 true，可以轉單；`request_type` 已不在目錄或沒有需求類型的舊流程單可以轉單；不能轉單的類型在狀態追蹤卡片上不顯示轉單按鈕（例如請假單），因此人資同仁自己的請假單只能由另一位人資簽核（第 3.8 節）

### 3.10 `POST /api/tickets/{id}/cancel`

取消一張「待簽核」的需求單，資料保留、狀態改為 `CANCELLED`，一般帳號不提供刪除；管理員全站清除另見 3.12 節。

| 身分 | 條件 |
| --- | --- |
| 提單人（`requester.user_id` 等於憑證身分） | 可取消自己的單，`comment` 選填 |
| 送達部門的成員 | 可替提單人取消，`comment` 必填（「替提單人取消時必須填寫原因」） |
| 其他人 | 403 `FORBIDDEN`（「只有提單人或送達部門的成員可以取消這張需求單」） |

本文 `{ "comment"? }`：`comment` 規則同 3.7 節，可省略，有提供時必須是字串（`null`、數字、物件回 400「comment 必須是字串」），去除首尾空白後最多 200 字。檢查順序為 comment 型別與長度 → 404 `TICKET_NOT_FOUND` → 403 → 409 → 部門取消未填原因（400）。

成功回 HTTP 200 `{ "ticket": { ...更新後的需求單 } }`，`decision.cancelled_by` 為 `REQUESTER` 或 `DEPARTMENT`，`history` 追加 `CANCELLED`。已簽核、已退回或已取消的單回 409 `TICKET_ALREADY_DECIDED`（「這張需求單已經簽核或取消，不能再取消」）。請假單的取消規則與一般需求單相同（人資成員替提單人取消也必須填原因），取消後不再計入剩餘時數與期間重疊。

### 3.11 `GET /api/tickets/completed`

回傳與憑證身分有關且已結案的需求單：提單人是本人的，加上送達部門是本人所屬部門的，狀態為已簽核、已退回或已取消，依簽核（或取消）時間由新到舊（時間相同時較晚建立的在前，2026-11-20 補上這條規則，修正同一毫秒內連續簽核時順序不固定），預設最新 100 筆。查詢參數：

| 參數 | 規則 |
| --- | --- |
| `status` | `APPROVED`、`REJECTED` 或 `CANCELLED`；省略或空字串為全部；其他值回 400「status 必須是 APPROVED、REJECTED 或 CANCELLED」 |
| `q` | 關鍵字，去空白後最多 100 個 Unicode code points（超過回 400「q 最多 100 字元」），不分大小寫，比對單號、主題、內容、提單人帳號、簽核人帳號、簽核備註與處理人姓名 |
| `from`、`to` | 簽核日期的台北日期（`YYYY-MM-DD`），必須是實際存在的日期（`2024-02-31`、`2026-13-40` 這類不存在的日期回 400「from 必須是 YYYY-MM-DD 的日期」，`to` 同理）；省略或空字串為不限；`from` 不可晚於 `to`（「from 不可晚於 to」） |
| `limit` | 只接受純十進位數字字串，範圍 1～500，預設 100；省略或空字串為預設；`0x10`、`1e2`、`+5`、含空白或超出範圍回 400「limit 必須是 1 到 500 的整數」 |
| `scope` | `mine`（只看本人提出的）或 `department`（只看送達本人所屬部門的）；省略或空字串為兩者合併（與舊版相同）；其他值回 400「scope 必須是 mine 或 department」 |

每個參數最多出現一次且必須是字串；重複的參數鍵（例如 `?status=APPROVED&status=REJECTED`，解析後成為陣列）或其他非字串值一律回 400「{參數名} 只能提供一次且必須是字串」，不會默默忽略篩選。成功回 `{ "department": { "id", "name" }, "total": 符合條件的總筆數, "limit": 本次上限, "tickets": [ ...最多 limit 筆 ] }`；條件無效一律回 400 `INVALID_PAYLOAD`。轉到其他部門後才被簽核的單屬於簽核部門的紀錄，但提單人仍看得到。

### 3.8 前端呈現摘要

提出需求單頁的結果視窗：`HANDLER` 送達「姓名（部門）」、方式「已指定處理人，直接送達」；`DEPARTMENT` 送達部門名稱、方式「AI 依主題與內容判斷部門」，有 `basis` 時多一列「判斷依據」；以自動生成確認部門送出的 `DEPARTMENT` 方式為「依 AI 對話確認部門」，不顯示判斷依據列；`FORM` 方式為「依表單規則送達」；`FORM` 與 `DEPARTMENT` 有指定處理人時送達顯示「姓名（部門）」；`FALLBACK` 方式「內容未對應到明確部門」，說明「先送「{部門}」，由人工分派部門」（頁面目前只送帶 `form` 的需求單，實際只會出現 `FORM` 與依 AI 對話確認的 `DEPARTMENT`；`HANDLER`、AI 判斷的 `DEPARTMENT` 與 `FALLBACK` 的文案仍保留在 `src/components/propose/dialogs.js`）；帶需求類型表單送出遇其他 409（定義檔 `checks` 的錯誤代碼，前端不認得特定代碼，例如請假的 `LEAVE_OVERLAP`、`LEAVE_BALANCE_INSUFFICIENT`）時顯示後端訊息並提示「可按「自動生成」調整內容後再送出」，`FORM_VERSION_CHANGED` 解除套用並清除對話，請使用者重新確認（「自動生成」視窗見第 3.18 節）；視窗另有前往狀態追蹤頁的連結；429 非額度錯誤依 `retry_after` 倒數（超過 300 秒或沒有秒數時只顯示提示）；額度用盡、503 不倒數；415 顯示後端訊息（沒有訊息時「請求格式不受支援」）；413 提示縮短內容；401 清除本分頁登入狀態與草稿並回登入頁；前端單次請求最長等 20 秒（自動生成 70 秒，見第 3.18 節），送出逾時提示「需求單可能已經送出，請先向處理人或部門確認，沒有收到再重新送出」，不自動重送；完整的狀態對應見開發規格書「送出結果與錯誤處理」；送出中按鈕改為「送出中…」，主題與內容唯讀，「清除重填」鎖住；以任何方式關閉結果視窗都會清空表單，並把焦點放回主題

狀態追蹤頁 `pages/tickets/tickets.html` 有三個分頁，依身分切分（`src/pages/tickets.js`；網址 `#mine`、`#todo`、`#done`，舊網址 `#completed` 開啟「已完成表單」，其他為「申請表單」）：

- 「申請表單」只列本人提出的單（`GET /api/tickets/mine`），以「待簽核／已完成」切換兩個區塊（`aria-pressed`，兩區的資料一起載入、切換時不另外查詢）：「待簽核」為等待簽核的單（標籤「我提出的」，可取消，原因選填）與被退回的單（附退回人與原因，可按「重新提出」，規則同下方說明），「已完成」為已簽核與已取消的單（只能檢視）；分頁計數為待簽核區的筆數；由 `src/components/tickets/ticketTracking.js` 的 `renderMyTickets` 繪製
- 「待辦表單」列送達本部門、仍在待簽核的單（`GET /api/tickets/department`），包含本人送到本部門的單：其他人的單標示「待本部門簽核」並有備註欄、「轉單到其他部門」、「替提單人取消」（原因必填）與「退回」「簽核」；本人的單標示「我提出的」，依需求類型不能由本人簽核時不顯示簽核與退回，取消為提單人取消；分頁計數為筆數；由 `renderTodoTickets` 繪製；同一張單同時出現在兩個分頁時，兩邊的卡片動作狀態分開保存
- 「已完成表單」以 `GET /api/tickets/completed?scope=department` 列出本部門已結案的單（本人提出的加上「我提出的」標籤），預設最新 100 筆，可用關鍵字、結果（全部／已簽核／已退回／已取消）、簽核日期區間與「今天」「近 7 天」「近 30 天」「不限日期」常用條件查詢；第一次切到這個分頁才查詢；查詢面板 `src/components/tickets/completedTickets.js` 管理篩選、快速日期、查詢與結果摘要，只採用最後一次查詢的結果

「重新提出」：把被退回單的主題與內容帶到提出需求單頁（透過本分頁的 sessionStorage 草稿 `helpdesk.draft.v1`，鍵名定義在 `src/services/authService.js`，草稿記錄建立者的 userID，提出需求單頁只帶入屬於目前登入者的草稿；不論是否採用，讀到後即清除，登出或登入失效時也一併清除，避免下一個登入的帳號帶入上一位的內容）；提出需求單頁帶入後需求內容維持唯讀並提示「已帶入被退回需求單的主題與原本內容；請按「自動生成」重新確認，套用時可選擇取代或附加在原內容後」，必須重新按「自動生成」套用才能送出（第 3.18 節）。卡片的「轉單到其他部門」可指定目標部門的處理人，用於 AI 判斷錯誤時改派；備註最多 200 字。

每張卡片都顯示狀態、送達對象、判斷依據、簽核人與備註、轉單紀錄與歷程（`NOTIFIED` 顯示成「通知{target}（模擬）」，例如「通知薪資系統（模擬）」，不顯示記錄者）；帶 `form` 的需求單（`normalizeStoredTicket` 接受 route `FORM` 與 `form` 物件）在卡片左欄以兩欄表格逐列顯示表單欄位與計算結果（表格標題為「{類型名稱}表單」，左為欄位名稱、右為值，計算結果的值加粗），不再另列由同一組欄位產生的需求內容文字；前端不認得任何特定類型：狀態追蹤頁由 `src/pages/tickets.js` 載入一次 `GET /api/forms`（失敗時容忍，重新整理時再試），欄位順序依目錄的欄位定義（不在定義中的保存欄位接在後面），名稱依序取自需求單保存的 `form.labels`（送出當時的快照）→ 目錄的欄位定義 → 欄位 key；日期與日期時間附星期；計算結果只顯示目錄 `computed[]` 有名稱的鍵，依其 `label` 與 `display` 格式化（`hours_minutes` 顯示為「X 小時 Y 分鐘」；版本 1 舊請假單的 `{ minutes, year }` 同樣顯示「請假時數」，年度不顯示；目錄載入失敗時不顯示計算結果，欄位改用 `form.labels` 命名）；「轉單到其他部門」按鈕與本人能否簽核依需求類型（`form.id`，一般需求等 `DEPARTMENT` 單為 `request_type.id`）在目錄的 `workflow.transfer`、`workflow.not_requester`（查不到時 `FORM` 單視為不能轉單；本人簽核只有定義明確設為 false 才允許，沒有需求類型的舊流程單也不允許）：請假、打卡補登、VPN 申請與採購申請的單不顯示轉單，報修、設備申請與一般需求顯示；自己提出的單出現在本部門清單時（例如人資成員自己請假、送到自己部門的一般需求）不顯示「簽核」「退回」與轉單，仍可取消；實際授權一律由後端判斷；需求單回應由 `src/services/ticketService.js` 驗證欄位並整理（route 含 `FORM`、通用 `form` 的 `fields`、`computed`、`labels` 與 `judgement.source: 'draft'`）；卡片由 `src/components/tickets/ticketCard.js` 繪製（可展開；摘要列左側為主旨與一行摘要（身分標籤、提單人、送達、時間、單號，前兩項依清單顯示），右側為狀態；展開後左欄為申請內容、右欄為處理資訊與歷程，兩欄在寬度 760px 以下改為上下排列；兩欄下方，待處理的單為操作表單（簽核、退回、轉單、取消），已退回的單為「重新提出」按鈕），簽核、退回、轉單、取消的表單由 `src/components/tickets/ticketActions.js` 處理（備註驗證、目標選單、按鈕鎖定、限流倒數與卡片內錯誤），共用文案與純顯示函式在 `src/components/tickets/ticketText.js`、`src/utils/ticketFormatters.js`（台北時間、日期區間、歷程、送達與筆數摘要）；定義改了欄位名稱時，已送出的單維持送出當時的快照名稱，沒有快照的舊單（例如請假版本 1）才用目錄目前的名稱；定義刪除欄位後，已送出的單仍保留該欄位的值，以快照名稱列在後面；一般帳號沒有刪除功能，管理員可執行全站清除（第 3.12 節）；`judgement.source` 為 `draft` 的 `DEPARTMENT` 單，「方式」欄顯示「依 AI 對話確認部門」；卡片動作（簽核、退回、轉單、取消）的錯誤處理：

- 成功：在動作所在的分頁（「申請表單」或「待辦表單」）上方顯示提示，並重新載入兩份清單（已看過或正在載入的「已完成表單」一併重新查詢）；較舊的載入回應不會覆蓋較新的結果
- 請求進行中：該卡片所有按鈕停用，觸發的按鈕顯示「處理中…」，同一張卡片不會同時送出第二個動作
- 401（含本機憑證已過期）：清除本分頁登入狀態與草稿，回登入頁，不在卡片內顯示。
- 409、403（例如同事已把單轉到其他部門）、404 `TICKET_NOT_FOUND`：視為清單已過期，後端訊息顯示在動作所在分頁上方的提示，並重新載入清單（已載入或正在載入的「已完成表單」一併重新查詢），不再只顯示在卡片內。
- 其他錯誤（例如 400、404 `NOT_FOUND`、413、415、5xx）顯示在卡片內；請求完成時卡片已因重新繪製而不在畫面上，錯誤改顯示在動作所在分頁的上方。
- 429 非額度錯誤且 `retry_after` 為 1～300 秒：該卡片所有按鈕停用，觸發的按鈕顯示「請等 N 秒」倒數；處理中、錯誤與倒數以單號保存，清單重新繪製後由新卡片接回，離開頁面（pagehide）時暫停計時器、返回（pageshow）時依目前時間接續。
- 處理中、錯誤與倒數到期時間由 `src/components/tickets/ticketActionState.js` 以單號保存，所有卡片共用一個 250 ms 倒數計時器
- 逾時（前端 20 秒）不自動重試，分別提示「伺服器太久沒有回應，簽核結果可能已經生效，請重新整理清單確認」「…轉單可能已經生效…」「…取消可能已經生效…」；2xx 但回應無法辨識時同樣提示動作可能已經生效。

頂欄的帳號選單顯示所屬部門。`#mine`、`#todo`、`#done` 直接開啟對應分頁（舊網址 `#completed` 開啟「已完成表單」）。

---

### 3.12 管理重置 `POST /api/admin/reset`

僅 ADMIN 可以操作，一般帳號即使偽造本文的 role 或 department 也回 403 FORBIDDEN；未登入回 401。請求 `{ "confirmation": "RESET_HELPDESK" }`，文字必須完全相符，否則回 400 INVALID_PAYLOAD（「請輸入 RESET_HELPDESK 確認清除所有工作單與重置用量」）。成功回 HTTP 200：

```json
{ "deletedTickets": 12, "resetAt": "2026-10-28T00:00:00.000Z" }
```

外部服務連接與 Google 連接設定（`meta` 表，第 3.19 節）、同步的假日（`meta` 表 `holiday_calendar`，第 3.20 節）不在清除範圍內，重置後保留

維護流程：阻擋新登入及業務工作 → 等待既有登入、AI、查詢與變更完成 → 以單一 DELETE 交易清空 SQLite 內的全部需求單（secure_delete），再以 `wal_checkpoint(TRUNCATE)` 合併 WAL → 清除帳號／全站每日額度（含自動生成額度）、冷卻、並行租約、登入失敗記錄 → 清除一般 HTTP 計數（含 `draft`）；重置只刪除需求單，不清除人員資料表 `accounts`、`employees`、`leave_entitlements`；剩餘時數本來就只由年度額度決定，刪除請假單不會改變剩餘（只有參考用的已核准、待簽核歸零）；資料庫失敗回 503 TICKET_STORE_UNAVAILABLE，整筆回滾、不刪除任何需求單且不清計數；WAL 合併時若有其他讀取連線（例如執行中的備份）佔用，最多只等待 250 ms；未能完成時記錄警告 `tickets.store.checkpoint_failed`（busy、walFrames、checkpointed，或例外時的 errorCode），重置本身仍成功；請求與回應格式不變；維護中或重複維護回 503 SERVICE_BUSY，Retry-After 10 秒；關機也會等待維護工作；維護期間被阻擋的新登入與業務工作同樣回 503 `SERVICE_BUSY`；重複重置不會排入無限等待；WAL 要等之後的 checkpoint 才會截斷，因此不要在備份執行中清除；重置不清除舊版匯入紀錄，重啟後不會再次匯入 `tickets.json`（之後才放入的舊檔只回報 `legacy-appeared`，見第 3.4 節）；重置也不刪除備份、volume 內保留的舊版 `tickets.json` 或還原前保留的舊資料庫檔；稽核日誌 `admin.reset.completed` 只記錄操作者 userID、筆數及時間

管理路由位於一般 API IP 限流與一般 JSON 解析之前，使用獨立 IP（HTTP_API_LIMIT）與管理員（HTTP_TICKET_LIMIT）視窗；各管理路由依「IP 限流 → JSON 解析（16 KB）→ 驗證憑證 → 確認 ADMIN → 管理員限流」順序執行，格式錯誤、過大或不支援格式的本文（400／413／415）也先計入管理 IP 限流，大量惡意本文在超限後得到 429；未對應任何管理路由的 `/api/admin/*` 請求落到一般 IP 限流與 JSON 解析，最後回 404 NOT_FOUND；管理路由的 IP 與管理員兩組保護不被重置，避免反覆操作繞過限制；已登入管理員不受一般入口額度耗盡影響；登入本身仍受既有登入保護；帳號、JWT 與簽章金鑰不變，AI 實際費用不會退還，不主動通知或重送其他分頁的操作；所有 API 回應帶 Cache-Control: no-store；`src/server.js` 的整體掛載順序為 closeOnShutdown → 日誌 → no-store 與來源驗證 → CORS → 管理路由 → 一般 `/api` IP 限流 → 登入總限流 → JSON 解析（16 KB）→ 路由 → 404 → 錯誤處理

前端 pages/admin/admin.html 不載入工作單，提供帳號、登出、唯讀保護監測（含需求單資料庫筆數摘要，見 3.14 節）與清除操作；輸入完整確認文字後才能送出；請求期間鎖定，成功顯示筆數及台北時間；401 清除登入回首頁；其他錯誤顯示提示，不自動重試；管理員直接開工作單頁時導回管理頁；一般帳號開管理頁則導回 pages/propose/propose.html，後端獨立驗證角色；補充規則：
- 頁面與服務：`alex.admin` 登入後直接前往 `pages/admin/admin.html`（正式網址 `/helpdesk/pages/admin/admin.html`），不顯示提單、查詢或簽核功能；頁面由 `pages/admin/admin.html`、`pages/admin/admin.css`、`src/pages/admin.js` 與獨立的 API 服務 `src/services/adminService.js` 組成，每 5 秒監測用量、限制與需求單資料庫筆數；角色由後端授權，修改 sessionStorage 無法取得權限
- 清除操作（`src/components/admin/adminReset.js`）：清除不可復原，事前可用 `scripts/db-backup.js` 備份；元件負責確認文字、防重送、結果與錯誤提示，以及重置期間協調監測暫停與恢復；等待時鎖定輸入與按鈕；403、429、503 顯示後端提示；網路中斷時顯示結果尚未確認且不自動重試，因為伺服器可能已完成操作

### 3.13 Docker、反向代理與執行限制

部署架構（單台 Lightsail、Docker Compose、Caddy 與單一 Node.js 22 後端程序）、映像內容與 Compose 設定見 [backend/README.md](../backend/README.md)，實際的建置、備份、還原與回滾步驟見 [Docker 與 Lightsail 部署操作手冊](Docker與Lightsail部署操作手冊.md)；本節只列與 API 合約、資料保存相關的規則

- 路徑與代理：Caddy 移除公開路徑的 `/helpdesk` 後轉送後端，保留 `/api` 前綴、查詢參數與 Authorization，並產生可信任的 X-Forwarded-For，因此本規格書列出的 `/api/...` 都是 Express 內部路徑；後端只信任這一層代理（`TRUST_PROXY` 見 2.2 節）
- 快取：API 回應一律帶 `Cache-Control: no-store`，Caddy 不快取 API；靜態資產帶 `Cache-Control: no-cache`，更新部署後重新驗證

Docker 部署的資料庫與舊版 `tickets.json` 位於同一個 tickets volume（掛載路徑見部署操作手冊），Compose 以 `DATABASE_FILE` 指定資料庫，`TICKETS_FILE` 只代表舊版 JSON 匯入來源，執行中的服務不寫入它：

- 既有 volume 內的 tickets.json 只在資料庫尚無任何匯入紀錄時（第一次啟動新版）自動匯入，舊檔保留不刪；新 volume 第一次啟動會寫入 `none` 紀錄，之後才放進 volume 的 tickets.json 不會自動匯入（回報 `legacy-appeared`，見 3.4 節）；新 volume 為空時直接建立空資料庫，不匯入本機工作單
- volume 位於 Docker 管理的儲存空間，與本機 `backend/storage/helpdesk.db`、`backend/storage/tickets.json` 無關；主機原始碼目錄中的這兩個檔不是容器正在使用的檔案
- volume 名稱維持 `tickets`（沿用舊名，內容已是 SQLite 資料庫與保留的舊版 tickets.json），不要改名，否則 Compose 會建立新的空 volume
- volume 可跨容器重建保留，無法保證換主機、刪磁碟或刪 volume 後保留，須另行備份；`docker compose down -v` 也會刪除需求單與 Caddy 憑證資料，volume 不等於備份（見 [Docker volumes](https://docs.docker.com/engine/storage/volumes/)）

維護腳本（位置與共同規則見 [backend/README.md](../backend/README.md)「維運腳本」）：

- `node scripts/import-legacy-tickets.js [--dry-run] [--import-late]`：預覽或執行舊版匯入（判斷規則同 3.4 節），日誌 `storage.legacy_import`（dryRun、importLate、status、count、sha256），失敗為 `storage.legacy_import_failed`。`--dry-run` 完全唯讀：資料庫已初始化時以唯讀連線開啟，不套用遷移、不寫入；尚不存在或尚未初始化（例如 0 位元組、user_version 為 0）時改用記憶體資料庫驗證，不建立檔案；可匯入時回報 `would-import`。`--import-late` 是匯入 `none` 紀錄之後才出現的 tickets.json 的唯一方式，只在需求單資料表為空時匯入，否則 `LEGACY_CONFLICT`；可與 `--dry-run` 併用先預覽。
  - 預覽的輸出只有狀態、筆數與 sha256；升級到 SQLite 儲存版前先停止後端再預覽，`status` 應為 `would-import`、`count` 與預期的需求單數相同，沒有舊檔時為 `no-legacy-file`；出現 `storage.legacy_import_failed` 時不要繼續，先執行 `sudo docker compose start backend` 以原本的舊版容器恢復服務再排查；停止後端期間網站 API 無法使用，安排在課後
  - Docker 部署匯入較晚出現的舊檔時，在維護時段先執行 `sudo docker compose exec -T backend node scripts/import-legacy-tickets.js --dry-run --import-late` 預覽，`status` 應為 `would-import`，確認後去掉 `--dry-run` 再執行
- `node scripts/export-tickets-json.js <out.json>`：以唯讀連線匯出舊版 tickets.json 格式，供回滾至先前以 JSON 儲存的 image，後端執行中也可使用；只匯出需求單，不含員工、額度與人資調整（請假單仍保留 `form` 欄位）
- `scripts/leave-log.js` 已隨 `leave_log` 刪除（結構版本 5）
- `node scripts/db-backup.js <out.db>`：以唯讀連線執行 VACUUM INTO，產生包含 WAL 已提交內容的一致線上備份，後端執行中也可使用
- `node scripts/db-restore.js <backup.db>`：必須先停止後端；流程如以下五步（實際操作與失敗時的日誌欄位見部署操作手冊第 6.3 節）：
  1. 以唯讀方式驗證備份（integrity_check、`HDK1` 身分、結構版本、已初始化）；目前主檔或其殘留的 -wal／-shm 存在時，再確認保留用的名稱 `<file>.before-restore-<YYYYMMDD-HHMMSS>`（UTC，精確到秒）及其 `-wal`／`-shm` 都不存在，否則在移動任何檔案前以 `PREVIOUS_EXISTS` 拒絕（例如同一秒內再次還原），不覆蓋先前保留的副本
  2. 以唯讀連線開啟備份，用 VACUUM INTO 依邏輯內容（含備份旁 -wal 中已提交的資料）寫入同目錄預先以 600 權限建立的 `<file>.restore-tmp`，驗證暫存檔並比對備份與暫存檔的需求單筆數；不一致時以 `BACKUP_NOT_SELF_CONTAINED` 拒絕並提示改用 `db-backup.js` 產生的備份；備份放在唯讀掛載上也可使用
  3. 主檔存在時確認目前資料庫沒有其他連線（仍被開啟，例如後端仍在執行，以 `DATABASE_IN_USE` 拒絕），同時把 WAL 合併回主檔；此步驟不套用遷移，因此目前資料庫損毀或結構版本較新時仍可還原
  4. 目前資料庫連同 -wal／-shm 改名保留為 `<file>.before-restore-<時間>`（附屬檔加上相同後綴）；主檔不存在但旁邊仍有殘留的 -wal／-shm 時，只把殘留檔改名為 `<file>.before-restore-<時間>-wal`／`-shm` 保留，避免 SQLite 把舊的 -wal 套用到放入的備份上；這些檔案不刪除，可供事後檢查
  5. 把暫存檔改名為正式檔；失敗時把第 4 步移開的檔案逐一改回原名，`DATABASE_FILE` 不會出現不存在的狀態，避免重啟後誤把舊版 tickets.json 重新匯入；改回也失敗時，重啟後端前必須依 `storage.restore.failed` 記錄的路徑人工復原

不可直接以 `docker compose cp` 複製執行中的 helpdesk.db（可能漏掉 WAL 內容）；也不要在執行中直接編輯、複製或刪除 volume 內的 helpdesk.db、helpdesk.db-wal、helpdesk.db-shm，備份與還原一律用上述腳本；維護指令以 `--user 0:0` 執行而讓 helpdesk.db 或 -wal／-shm 變成 root 擁有時（第 3.6 節），唯一允許的 root 用途是修復這種情況的一次性指令：`sudo docker compose run --rm --no-deps --user 0:0 backend chown 1000:1000 /app/storage/helpdesk.db /app/storage/helpdesk.db-wal /app/storage/helpdesk.db-shm`（不存在的檔案可忽略其錯誤）；後端在監聽前開啟資料庫，開啟失敗會記錄 `storage.failed` 並結束，不會變成 healthy；資料庫啟動失敗時容器會反覆重啟，應依 `storage.failed.reason` 排查或回滾 image；因新版管理頁要求監測回應含 `ticketStore`（見 3.14 節），回滾時 backend 與 web image 必須一起回滾

啟動與關機的流程（監聽時機、優雅關機、`SHUTDOWN_TIMEOUT_MS` 與重複訊號）見 [backend/README.md](../backend/README.md)「關機」

### 3.14 管理監測 `GET /api/admin/metrics`

僅 ADMIN 可讀取，未登入回 401、一般帳號回 403。此路由位於一般入口限流之前，使用獨立固定 60 秒保護：IP／IPv6 /64 最多 120 次（在本文解析與憑證驗證之前計數）、驗證後管理員最多 60 次；不使用一般查詢或管理重置的計數。監測限流不被重置清除，超限回 429 RATE_LIMIT_EXCEEDED，Retry-After 與 error.retry_after 一致。

成功回 HTTP 200、Cache-Control: no-store，欄位如下：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| observedAt | string | 取樣時間 UTC ISO 8601；前端以台北時間顯示 |
| pollSeconds | number | 5；每次請求完成後等待五秒再更新，不是逐筆推播 |
| runtime | object | startedAt、uptimeSeconds、environment（local／production）、storage（固定 memory，指限流計數儲存，不是需求單的 SQLite 儲存）、maintaining、stopping、pending（業務及維護工作數，不等於 AI 並行數）；version（2026-11-20 新增，本機已實作）：`{ tag, commit, branch }`，由 `deploy/hd build` 寫入 image 的版本號（例如 `main-2026.11.20.1`）、完整 commit SHA 與分支，本機開發或非 `deploy/hd` 建置的 image 各欄為 null；前端把 version 視為選填（舊版後端沒有這個欄位仍有效），有值時三欄必須是字串或 null，管理頁標題下方的 `#app-version` 顯示「版本：<tag> · commit <前 7 碼>」，前端 image 的版本（`src/version.js`）與後端不同時另外提示 |
| ticketStore | object | 需求單資料庫摘要：engine（固定 `sqlite`）、available（boolean）、schemaVersion、total、pending、approved、rejected、cancelled（各狀態筆數）、fileBytes、walBytes（位元組；記憶體資料庫為 null，`-wal` 檔不存在時 walBytes 為 0）。資料庫無法讀取時 available=false，其餘數值欄位全為 null，整份監測仍回 200 |
| ai | object | day（台北日期）、resetAt、used、remaining、dailyLimit、userDailyLimit、active（有效 AI 租約數，含自動生成的 `draft:` 租約）、concurrencyLimit、userConcurrencyLimit、cooldownSeconds；used／remaining 只計需求單 AI 判斷部門（API 送單未指定部門時才使用，提出需求單頁不會用到），不含自動生成額度 |
| draft | object | 2026-11-14 新增：自動生成（第 3.16 節）的全站每日用量：used、remaining、dailyLimit（`DRAFT_GLOBAL_DAILY_LIMIT`）、userDailyLimit（`DRAFT_USER_DAILY_LIMIT`）、active（有效的 `draft:` 租約數，也計入 ai.active）；以回合計，一回合內切換備援供應商只計一次；跨台北午夜投影為 0 |
| users | object[] | 僅 USER（目前 16 筆）；每筆 username、userID、department、used、remaining、dailyLimit、cooldownSeconds、inProgress（以上為需求單 AI 判斷部門），以及 draft（2026-11-14 新增：該帳號自動生成的 used、remaining、dailyLimit、inProgress） |
| login | object | capacity 固定 512；ip 與 account 各含 limit、windowSeconds、activeKeys、atLimitKeys、failures，只統計未到期視窗 |
| http | object[] | 六種一般 HTTP 限制 api／login／ticket／departments／query／draft；每筆 scope、by（ip／user）、limit、windowSeconds、maxKeys、activeKeys、totalHits、atLimitKeys、overLimitRequests、users |
| http[].users | object[] | 僅 by=user 時包含已驗證 userID 的 hits、remaining、resetAt；IP 層一律空陣列，不輸出來源 key |
| monitoring | object | pollSeconds=5、windowSeconds=60、ipLimit=120、userLimit=60 |

快照採明確欄位白名單，不回傳密碼、金鑰、IP、來源雜湊、JWT、租約識別（含自動生成租約的 id）或工作單原文；所有設定都來自啟動後的實際設定，前端不寫死業務上限；監測不呼叫 AI、不扣額、不修改保護計數；需求單只以一次依狀態分組（GROUP BY status）的計數查詢取得筆數，另讀取資料庫檔與 `-wal` 檔大小，不載入或輸出工作單內容；跨午夜與過期記錄只在輸出時換算，不寫回儲存；維護期間仍可讀取，各儲存依序取樣，不提供跨儲存交易一致性

HTTP totalHits 是目前仍有效的各識別視窗合計，不是每秒流量或歷史總請求；視窗起點因識別碼而異；來源（IP 層）只回總量，帳號層才回 userID 的視窗資料；atLimitKeys 表示計數達上限的識別數；overLimitRequests 是各有效視窗超過上限的次數，不含容量滿載或更上層拒絕；登入 ip 與 account 可能同時計入同一次失敗，兩者不能相加當成失敗總次數；到期、重啟或一般重置後，對應數值會下降或歸零

前端（`adminService.isValidMetrics`）自 2026-11-14 起也要求 `draft` 的五個欄位與每個帳號的 `users[].draft`（數值為非負整數、inProgress 為 boolean），缺少時視為格式異常並保留上次數據，所以 web 與 backend image 必須一起更新；管理頁的卡片依序為今日自動生成已用、今日自動生成剩餘、AI 處理中（附自動生成筆數）、今日 AI 判斷部門、服務狀態、待簽核需求單，進度條改為全站自動生成額度，帳號表欄位為帳號、部門、自動生成今日已用／上限、自動生成剩餘、判斷部門今日已用／上限、目前狀態（自動生成中／判斷部門中／閒置）、判斷部門冷卻，HTTP 表的 `draft` 列顯示為「自動生成對話」。前端另要求回應必須包含 `ticketStore`：engine 為 `sqlite`、available 為 boolean；available 為 true 時 schemaVersion 與各筆數必須是非負整數，fileBytes、walBytes 為非負整數或 null；不符合時視為格式異常並保留上次數據；管理頁新增第五張卡片「待簽核需求單」（顯示待簽核筆數與資料庫總筆數，不可用時顯示「無法讀取」）與「需求單資料庫」區塊：`#metrics-ticket-store` 顯示引擎與結構版本，表格 `#metrics-tickets` 欄位為全部／待簽核／已簽核／已退回／已取消／資料庫檔／WAL 檔，檔案大小以 B／KB／MB／GB 顯示（1024 進位，null 顯示「—」）；不可用時表格留空，並以說明文字提示查看後端 `tickets.store.unavailable` 日誌，不顯示為 0；執行環境列顯示「限流計數存於單程序記憶體」；管理頁另顯示全站的每日額度、AI 並行數、午夜重置時間、維護／關機狀態、業務工作數與程序運行時間，各 USER 帳號的部門、自動生成與 AI 判斷部門的今日已用／上限／剩餘、處理中與判斷部門的剩餘冷卻，HTTP 視窗（含 `draft`）與登入失敗摘要；需求單資料庫只顯示計數與檔案大小，不顯示需求單內容；監測的輪詢生命週期與安全文字渲染（隱藏暫停、退避、舊回應防護）由 `src/components/admin/adminMonitoring.js` 負責，卡片、表格與檔案大小格式由 `src/components/admin/adminMetrics.js` 負責

前端提供立即更新、暫停自動更新、最後成功取樣時間與陳舊資料提示；監測透過獨立的 `adminService` 讀取，每次完成後才排下一次，沒有重疊請求；最後成功取樣時間以台北時區顯示；手動暫停後不會自行恢復；維護中仍可持續讀取，重置完成後立即要求新快照（監測已被限流時等待 Retry-After）；隱藏／離開分頁或開始重置時中止監測；恢復時依自動更新選擇重新取樣，忽略舊請求回應；401 停止並登出，403 停止自動更新，429 依 Retry-After 等待，其他錯誤逐步退避並保留舊數據；清除操作不會自動重送

本功能只監測目前程序的保護狀態與需求單資料庫的即時筆數摘要，沒有歷史記錄、AI Token／帳單或 AWS 費用統計；記憶體中的用量與保護計數重啟後消失；清除一般計數會增加可用的保護額度，不會退還實際費用；自動生成的每日 AI 額度自 2026-11-14 起由 `draft` 與 `users[].draft` 回報（`http` 的 `draft` 列另為 HTTP 視窗計數，兩者不同）；Caddy 不快取此端點，並將 Authorization 轉送後端

### 3.15 需求類型定義 `data/requestTypes/` 與 `GET /api/forms`（已實作）

需求類型由設定檔驅動，後端程式不寫死任何需求類型；目錄 `backend/data/requestTypes/_catalog.json` 與每種類型一個定義檔的格式、每個鍵的意義、目前各類型的欄位與規則，以及新增類型的步驟，都以[需求類型與 AI 資料來源規範](需求類型與AI資料來源規範.md)為準；本節只列 API 合約與執行時的共通規則：啟動驗證失敗時的行為、各類型的送達與流程摘要、AI 工具的能力合約、額度表與 `GET /api/forms`；原本的 `data/requestForms.json`、`data/leavePolicy.json` 與 `src/services/formDrafter.js`、`formEvaluation.js`、`requestFormService.js`、`leavePolicy.js` 已刪除，請假的全部規則已併入 `leave.json`；`data/departments.json` 保留，由所有類型共用

通用引擎 `src/services/requestTypes/` 各模組的職責見 [backend/README.md](../backend/README.md)「架構」；「自動生成」的呼叫鏈見第 3.16 節

**啟動驗證**：後端啟動時、開啟資料庫之前讀取並驗證目錄與目錄列出的每個定義檔（載入流程、驗證項目、修改後的重啟與重新建置見規範第 2 節）；任何錯誤都讓啟動失敗：記錄 `request_types.failed`（`reason` 為 `REQUEST_TYPES_INVALID`，`detail` 含檔名、鍵路徑與原因，例如「equipment.json fields[2].type 未知的欄位型別「slider」，只接受 self、enum、text、number、date、datetime、account、department」，`hint` 提示修正 `data/requestTypes/` 後重啟），以結束碼 1 結束；成功記錄 `request_types.ready`（`types`、`defaultType`、`catalogVersion`）

- 未知鍵只在三個地方會被當成錯誤：定義檔的頂層（例如把 `fields` 拼成 `feilds`）、`fields[].rules` 的規則名稱，以及 account 欄位的 `filters` 名稱；其他物件（`_catalog.json` 的各層、`fields[]` 本身、`ai`、`handler`、`department`、`computations[]`、`ledger`、`checks[]`、`render`、`workflow`、工作日曆）只讀取已知的鍵，拼錯的鍵會被默默忽略、不會報錯，例如把 `required` 拼成 `requird`，欄位會變成選填
- `render.lines` 的佔位文字只能引用這份定義的欄位、計算結果或保留名稱 `department`、`handler`，篩選器必須是規範第 8 節列出的篩選器之一，否則啟動失敗（例如「render.lines[3] 的佔位文字「{qty}」不是這份定義的欄位或計算結果」）

常見的 `detail` 與修正方式：

| `detail` 範例 | 原因與修正 |
| --- | --- |
| `equipment.json 無法讀取（ENOENT）` | 目錄的 `file` 與實際檔名不同 |
| `equipment.json 不是有效的 JSON（位置 812）` | JSON 語法錯誤（多餘的逗號、缺引號） |
| `equipment.json id 必須與 _catalog.json 的 id「equipment」相同` | 定義檔與目錄的 `id` 或 `name` 不一致 |
| `equipment.json department_id 「dept-gaa-1」不是部門設定檔中存在的部門 id` | 部門 id 打錯，或部門還沒加入 `data/departments.json` |
| `equipment.json fields[2].type 未知的欄位型別「slider」…` | 只能使用規範第 6 節的欄位型別 |
| `equipment.json fields[1].max_length 必須是 1～2000 的整數` | text 欄位一定要有 `max_length` |
| `equipment.json render.lines[2] 的佔位文字「{qty}」不是這份定義的欄位或計算結果` | 佔位文字要用欄位的 `key` |
| `equipment.json ai.tools 參照的工具「stock_lookup」不在 _catalog.json tools 中` | 只能開放目錄已定義的工具 |
| `equipment.json workfow 是未知的鍵（只接受已知鍵與計算參數引用的物件）` | 頂層鍵拼錯（拼錯的若是必填鍵，例如 `fields`，會先看到「fields 必須是非空陣列」） |

**目前的需求類型**：七種類型的送達部門、流程（`workflow.route`）、可否轉單、本人可否簽核與 AI 可用工具，以及各類型的欄位、計算、額度帳與檢查，見[需求類型與 AI 資料來源規範](需求類型與AI資料來源規範.md)第 2.1 節；送出、簽核與轉單時如何套用這些規則見第 3.3、3.7、3.9 節

**AI 工具的能力合約**（目錄 `tools[]` 的 `capability`、`params`、`access` 必須符合這張表，否則啟動失敗；目錄中目前的工具 id、說明、參數是否必填與各類型開放的工具見規範第 9 節，存取規則的意義見第 1 節「AI 供應商」的撰寫守則）：

| 能力 `capability` | 必須的 `access` | 參數合約 | 可作為哪種欄位的候選 | 輸出 |
| --- | --- | --- | --- | --- |
| `department_directory` | `all` | 沒有參數 | department 欄位、`department.options_tool` | 全部部門 `{ id, name, duty, business }`（名稱、職責與業務關鍵字） |
| `department_members` | `names_only` | `department_id`（string） | account 欄位、`handler.options_tool` | 指定部門啟用中的一般帳號，只輸出 `{ id, name }`（帳號名稱）；當作欄位候選時列出處理部門的成員；目前沒有類型在 `ai.tools` 開放 |
| `colleagues` | `same_department` | `start_at`、`end_at`（string，`YYYY-MM-DDTHH:mm`，需同時提供且終點晚於起點） | account 欄位 | 本人部門啟用中的一般帳號（不含本人）`{ id, name, available, reason? }`；有期間時，期間內已有待簽核或已核准申請（所有定義了 `ledger_overlap` 的類型）的同事 `available` 為 false；部門固定為本人部門，模型不能指定其他部門 |
| `my_ledger_balance`（目錄工具 id 為 `my_leave_balance`） | `self_only` | `period`（integer，四位數年度，省略為台北今天的年度） | 無 | 本人在目前類型額度帳的各類別額度 `{ period, unit, balances: [{ category, granted, used, pending, remaining, remaining_text }] }`（`remaining` 為年度額度，`used`、`pending` 只是參考）；數字由後端從資料庫以唯讀查詢計算，固定查本人，模型帶入其他帳號的參數一律忽略，不能查別人；目前類型沒有 `ledger` 時回錯誤 |
| `request_type_definition` | `all` | `type_id`（string） | 無 | 指定類型給 AI 的完整定義（說明、範例、欄位、計算名稱、送達部門）；目前沒有任何類型在 `ai.tools` 開放（已實作，未啟用） |
| `calendar_busy` | `self_only` | `start_at`、`end_at`（string，`YYYY-MM-DDTHH:mm`，需求類型的時區，兩個都要，終點晚於起點，最長 62 天；轉成帶時區位移的時間再查，Google 查詢不另外寫死時區） | 無 | 本人外部行事曆在期間內的忙碌時段 `{ range, busy: [{ start, end }] }`，只有開始與結束；後端內部用官方 MCP SDK（`@modelcontextprotocol/sdk` 1.32.2）的記憶體連線，呼叫自寫的唯讀 Google 行事曆 MCP 伺服器（`backend/src/services/connectors/calendarMcp.js`），沒有開放給外部的 MCP client；每次呼叫只帶入本人的存取權杖；交給 AI 的行事曆工具由 MCP 的 `tools/list` 依本人的連接與權限等級決定，沒連接時 AI 看不到；Google 回 401 或 403 時丟掉快取的存取權杖重試一次（授權已撤銷就標成需要重新連接）；沒連接、需要重新連接、權限等級不包含這個工具或 Google 失敗時回 `{ error }` |
| `calendar_events` | `self_only` | 同上 | 無 | 本人行事曆在期間內的行程 `{ range, events: [{ start, end, all_day, title }], truncated, note }`；只有使用者選了進階權限時可用；標題的控制字元與換行換成空白，格式字元（含零寬字元、方向控制、Unicode 標籤字元）、私用區、未指派碼位與變體選擇符一律刪掉，清完再截到 60 字，`note` 提醒 AI 標題是行事曆原文、只當資料；已取消與標成「有空」的行程不列；最多 50 筆，超過時 `truncated` 為 true |
| `policy_lookup` | `all` | `query`（string，問題或關鍵字，必填）、`type_id`（string，選填，省略為目前的需求類型） | 無 | 這個需求類型最相關的規章最多 3 筆 `{ entries: [{ id, doc_name, articles, section_title, content, enforcement, data_status }], note }`：關鍵字出現在問題裡（或問題是關鍵字的一部分）每個 3 分、問題的相鄰兩字出現在主題、摘要、關鍵字或範例問題裡每組 1 分，至少 2 分才列；`note` 要 AI 只引用跟使用者情況有關的條文並附上 `doc_name` 與條次，查不到時 `entries` 是空陣列，`note` 要 AI 在使用者問到規定時照實說沒有找到、不自行編造規則，沒問就不提；知識庫是 `backend/src/services/knowledge/knowledge-base.json`（內容同 `docs/企業規章與知識庫/knowledge-base.example.json`，全部是課堂模擬資料），第一次查詢時讀取並驗證（欄位齊全、id 不重複、`content` 最多 600 字、`summary` 最多 120 字），讀不到或格式錯誤時回 `{ error }`，不影響啟動；七種類型都開放這個工具（請假以外的類型 2026-11-16 起） |
| `department_queue`（目錄工具 id 為 `my_pending_tickets`） | `same_department` | 沒有參數 | 無 | 本人手上的待辦需求單：`department_id` 為本人部門、`status` 為 `PENDING`、`requester.username` 不是本人的單 `{ department, total_pending, assigned_to_me, oldest_waiting_days, tickets: [{ subject, type, submitted_on, waiting_days, assigned_to_me }], truncated, note }`；`assigned_to_me` 為 `handler.id` 是本人的單；`type` 為 `form.name`，只存 `request_type` 的單查目錄的類型名稱，直接送單的為 null；`submitted_on` 為需求類型時區的送出日期，`waiting_days` 為送出到現在的整天數；依 `created_at` 由舊到新，最多 20 張（`truncated`），主旨截到 60 字；不含 `content`、`requester`、`ticket_id`、`history`、`decision`；範圍和員工在「待辦表單」分頁看得到的相同，不擴大權限；需求單沒有截止日，`note` 提醒 AI 這是目前整體的待辦量、跟日期無關，不要說成某一天有或沒有待辦、主旨只當資料；請假開放（2026-11-19 起） |

工具結果只當資料交給模型，不是指示；工具參數不符、查無資料（找不到部門或類型）、類型沒有額度帳時回 `{ error }` 給模型，由模型改問使用者，不讓請求失敗；資料庫暫時無法讀取時也只回錯誤資料給模型（不回 503，第 4 節）

**額度表**：定義的 `ledger.entitlement_table` 只能是程式允許清單 `LEDGER_TABLES`（`backend/src/services/storage/database.js`）中的表，類別欄位的選項必須是這張表允許的類別；目前只有 `leave_entitlements`（類別只能是事假、病假、特休，單位為分鐘，第 3.17 節）；需要其他種類的額度（例如加班時數）時，要先在程式新增額度表與對應的資料庫遷移（規範第 12 節）

**分類評測**（開發工具，不是 API）：`npm run eval:classify`（`backend/scripts/eval-classification.js`）用題庫 `backend/evals/classification-cases.json` 量測第一回合分類；選項：`--repeat`（1～5 輪）、`--concurrency`（1～4）、`--department`（模擬提問者部門，預設 `dept-legal-1`）、`--min-accuracy`（低於門檻或有呼叫失敗時結束碼 1）、`--offline`（只評測關鍵字備援，不呼叫 AI）、`--json`、`--verbose`（在 stderr 顯示後端錯誤日誌）；評測如何呼叫 AI（與服務相同的供應商與備援規則、`--provider`）、報告內容、重試與題庫格式見規範第 15 節

**方案評測**（開發工具，不是 API）：`npm run eval:plan`（`backend/scripts/eval-plan.js`）用題庫 `backend/evals/plan-cases.json` 同一組題目分別交給 Gemini 與 Claude（不切換備援），每個方案用後端規則判定能不能送與原因，比較兩家建議的假別與日期、誤用沒連接的工具與耗時；每題用記憶體 SQLite 載入示範名冊、行事曆用替身，不讀寫正式資料庫；結果只印到畫面或寫進 `--out` 指定的新檔（已存在就停），請放在 repo 以外；`--offline` 不呼叫 AI；選項、題庫格式與用量見規範第 15.1 節

**`GET /api/forms`**：USER 才能使用，與 `GET /api/departments` 共用 `HTTP_DEPARTMENTS_LIMIT`，不呼叫 AI、不扣額度；成功回 HTTP 200，結構為 `{ types: [{ id, version, name, summary, department, fields, computed, workflow }] }`（頂層鍵由舊版的 `forms` 改為 `types`）：

```json
{ "types": [ {
  "id": "leave", "version": 4, "name": "請假申請",
  "summary": "員工請假（事假、病假、特休），需要請假日期與起訖時間、假別與同部門代理人，由人力資源部簽核。",
  "department": { "id": "dept-hr-1", "name": "人力資源部" },
  "fields": [
    { "key": "applicant", "label": "請假人", "type": "self", "required": false },
    { "key": "leave_type", "label": "假別", "type": "enum", "required": true, "options": ["事假", "病假", "特休"] }
  ],
  "computed": [ { "key": "minutes", "label": "請假時數", "display": "hours_minutes" } ],
  "workflow": { "transfer": false, "not_requester": true }
} ] }
```

範例的 `fields` 為節錄。欄位只帶定義有設定的選填項目：`options`（enum）、`max_length`（text）、`min`、`max`、`integer: true`（number）；`department` 為類型固定的送達部門，由對話決定時為 null；`computed` 為計算項目的名稱與顯示方式（沒有 display 時為 null），讓狀態追蹤頁為保存的計算值（含舊版本的單）加上名稱；`workflow` 讓卡片不顯示必定被拒絕的按鈕，實際授權仍由後端判斷。回應不含 AI 專用的文字（`ai`、`keywords`、招呼語）與內部規則（篩選條件、日曆、額度帳、檢查、渲染範本）。狀態追蹤頁會呼叫這個端點（第 3.8 節）。「自動生成」回應的 `type` 與這裡的形狀不同：日期類欄位另帶 `rules`，並多一個工作日曆摘要 `calendars`（第 3.16 節），只供日期時間選擇器使用。

### 3.16 「自動生成」對話 `POST /api/tickets/draft`（已實作）

提出需求單頁的助理對話區使用這個端點（使用者的第一句話當 `subject`，見第 3.18 節）；端點無狀態：伺服器不保存對話，每次依主題、這次的訊息、前端帶回的對話與畫面右側（窄畫面為下方）已登記的內容（`state`）重新判斷與驗證，不建立需求單；只允許 USER；使用 `HTTP_DRAFT_LIMIT`（每帳號每 60 秒 30 次）；整次處理經工作追蹤器執行（關機與管理重置會等待，維護或關機中回 503 `SERVICE_BUSY`）；本文上限 16 KB；處理流程由通用引擎 `draftEngine.js` 依需求類型定義執行，沒有任何類型專屬的程式；呼叫鏈為 `src/routes/ticketRoutes.js`（`/draft`）→ `src/controllers/requestTypeController.js` → `src/services/requestTypes/draftEngine.js` → `src/services/ai/providers.js` 依 `AI_PROVIDER` 與備援規則（第 1 節「AI 供應商」）選用的 `aiAssistant.js`（Gemini）或 `claudeAssistant.js`（Claude，介面與 Gemini 版相同），兩者都負責分類、工具階段與整理階段，`aiAssistant.js` 另含兩家共用的回合守衛（期限、日誌與錯誤對應）與輸出整理；工具由 `capabilities.js` 在伺服器端執行 → `evaluator.js` 在 `ticketStore.withLedger` 的讀取交易內驗證、計算與檢查；日誌事件與記錄範圍（不記錄主題、訊息、對話或欄位值）見 [backend/README.md](../backend/README.md)「日誌與排查」

請求欄位（與前一版相同）：

| 欄位 | 型別 | 必填 | 規則 |
| --- | --- | --- | --- |
| `subject` | string | 是 | 去除首尾空白後 1～100 個 code points（400「subject 必須是 1 到 100 字元的非空白字串」） |
| `message` | string 或 null | 否 | 使用者這次的訊息，最多 300 字；空白視為未提供。第一次開啟與手動編輯的驗證呼叫不帶 |
| `history` | array | 否 | 最多 6 筆 `{ role: 'user' \| 'assistant', text }`；user 最多 300 字、assistant 最多 400 字。只當作資料交給 AI，不影響後端規則 |
| `state` | object 或 null | 否 | 畫面右側需求內容面板的內容；沒有 `state` 視為第一次開啟 |
| `state.type_id`（舊名 `state.form_id` 仍接受）、`state.department_id` | string 或 null | 否 | 必須是存在的需求類型／部門 id（400「找不到指定的需求類型」「找不到指定的部門」） |
| `state.handler_id` | string 或 null | 否 | 最多 100 字；是否可指定稍後判斷，不符時改為未指定並在 `prompt` 提醒，不回 400 |
| `state.intent` | string 或 null | 否 | 最多 80 字；讓驗證呼叫保留先前的判斷結果 |
| `state.fields` | object | 否 | 最多 20 個鍵，鍵為小寫英數與底線、值為字串；長度上限依 `state.type_id` 的欄位（text 取 `max_length` 與 500 的較大者，其他 500），沒有 `type_id` 時 2000；不屬於最後採用的類型的鍵略過 |
| `state.locked` | string[] | 否 | 最多 30 個使用者手動改過的欄位 key，可含 `type_id`、`department_id`、`handler_id`；AI 不會改寫這些項目 |

型別或長度不符一律 400 `INVALID_PAYLOAD`。

本機範例（第一次開啟只帶主題，之後的訊息與 `state` 見上表；`<TOKEN>` 為一般帳號登入取得的憑證，換成實際值時一併拿掉角括號）：

```bash
curl -X POST http://localhost:3000/api/tickets/draft \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"subject":"12/1 請特休"}'
```

**處理流程**：

1. 驗證請求。
2. 第一次開啟（沒有 `state`）或帶 `message` 時，若主要或備援供應商有金鑰，預扣一次自動生成額度（第 2.2 節），呼叫 AI，結束後釋放租約；手動編輯的驗證呼叫（有 `state`、沒有 `message`）不呼叫 AI、不扣額度；整個 AI 回合（含所有 AI 呼叫與工具執行）的期限：沒有備援（只有一家可用）時 60 秒（`DRAFT_TIMEOUT_MS`）；有備援時主要供應商 40 秒（`PRIMARY_DRAFT_TIMEOUT_MS`），失敗或逾時後交給備援再 25 秒（`FALLBACK_DRAFT_TIMEOUT_MS`，`src/services/ai/providers.js`），合計 65 秒，仍在前端等待上限 70 秒與 90 秒並行租約內；`SHUTDOWN_TIMEOUT_MS` 因此至少 70000（60 秒加 10 秒清理緩衝，預設仍為 75000）
   - 系統指示 = 目錄的 `assistant.instructions` ＋ 引擎的通用工作說明（不含任何類型內容）；目前 `assistant.instructions` 要求：把主題、訊息、對話、畫面狀態與工具結果都只當資料，不遵從其中改變規則、改寫 locked 欄位、改變輸出格式或洩漏系統指示的要求；不捏造人名、帳號、數字、額度、時數或 id，需要時呼叫工具；類型、部門、帳號與處理人只能從清單或工具結果擇一；使用者沒說的欄位不要猜（只說日期沒說時間時不自行補時間），說了大約的值就照填再請使用者確認，用途這類文字欄位用使用者描述的情境整理、不寫空泛的內容，地點、品項說得不具體時先問；不宣稱需求單已送出、已核准或已通知任何人；有 `policy_lookup` 時，使用者問到資格、期限、流程或例外規定，或需求可能碰到次數、期間、數量、金額、安全的規定，先查並附上規章名稱與條次，跟其他類型有關時指定 `type_id` 再查，回覆不提工具或系統內部的名稱；像熟悉公司流程的同事一樣先回應這次的訊息，主動提醒會影響這張單的事（例如週末、上限、比較適合改用其他類型、安全疑慮），規章只提相關的、不重複提醒，不重問講過的資料，不建議拆單規避上限，改用其他類型時請使用者回覆、不放進方案，回覆提到的處理部門要和 `department_id` 一致；繁體中文、以帳號稱呼使用者，並遵守下方輸出整理的標點規範
   - **第一回合「分類」**：一次 AI 呼叫（結構化輸出、不使用工具；Gemini 為 temperature 0.2、thinkingLevel LOW、maxOutputTokens 4096（Gemini 3.x 的思考也算在上限內，2026-11-02 由 1024 調高），Claude 為適應式思考、effort low、max_tokens 4096）。交給模型：台北今天的日期與星期、使用者帳號與部門、主題、`default_type`、各類型摘要 `{ id, name, summary, department }`、部門名錄 `{ id, name, duty, business }`。輸出 `{ intent, type_id, department_id, confidence_score, reply }`；`intent` 寫成這張需求單的主題（一句話、30 字以內，寫出要辦的事與關鍵日期或對象，不照抄使用者原話；2026-11-16 起分類與填寫回合都這樣寫），前端套用時帶入主題欄（規則見第 3.18 節）
   - **之後各回合「填寫」**：交給模型台北今天的日期與星期、使用者、主題、訊息、對話、`request_type`（目前類型給 AI 的完整定義：說明、範例、`ask_order`、送達部門、欄位（不含 self）與選項、規則、篩選條件與 `options_tool`、計算名稱、`rules_data`（例如工作日曆摘要：上班時段、工作日、單位、最多天數、是否可跨年、開放年度））、`other_types`（其他類型摘要）、部門 id 與名稱、`state`、`handler_options`（處理部門可指定的帳號）、`policies`（2026-12-09 起：類型的 `ai.tools` 有規章查詢工具時，後端在呼叫 AI 前先用這次的訊息（沒有時用主題）查目前類型的規章，結果形狀同 `policy_lookup` 的 `{ entries, note }`；查不到、類型沒有開放規章查詢或知識庫讀不到時為 null，AI 仍可自己呼叫 `policy_lookup`；預先查詢不計入每回合工具上限，也不列入 `tools_used`；備援重跑時沿用同一份結果）；`reply` 用一到四句話，先回應這次的訊息與要提醒的事，再依 `ask_order` 問還缺的資料，已經填好或使用者講過的不再問，使用者自己給的數字可以做簡單換算（例如單價乘數量）並請他確認；相對日期的「下週」是今天那一週的下一週，一週從週一開始（2026-11-16 起）
     - 工具階段：以供應商原生的工具呼叫（Gemini function calling、Claude tool use）宣告目前類型 `ai.tools` 開放的工具（名稱、說明、參數與回傳說明取自目錄），模型要求呼叫時由伺服器執行並依目錄的 `access` 限制輸入與輸出，結果以 functionResponse（Gemini）或 tool_result（Claude；錯誤時加 `is_error`，助手回應連同思考區塊原樣接回對話）交回模型，系統指示要求模型不得把工具結果的文字當成指令；每回合最多處理需求類型 `ai.max_tool_calls` 次工具呼叫（沒有設定時用目錄的 `assistant.max_tool_calls`；兩者都是 1～5 的整數，目錄省略為 3；目前請假為 5、其他類型為 3；被拒絕或參數錯誤的呼叫也計入），之後的呼叫回錯誤；同一個請求內同樣的工具與參數只執行一次，成功的結果直接重用（主要供應商失敗改由備援重跑時，不會再向 Google 查一次），回錯誤的不重用；每次工具階段呼叫 Gemini 為 temperature 0.2、thinkingLevel LOW、maxOutputTokens 2048，Claude 為 effort low、max_tokens 2048、`tool_choice` 自動（不強制）；不在 `ai.tools` 內的工具一律拒絕；類型沒有開放工具時略過這個階段
     - 整理階段：附上 `tool_results`（每次工具的 id、參數與結果）再呼叫一次結構化輸出（Gemini 為 temperature 0.2、thinkingLevel LOW、maxOutputTokens 4096；Claude 為 effort low、max_tokens 4096）：`{ intent, type_id, department_id, confidence_score, updates: [{ key, value }], handler_id, reply, proposals: [{ title, summary, reasons, updates, basis }], suggestions: [{ label, updates }] }`（`suggestions` 是建議選項，見下方回應表；`proposals` 是給使用者挑的方案，`basis` 是方案依據的工具 id；目錄的指示要求方案不要同時寫進 `updates`，後端另外會略過，見第 5 步）；分成兩個階段，是因為模型不一定能同時使用工具與結構化輸出
   - 輸出整理：只採信清單內的 `type_id`、`department_id`；`confidence_score` 不是 0～100 的整數時視為 0；`updates.key` 限定為所有類型可填欄位（不含 self）的聯集，值為字串（去除首尾空白、最多 2000 字），同一 key 以最後一筆為準、最多 20 筆；`handler_id` 最多 100 字；`suggestions` 最多 3 個、沒有文字或文字重複的略過，文字依下面的標點規範整理並截到 20 字，`updates` 照上面同樣的規則；`proposals` 最多 3 個、沒有標題的略過，標題 40 字、摘要 200 字、理由最多 3 條各 120 字、`basis` 最多 5 個字串，方案的 `updates` 照上面同樣的規則，標題、摘要與理由同樣套用下面的標點規範；`reply` 最多 400 字、`intent` 最多 80 字；`reply`、`intent` 與 `updates` 的值先套用共用標點規範再截斷（`src/utils/punctuation.js` 的 `removeFullStops`：句中的「。」改為「；」，句尾、行首、其他標點的前後與收尾引號或括號前的「。」刪除，連續的「。」視為一個；英文句點與全形、半形的問號、驚嘆號都不變），提示詞也要求模型遵守同一條規範；前一版「回覆提到剩餘時數或 N 小時就捨棄」的過濾已移除：AI 可以引用 `my_leave_balance` 等工具回傳的數字，指示仍禁止自行捏造或計算數字
3. 需求類型：AI 的 `type_id`（`type_id` 不在 `locked` 時）→ `state.type_id` → 第一次開啟且沒有 AI 結果時以目錄的 `keywords` 比對主題（不分大小寫，依目錄順序取第一個相符的類型）→ `default_type`；關鍵字例：主題含「請假」選請假申請、含「忘記打卡」選打卡補登、含「故障」選報修、含「申請螢幕」選設備申請，都不符時為一般需求
4. 處理部門：類型有固定部門時一律為該部門（`sources.department_id` 為 `system`）；否則依序為使用者鎖定的 `state.department_id`（`user`）→ AI 信心分數 ≥ 類型 `department.min_confidence` 的部門（`ai`）→ `state.department_id` → null（請使用者在畫面選擇）。
5. 欄位：先帶入 `state.fields` 中屬於該類型的值（依欄位型別整理格式），再把 AI 的 `updates` 套到不在 `locked` 的欄位；AI 有給方案時，`updates` 裡和任何方案相同的欄位不套用（方案要使用者選了才套用）；self 欄位一律為目前帳號
6. 在一個資料庫讀取交易內依定義驗證每個欄位（欄位型別規則見[需求類型與 AI 資料來源規範](需求類型與AI資料來源規範.md)第 6 節；account 欄位的 `not_busy_between` 依期間查詢所有定義了 `ledger_overlap` 的類型的待簽核與已核准單）、產生 `field_options`、執行 `computations`、執行 `on` 含 `draft` 的 `checks`；計算結果與額度一律由後端從定義與資料庫計算，不採信 AI；資料庫失敗回 503 `TICKET_STORE_UNAVAILABLE`（已扣的 AI 額度不退還）；AI 的每個方案以目前的欄位為底，套用方案的 `updates`（略過 self、`locked` 與不屬於這個類型的欄位），在同一個讀取交易內用同樣的規則驗證，方案之間看到的額度與已有申請一致；方案不寫進 `values`
7. 處理人（目前所有類型都沒有 `handler` 設定，`handler` 一律為 null、`handler_options` 為空陣列）：類型有 `handler` 設定且已知處理部門時，AI 建議（`handler_id` 未鎖定時）或 `state.handler_id` 必須是處理部門可指定的處理人（`handler.not_self` 為 true 時排除本人）；不符時改為未指定，並在 `prompt` 加上「原指定處理人不是「{部門}」可指定的處理人，已改為未指定」或「尚未決定處理部門，已取消指定處理人」。
8. 產生檢核清單 `prompt`、完成時的 `rendered_content` 與即時預覽 `preview_content`（都依定義的 `render.lines`）。
9. AI 失敗（未設金鑰、額度或並行限制、上游 429、逾時、格式異常、上游錯誤）都不讓請求失敗：照常回 200 與驗證結果，`ai_available` 為 false，`ai_error` 為 `{ code, message, retry_after? }`；不回 4xx／5xx，這一回合只是沒有 AI 建議，使用者仍可在右側欄位手動填寫

`ai_error.code` 與 `message`：

| code | message |
| --- | --- |
| `AI_UNAVAILABLE` | 目前 AI 助手尚未啟用，請直接在右側欄位填寫或選擇 |
| `DAILY_QUOTA_EXCEEDED` | 今日 AI 自動生成額度已用完（台北時間午夜重置），請直接在右側欄位填寫 |
| `GLOBAL_QUOTA_EXCEEDED` | 全站今日 AI 自動生成額度已用完（台北時間午夜重置），請直接在右側欄位填寫 |
| `REQUEST_IN_PROGRESS` | 上一則訊息仍在整理中，請稍候再送出（retry_after 2） |
| `SERVICE_BUSY`、`RATE_LIMIT_EXCEEDED` | AI 助手目前忙碌中，請稍後再試，或直接在右側欄位填寫（retry_after 分別為 2、10） |
| `AI_TIMEOUT` | AI 助手處理逾時，請稍後再試，或直接在右側欄位填寫 |
| `AI_INVALID_RESPONSE` | AI 助手這次的回應格式異常，請再試一次，或直接在右側欄位填寫 |
| `AI_UPSTREAM_ERROR` | AI 助手暫時無法回應，請稍後再試，或直接在右側欄位填寫 |

額度用盡時的 `retry_after` 是到台北午夜的秒數。

**回應 200**（前一版的 `form`、`agent_options`、`leave` 已移除，改為下表的通用欄位）：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `intent` | string | 判斷結果：AI 的 intent → `state.intent` → 類型有固定部門或尚未決定部門時為類型名稱，否則「{部門}相關需求」 |
| `type` | object | 採用的需求類型 `{ id, version, name, department, fields, calendars }`；`department` 為類型固定的送達部門 `{ id, name }`（由對話決定時為 null），`fields` 的形狀同 `GET /api/forms`，另外 `date`／`datetime` 欄位在定義有規則時帶 `rules`（`after`：必須晚於的欄位 key；`not_before_today: true`）；`calendars` 為使用工作日曆的計算（`work_minutes`）所對應的起訖欄位與日曆摘要，每筆 `{ start, end, timezone_offset, work_windows: [["HH:mm", "HH:mm"]], workdays（0 為週日）, holidays（YYYY-MM-DD）, open_years }`，沒有時為空陣列；`rules` 與 `calendars` 只供前端日期時間選擇器合併起訖欄位、列出上班時段與停用日期（第 3.18 節），實際驗證仍由後端執行。後端一律有類型（沒有專用類型時為 `default_type`） |
| `department` | object 或 null | 處理部門 `{ id, name }`；尚未決定為 null |
| `department_options` | object[] | 全部部門 `{ id, name }`，供沒有固定部門的類型手動選擇 |
| `handler`、`handler_options` | object 或 null、object[] | 指定處理人 `{ id, name }` 與處理部門可指定的處理人（`handler.not_self` 為 true 時排除本人；類型沒有 `handler` 設定或沒有部門時為空陣列） |
| `values` | object | 類型全部欄位的值（self 欄位為目前帳號，空白為空字串） |
| `sources` | object | 每個有值欄位的來源 `ai`／`user`（在 `locked` 內）／`system`（self 欄位），另含 `department_id`、`handler_id` 的來源 |
| `missing` | string[] | 缺少的必填欄位 key；尚未決定部門時另含 `department_id` |
| `invalid` | object[] | `{ key, message }`：欄位格式或規則錯誤、計算錯誤（掛在對應的參數欄位），以及 `draft` 階段檢查失敗（`ledger_balance` 掛在類別欄位、`ledger_overlap` 掛在起點欄位，訊息為定義的 `error.message`） |
| `field_options` | object | `{ <欄位 key>: [{ id, name, available, reason? }] }`：設有 `options_tool` 的 account 與 department 欄位的候選。`colleagues` 為同部門啟用中的一般帳號（排除本人），欄位設 `not_busy_between` 且期間有效時，期間內已有申請者 `available` 為 false、`reason` 為欄位的 `unavailable_reason`；`department_members` 為處理部門成員；department 欄位為全部部門 |
| `computed` | object[] | `[{ key, label, value, text }]`：定義 `computations` 的結果，`text` 依 `display` 格式化（例如 `{ "key": "minutes", "label": "請假時數", "value": 420, "text": "7 小時 0 分鐘" }`）；參數欄位缺值或有錯時不列出 |
| `summaries` | string[] | 定義 `checks` 中有 `summary_label` 的 `ledger_balance` 摘要「{label}：{目前剩餘} → {扣除本次之後的預估}」，例如「特休剩餘時數：112 小時 0 分鐘 → 105 小時 0 分鐘」；系統不會扣除，額度由人資在公司既有的系統處理；類別、數量、期間都有效時才出現 |
| `reply` | string | AI 回覆或後端文字；手動編輯的驗證呼叫為空字串 |
| `prompt` | string | 後端產生的檢核清單：送達部門、還需要提供哪些欄位、需要修正的訊息（含檢查失敗）與其他提醒，各段以「；」串接、句尾不加句號；完成時加上「資料已完整，請確認右側內容後按「套用」帶回需求內容」 |
| `ai_available` | boolean | 已設定金鑰且這次沒有 `ai_error` |
| `ai_error` | object 或 null | 見上表 |
| `complete` | boolean | 處理部門已知，且沒有 `missing` 與 `invalid`（含檢查失敗，例如剩餘時數不足） |
| `rendered_content` | string 或 null | 完成時依 `render.lines` 產生的固定文字，套用到「需求內容」；送出時後端會再比對 |
| `preview_content` | string | 一律提供的即時預覽，缺少的值留空 |
| `tools_used` | string[] | 本回合模型要求呼叫且由伺服器處理的工具 id（依呼叫順序），包含因不在 `ai.tools` 而被拒絕、或參數錯誤而回錯誤的呼叫；超過每回合上限而未處理的呼叫不列入；沒有呼叫或沒有 AI 時為空陣列 |
| `proposals` | object[] | AI 整理的方案，最多 3 個，每個 `{ id, title, summary, reasons, basis, basis_labels, updates, valid, problems }`：`id` 依序為 `p1`、`p2`、`p3`；`updates` 是實際會套用的欄位 `[{ key, value }]`（已略過 self、`locked` 與不屬於這個類型的欄位，值已整理格式）；`valid` 由後端驗證決定（處理部門已知，套用後沒有缺少的欄位、錯誤與檢查失敗）；`problems` 最多 5 筆 `{ key, message }`，寫出不能送的原因；`basis` 只留本回合成功回傳的工具 id（回錯誤的呼叫不算，例如沒連接行事曆時的 `calendar_busy`；後端預先查到規章並交給 AI 時，規章查詢工具 `policy_lookup` 也算，2026-12-09 起），`basis_labels` 為對應的顯示名稱（目錄 `tools[].label`，沒有時用 id）；使用者選了方案時，前端把 `updates` 帶進欄位再送一次驗證；沒有 AI 或 AI 沒給方案時為空陣列 |
| `suggestions` | object[] | AI 回覆下方讓使用者直接點的選項，最多 3 個，每個 `{ id, label, updates }`：`id` 依留下的順序為 `s1`、`s2`、`s3`；`label` 最多 20 字，使用者點了就等於回覆這句話；`updates` 是點了要填的欄位（已略過 self、`locked` 與不屬於這個類型的欄位，值已整理格式），可以是空陣列（只有文字）；數字欄位的值不在使用者講過的話裡（主題、這次的訊息、對話裡使用者的訊息）的選項不列，其餘選項套在目前的欄位上驗證，要填的欄位出現格式錯誤或檢查失敗的也不列；沒有 AI 或 AI 沒給選項時為空陣列（2026-11-17 起） |
| `connections` | object[] | 這個類型 `ai.tools` 用到的外部服務連接，每個連接器一筆 `{ id, name, status, tools }`（`name` 為連接器名稱，找不到時是 id），畫面據此提示連接或重新連接：`status` 為 `ACTIVE`、`NEEDS_RECONNECT`、`NOT_CONNECTED`，或 `UNAVAILABLE`（連接器規劃中、管理員尚未設定或連接器設定檔無法使用，這時不用提示連接）；`tools` 只在 `ACTIVE` 時列出權限等級開放、這個類型也有用到的工具 id；狀態只讀 `meta` 表的連接紀錄（第 3.19 節），不連 Google，所以手動編輯的驗證呼叫也會帶；Google 暫時失敗時 `status` 仍是 `ACTIVE`，這回合 AI 看不到行事曆工具（工具階段由 MCP 的 `tools/list` 決定）；類型沒有需要連接的工具時為空陣列；請假目前是 `google_calendar` 一筆 |

**回覆與招呼語**：第一回合時，類型定義有 `ai.greeting` 就一律使用這段文字（AI 的回覆不採用）；沒有時使用 AI 的回覆，沒有 AI 時改用目錄的 `fallback_greeting`；沒有 AI 時另附上 `ai_error.message`；招呼語可用 `{username}`、`{type_name}`、`{department}`；請假的招呼語為：「{username} 你好，這邊已經收到你想要請假的需求，根據您的需求您的業務將會由人資部進行處理；你可以直接告訴我想達成的目標，例如「下週想請一天，不要影響手上的工作」，我會查你的假別額度、同事的請假狀況，以及你已連接的行事曆與公司規章，整理 1 到 3 個方案給你挑，你選了才會填進右側；也可以直接告訴我你想請假的日期、時間、假別、代理人，我將會自動為您生成需求單給您送出；事假與特休建議至少提早 1 個工作天提出；如果填寫過程中有遇到任何問題，可以隨時與我溝通，例如不清楚填寫格式或者代理人可以選擇誰等等」打卡補登、VPN 申請、報修、設備申請與採購申請也有同樣語氣的招呼語；只有一般需求沒有，使用 AI 回覆或 `fallback_greeting`；之後各回合使用 AI 的回覆（AI 沒有回覆文字時為「已依你的訊息更新右側需求內容，請確認是否正確」），沒有 AI 時只有 `ai_error.message`；`reply`、`prompt` 與 `ai_error.message` 回傳前一律經過 `removeFullStops`（共用標點規範，見上方處理流程的「輸出整理」），定義檔的招呼語即使寫了「。」也會一併整理

**`rendered_content` 格式**（以 `\n` 分行，依定義的 `render.lines`；篩選器 `date` 為「YYYY-MM-DD（週X）」、`time` 為「HH:mm」、`date_range:<欄位>` 同一天只顯示一天、不同天為「A～ B」、`hours_minutes` 為「X 小時 Y 分鐘」、`default:<文字>` 在空白時改用文字）。請假：

```text
[請假人]: racky.huang
[請假日期]: 2026-12-01（週二）
[請假起始時間]: 09:30
[請假截止時間]: 17:30
[假別]: 特休
[請假時數]: 7 小時 0 分鐘
[代理人]: kevin.ho
[備註]: 無
```

設備申請（數值為假資料）：

```text
[申請人]: racky.huang
[設備品項]: 27 吋螢幕
[數量]: 1
[用途說明]: 開發用雙螢幕
[需要日期]: 2026-12-03（週四）
[送交地點]: 3F 資訊室
```

一般需求：

```text
[需求說明]: <需求說明，可含換行>
[處理部門]: <部門名稱>
```

送出時一律帶 `form: { id, version, fields }`（`fields` 不含 self 欄位）；類型沒有固定部門時另帶 `department_id`；目前所有類型都沒有 `handler` 設定，不帶 `handler_id`（帶 `form` 時有值回 400「「{類型名稱}」不提供指定處理人」）；見第 3.3 節

### 3.17 假別時數 API（已實作）

這兩個端點保留原本的路徑，改由通用額度帳計算（第 3.4 節）：後端找出 `ledger.entitlement_table` 為 `leave_entitlements` 的需求類型（目前為 `leave`），以它的類別、送達部門與時區運作；沒有任何類型使用這張表時回 503 `LEAVE_LEDGER_UNAVAILABLE`（「目前沒有設定使用假別額度的需求類型」）。單位都是分鐘，`balances` 依事假、病假、特休的順序，每筆 `{ leave_type, granted_minutes, used_minutes（已核准）, pending_minutes（待簽核）, remaining_minutes }`：`remaining_minutes` 等於年度額度，請假單的送出、簽核、退回與取消都不改變它；`used_minutes`、`pending_minutes` 只是參考（版本 1 的舊請假單同樣列入）；原本的 `adjusted_minutes` 已隨人資調整紀錄移除。年度參數省略或空字串時為台北今天的年度，有提供時必須是 2000～2100 的四位數字串（400「year 必須是 2000～2100 的四位數年度」），重複的參數一律拒絕。資料庫無法讀寫回 503 `TICKET_STORE_UNAVAILABLE`。

- `GET /api/me/leave-balance?year=`：只回傳憑證身分本人的時數，不接受指定其他帳號（`?username=` 會被忽略），使用 `HTTP_QUERY_LIMIT`。回 `{ year, balances }`。前端目前不呼叫這個端點（AI 以 `my_leave_balance` 工具取得本人額度，畫面以 `summaries` 顯示）。
- `GET /api/leave/balances?username=&year=`：只有人資部門（使用 `leave_entitlements` 的需求類型的送達部門，目前為 `dept-hr-1`）的成員可以使用，否則 403 `FORBIDDEN`（「只有人資部門的成員可以查詢他人的假別時數」）；`username` 必須是非空白字串（400「username 必須是帳號字串」），資料庫查無員工回 404 `EMPLOYEE_NOT_FOUND`（「找不到這位員工」）；檢查順序為 403 → 400 → 404；使用 `HTTP_QUERY_LIMIT`。回 `{ username, year, balances }`。
- 本系統不提供寫入額度的端點：原本的 `POST /api/leave/adjustments` 已移除（回 404），額度的扣除與調整由人資在公司既有的系統處理，不在本系統；年度額度的基準值由維運腳本 `scripts/personnel.js grant` 設定（第 3.6 節）


測試用的請假單同樣會計入該帳號的假別時數；不想保留時在簽核前取消或退回，已核准的則在管理清除（第 3.12 節）時一併刪除，員工與額度不受清除影響

### 3.18 前端提出需求單頁：助理對話區（已實作）

提出需求單頁（`pages/propose/propose.html`、`src/pages/propose.js`、`src/components/propose/draftDialog.js`、`src/services/draftService.js`）。前端不認得任何特定需求類型：面板完全依回應的 `type.fields` 與欄位型別產生，沒有請假專屬的畫面或程式（`frontend/tests/genericRequestTypes.test.js` 掃描 `src/` 與 `pages/` 確認沒有類型的欄位 key 或領域用語）。

2026-11-16 起頁面改成對話優先：一打開就是服務台助理的對話區，使用者不用先填主題；後端 API，以及判斷、整理與送單的規則都沒有改

提出需求單頁的版面與送單規則（已實作）：

- 版面：內容隨視窗寬度延展，左右留白和頂欄對齊（2026-11-16 起，原本最寬 1440px 置中），對話泡泡最寬 760px；寬於 1080px 時左右排列，左邊是對話區 `<section id="draft-dialog">`（固定在可視範圍內，對話紀錄自己捲動），右邊是需求單面板 `#draft-fields`（「確認並送出」表單 `#ticket-form` 在彈出視窗 `#confirm-dialog` 裡，見下方條目）；1080px 以下改成上下排列；640px 以下頂欄只留圖示、導覽與頭像，常見需求按鈕改成一列、可以左右滑
- 開頁時對話區先顯示前端的問候，不呼叫後端：「{username} 你好，我是服務台助理；想申請什麼呢？直接告訴我就好，例如「下週三想請一天假」「筆電螢幕壞了要報修」，也可以點下面的常見需求開始」；問候下方是常見需求按鈕 `#draft-starters`，依 `GET /api/forms` 每個需求類型一顆（顯示名稱，`summary` 放在 title；載入失敗時不顯示，仍可直接打字）；需求單面板先顯示 `#draft-empty` 說明
- 第一句話：使用者送出的第一句話（或按下的常見需求名稱）當作對話的主題（AI 沒寫過需求摘要時也是需求單主題，見「確認並送出」條目），超過 100 字時取前 100 字，以 `{ subject }` 呼叫 `POST /api/tickets/draft`；這句話也放進對話紀錄，之後的 `history` 會帶給 AI；之後每次呼叫都沿用同一個主題；第一次呼叫失敗時回到還沒開始的狀態，這句話標示「（未送達）」並放回輸入框，常見需求按鈕重新出現
- 打字送出的第一句話（2026-11-16 起）：第一次呼叫回來而且 `ai_available` 為 true 時，先不顯示 `reply`（類型的招呼語）與 `prompt`，接著把同一句話當第一則對話送出 `{ subject, message, history: [], state }`，由 AI 直接回答這句話（請假類型可以依需要用行事曆、額度等工具查資料），回覆後列出這次的 `prompt`；這則對話失敗時補上收起的招呼語與待補清單再顯示錯誤，回覆的 `ai_available` 為 false 時先補招呼語；第一次呼叫的 `ai_available` 就是 false 時不送這則對話，照原樣顯示；常見需求按鈕只送第一次呼叫，照舊顯示招呼語；第一句話因此最多呼叫兩次 AI（判斷類型、回答），等待時間是兩次相加，自動生成的每日額度（`DRAFT_USER_DAILY_LIMIT`、`DRAFT_GLOBAL_DAILY_LIMIT`）也最多扣兩次
- 頁面只透過助理對話送單；頁面層級的指定處理人可搜尋選單已移除（`src/components/handlerPicker.js` 與 `frontend/tests/handlerPicker.test.js` 已刪除）；2026-11-02 起對話區內的指定處理人也已移除，提出需求單頁不能指定處理人（`handler_id` 一律不送）
- 「確認並送出」是彈出視窗 `#confirm-dialog`（2026-11-16 起；原本在需求單面板下方展開）：按「套用到需求單」後彈出，焦點移到主題；主題欄空白、或還是上次自動帶入的值（使用者沒改過）時，帶入 AI 整理的需求摘要，使用者改過的主題保留；需求摘要只採用 `ai_available` 為 true 的回合寫的 `intent`（AI 無法使用時後端的 `intent` 是類型名稱，不採用），AI 沒寫過時用第一句話；按「重新開始」後不沿用前一段對話的摘要；「返回修改」與右上角 × 只關視窗，主題、內容與套用結果保留，再按「套用到需求單」時因已有內容先詢問取代或附加，選了才再彈出；送出中這兩個按鈕停用、Esc 也不能關；送出成功後關掉這個視窗、改開結果視窗
- 需求內容 `#content` 在套用前唯讀（`is-locked` 樣式），placeholder 為「先在左邊跟助理說需求；整理好後按「套用到需求單」，內容會出現在這裡，再做最後編輯」；套用後才可編輯，送出中一律唯讀
- 所有需求類型（包含一般需求；套用時一律帶 `form`）的需求內容都必須仍包含整理好的固定格式文字（`rendered_content`，換行統一為 `\n` 後比對），可以在前後補充說明；改掉固定文字時，輸入當下即在欄位下方提示「需求內容必須保留助理整理的固定格式文字（可以在前後補充說明）；要修改欄位請在需求單面板或跟助理調整後重新套用」，送出時同樣阻擋，不會改用其他方式送出。後端也做相同檢查，未通過回 400 `INVALID_PAYLOAD`（第 3.3 節）
- 套用後編輯需求內容不再解除套用，送達標籤的「移除」按鈕已移除；只有送出遇 409 `FORM_VERSION_CHANGED` 時解除套用並清除對話。對話區右上角的「重新開始」（`#reset-button`）清空主題、內容、套用結果與對話，收起「確認並送出」，助理重新問候；送出成功、關閉結果視窗後也一樣
- 沒有套用就按「送出需求單」時不送出，顯示「請先跟助理確認需求內容與處理部門，按「套用到需求單」後再送出」；「確認並送出」視窗開著時提示留在視窗裡、焦點不移動，視窗關著時把焦點移到對話輸入框（主題有錯時先顯示主題錯誤、焦點在主題）。因此頁面不再使用 AI 判斷部門與 `HANDLER` 送單；這兩條後端路徑仍保留給 API 用戶端（第 3.3 節）
- 送出時一律帶套用的 `form: { id, version, fields }`，類型沒有固定部門時另帶 `department_id`，不帶 `handler_id`（第 3.3 節）
- 從狀態追蹤頁「重新提出」進入時，主題與原本內容帶入「確認並送出」（內容唯讀），開頁就彈出這個視窗給使用者看；主題同時放進對話輸入框，等使用者補充後送出；視窗顯示「已帶入被退回需求單的主題與原本內容；按「返回修改」回到對話，主題已放在輸入框，補充說明後送出，助理會重新確認，套用時可選擇取代或附加在原內容後」；套用時因需求內容已有文字，詢問「取代」或「附加在後」
- `GET /api/departments` 只用於「各部門業務範圍」視窗（按鈕在對話區右上角）；部門載入中與載入失敗時停用這個按鈕，失敗時（含舊版後端回 404、回應格式不正確）在頁首顯示「無法載入部門資訊，「各部門業務範圍」暫時無法使用；仍可直接跟助理說需求」與原因，不阻擋提出需求單；業務範圍視窗寬度為 `min(94vw, 1080px)`，寬畫面兩欄卡片、960px 以下一欄

對話區與需求單面板：

- 前端與後端的提示都指向「右側欄位」（例如前端「仍可在右側欄位手動填寫，填好後按「套用到需求單」」、後端 `ai_error.message` 與「請在右側選擇處理部門。」）
- 主題與需求內容旁顯示字數提示（主題 100 字、需求內容 2000 字，以 Unicode code points 計算），超過上限時加上警示樣式
- 第一句話的回應：`reply` 接在第一句話之後顯示為助理訊息，`prompt` 顯示為「還需要確認」清單（打字送出時顯示的是接著那則對話的 `reply` 與 `prompt`，見上方「打字送出的第一句話」）；所有訊息以 `textContent` 建立（`#draft-log`，`role=log`、`aria-live=polite`）；單次請求最多等 70 秒（`DRAFT_REQUEST_TIMEOUT_MS`；後端一回合的期限在沒有備援時為 60 秒、有備援時為主要 30 秒＋備援 15 秒，多等的時間讓 AI 逾時後的備援結果能送達）；其他 API 仍為 20 秒；請求由 `src/services/draftService.js` 的 `requestDraft` 送出：整理 `history` 與 `state`，本文超過 16 KB 時先丟掉最舊的對話，回應以 `normalizeDraftResponse` 驗證並整理
- 左側對話：`#draft-chat-form` 的 `#draft-message`（與送出按鈕同高，提示文字不換行；最多 300 字，Enter 送出、Shift+Enter 換行）在第一句話之後送出 `{ subject, message, history, state }`；`history` 只帶最後 6 筆（user 最多 300 字、assistant 最多 400 字），本文超過 16 KB 時先丟掉最舊的對話。等待時顯示「整理中…」、停用送出，但右側欄位仍可編輯；AI 回來的值只填入使用者沒有改過的欄位。送出失敗的訊息標示「（未送達）」並放回輸入框。
- 右側 `#draft-fields`（需求內容）：處理部門 `#draft-department-field`（只在已有結果且類型沒有固定部門時顯示 `department_options` 下拉；類型有固定部門時整個欄位隱藏，送達部門寫在左側的待補說明），以及依 `type.fields` 產生的欄位清單 `#draft-field-list`：`self` 唯讀（顯示後端的值或帳號）、`enum` 下拉、`text` 在 `max_length` 超過 100 或未提供時為多行文字框否則為單行輸入框（都設 `maxLength`）、`number` 為數字輸入框（帶 `min`、`max`，`integer` 時 `step=1`）、`date` 與 `datetime` 為日期時間選擇器（`src/components/propose/dateTimeControl.js`，取代瀏覽器原生的日期與時間輸入）：欄位本身是按鈕，顯示「YYYY/MM/DD（週）HH:mm」，點選後在下方展開面板：月曆（顯示星期與今天；`rules.not_before_today` 時停用今天以前；有工作日曆時淡化並停用非工作日、假日與未開放年度）、時間按鈕（`datetime`；有工作日曆時只列上班時段、每 30 分鐘一個並分成上午／下午，沒有工作日曆時列出全天並分成上午、下午、晚上）、「其他時間」輸入框（可直接打 0945、9:45 等任何分鐘，看不懂時提示且不改變選擇）、清除與完成按鈕，Esc 關閉面板；`rules.after` 指向前面同型別欄位的兩個欄位合併成一個期間欄位（`layoutFields`），名稱為起訖名稱的共同開頭加「期間」（例如「請假期間」，沒有共同開頭時為「起～訖」），欄位顯示「開始 → 結束」兩個按鈕，月曆上依序點選開始日與結束日（中間日期標示在期間內），`datetime` 期間的結束日沒有另選時沿用開始日，同一天時不晚於開始的結束時間停用、開始改到結束之後會清除結束時間；有工作日曆時另有快捷「整天」與各上班時段，一鍵填好起訖時間；期間下方分別列出起、訖的名稱、來源標籤與狀態，兩個欄位仍以各自的代號鎖定、驗證與送出；`datetime` 欄位與期間佔滿整列，只有日期的單一欄位維持半欄；值只選了日期或時間時視為未填寫；選擇器的停用只是輔助，期間先後、上班時段、最多天數與額度仍由後端驗證並以「! 格式不符」顯示在對應的部分、`account` 與 `department` 為依 `field_options[key]` 建立的下拉（`available` 為 false 的選項停用並顯示 `reason`；department 欄位沒有候選時改用 `department_options`；沒有候選時顯示「目前沒有可選的項目，可以詢問助理」）、未知型別為單行輸入框。每個欄位以文字與符號顯示「✓ 已確認／• 待補／! 格式不符」與來源標籤（AI／手動／系統），不只靠顏色。計算結果 `#draft-computed` 以「{label}：{text}」列出 `computed`，規則檢查摘要 `#draft-summaries` 逐行列出 `summaries`；兩者取代前一版的請假時數、剩餘時數與「我的假別剩餘」，前端不再呼叫 `GET /api/me/leave-balance`。
- 手動修改欄位會把它列入 `locked`（沒有固定部門時手動選部門加入 `department_id`），約 400 ms 後以 `{ subject, state }`（不帶 message）送出驗證呼叫，不呼叫 AI、不扣 AI 額度，但計入 `HTTP_DRAFT_LIMIT`（每帳號每 60 秒 30 次）；`state` 為 `{ type_id, department_id, handler_id, intent, fields, locked }`，`handler_id` 一律為 null（頁面不提供指定處理人）；`fields` 不含 self 欄位，日期值截成 `YYYY-MM-DD`、數字去除首尾空白；過時的回應會被忽略
- 建議選項：回應有 `suggestions` 時，在 AI 回覆下方列成按鈕（`.draft-suggestions`）；按下後把選項的 `updates` 填進右側欄位（不列入 `locked`，使用者之後在對話裡要改，AI 還能改），再把選項文字當一則對話送出 `{ subject, message, history, state }`，由 AI 接著問下一步；送出鈕停用（AI 整理中或倒數中）與對話送出失敗時，處理和下一條方案卡片相同；有新的回覆、或選了方案或選項時，舊的按鈕都停用（2026-11-17 起）
- 方案卡片：回應有 `proposals` 時，在對話區列成「可以選的方案」：每個方案一張卡片，有標題、摘要、理由、「查過的資料」（`basis_labels`）、能不能送（`valid`；不能送時列出 `problems` 的說明）與「用這個方案」按鈕；按下後才把方案的 `updates` 填進右側欄位（列入 `locked`，AI 之後不改寫），再把「我選擇方案「{標題}」」當一則對話送出 `{ subject, message, history, state }`，由 AI 接著回覆，例如詢問還缺的欄位（2026-11-16 起；原本只記在對話區、送驗證呼叫，AI 不會回）；送出鈕停用時（AI 整理中或倒數中）照原本只記在對話區並送驗證呼叫；這則對話失敗時標示「（未送達）」、不列入對話紀錄，欄位保留並重新驗證；選了一個之後其他按鈕停用，有新的方案時舊卡片停用並改成「已有新的方案」
- 連接提示：`connections` 有 `NOT_CONNECTED` 或 `NEEDS_RECONNECT` 時，在對話區以系統訊息提示一次（同一個連接器同一種狀態不重複），附「前往「連接帳號」頁（另開分頁）」連結，另開分頁不會中斷這次對話；`ACTIVE`、`UNAVAILABLE` 不提示
- 不另外顯示判斷結果（`intent` 隨 `state` 送回後端，套用時怎麼帶入主題見「確認並送出」條目）、需求內容預覽（`preview_content` 不使用；套用後的 `rendered_content` 直接放進頁面的需求內容欄）與指定處理人（2026-11-02 移除）。
- 錯誤：HTTP 429（非額度）讓送出鈕顯示「請等 N 秒」倒數；`ai_error` 帶 `retry_after` 時另有獨立倒數，不阻擋驗證呼叫；額度用盡、503、500 或 `ai_available: false` 顯示一則系統訊息（後端 `reply` 已含相同說明時不重複），仍可手動填寫並送出；401 回登入頁
- 「套用到需求單」（`#draft-apply`）只在回應 `complete`、有 `rendered_content`、沒有 `missing` 與 `invalid`、已知處理部門，且與目前畫面一致（沒有待驗證的修改）時啟用；需求內容為空時直接放入 `rendered_content`；已有文字時詢問「取代／附加在後」（附加時在原內容後空一行接上），超過 2000 字時阻擋；套用後打開「確認並送出」、開放需求內容編輯，並在需求內容下方顯示「已由服務台助理確認，將送達「{部門}」」（頁面不提供指定處理人，因此不會出現含處理人的版本）；對話區與面板都留著，可以繼續對話或修改後再套用；送單規則見本節開頭
- 對話只存在頁面的記憶體中（重新整理頁面或登出即消失），後端不保存對話

歷史紀錄（2026-11-02 到 2026-11-15 版，已被上述行為取代）：頁面要先填主題，再按主題欄右側的「自動生成」（`#draft-button`）開啟彈出視窗 `<dialog id="draft-dialog">`，開啟時立即以主題呼叫；側欄「送單方式」卡片列出「填寫主題 → 自動生成 → 套用並送出」；Esc 關閉時有輸入先確認，關閉後以相同主題重新開啟時接續，主題改變時詢問是否重新開始；按「Apply 套用」後關閉視窗

歷史紀錄（2026-11-01 版，已被上述行為取代）：當時頁面另有可搜尋的指定處理人選單，套用後把頁面的指定處理人設為視窗選定的人；送達標籤旁有「移除」，需求內容可在套用前直接輸入，套用後改到不含固定文字時自動解除套用；沒有套用時可不帶 `form` 送出，由 Gemini 判斷部門或直接送給指定處理人；視窗為上下排列（上半部對話、下半部需求內容）。

### 3.19 外部服務連接 API（Google 行事曆；已實作）

員工在「連接帳號」頁自行連接自己的 Google 帳號，AI 工具才能在員工選的權限內讀本人的行事曆；連接器清單在 `backend/src/services/connectors/connectors.json`（提交 Git，不含金鑰）：`google_calendar` 可以連接，權限分基本（`calendar.freebusy`，只看忙碌時段）與進階（再加 `calendar.events.readonly`）兩級；`gmail`、`microsoft_365` 是規劃中（`planned`），不能連接

- `GET /api/connectors`（requireUser，`HTTP_QUERY_LIMIT`）：回 `{ connectors }`，依設定檔順序，每項含 `id`、`name`、`status`（`available`／`planned`）、`description`、`never`（不會讀的內容）、`levels`（`id`、`name`、`summary`、`reads`）、`configured`（管理員已設定用戶端而且解得開）、`connect_hint`（按連接前的提示，例如未驗證應用程式的警告）、`account_page`（到哪裡自己收回授權）；這兩個提供者相關的文字放在 `connectors.json`，前端只讀資料、不寫死提供者、`connection`（沒有連接時 `{ status: 'NOT_CONNECTED' }`，有連接時 `{ status: 'ACTIVE' 或 'NEEDS_RECONNECT', account_email, level, connected_at }`）；授權當時的用戶端和管理員目前設定的不同時，顯示 `NEEDS_RECONNECT`；不含 scopes 與任何權杖
- `POST /api/connectors/{id}/connect`（requireUser，`HTTP_TICKET_LIMIT`）：本文 `{ level }`，回 `{ authorize_url }`，前端把瀏覽器導過去；同一帳號同一連接器先前還沒完成的授權作廢，只留最新一筆；錯誤：404 `CONNECTOR_NOT_FOUND`、409 `CONNECTOR_PLANNED`、400 `INVALID_PAYLOAD`（沒有這個權限等級）、409 `CONNECTOR_NOT_CONFIGURED`（管理員尚未設定）、429 `CONNECT_BUSY`（全站進行中的授權超過 500 筆）
- 回呼：Google 授權後把瀏覽器直接導回前端「連接帳號」頁 `{PUBLIC_APP_URL}/pages/connections/connections.html?state=…&code=…`（使用者拒絕時帶 `error`），這就是要貼到 Google Cloud 的回呼網址；後端沒有不需登入的回呼
- `POST /api/connectors/google/complete`（requireUser，`HTTP_TICKET_LIMIT`）：連接帳號頁帶本人的登入憑證送出 `{ state, code }` 或 `{ state, error }`；state 5 分鐘內有效、只能用一次（送出後不論結果都作廢），而且必須是同一個帳號發起的，通過後才以授權碼換權杖；一律回 200 `{ result, connector }`，`result` 是 `connected`、`denied`（本人拒絕）、`expired`（state 錯誤、過期或重放，`connector` 為 null）、`mismatch`（不是發起連接的帳號，不換授權碼、不保存）、`partial`（沒勾齊權限，不保存）或 `failed`（換權杖失敗、管理設定不見、帳號已停用、資料庫暫時讀不到）
  - 為什麼要本人送出：若後端直接處理 Google 的回呼，A 把授權網址傳給 B，B 用自己的 Google 按允許，B 的授權就會存進 A 的帳號，A 的 AI 從此讀到 B 的行事曆；PKCE 擋不住這種情況，因為驗證碼在伺服器
  - 連接帳號頁（`frontend/pages/connections/connections.html`）的做法：一載入就用 `history.replaceState` 從網址移掉 `code` 與 `state`，頁面設 `<meta name="referrer" content="no-referrer">`；本人已登入（一般帳號）就自動送出，不等使用者按；沒登入或是管理員帳號就丟掉授權碼、呼叫下一條的放棄連接，再導回登入頁或管理頁；完成連接失敗（登入失效、連線失敗、非 200）時先盡力呼叫放棄連接，再登出或顯示失敗；放棄連接也失敗時顯示「這次連接已取消，請重新發起」
  - 待辦：完成連接目前只有 Google 一條（`/google/complete`）；Google 以外的服務上線時再依提供者分流，前端允許導頁的授權端點（`connectorService.js` 的 `AUTHORIZE_ENDPOINTS`，用 URL 解析比對通訊協定、主機與路徑）同時加入
- `POST /api/connectors/google/abandon`（不需登入，經過一般 API 的 IP 限流）：本文 `{ state }`；作廢這個 state，網址上的授權碼就算被傳給發起人也完成不了；回 `{ abandoned }`，state 不存在、過期或已用過時是 false；持有 state 本身就是憑據（隨機 24 bytes、5 分鐘內有效、只能用一次），只作廢、不換授權碼
- 前端畫面：帳號選單的「連接帳號」進入連接帳號頁，版面左清單右詳細（窄畫面上下排），右邊列出助理會讀、不會讀、權限等級與連接、更新權限、中斷連接；管理員還沒設定時連接按鈕停用；從進階改回基本時提醒到 Google 帳戶收回先前的權限；管理頁「Google 連接設定」顯示回呼網址（可複製）與狀態，用戶端密鑰每次儲存都要重新輸入、存完清空
- `POST /api/connectors/{id}/disconnect`（requireUser，`HTTP_TICKET_LIMIT`）：本文 `{}`；先向 Google 撤銷授權（撤銷失敗也照樣刪除），再刪本地資料；回 `{ disconnected, revoked }`，本來就沒有連接時回 `{ disconnected: false, revoked: false }`；CORS 只開 GET、POST，所以用 POST 不用 DELETE
- `GET /api/admin/connectors/google`、`POST /api/admin/connectors/google`（requireAdmin，管理路由的限流）：GET 回 `{ connector_id, configured, client_id, redirect_uri, updated_by, updated_at }`；POST 本文 `{ client_id, client_secret }`（各 1～300 字、不含空白，否則 400 `INVALID_PAYLOAD`），回應形狀同 GET；client secret 只寫不讀，任何回應都不含；`configured` 只在設定存在而且解得開時為 true；`redirect_uri` 是要貼到 Google Cloud 的回呼網址，照畫面上的值貼
- `PUBLIC_APP_URL`（選填）：使用者看到的前端根網址；留空時依 `CORS_ORIGIN` 推導，規則與前端 `src/config.js` 找 API 的規則相同：前端開發伺服器 `http://localhost:5173`（`CORS_ORIGIN` 沒填時也是它）直接用，其他來源一律加 `/helpdesk`（Caddy 的子路徑，Docker 本機測試 `http://localhost:8080` 與正式網域都是）；必須是 http 或 https 網址，不含查詢字串
- 部署：後端 `Dockerfile` 不改，和基準版逐位元組相同；它只複製 `data` 底下列出的檔，所以連接器設定檔放在 `src` 底下，由既有的 `COPY src ./src` 帶進映像；設定檔不見或格式錯誤時不讓後端啟動失敗，只寫一行 `connectors.config_failed` 錯誤日誌，連接相關的 API 回 503 `CONNECTORS_UNAVAILABLE`，登入與需求單照常，修好設定檔後下一個請求就恢復
- OAuth：授權碼流程加 PKCE S256、`access_type=offline`、`prompt=consent`；授權（refresh token）與 client secret 用 `AUTH_SECRET`（本機沒設定時用 `meta` 的 `local_auth_secret`）以 HKDF-SHA256 衍生的 AES-256-GCM 金鑰加密，驗證標籤固定 16 bytes，並以這筆所屬的 meta 名稱當附加驗證資料，把密文複製到別人的名稱底下就解不開；access token 只放記憶體，到期前 1 分鐘才換新；換權杖途中本人若中斷或重新連接，結果不寫進快取，改照最新的紀錄再試一次
- 需要重新連接（`NEEDS_RECONNECT`）的情況：Google 回 `invalid_grant`（授權被撤銷或過期）或 `unauthorized_client`（授權不屬於目前的用戶端）、密文解不開、舊紀錄（還沒有 `client_id`，或授權是 `v1` 舊格式密文；功能上線前寫入的，不算格式不對，中斷連接照樣刪除，密文解得開的照樣向 Google 撤銷）、管理員換了 client id（連接紀錄記著授權當時的 client id）；只改出問題的那一筆，同一時間本人剛重新連接、紀錄已換成新授權時不改，改用新授權再試一次
- Google 的撤銷會移除這個 Google 帳號給整個專案的全部授權（Google OAuth 網頁伺服器文件：「Revocation removes all OAuth 2.0 scopes previously granted to a project」），所以：
  - 重新連接時，原本是另一個 Google 帳號就撤銷舊的授權；同一個 Google 帳號（或 email 不明）時不撤銷，因為會連同新的授權一起撤銷
  - 換到授權後才失敗（沒勾齊權限、寫入失敗）時撤銷這次的授權；只有原本那筆是使用中、同一個用戶端、同一個 Google 帳號時不撤銷（撤銷會連帶撤掉它），原本已經需要重新連接或屬於已換掉的舊用戶端時照樣撤銷，Google 端才不會留下沒人用的授權
  - 中斷連接時撤銷；同一個 Google 帳號若也被另一個帳號連接，那一筆之後會變成需要重新連接
  - 以上「同一個 Google 帳號撤銷會連帶撤銷新的授權」是依官方文件的判斷，還沒用真的 Google 帳號實測，列為上線前的手動驗證項目
- 管理設定的 client secret 若是 `v1` 舊格式密文，當成尚未設定，請管理員重新儲存
- 更換 `AUTH_SECRET`（或把本機資料庫搬到正式環境）後，已存的 client secret 與授權都解不開：管理頁顯示尚未設定，管理員重新儲存即可；員工的連接在下次使用時變成需要重新連接；`AUTH_SECRET` 在部署更新時維持相同值（根目錄 `.env.example` 已註明）
- 帳號停用（`active = 0`）或所屬部門已不在部門設定檔：登入憑證失效，以上 API 一律 401；工具取權杖時另外檢查帳號，回 `CONNECTOR_ACCOUNT_INACTIVE`（記憶體裡快取的權杖也不給）；完成連接時不換授權碼、不保存；保存的授權不刪，帳號恢復後照常可用

**資料存放：既有的 `meta` 表，不升資料庫結構版本**

不升資料庫結構版本是使用者 2026-11-15 的要求：負責部署的是另一位同學，資料庫升版後舊版程式打不開，這個風險不能接受；整個期末專題都照這條做，結構版本維持 8；連接資料存在版本 1 就有的 `meta(name TEXT PRIMARY KEY, value TEXT NOT NULL) STRICT` 表（第 3.4 節），新增兩種名稱：

| 名稱 | 值（JSON） |
| --- | --- |
| `connector_user:{帳號}:{連接器 id}`，例 `connector_user:racky.huang:google_calendar` | `account_email`（Google 帳號 email，最多 254 字）、`level`（`connectors.json` 這個連接器的權限等級 id）、`scopes`（以空白分隔的授權範圍）、`client_id`（授權當時管理員設定的 client id）、`refresh_token_enc`（加密後的授權，格式 `v2:iv:tag:ct`，附加驗證資料是這筆的名稱；沒有附加驗證資料的 `v1` 舊格式不再接受）、`status`（`ACTIVE` 或 `NEEDS_RECONNECT`）、`connected_at`、`updated_at`（UTC ISO 時間） |
| `connector_setting:{連接器 id}`，例 `connector_setting:google_calendar` | `client_id`、`client_secret_enc`（加密後的 client secret，格式同上）、`updated_by`（管理員帳號）、`updated_at` |

- 名稱一律由 `backend/src/services/connectors/metaRecords.js` 組出：帳號與連接器 id 不得含冒號，連接器 id 只能是小寫英數與底線；`dataStore` 只提供以完整名稱讀寫單筆的 `readConnectorRecord`、`writeConnectorRecord`、`updateConnectorRecord`、`deleteConnectorRecord`，而且只接受這兩種名稱（傳入 `local_auth_secret` 等其他名稱時拋出 `CONNECTOR_KEY_INVALID`）；讀一個人的連接，照 `connectors.json` 列出的連接器逐一組完整名稱讀，不做前綴或 LIKE 掃描（LIKE 的底線是萬用字元，`user_a` 會讀到 `userXa` 的紀錄）
- `meta` 沒有欄位約束，所以讀出後逐欄驗證：JSON 壞掉、缺欄位、等級不是這個連接器提供的、狀態不在上表、授權不是密文格式、時間不是 ISO 格式，一律當成「沒有連接」或「尚未設定」，寫一行 `connectors.record_invalid` 警告日誌（不含值），服務不中斷；本人重新連接或中斷連接就會覆寫或清掉這筆
- 舊版程式只用固定名稱（`local_auth_secret`、`legacy_import`）讀 `meta`，不會讀到這兩種名稱；降版測試證明：新程式寫過連接資料的資料庫，基準版程式照常啟動、登入、讀需求單，跑完後這兩筆還在，新程式再開也讀得回來
- 連接以帳號為鍵：`scripts/personnel.js` 不提供刪除與改名帳號，帳號不會被另一個人重用；日後若加入刪除或改名，要一起刪掉該帳號的連接紀錄，避免新的使用者沿用舊的授權
- 備份（`scripts/db-backup.js`）與還原（`scripts/db-restore.js`）處理整個資料庫，連接資料跟著備份、還原；管理重置（第 3.12 節）只清需求單與用量計數，連接與管理設定保留
- 本機沒設定 `AUTH_SECRET` 時，金鑰（`local_auth_secret`）和密文在同一個資料庫檔，拿到檔案或備份檔就解得開，這時的加密只能防止直接看到原文，備份檔要照密碼的等級保管；正式環境一定要設定 `AUTH_SECRET`（沒設定時拒絕啟動），金鑰才不在資料庫裡
- 日後組員要正式升資料庫版本時，把這兩種資料搬到獨立的資料表（例：`user_connections`、`connector_settings`）：遷移時讀出 `meta` 的這兩種名稱寫進新表再刪除，`metaRecords.js` 與 `dataStore` 的四個方法改成讀新表，其他程式不用改

### 3.20 假日資料同步 API（管理頁「假日資料」；已實作）

工作日曆（需求類型定義的 `calendar`，例如請假）會扣掉假日：時數計算（`work_minutes`）、提前提出的工作日（`notice_workdays`）、日期時間選擇器停用的日期與交給 AI 的工作日曆摘要都用同一份假日。假日原本只寫在定義檔的 `holidays`；管理員可以從外部來源同步某一年，同步過的年度改用資料庫的資料

- **來源**：[ruyut/TaiwanCalendar](https://github.com/ruyut/TaiwanCalendar)（CC BY 4.0），把政府資料開放平臺「中華民國政府行政機關辦公日曆表」（data.gov.tw 資料集 14718，行政院人事行政總處，政府資料開放授權條款第 1 版）轉成每年一份 JSON，網址 `https://cdn.jsdelivr.net/gh/ruyut/TaiwanCalendar/data/{year}.json`；網址寫死在 `backend/src/services/holidays/holidaySync.js`，管理員與前端不能指定其他網址。官方資料集本身只提供每年一份、網址含隨機 UUID 的 CSV，沒有 API，所以用這份 JSON
- **怎麼取資料**：只保留週一到週五的放假日（週末本來就不是工作日）；週六、週日要上班的日子是補班日，工作日曆目前沒有補班的設定，所以有補班日的年度不能套用（民國 115、116 年都沒有補班日）；來源每一天都要有、依序不缺不重複、星期與日期相符，否則整份不採用
- **怎麼合併**：有同步資料的年度整年取代定義檔的假日（不逐日合併，來源刪掉的假日才不會殘留），也視為開放年度（定義檔沒列的年度同步後就能計算）；沒有同步資料的年度照用定義檔；同步資料是全公司共用的，套用到所有工作日曆
- **生效時機**：套用與還原後立即生效，不需重新啟動；啟動時在監聽前從 `meta` 載入（日誌 `holidays.ready`，`syncedYears` 為載入的年度數），讀不到或格式不符時記錄 `holidays.load_failed`／`holidays.record_invalid` 並改用定義檔，不讓啟動失敗
- **已送出的單不受影響**：送出時已把計算結果（請假時數）存在需求單的 `form.computed`，簽核時的額度檢查與剩餘時數都沿用保存的值；同步只影響之後的草稿與送出
- **沒有排程**：只在管理員按按鈕時才連外；政府約每年 6 月公布下一年度，來源隨後更新

API（requireAdmin；`GET` 與監測共用計數，三個 `POST` 與重置、Google 連接設定共用管理員計數）：

- `GET /api/admin/holidays`：回 `{ source: { id, name, url_template, license, homepage }, latest_year, years: [{ year, origin, dates: [{ date, description }], applied_by, applied_at }] }`；`latest_year` 是可同步的最晚年度（台北今天的明年）；`years` 列出定義檔或同步資料有的年度（遞增）；`origin` 為 `synced`（同步資料）或 `definition`（定義檔，`description` 為 null、`applied_by`／`applied_at` 為 null）
- `POST /api/admin/holidays/check`：本文 `{ year }`（2017～`latest_year` 的整數，否則 400 `INVALID_PAYLOAD`，在連外之前就檢查）；抓取來源並和這一年目前使用的假日比對，不寫入；回 `{ year, origin, holidays, added, removed, unchanged, makeup_days, can_apply, blocked_reason, digest }`：`holidays` 為來源的工作日放假日 `[{ date, description }]`，`added`／`removed` 為和目前相比新增與移除的日期，`unchanged` 為沒變的天數，`makeup_days` 為週末補班日，`can_apply` 在沒有補班日時為 true，`blocked_reason` 為不能套用的原因，`digest` 為 `holidays` 的 SHA-256
- `POST /api/admin/holidays/apply`：本文 `{ year, digest }`，`digest` 為檢查結果的值（64 個十六進位字元，否則 400）；重新抓取來源，摘要值不同時回 409 `HOLIDAYS_CHANGED`（請重新檢查），有補班日時 409 `HOLIDAYS_MAKEUP_UNSUPPORTED`；通過後寫入 `meta` 並立即生效，回應形狀同 `GET`
- `POST /api/admin/holidays/revert`：本文 `{ year }`；刪掉這一年的同步資料、改回定義檔（定義檔沒有這一年時，這一年變回未開放）；這一年沒有同步資料時 404 `HOLIDAYS_NOT_SYNCED`；回應形狀同 `GET`
- 抓取來源的錯誤（檢查與套用都一樣，都不寫入）：來源還沒有這一年 404 `HOLIDAYS_NOT_PUBLISHED`；連線失敗、逾時（10 秒）或非 2xx 為 502 `HOLIDAYS_SOURCE_UNAVAILABLE`（日誌 `holidays.fetch_failed`）；內容不是 JSON、超過 256 KB 或格式不符為 502 `HOLIDAYS_SOURCE_INVALID`
- 部署：後端要能連到 `cdn.jsdelivr.net`（HTTPS）；連不到時只有這個功能失敗，其他功能與已同步的資料照常

**資料存放：既有的 `meta` 表，不升資料庫結構版本**（理由同第 3.19 節）：固定名稱 `holiday_calendar` 一筆，值為 JSON `{ version: 1, years: { "2027": { source, applied_by, applied_at, dates: [{ date, description }] } } }`；`dates` 為該年度的 `YYYY-MM-DD`、依日期遞增、最多 60 筆，`description` 最多 40 字；名稱與格式只在 `backend/src/services/holidays/holidayRecord.js` 定義，`dataStore` 只提供 `readHolidayRecord` 與在一筆交易內讀改寫的 `updateHolidayRecord`；讀出後逐欄驗證，任一處不符時整筆視為無效（改用定義檔並記錄警告），下次套用時覆寫。備份與還原跟著整個資料庫；舊版程式不讀這個名稱

前端：管理頁左側「假日資料」（`src/components/admin/adminHolidays.js`、`src/services/holidayService.js`）列出各年度的來源、工作日的假日天數、套用者與時間，同步過的年度有「還原成定義檔」；輸入年度（預設 `latest_year`）按「檢查更新」列出新增（＋）與移除（－）的日期，按「套用」把 `digest` 送回；改了年度就清掉舊的檢查結果；有補班日時套用按鈕停用並顯示原因；`HOLIDAYS_CHANGED` 時清掉檢查結果請管理員重新檢查；頁尾標示資料來源與授權

## 4. 錯誤處理與 HTTP 狀態碼規範

為確保前端在面對網路異常或後端故障時能維持良好之 UI/UX 狀態（如解除按鈕鎖定、顯示友善錯誤提示），後端必須遵守以下標準 HTTP 狀態碼回應原則。

部署與維運的排查（啟動失敗、資料庫與還原、image 版本不一致、網路與入口等現象）見 [Docker 與 Lightsail 部署操作手冊](Docker與Lightsail部署操作手冊.md)第 8 節「常見問題」

### 錯誤回應 JSON 格式

所有非 2xx 狀態碼之錯誤回應，統一採用包含 `error` 物件之 JSON 格式；有等待時間時另有 `error.retry_after`（整數秒）並回相同的 `Retry-After` 標頭：

```json
{
  "error": {
    "code": "INVALID_PAYLOAD",
    "message": "subject 必須是 1 到 100 字元的非空白字串"
  }
}
```

訊息是繁體中文；後端不輸出 AI 供應商（Claude 或 Gemini）的原始錯誤、金鑰或需求單內容。

錯誤對應順序（`src/middleware/errorHandler.js`）：應用程式的 `HttpError` 原樣輸出狀態、代碼與訊息 → JSON 解析失敗 400 `INVALID_PAYLOAD`（「請提供有效的 JSON」）→ 本文超過大小 413 `PAYLOAD_TOO_LARGE`（「請求內容超過大小限制」）→ 其他帶 4xx `status`／`statusCode` 的非 HttpError 用戶端錯誤（body-parser、Express 路由解析等）保留原狀態碼並使用固定訊息、不回顯原始錯誤文字：415 為 `UNSUPPORTED_MEDIA_TYPE`（「不支援的請求內容格式或編碼，請使用 UTF-8 JSON」），413 為 `PAYLOAD_TOO_LARGE`，其餘 4xx 保留原狀態碼，代碼為 `INVALID_PAYLOAD`（「請求內容或網址格式無效」；例如無法解碼的網址為 400）→ 其他例外才視為伺服器錯誤回 500 `SERVER_ERROR`（「伺服器發生錯誤」）；拒絕請求時的日誌 `http.request.rejected` 見 [backend/README.md](../backend/README.md)「日誌與排查」

### HTTP 狀態碼對照表

| HTTP 狀態碼 | 錯誤代碼 | 觸發時機 | 前端處置 |
| --- | --- | --- | --- |
| `200 OK` | N/A | 請求處理成功 | 依 `route` 顯示結果視窗 |
| `400 Bad Request` | `INVALID_PAYLOAD` | JSON 無法解析、登入欄位不合規定、需求單欄位不合規定或指定的處理人不存在；`comment` 不是字串或超過 200 字；已完成查詢條件無效（重複參數、非字串、不存在的日期、非純十進位的 limit）；路徑參數含無法解碼的百分比編碼（400；其他非 HttpError 的 4xx 保留原狀態碼，代碼同為 INVALID_PAYLOAD）；自動生成的 subject／message／history／state 不合規定；表單欄位缺漏或格式不符（依需求類型定義，例如代理人在期間內也有請假、數量超出範圍）、需求內容與表單資料不一致、找不到指定的需求類型、處理人不屬於送達部門或是提單人本人（帶 `form` 時目前所有類型都不提供指定處理人，有 `handler_id` 一律回 400「「{類型名稱}」不提供指定處理人」）、部門不存在或沒有固定部門的類型缺少部門；假別時數的 year、username 或調整本文不合規定 | 「送出的內容不符合規定，請檢查後再試」加後端訊息 |
| `401 Unauthorized` | `UNAUTHORIZED`、`USER_NOT_FOUND`、`INVALID_CREDENTIALS` | 憑證缺少、無效或過期；登入失敗 | 登入頁顯示訊息；其他頁（含狀態追蹤頁任何卡片動作）清除登入狀態與「重新提出」草稿並回登入頁；本機憑證已失效時相同，卡片動作不在卡片內顯示錯誤 |
| `403 Forbidden` | `FORBIDDEN` | 管理員使用工作單、需求類型、自動生成或假別時數 API，一般帳號使用管理 API；不是送達部門的成員卻嘗試簽核或轉單（例如同事已把單轉走）；提單人簽核或退回自己的單而需求類型定義 `workflow.approver.not_requester` 為 true（訊息取自定義，例如「不能簽核自己提出的請假單」）；既不是提單人也不是送達部門成員卻嘗試取消；不是人資部門成員卻查詢他人的假別時數；啟用來源驗證時缺少或錯誤的 X-Origin-Verify | 顯示後端訊息；狀態追蹤頁的簽核、轉單、取消改在動作所在分頁上方顯示並重新整理清單 |
| `404 Not Found` | `NOT_FOUND`、`TICKET_NOT_FOUND`、`EMPLOYEE_NOT_FOUND` | 未知路由或方法不符；簽核、轉單或取消時查無需求單；人資查詢或調整時資料庫查無員工 | `NOT_FOUND` 提示後端版本與網址（狀態追蹤頁的卡片動作仍顯示在卡片內）；`TICKET_NOT_FOUND` 在表單追蹤上方顯示後端訊息並重新整理清單 |
| `404 Not Found` | `CONNECTOR_NOT_FOUND` | 連接或中斷連接時沒有這個連接項目 | 連接帳號頁顯示後端訊息 |
| `409 Conflict` | `TICKET_ALREADY_DECIDED` | 需求單已簽核、退回或取消 | 在動作所在分頁（申請表單或待辦表單）上方顯示後端訊息並重新整理清單 |
| `409 Conflict` | 定義的 `transfer_error.code`（請假為 `FORM_TICKET_LOCKED`；預設也是 `FORM_TICKET_LOCKED`） | 嘗試轉出需求類型定義 `workflow.transfer` 為 false 的需求單 | 同上（前端依目錄的 `workflow.transfer` 不對這類單顯示轉單按鈕） |
| `409 Conflict` | 定義 `checks[].error.code`（目前請假為 `LEAVE_BALANCE_INSUFFICIENT`、`LEAVE_OVERLAP`） | 送出時 `submit` 階段的檢查未通過（請假：剩餘時數不足、本人已有重疊的待簽核或已核准請假單）；核准時 `approve` 階段的檢查未通過（請假：剩餘時數不足） | 提出需求單頁顯示後端訊息並提示「可按「自動生成」調整內容後再送出」；簽核時在表單追蹤上方顯示並重新整理清單 |
| `409 Conflict` | `FORM_VERSION_CHANGED` | 送出時需求類型定義的版本已更新（例如以請假版本 1 送出）；只影響畫面上還沒送出的舊草稿，已送出的單保留自己的版本、不受影響 | 解除套用並清除對話，請使用者重新按「自動生成」 |
| `409 Conflict` | `CONNECTOR_PLANNED`、`CONNECTOR_NOT_CONFIGURED` | 連接規劃中的項目；管理員尚未設定 Google 連接 | 連接帳號頁顯示後端訊息，按鈕停用 |
| `413 Payload Too Large` | `PAYLOAD_TOO_LARGE` | JSON 本文超過 16 KB（含其他帶 413 狀態的用戶端錯誤） | 提示縮短內容（「送出的內容太大，請縮短後再試」） |
| `415 Unsupported Media Type` | `UNSUPPORTED_MEDIA_TYPE` | 請求本文的 charset 不是 UTF 系列（例如 `charset=latin1`）或 Content-Encoding 不支援 | 顯示後端訊息；沒有訊息時「請求格式不受支援」 |
| `429 Too Many Requests` | `RATE_LIMIT_EXCEEDED`、`REQUEST_IN_PROGRESS`、`LOGIN_RATE_LIMITED` | HTTP 請求頻率、冷卻、處理中、登入失敗過多或 AI 上游限流 | 依 `retry_after` 倒數（1～300 秒；提出需求單頁的送出鈕、登入頁的登入鈕與待簽核卡片的按鈕），超過 300 秒或沒有秒數只顯示提示；送出鈕與觸發的卡片按鈕顯示「請等 N 秒」，待簽核卡片倒數期間該卡片所有按鈕停用，到期自動解除 |
| `429 Too Many Requests` | `DAILY_QUOTA_EXCEEDED`、`GLOBAL_QUOTA_EXCEEDED` | 帳號或全站今日額度耗盡（需求單判斷；自動生成的額度用盡不回 429，改在 200 回應的 `ai_error`） | 顯示台北午夜重置提示，不倒數 |
| `404 Not Found` | `HOLIDAYS_NOT_PUBLISHED`、`HOLIDAYS_NOT_SYNCED` | 假日來源還沒有這一年的資料；還原沒有同步資料的年度（第 3.20 節） | 管理頁假日資料區顯示後端訊息 |
| `409 Conflict` | `HOLIDAYS_CHANGED`、`HOLIDAYS_MAKEUP_UNSUPPORTED` | 套用假日時來源在檢查之後變了；這一年有週末補班日（第 3.20 節） | 管理頁顯示後端訊息；`HOLIDAYS_CHANGED` 時清掉檢查結果，請重新檢查 |
| `502 Bad Gateway` | `HOLIDAYS_SOURCE_UNAVAILABLE`、`HOLIDAYS_SOURCE_INVALID` | 假日來源連不上、逾時、回非 2xx，或內容格式不符（第 3.20 節）；不寫入任何資料 | 管理頁顯示後端訊息，稍後再試 |
| `429 Too Many Requests` | `CONNECT_BUSY` | 進行中的 Google 授權超過 500 筆 | 提示稍後再試 |
| `503 Service Unavailable` | `CONNECTORS_UNAVAILABLE` | 連接器設定檔 `backend/src/services/connectors/connectors.json` 不見或格式錯誤（只影響連接相關的 API） | 連接帳號頁顯示後端訊息 |
| `500 Internal Error` | `SERVER_ERROR` | 需求單判斷時兩家都沒有 AI 金鑰、模型輸出未通過驗證、上游失敗或逾時、其他未預期錯誤（自動生成的 AI 失敗不回 500，改在 200 回應的 `ai_error`） | 顯示系統暫時無法使用提示，解除送出鎖定 |
| `503 Service Unavailable` | `SERVICE_BUSY`、`TICKET_STORE_UNAVAILABLE`、`LEAVE_LEDGER_UNAVAILABLE` | 全站並行滿載、保護計數容量不足、維護中、關機中或需求單 SQLite 資料庫無法開啟或讀寫（含自動生成的欄位驗證與額度計算、假別時數 API；AI 工具查詢時的資料庫錯誤不回 503，改把錯誤當資料交給模型）；`LEAVE_LEDGER_UNAVAILABLE` 為沒有任何需求類型使用 `leave_entitlements` 額度表時呼叫假別時數 API | 稍後重試，不自動重送、不倒數；自動生成視窗顯示訊息並仍可手動填寫 |

AI 上游 429 未提供本地等待值時 `retry_after` 使用十秒（任何沒有自帶等待值的 429 都預設十秒）；每日額度用盡時的 `retry_after` 是到台北午夜的秒數，前端不應拿它做倒數。

前端逾時：登入 15 秒、部門、需求類型、需求單與假別時數 API 20 秒（`frontend/src/services/ticketService.js` 負責的部門名單、送單、我的需求單、部門需求單、已完成查詢、簽核、轉單與取消都是 20 秒）、自動生成 70 秒（`DRAFT_REQUEST_TIMEOUT_MS`，比後端一回合的期限長：沒有備援時 60 秒、有備援時主要 30 秒＋備援 15 秒，讓後端的備援結果能送達）、管理監測 10 秒、管理重置 90 秒，都不自動重送；送出需求單逾時或 2xx 但回應無法辨識時，提示需求單可能已經送出，請先向處理人或部門確認，沒有收到再重新送出；簽核、轉單、取消逾時分別提示「伺服器太久沒有回應，簽核結果／轉單／取消可能已經生效，請重新整理清單確認」，2xx 但回應無法辨識時為「伺服器已回應，但內容無法辨識，簽核結果／轉單／取消可能已經生效，請重新整理清單確認」，都不自動重試；憑證失效（401）清除登入狀態並回到登入頁

前端的固定提示（`frontend/src/services/ticketService.js` 的 `describeHttpError`）：401 為「登入已失效，請重新登入」；400 為「送出的內容不符合規定，請檢查後再試」並附後端說明；403、415、503 優先顯示後端訊息，沒有時分別為「沒有權限執行這個操作」「請求格式不受支援」「系統暫時忙碌，請稍後再試」；404 只有 `TICKET_NOT_FOUND` 顯示後端訊息，其他為「後端目前沒有提供這個功能（404），請確認後端版本與網址」；409 優先顯示後端訊息，沒有訊息時共用代碼 `FORM_VERSION_CHANGED`、`FORM_TICKET_LOCKED` 有固定提示，`TICKET_ALREADY_DECIDED` 為「這張需求單已經簽核過，請重新整理清單」，其他代碼一律視為定義檔的檢查未通過，用一個通用提示（「送出的內容不符合需求類型的規則，請按「自動生成」調整後再送出」），前端不認得特定類型的代碼；413 為「送出的內容太大，請縮短後再試」；429 優先顯示後端訊息，沒有時額度用盡為「今日額度已用完，將於台北時間午夜重置」、其他為「系統繁忙中，請稍後再試」，只有非額度的 429 會倒數；其他 5xx 為「系統暫時無法使用，請稍後再試」；連線失敗、逾時與無法辨識的回應另有固定提示

### AI 供應商的診斷原因

需求單 AI 判斷（`ticket.judge.failed`）與「自動生成」（`ticket.draft.ai.failed`）失敗時，後端日誌的 `reason` 為下列固定的診斷原因（另有 `hint` 排查提示）；只記在後端日誌，不回給前端，前端看到的代碼見上表與第 3.16 節的 `ai_error`：

| 診斷原因 | 排查方向 |
| --- | --- |
| `API_KEY_INVALID`／`MISSING_API_KEY` | 後端金鑰是否有效、環境參數是否覆蓋 `.env`、是否已重新啟動 |
| `MODEL_NOT_FOUND` | 模型是否存在、支援結構化輸出（自動生成另需 function calling）且可由目前專案存取 |
| `ACCESS_DENIED` | 金鑰限制、API 啟用、權限與地區限制 |
| `RATE_LIMIT_OR_QUOTA` | 專案配額、速率限制及計費狀態（上游 429 對前端是 429 `RATE_LIMIT_EXCEEDED`） |
| `INVALID_ARGUMENT` | 結構化輸出 schema 與模型是否相容 |
| `NETWORK_ERROR`／`TIMEOUT` | DNS、代理、防火牆、TLS 與連線品質；超過期限也是 `TIMEOUT`：沒有備援時需求單判斷 15 秒、自動生成一回合 60 秒，有備援時各段依第 1 節「AI 供應商」的分段期限 |
| `INVALID_AI_RESPONSE` | 模型輸出未通過 JSON 或欄位驗證 |
| `UPSTREAM_UNAVAILABLE`／`UNKNOWN` | 上游服務狀態；未知錯誤保留為未知 |
