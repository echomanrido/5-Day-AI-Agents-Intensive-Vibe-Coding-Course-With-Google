# 《The New SDLC With Vibe Coding》逐頁詳細中文筆記與實務範例

此筆記依據白皮書原始 51 頁內容，逐頁提煉核心要點、進行詳細中文解析，並針對每一頁的核心概念設計了具體的「實務案例與應用」，以幫助讀者更好地理解並將其應用於現代軟體工程中。

---

## Page 1
* **分類**：封面與主題宣告
* **標題**：The New SDLC With Vibe Coding
* **副標題**：From ad-hoc prompting to Agentic Engineering
* **核心要點**：
  1. 宣告軟體開發生命週期（SDLC）正在經歷從隨性提示詞（Ad-hoc prompting）向代理工程（Agentic Engineering）的轉移。
  2. 探討 AI 在現代開發中所扮演的實施者角色，以及人機協同的新範式。
  3. 作者為 Addy Osmani, Shubham Saboo, 與 Sokratis Kartakis (Google)。
* **詳細說明**：
  本白皮書旨在探討在 AI 編程代理（AI Coding Agents）時代下，軟體工程的本質如何改變。傳統上由工程師手寫語法（Syntax）的時代正在終結，未來將由人類提供意圖（Intent）與約束，而由 AI 負責具體的代碼實作與除錯。
* **實務案例與應用**：
  * **傳統開發場景**：開發者手寫 Express.js 的 CRUD 路由、處理 JSON 欄位驗證、手寫 SQL 語法，花費數小時在 boilerplate 上。
  * **現代開發範式**：開發者在系統中輸入「建立一個符合 RESTful 規範的使用者管理模組，包含 API 欄位驗證與 SQL 連線」，AI 代理在幾秒內生成完整代碼並通過基本的語法檢查。

---

## Page 2
* **分類**：致謝與貢獻者 (Acknowledgements)
* **標題**：致謝與團隊貢獻
* **副標題**：本白皮書的背後團隊
* **核心要點**：
  1. 感謝內容貢獻者：Elia Secchi, Julia Wiesinger, Anant Nawalgaria。
  2. 策劃與編輯：Anant Nawalgaria；設計師：Michael Lanning。
  3. 發表時間為 2026 年 5 月。
* **詳細說明**：
  本報告結合了 Google 團隊在開發與實踐 AI 代理（如 Gemini CLI、Agents CLI）過程中的第一手觀察，以及與產業界專家合作的實務回饋。
* **實務案例與應用**：
  * 這份白皮書並非單純的學術幻想，而是奠基於 2025-2026 年間數十萬專業開發者使用 AI Agents（如 Claude Code, Cursor, Antigravity）的實際效能統計與經濟學分析。

---

## Page 3
* **分類**：目錄 (Table of Contents)
* **標題**：章節目錄 - 第一部分
* **副標題**：從導言到新 SDLC 階段的展開
* **核心要點**：
  1. 導言：為何是現在？此白皮書為誰而寫？
  2. 從語法到意圖的轉變，以及 AI Agents 的快速複習。
  3. Vibe Coding 的定義，以及從 Vibe Coding 到 Agentic Engineering 的光譜。
* **詳細說明**：
  第一部分的目錄指引讀者認識 AI Agents 的基本組成架構（模型、工具、記憶、編排、部署），並定義什麼是 Vibe Coding，進而引出 Context Engineering（上下文工程）的核心概念。
* **實務案例與應用**：
  * 閱讀指引：開發者可以將此目錄作為建立內部 AI 導入規範的框架，例如直接參考「Context engineering: the real skill」來優化專案的 `AGENTS.md`。

---

## Page 4
* **分類**：目錄 (Table of Contents)
* **標題**：章節目錄 - 第二部分
* **副標題**：工廠模型、裝具工程與角色演進
* **核心要點**：
  1. 工廠模型：建立「生產代碼的系統」。
  2. 裝具工程（Harness Engineering）：包裹模型的周邊機制。
  3. 開發者的演進角色：Conductor（指揮家）與 Orchestrator（編排者）。
* **詳細說明**：
  第二部分的目錄深入探討了軟體工程系統的硬體與軟體建設。特別是「裝具（Harness）」，即圍繞在模型外層的沙箱、工具集、護欄、測試和可觀測性，這是決定 AI 能否在生產環境落地的關鍵。
* **實務案例與應用**：
  * 當架構師嘗試在企業內部引進 AI 代理時，此章節目錄提供了完整的技術地圖：不僅要引進模型，更要建設專屬的代碼沙箱與自動化測試回饋機制（Harness）。

---

## Page 5
* **分類**：目錄 (Table of Contents)
* **標題**：章節目錄 - 第三部分
* **副標題**：AI 開發經濟學與起點建議
* **核心要點**：
  1. 生產級 Vibe Coding 代理的實踐與 Google Agents CLI。
  2. AI 開發的經濟學：TCO、Token 燃燒率與智慧模型路由。
  3. 給個人、主管與組織的具體起步建議，以及總結。
* **詳細說明**：
  第三部分目錄帶領讀者進入財務與組織落地視角。在 token 計費的經濟體制下，如何透過 Context Engineering 與智慧模型路由（Model Routing）來降低 TCO（整體擁有成本），避免 Vibe Coding 帶來的「Token 燃燒」隱性技術債。
* **實務案例與應用**：
  * 財務長與工程副總可直接對照本部分，評估在導入大模型時，如何透過 Skills（技能）和小型模型路由來節省高達 90% 的 API 帳單費用。

---

## Page 6
* **分類**：引言 (Introduction)
* **標題**：從寫代碼到表達意圖
* **副標題**：軟體工程最深刻的轉移
* **核心要點**：
  1. 歷史上的編程是一種「翻譯」工作：理解人類問題 -> 設計抽象方案 -> 用語法呈現。
  2. 每一步的翻譯都會引入摩擦力（Friction），而這個摩擦力正在因 AI 而坍塌。
  3. 開發者與機器的主要介面不再是括號與分號，而是「意圖」。
* **詳細說明**：
  傳統開發中，程式設計師花費大量精力在滿足編譯器的語法規範上（如型別檢查、語法排版）。AI 時代的到來，使得這個「翻譯」工作可以完全由智能系統接管，工程師的職責轉向「表達正確的意圖」與「架構設計的判斷」。
* **實務案例與應用**：
  * **傳統方式**：手寫繁瑣的 TypeScript Interface 與 Zod Schema，花費 30 分鐘調整欄位語法。
  * **意圖驅動**：直接下達指令給 AI：「我需要一個處理訂單退款的資料結構，欄位必須包含訂單ID、退款金額（需為正數）、原因以及時間戳記。」AI 自動生成對應的 TypeScript 型別與 Zod 驗證代碼。

---

## Page 7
* **分類**：引言 (Introduction)
* **標題**：AI 程式代理的普及與演進
* **副標題**：2026 年初的產業實況數據
* **核心要點**：
  1. 85% 專業開發者定期使用 AI 程式代理，51% 每天使用，41% 的新代碼為 AI 生成。
  2. 演進軌跡：Autocomplete -> Inline Suggestion -> Chat-based -> Coding Agents -> Autonomous Agents。
  3. 自主代理已能獨立複製 repository、規劃多檔案修改、在沙箱跑測試並提交 PR。
* **詳細說明**：
  AI 在軟體開發的應用經歷了五個世代的演進。從最早的單純 token 預測（Autocomplete），發展到如今能夠完全自主在沙箱環境中，透過「規劃-執行-測試-修正」閉環來完成任務的自主代理。
* **實務案例與應用**：
  * **演進對比**：
    * *2021 (Autocomplete)*：打出 `def`，編輯器提示 `def calculate_total`。
    * *2026 (Autonomous Agent)*：在 Issue 下寫下「修正購物車在折扣碼過期時會導致結帳報錯的 bug」，Agent 自行查找代碼、定位問題、修改 3 個相關檔案、執行本機測試確認通過、最後提交 PR。

---

## Page 8
* **分類**：引言 (Introduction)
* **標題**：從 Autocomplete 到 Autonomy
* **副標題**：AI 開發光譜的兩端
* **核心要點**：
  1. 光譜的一端是隨性的 Vibe Coding，另一端是紀律嚴明的 Agentic Engineering。
  2. Vibe Coding 依賴直覺與反覆嘗試，接受 AI 回傳的任何內容，缺乏驗證。
  3. Agentic Engineering 在人類設計的約束、測試與反饋迴圈下，將 AI 作為強大的實施引擎。
* **詳細說明**：
  當開發者對 CTO 說「我們團隊正在 vibe coding 支付系統」時，這會引起極大警覺；但若說「我們團隊實踐 agentic engineering，讓 AI 在我們設計的自動化測試約束下執行代碼實作」，這就是一個完全不同的嚴謹對話。
* **實務案例與應用**：
  * **Vibe Coding**：開發者用 Prompt 叫 AI 寫一個發送簡訊的腳本，跑一次看看發現有動，就直接 commit 推上 master。
  * **Agentic Engineering**：在寫簡訊功能前，開發者先寫好規格與 Unit Test，並配置 CI 護欄（如禁止硬編碼 API Key）。AI 代理在這些約束下生成代碼，並在 sandbox 中跑通所有測試後，才提交進入 Code Review。

---

## Page 9
* **分類**：引言 (Introduction)
* **標題**：心智模型與讀者定位
* **副標題**：為什麼需要這份白皮書
* **核心要點**：
  1. 工具每週都在更新，工程團隊需要的是持久的「心智模型」與原則。
  2. 本書適合希望在引進 AI 的同時，不犧牲生產級軟體品質的工程師與技術領袖。
  3. 讀者需要熟悉現代軟體開發實務，但不需要懂 AI 或機器學習的底層細節。
* **詳細說明**：
  這是一份為工程團隊量身打造的實務指南。當我們不再討論具體某個模型的 Prompt 技巧，而是從系統工程（System Engineering）的角度來看待 AI 時，我們才能真正建立起可靠的軟體。
* **實務案例與應用**：
  * 技術經理在評估 Cursor、Claude Code 或自研 AI 工具時，不應只比較誰的問答比較聰明，而應評估該工具是否容易與團隊現有的 CI/CD 流程、測試套件以及安全性 Guardrails 進行整合。

---

## Page 10
* **分類**：AI Agents 快速複習 (AI Agents Refresher)
* **標題**：什麼是 AI Agent？
* **副標題**：代理人循環的運作本質
* **核心要點**：
  1. AI Agent 是一個感知目標、規劃步驟、呼叫工具、觀察結果並自我修正的閉環系統。
  2. Chatbot 只會產生回覆並等待下一次 prompt；Agent 則會在後台自主運作自己的 Loop。
  3. 核心循環：Perceive (感知) -> Plan (規劃) -> Act (行動/工具) -> Observe (觀察) -> Iterate (迭代)。
* **詳細說明**：
  Agent 的核心能力在於「自我修正（Self-Correcting）」。當它執行的工具（例如執行編譯命令）回傳錯誤時，它不會直接放棄，而是把該錯誤作為新的輸入，重新調整計畫並採取新的行動，直到達成目標。
* **實務案例與應用**：
  * **實例（自我除錯）**：
    1. **目標**：修復 Python 檔案中的語法錯誤。
    2. **行動**：Agent 使用 `replace_file_content` 編輯檔案。
    3. **觀察**：執行 `python script.py`，終端回傳 `IndentationError: expected an indented block`。
    4. **迭代**：Agent 讀取此報錯，發現自己縮排少了一格，再次調用編輯工具修正縮排，直到執行成功。

---

## Page 11
* **分類**：AI Agents 快速複習 (AI Agents Refresher)
* **標題**：AI 代理人的五大支柱
* **副標題**：Agent 的底層解構
* **核心要點**：
  1. **Model**（模型）：推理引擎，決定下一步要思考、呼叫什麼工具或回覆什麼。
  2. **Tools**（工具）：與世界連結的橋梁（API、執行腳本、數據庫查詢、其他 Agent）。
  3. **Memory**（記憶）：狀態儲存，包含短期會話日誌與長期專案規則，避免每次都從零開始。
  4. **Orchestration**（編排）與 **Deployment**（部署）：運行 Loop 的代碼與雲端基礎設施。
* **詳細說明**：
  一個完整的 Agent 系統必須具備這五個部分。許多人以為只有大語言模型（Model）重要，但實際上如果沒有 Tools（例如讀寫檔案的工具）與 Orchestration（引導循環的邏輯），模型就只是個無法對現實世界產生影響的聊天對象。
* **實務案例與應用**：
  * **Antigravity 的五大支柱**：
    * *Model*：Gemini 3.5 Flash (Medium)。
    * *Tools*：`view_file`、`write_to_file`、`run_command`。
    * *Memory*：讀取的專案規則與本次對話上下文。
    * *Orchestration*：Gemini 內建的 Agent Loop 與工具調用調度邏輯。
    * *Deployment*：本地 VS Code 插件或終端環境。

---

## Page 12
* **分類**：什麼是 Vibe Coding (What is Vibe Coding)
* **標題**：向氛圍妥協的 Vibe Coding
* **副標題**：Andrej Karpathy 的洞察與名詞起源
* **核心要點**：
  1. 2025 年 2 月，Andrej Karpathy 描述了一種「完全交給 vibes，忘記代碼存在」的新寫程式方式。
  2. 開發者用自然語言描述想要什麼，接受 AI 的輸出；出錯時，就把錯誤訊息複製貼上回去叫 AI 修正。
  3. Vibe Coding 迅速成為所有 AI 輔助開發的代名詞，但也因而被泛用而失去焦點。
* **詳細說明**：
  Vibe Coding 的魅力在於極低的前期成本與極快的初始速度。開發者不需要理解語法、不需要寫測試、甚至不需要閱讀生成的代碼。然而，隨著系統複雜度提升，這種「試誤法（Trial-and-error）」會面臨瓶頸，因為 AI 可能在修改 A 的同時改壞了 B。
* **實務案例與應用**：
  * **典型 Vibe Coding 現場**：
    * 開發者：「幫我寫一個能抓取網頁資料並寄送 Email 的腳本。」
    * AI 給出代碼，開發者執行後報錯：`ModuleNotFoundError: No module named 'requests'`。
    * 開發者不加思考，直接複製報錯丟回給 AI。
    * AI：「對不起，請執行 `pip install requests`。」開發者照做。這就是完全依靠直覺與氛圍的互動。

---

## Page 13
* **分類**：Vibe Coding 到 Agentic Engineering 頻譜
* **標題**：AI 開發的三大維度比較
* **副標題**：從 Vibe Coding 到 Agentic Engineering 的頻譜 (表一)
* **核心要點**：
  1. **意圖規範**：隨性口語提示 -> 詳細 Prompt 搭配約束 -> 正式 spec 與架構文件。
  2. **驗證方式**：「看起來會動？」 -> 手動點擊、抽查 -> 自動化測試、CI/CD 與 LM judges。
  3. **錯誤處理**：貼錯誤訊息給 AI -> 人類診斷根因再交由 AI 修 -> 代理在約束內自我診斷與修復。
* **詳細說明**：
  | 維度 | Vibe Coding | Structured AI-Assisted | Agentic Engineering |
  | :--- | :--- | :--- | :--- |
  | **意圖規範** | 隨性口語提示 | 詳細 Prompt 與範例/約束 | 正式 spec、架構與記憶文件 |
  | **驗證方式** | "看起來會動嗎？" | 手動測試、抽查 | 自動化測試套件、CI/CD 關卡、LM 評判 |
  | **代碼庫理解** | 極少；開發者可能不讀代碼 | 關鍵路徑的選擇性審查 | 架構全面審查，AI 負責細作 |
  | **錯誤處理** | 貼錯誤訊息給 AI | 開發者診斷根因，AI 修復 | 代理在約束內自診斷，人類處理架構問題 |
  | **適用範圍** | 原型、個人項目、黑客松 | 現有代碼庫中的功能開發 | 生產系統、團隊規模開發 |
  | **風險狀況** | 高；適用於可拋棄的代碼 | 中；關鍵節點有人類評判 | 低；每階段有系統化驗證 |
* **實務案例與應用**：
  * **項目升級案例**：一個黑客松的 Prototype 專案（使用 Vibe Coding）要上線營運時，架構師必須為其補上 Swagger Spec、Jest 測試套件，並在 CI 加上 `eslint` 與安全漏洞掃描，正式將其納入 Agentic Engineering 的軌道。

---

## Page 14
* **分類**：驗證機制 (Verification)
* **標題**：裝具驗證：Tests 與 Evaluations
* **副標題**：如何確保 AI 產出的正確性
* **核心要點**：
  1. 兩者最大的區別在於「輸出是如何被驗證的」。
  2. **Tests**（測試）：驗證確定性（Deterministic）部分。例如：特定輸入必須產生特定輸出。
  3. **Evaluations**（Evals，評估）：驗證非確定性（Non-deterministic）部分。例如：Agent 的步驟軌跡是否正確、代碼品質是否達標。
* **詳細說明**：
  在 vibe coding 中，驗證是選配且隨性的。在 agentic engineering 中，必須結合 Tests 與 Evals。單純代碼跑得通（Tests 通過）並不代表它安全或符合公司架構設計（Evals 通過）。一個跳過了所有安全檢查但編譯通過的代碼，比一個有明顯語法錯誤的代碼更具危險性。
* **實務案例與應用**：
  * **實務實作**：
    * *Tests 範例*：使用 `pytest` 測試 `calculate_tax(100) == 5`。
    * *Evals 範例*：使用 LLM-as-a-judge。傳入 AI 生成的代碼，並用以下 Prompt 叫另一個模型評估：「該代碼是否包含 SQL Injection 風險？請回答是或否。」

---

## Page 15
* **分類**：上下文工程 (Context Engineering)
* **標題**：上下文工程：AI 開發的真正核心
* **副標題**：決定代碼品質的關鍵並非 Prompt，而是 Context
* **核心要點**：
  1. 隨著領域成熟，關鍵洞察出現：代碼品質取決於你提供了什麼上下文，而非 Prompt 有多聰明。
  2. Context Engineering 是為 AI 提供結構化、豐富專案背景（代碼庫、架構、規範、意圖）的實踐。
  3. 開發者必須管理 6 種上下文：Instructions, Knowledge, Memory, Examples, Tools, Guardrails。
* **詳細說明**：
  這六大上下文決定了 Agent 的行為邊界：
  * **Instructions**：核心角色與目標。
  * **Knowledge**：架構圖、文檔、領域資料。
  * **Memory**：短期會話與長期持久狀態。
  * **Examples**：Few-shot 範例（對照組）。
  * **Tools**：API、腳本的精確宣告。
  * **Guardrails**：硬性限制與安全規範。
* **實務案例與應用**：
  * 當我們希望 AI 幫我們寫符合公司規範的 Python 代碼時，比起在 Prompt 裡寫「請寫漂亮的 Python」，更好的做法是提供一個 `pep8` 的 linter（屬於 Tools）以及幾段公司現有的優秀代碼（屬於 Examples）給 Agent。

---

## Page 16
* **分類**：上下文工程 (Context Engineering)
* **標題**：靜態與動態上下文的權衡
* **副標題**：Token 經濟學下的架構決定
* **核心要點**：
  1. **Static Context**（靜態上下文）：預先載入，如系統指令、`AGENTS.md`、`CLAUDE.md`。定義 Agent 的身份與全局規則。費用昂貴（每次對話都佔用 token）。
  2. **Dynamic Context**（動態上下文）：按需加載，如技能指令、RAG 檢索文檔、會話歷史。效率高，只在需要時付費。
  3. 這是系統設計的權衡：過多靜態上下文浪費 Token 且稀釋訊號；過少則 Agent 容易忘記關鍵規範。
* **詳細說明**：
  優良的 Agent 系統將靜態與動態的邊界視為一等公民架構決定（First-class architectural decision），這需要進行版本管理與持續審查。
* **實務案例與應用**：
  * **專案配置**：
    * *Static (AGENTS.md)*：寫入限制「本專案一律使用 Node.js v20，並使用 Fastify 框架，禁止使用 Express」。
    * *Dynamic (RAG/Skills)*：當用戶要求「請幫我串接 Stripe 支付」時，Agent 才去 RAG 資料庫檢索 Stripe API 的最新文檔並加載進 context。

---

## Page 17
* **分類**：上下文工程 (Context Engineering)
* **標題**：管理動態上下文的利器：Agent Skills
* **副標題**：漸進式披露專業知識的結構化套件
* **核心要點**：
  1. Agent Skills 是結構化、可移植的程序知識包，只有在任務匹配時才會被加載。
  2. 讓 Agent 在啟動時維持輕量級的「全才（Generalist）」，在需要時才藉由 Metadata 匹配加載 Skills。
  3. 這使得 Agent 可以隨身攜帶數十種專業能力，但只為當下使用的那一個支付 token 成本。
* **詳細說明**：
  透過 Progressive Disclosure（漸進式披露）的機制，系統在啟動時只給模型讀取 Skills 的簡短描述（Metadata）。當模型決定執行特定任務時，Orchestrator 才會把該 Skill 的完整指令（如 `SKILL.md`）加載進 context 裡。
* **實務案例與應用**：
  * 在 Google 雲端開發環境中，Agent 帶有 `gcp-spark`、`dbt-bigquery`、`dataform-bigquery` 等 Skills。如果任務只是普通的網頁修改，這三個 Skill 的詳細指令與參考代碼就不會載入，省下數萬 tokens。

---

## Page 18
* **分類**：上下文工程 (Context Engineering)
* **標題**：Agent Skills 解決的四大痛點
* **副標題**：從「欺騙 AI」到「指導新同事」
* **核心要點**：
  1. 解決 Prompt 過載引起的 Context 腐爛（Context rot）。
  2. 為 LLM 提供程序記憶（Procedural memory）。
  3. 降低多代理架構的運營開銷。
  4. 實現工具與廠商之間的可移植性（Portability）。
* **詳細說明**：
  從「Prompt 工程」到「Context 工程」的轉變反映出一個更深層的真理：模型不需要你用巧妙的言詞去「欺騙」或「催眠」它，它需要的是跟一個優秀的人類開發者一樣的上下文。核心問題從「我要怎麼騙 AI 幫我寫好代碼？」變成「一個新同事要有效貢獻，他需要知道什麼？我要怎麼把這些知識編碼成 AI 能用的形式？」。
* **實務案例與應用**：
  * 團隊不應該寫「你是個寫 React 的神，請務必寫出完美無 bug 的 React 代碼」這種無意義的 prompt。而是應該寫一份 `.agents/rules/react_conventions.md`，說明「我們使用 Functional Component、使用 TailwindCSS，並一律使用 TypeScript 嚴格模式」，這就是指導新同事的思維。

---

## Page 19
* **分類**：新軟體開發生命週期 (The New SDLC)
* **標題**：傳統 SDLC 面臨的壓縮與挑戰
* **副標題**：當編寫代碼不再是瓶頸
* **核心要點**：
  1. 上下文工程移轉了軟體開發的瓶頸：從手寫 boilerplate code 的「手部動作」，變成了定義系統邊界的「大腦決策」。
  2. 傳統 SDLC (Requirements -> Design -> Implementation -> Testing -> Review -> Maintenance) 正在被壓縮。
  3. 實施階段從幾週縮短到幾小時，但需求、架構與驗證依然受限於人類思維的步調。
* **詳細說明**：
  這導致了 SDLC 的不均勻壓縮。這不是一個「更快版的舊 SDLC」，而是一個「全新的工作流」：各階段邊界模糊，迭代週期從「以週為單位（Agile Sprint）」縮短到「以分鐘為單位」。
* **實務案例與應用**：
  * **傳統 Agile**：Sprint Planning 花 1 天分配任務，開發者花 5 天寫代碼，QA 花 2 天測試。
  * **AI-Driven SDLC**：開發者在 30 分鐘內寫好 Specs 與 Evals 規格，AI Agent 在 10 分鐘內自動在背景完成實施並通過測試。開發者與架構師隨後花 1 小時進行 CR 與架構檢驗。

---

## Page 20
* **分類**：新軟體開發生命週期 (The New SDLC)
* **標題**：傳統 SDLC 與 AI-Driven SDLC 的對比
* **副標題**：2026 年中旬的開發流程現況 (圖表五)
* **核心要點**：
  1. 傳統流程中，每個階段是線性的、耗時數天至數週。
  2. AI-Driven 流程中，規格說明書（Specs）直接轉化為評估標準（Eval criteria），自動自我修正。
  3. 不變的常數是：人類的判斷力、品味，以及當機器承擔更多實施時，人類驗證 AI 輸出的技能。
* **詳細說明**：
  * 傳統迭代：需求 (2-3天) -> 設計 (1-2天) -> 實施 (1-3週) -> 測試 (3-5天) -> 審查部署 (2-3天)。
  * AI 驅動迭代：需求規格（成為新瓶頸） -> 設計（架構決策被放大） -> 實施（幾分鐘到幾小時） -> 測試與驗證（結合 Output 與 Trajectory Eval，自主修正） -> 審查部署 -> 持續自動化維護。
* **實務案例與應用**：
  * 由於 AI 能以極速生成大量代碼，如果人類沒有在「設計」與「驗證」關卡把關，系統會以極快的速度堆積難以維護的垃圾代碼，這就是為什麼「驗證能力」成為 2026 年工程師的核心競爭力。

---

## Page 21
* **分類**：AI 改變各開發階段 (Phase Transformation)
* **標題**：需求與規劃的變革
* **副標題**：消弭「意圖」與「實施」的歷史鴻溝
* **核心要點**：
  1. 傳統上，將業務需求轉化為技術規格是手動且容易出錯的過程。
  2. 現代 AI 能夠直接參與需求細化：自動生成 user stories、找出人類漏掉的 edge cases、從自然語言生成 API schema。
  3. 需求不再是一份被交接的靜態文件，而是一場產生規格與初始實作的人機對話。
* **詳細說明**：
  透過 Agentic 研發環境，開發者可以直接將一份業務企劃書丟給 AI，AI 會自動列出所有邊界情況（Edge cases），並生成互動原型（Interactive prototype），使需求到原型的時間近乎為零。
* **實務案例與應用**：
  * **實務應用**：PM 輸入「我們需要新增一個功能：使用者連續登入 7 天可以獲得折價券。」AI 自動回覆：「請確認：1. 折價券過期時間為何？2. 跨時區如何計算登入？3. 獲得折價券是否需要寄送通知？」並同步產出 API 的初步 Draft。

---

## Page 22
* **分類**：AI 改變各開發階段 (Phase Transformation)
* **標題**：設計與架構的變革
* **副標題**：人類最頑固的防線：Trade-offs
* **核心要點**：
  1. 架構是 SDLC 中最頑固的人類核心階段，因為它涉及商業脈絡與長期戰略取捨（consistency vs availability 等）。
  2. AI 無法完全理解這些 organizational constraints；但它極擅長在架構決定後，快速建立腳手架（Scaffolding）。
  3. 工程師的角色從「手寫 boilerplate」轉向「做出並記錄結構性決定」。
* **詳細說明**：
  AI 無法替你決定要用 PostgreSQL 還是 MongoDB，也無法替你承擔商業風險。但一旦你決定了「我們使用 microservices 架構，並透過 Kafka 進行非同步溝通」，AI 代理可以瞬間幫你把所有服務的 Kafka client 骨架與連線重試邏輯以一致的 pattern 寫出來。
* **實務案例與應用**：
  * **架構決策案例**：人類架構師撰寫一份 ADR (Architecture Decision Record)，指出「我們需要採用 DDD (Domain-Driven Design) 來重構訂單模組」。AI Agent 讀取此 ADR，隨即自動為訂單模組生成 Entity、Value Object、Aggregate Root 與 Repository 的資料夾結構與基礎類別。

---

## Page 23
* **分類**：AI 改變各開發階段 (Phase Transformation)
* **標題**：實施、測試與品質保證的變革
* **副標題**：METR 研究的 19% 警訊與品質飛輪
* **核心要點**：
  1. AI 帶來 25-39% 生產力提升，但 METR 研究發現熟練開發者在特定任務上多花了 19% 時間，原因在於「驗證、除錯與修正 AI 輸出」。
  2. 測試 AI 代碼需要雙重評估：Output Eval (結果編譯、測試通過嗎？) 與 Trajectory Eval (過程軌跡、推理步驟正確嗎？)。
  3. 品質飛輪（Quality Flywheel）：評估 -> 診斷失敗歸類 -> 優化提示/工具 -> 迴歸測試 -> 生產監控。
* **詳細說明**：
  AI 寫程式非常流暢，但有時會給出「看起來對但實際上跳過了關鍵驗證步驟」的危險代碼。因此，Trajectory Eval（軌跡評估）非常重要，必須檢查 Agent 究竟調用了哪些工具，有沒有確實執行 linter 和 security scan，還是直接假裝測試通過。
* **實務案例與應用**：
  * **品質飛輪實作**：
    1. **評估**：在 CI 中運行 Eval 套件，發現 Agent 在處理交易時有 5% 的機率會遺漏寫入日誌。
    2. **診斷**：歸類原因為「Agent 混淆了非同步的寫入順序」。
    3. **優化**：在專案的 `.agents/AGENTS.md` 中加入規則：「所有資料庫寫入操作必須使用 `await` 確保完成後才能回傳。」下次 Agent 產出代碼時便會自動遵循。

---

## Page 24
* **分類**：AI 改變各開發階段 (Phase Transformation)
* **標題**：審查、部署與維護的現代化
* **副標題**：工廠模型 (The Factory Model) 的誕生
* **核心要點**：
  1. Code Review：AI 作為第一關審查，抓出語法、風格與安全性問題，降低人類審查的認知負荷。
  2. 維護：AI 大幅降低技術債的清理成本，讓 legacy code 容易被導覽、理解與重構。
  3. 工廠模型：開發者的主要產出不再是代碼本身，而是設計一套「能自動生產與驗證代碼的系統（工廠）」。
* **詳細說明**：
  在工廠模型中，開發者就像工廠經理。經理不需要親手組裝每個零件，而是要設計裝配線，給予 Agent 成功的標準與約束（Tests/Guardrails），讓 Agent 自行在裝配線上迭代生產代碼，並通過質量關卡。
* **實務案例與應用**：
  * **工廠模型實務**：
    * *輸入*：新功能 Spec。
    * *工廠裝配線*：
      1. Planning Agent 擬定變更計畫。
      2. Coding Agent 在 Sandbox 執行檔案修改。
      3. Tests Gate 執行自動化測試。若失敗，將 stderr 送回 Planning Agent 重新修正。
      4. Guardrails Gate 執行安全掃描與 token 限制檢查。
    * *輸出*：通過驗證、可直接上線的代碼。

---

## Page 25
* **分類**：工廠模型 (The Factory Model)
* **標題**：開發者在代碼工廠的角色
* **副標題**：給予成功標準，而非步驟指令
* **核心要點**：
  1. 工廠經理設計裝配線並確保品質控制（Quality Control）。
  2. 成功的關鍵在於：給予 Agents「成功標準（Success Criteria）」，而非一步步的操作說明，然後讓它們自行迭代。
  3. 這引出核心問題：工廠裡最核心的機器——Agent 本身，究竟長什麼樣子？
* **詳細說明**：
  如果開發者只給 Agent 一步步的死板指令，AI 就失去了自主修正的能力，反而容易出錯。正確的做法是定義好「預期結果是什麼（以 test 呈現）」以及「有哪些事情不能做（以 guardrail 呈現）」，讓 Planning/Coding Agents 發揮其 Reasoning Loop 尋找最佳路徑。
* **實務案例與應用**：
  * **不佳的做法**：叫 AI「打開 orders.py，在第 45 行加上 async，然後在第 48 行呼叫 db_commit()，然後...」。
  * **工廠思維做法**：提供訂單狀態轉換的 State Machine 規格，並附上 Unit Test。指令：「請實作 order.py 中的狀態轉換邏輯，確保通過 state_test.py 中的所有測試。」

---

## Page 26
* **分類**：裝具工程 (Harness Engineering)
* **標題**：裝具工程：超越裸引擎的周邊建設
* **副標題**：Agent = Model + Harness
* **核心要點**：
  1. 如果開發者是經理，AI 模型只是工廠地板上的裸引擎（Engine）。
  2. 裸引擎自己無法造車，它需要傳動帶、齒輪、感測器，這在 AI 輔助開發中稱為「裝具（Harness）」。
  3. 心智模型公式：`Agent = Model + Harness`。
* **詳細說明**：
  許多人誤以為只要模型變聰明，Agent 就會變聰明。這是一個錯誤的直覺。模型只是輸入之一，圍繞在模型外面的 prompts、tools、context policies、hooks、sandboxes、observability 才是「Harness（裝具）」。這套 Harness 才是讓模型能夠真正「完成任務」的支架。
* **實務案例與應用**：
  * **LangChain 研究實例**：保持底層大模型完全不動，僅僅微調 system prompt、提供更好的檢索 tools、以及加入中間件邏輯（Harness 調整），就讓 Agent 在代碼基準測試中的得分提高了 **13.7 分**。

---

## Page 27
* **分類**：裝具工程 (Harness Engineering)
* **標題**：裝具解構與層級剖析
* **副標題**：LLM 只是引擎，Harness 才是車身 (圖表七)
* **核心要點**：
  1. 裸模型是沒有狀態、無法執行工具、沒有約束的。
  2. Harness 賦予模型：狀態管理（State）、工具執行（Tool execution）、反饋迴圈（Feedback loops）與可強制的約束（Enforceable constraints）。
  3. 現代開發者在使用 Cursor, Claude Code, Antigravity 時，其感受到的好用度，90% 來自於 Harness 的設計，而非底下的裸模型。
* **詳細說明**：
  Harness 的層級解構：
  * **最核心**：LLM（大模型，提供基本推理）。
  * **框架層 (Framework Layer)**：Orchestration 邏輯、Guardrails/Hooks、Instructions/Rule Files、Tools/MCP Servers。
  * **開發者介面 (Developer Interface)**：CLI / IDE 整合。
  * **雲端基礎設施 (Cloud Infrastructure)**：Session/Memory 儲存、Eval、可觀測性/追蹤、部署配置。
* **實務案例與應用**：
  * 當我們在本地端開發，AI Agent 能讀取我們的 workspace 目錄（透過 File Tools）並在我們本機跑 node 測試（透過 Terminal Tools），這些工具與環境的串接就是本地 IDE 提供的高效 Harness。

---

## Page 28
* **分類**：裝具工程 (Harness Engineering)
* **標題**：Harness 的具體元件清單
* **副標題**：工程團隊的真正守備範圍
* **核心要點**：
  1. **Instructions & Rule Files**：定義 Agent 身份與不可做之事的文本（如 `AGENTS.md`）。
  2. **Tools**：函數、MCP 伺服器、API 以及說明其使用時機的描述。
  3. **Sandboxes & Execution Environments**：隔離的執行空間，限制 Agent 權限。
  4. **Orchestration, Guardrails, Observability**：編排邏輯、生命週期 Hooks 與監控日誌。
* **詳細說明**：
  這些元件不是模型提供商（如 OpenAI、Google Vertex AI）的責任，而是「你的軟體工程團隊」的責任。團隊必須自己建立適合自己專案的 sandbox 環境、定義專屬的 MCP 伺服器，並實作 observability 監控 token 成本。
* **實務案例與應用**：
  * **企業 Harness 實作**：為了防止 AI 代理不小心刪除生產資料庫，企業在其調用工具的 Harness 中加上 Hook：當 detect 到 bash 指令中包含 `drop database` 或 `rm -rf` 且路徑為敏感資料夾時，Harness 會自動攔截並拒絕執行，不需經過模型。

---

## Page 29
* **分類**：裝具工程 (Harness Engineering)
* **標題**：Harness 在 SDLC 中的運作 (I)
* **副標題**：配置階段與實施階段的裝具角色
* **核心要點**：
  1. **第一階段：Requirements, Planning & Architecture (Configuring the Harness)**：
     * 開發者配置裝具的規則檔案（如 `AGENTS.md`），定義架構約束。
     * 定義 Agent 能呼叫的專屬工具（如特定的資料庫 API 規格）。
  2. **第二階段：Implementation (Running the Harness)**：
     * 當 Agent 撰寫代碼時，Harness 提供安全的 Sandbox 與限制邊界，使其保持專注。
* **詳細說明**：
  在運行階段，裝具就像是防護欄。Agent 在 Sandbox 內產生代碼並呼叫工具，若需要上網查 API 文件，裝具提供 Web Search Tool；若需要讀檔，裝具提供 Read File Tool，確保一切都在可控範圍內運作。
* **實務案例與應用**：
  * **實務場景**：當 Agent 被配置了「只能訪問 `src/components/` 目錄」的工具限制時，即便它嘗試去讀取 `.env` 檔案以獲取機密，Harness 的 File Tool 會直接返回「Permission Denied」，從源頭切斷漏失機密的風險。

---

## Page 30
* **分類**：裝具工程 (Harness Engineering)
* **標題**：Harness 在 SDLC 中的運作 (II)
* **副標題**：測試階段與維護階段的裝具角色
* **核心要點**：
  1. **第三階段：Testing & QA (The Feedback Loop)**：
     * 當 Agent 寫好 function，裝具自動在 sandbox 終端跑測試。若失敗，攔截 error output 並自動路由回模型叫它重新嘗試，實現「Think-Act-Observe」自我修正閉環。
  2. **第四階段：Review, Deploy & Maintenance (Observing the Harness)**：
     * 執行 deterministic hooks（如攔截包含金鑰的 commit）。
     * 可觀測性層追蹤 token 成本、延遲與 Agent drift（行為偏離）。
* **詳細說明**：
  測試與除錯是裝具發揮最大威力的地方。手動貼報錯是非常沒效率的 vibe coding 行為；而在 agentic engineering 中，裝具把執行環境的報錯 stderr 轉化為下一次推理的 prompt 上下文，讓 Agent 實現毫秒級的自動 debug。
* **實務案例與應用**：
  * **自動除錯 Pipeline**：
    1. Agent 修改了 `auth.py`。
    2. Harness 自動執行 `pytest tests/test_auth.py`。
    3. 測試失敗，拋出 `NameError: name 'jwt' is not defined`。
    4. Harness 將此報錯餵回給 Agent，Agent 自動在 `auth.py` 頂部補上 `import jwt`，重新執行測試直到通過。

---

## Page 31
* **分類**：裝具工程 (Harness Engineering)
* **標題**：Agent 失敗的真相：配置失敗
* **副標題**：不要一味責怪模型
* **核心要點**：
  1. Vibe coding 與 Agentic engineering 的分界不在於你用什麼模型，而在於你如何「配置裝具」。
  2. 在 Terminal Bench 2.0 上，同一個 team 只修改了 Harness，就把 Agent 排名從 Top 30 以外拉升到 Top 5，模型完全沒有變更。
  3. 當 Agent 產出錯誤，開發者的直覺是責怪模型笨；但多數失敗其實是「配置失敗」（缺少工具、規則含糊、護欄缺失、或是 context 灌滿雜訊）。
* **詳細說明**：
  如果一個新來的實習生因為你沒給他專案文件與資料庫帳號而寫不出正確程式，你不會怪他智商不夠；同樣地，如果沒有為 AI 提供精確的 Schema 和編程規範，它當然也無法寫出對的代碼。
* **實務案例與應用**：
  * **除錯對比**：
    * *失敗診斷*：「這大模型太爛了，寫出來的 SQL 語法都不對，欄位名稱都寫錯。」
    * *正確做法*：檢查發現我們沒有提供資料庫 schema。將 DDL 結構放入 Agent 的動態上下文，Agent 立刻寫出 100% 正確的 SQL。

---

## Page 32
* **分類**：開發者的角色演進 (Developer's Role)
* **標題**：指揮家與編排者
* **副標題**：人機協同的兩種核心模式 (圖表八)
* **核心要點**：
  1. **Conductor**（指揮家）：實時、同步、在 IDE 內。按鍵級別控制、即時回饋。適合探索性編程、原型開發、學習新 API。
  2. **Orchestrator**（編排者）：非同步、高階、多代理。目標級別控制、延遲回饋。適合功能開發、代碼庫遷移、測試生成。
  3. 現代開發者需要在這兩種模式之間流暢、靈活地切換。
* **詳細說明**：
  * **Conductor 模式**下，開發者緊密盯著螢幕，看著 AI 自動完成下一行代碼（Inline Completion），隨時手動微調。
  * **Orchestrator 模式**下，開發者扮演專案經理，下達高階任務目標，Agent 在後台運行，開發者定期檢查輸出並提供方向修正。
* **實務案例與應用**：
  * **角色切換實例**：
    * *Conductor 狀態*：開發者正在嘗試串接一個剛發佈的全新 SDK，由於沒有現成模式，他在 IDE 裡一步步寫程式，並叫 Copilot 補全下一行。
    * *Orchestrator 狀態*：API 架構已經底定，開發者開一個 Issue 叫 AI Agent 去把全專案 50 個 API 接口補上 Unit Tests，自己在背景繼續做別的事，半小時後再來 CR。

---

## Page 33
* **分類**：開發者的角色演進 (Developer's Role)
* **標題**：Conductor 與 Orchestrator 模式深探
* **副標題**：開發者心流與工具鏈的對應
* **核心要點**：
  1. Conductor 模式非常符合傳統開發者的習慣，保留了對每一行代碼的掌控感，但會成為生產力吞吐量的瓶頸。
  2. Orchestrator 模式將開發者推向更高抽象層，大幅釋放產能，但需要完全不同的工程技能集。
  3. 支持工具：Conductor（GitHub Copilot, Cursor Chat）；Orchestrator（Google Jules, Claude Code, Copilot Agent Mode）。
* **詳細說明**：
  在 Orchestrator 模式下，開發者不看代碼一行行跳出來，而是像對待一個 junior 同事一樣，給予清晰的 Issue 描述，Agent 在沙箱中跑編譯、跑測試、自己改錯，最後提 PR 供人類審查。
* **實務案例與應用**：
  * **瓶頸突破**：如果一個資深工程師每天只用 inline completion（Conductor 模式），他的產出速度頂多提升 20%；但若他學會使用背景運行的 Terminal Agent（Orchestrator 模式）同時去修改 3 個獨立的 bug，他的產出吞吐量便能翻倍。

---

## Page 34
* **分類**：開發者的角色演進 (Developer's Role)
* **標題**：Orchestrator 必備技能與 80% 問題
* **副標題**：未來工程師的核心競爭力
* **核心要點**：
  1. Orchestrator 核心技能：**Specification** (精確定義任務)、**Decomposition** (任務拆解)、**Evaluation** (品質評估)、**System Design** (設計約束系統)。
  2. **80% 問題**：AI 能在幾分鐘內寫出 80% 的 happy path 代碼，但剩下的 20%（Edge cases、錯誤處理、複雜整合）極需人類的深層專案脈絡。
  3. AI 錯誤已從單純語法錯演變為更隱蔽的「概念邏輯假定錯誤」。
* **詳細說明**：
  AI 生成的 code「看起來很完美」，甚至能跑通基礎測試，但在極端情況下（例如高併發、網路中斷、極端輸入）會崩潰。這就是 20% 問題。開發者必須保留精力，專注於 AI 容易掙扎的地方：需求澄清、架構取捨與正確性驗證。
* **實務案例與應用**：
  * **任務分解實務**：不要丟給 AI「幫我寫一個完整的電商後台」。而是拆解為：「1. 實作訂單建立的 API 並通過輸入驗證；2. 實作當庫存不足時的錯誤拋出機制；3. 為這兩個部分撰寫 Mock 測試。」這樣 Agent 才能跨越 80% 問題，寫出可靠的代碼。

---

## Page 35
* **分類**：程式代理人實踐 (Coding Agents in Practice)
* **標題**：現代開發者的一天
* **副標題**：AI 代理人的三種存在形式
* **核心要點**：
  1. 現代開發者大部分工作在 terminal 中以自然語言與 Agent 對話，並叫另一個 Agent 在 IDE 中打字。
  2. AI 程式代理出現在三個場景：**In the editor** (編輯器內)、**In the terminal** (終端內)、**In the background** (背景/雲端沙箱內)。
  3. 大多數開發者在一天之內會同時使用這三種形式。
* **詳細說明**：
  * *Editor*：專注於心流維持（Completion、單一檔案解釋）。
  * *Terminal*：適合跨多個檔案重構、探索不熟悉的 repo，Agent 能在此執行命令並反應結果。
  * *Background*：適合需要耗時數小時、非同步執行的獨立大任務（如版本遷移）。
* **實務案例與應用**：
  * **一日開發流**：
    * *早上*：打開 Terminal Agent，叫它跑指令掃描整個 repo，找出所有沒寫註釋的 API 並回報。
    * *下午*：在 IDE (Editor) 中編寫核心算法，利用 inline completion 幫忙補齊 math helper functions。
    * *傍晚*：將一個老舊的模組遷移任務指派給 Background Agent，下班去喝咖啡，明天早上來審查它提的 PR。

---

## Page 36
* **分類**：程式代理人實踐 (Coding Agents in Practice)
* **標題**：當 Agent學會建置 Agent
* **副標題**：生產級代理人與原型代理人的分水嶺
* **核心要點**：
  1. 當你要建置的「軟體產品」本身就是一個 AI Agent 時，挑戰完全不同。
  2. 原型 Agent 可以是純 vibe coding（本機跑個 script）；但面對真實使用者的生產級 Agent 是一個「產品」。
  3. 生產級 Agent 需要專屬的記憶儲存、細粒度的工具權限管理、Eval 測試覆蓋率與可觀測性追蹤。
* **詳細說明**：
  如果你在終端叫 AI 寫個網頁，AI 寫壞了，大不了重來。但如果你的產品是一個「自動替公司回覆客戶退款信件」的 Agent，一旦它判斷錯誤把 100 萬台幣退給客戶，這就是災難。因此，它需要極度嚴謹的 Harness 保護。
* **實務案例與應用**：
  * **生產級 Agent 建設**：開發一個客服 Agent，必須為其 Tools 加上嚴格的「權限沙箱」（例如限制它只能讀取該客訴用戶的訂單，禁止讀取其他用戶的隱私資料），並加上 Observability 追蹤它每一次對 LLM 呼叫的 prompt 與 output 軌跡。

---

## Page 37
* **分類**：Google 代理人工具鏈 (Google Agents CLI)
* **標題**：Google Agents CLI 介紹
* **副標題**：無縫過渡至生產級雲端代理
* **核心要點**：
  1. `Agents CLI` 是 Google Cloud 推出的小型命令列工具，旨在協助開發者在 GCP 上建置、評估與部署生產級 Agent。
  2. 它不綁定特定的 Coding Agent，無論你用 Claude Code、Cursor 還是其他工具，它都能協同工作。
  3. 安裝後，它為你的 Coding Agent 賦予 7 種涵蓋整個 ADK (Agent Development Kit) 生命週期的專業 Skills。
* **詳細說明**：
  開發者不需要花幾週去學習複雜的 GCP SDK，只需要用自然語言告訴你的 Coding Agent 你想建置什麼，Coding Agent 就會動態加載 Agents CLI 提供的 Skills，自動在背景完成腳手架建立、代碼撰寫、Eval 測試與部署。
* **實務案例與應用**：
  * **工作流場景**：開發者在終端安裝好 Agents CLI 後，對著 Claude Code 說：「幫我建置一個能查詢公司內部 PDF 文件的 RAG 代理，並部署到 Google Cloud。」Claude Code 自動調用 CLI Skills，在背景將一切建置妥當。

---

## Page 38
* **分類**：Google 代理人工具鏈 (Google Agents CLI)
* **標題**：建置-評估-部署生命週期
* **副標題**：Agents CLI 的代碼實踐 (代碼片段一)
* **核心要點**：
  1. 一鍵配置命令：`uvx google-agents-cli setup`。
  2. 在 Coding Agent 中發出高階意圖指令，自動展開 ADK 專案模版、編寫代碼、生成 evalset 並進行雲端部署。
  3. 多代理協調底層架構：使用 MCP (Model Context Protocol) 存取工具，使用 A2A (Agent-to-Agent) 進行代理間的非同步委託。
* **詳細說明**：
  ```bash
  # 步驟 1: 一次性安裝與初始化
  uvx google-agents-cli setup
  
  # 步驟 2: 在你的 Coding Agent 內直接對話驅動
  > 幫我建置一個能回答專案文檔問題的客服代理。
  > 針對 FAQ 測試集（FAQ dataset）對它進行 Evaluation。
  > 將此代理部署到 Google Cloud Agent Engine。
  ```
  背後會將本地的原型無縫轉化為運行在 Google Cloud 安全運行期（Agent Runtime）上的微服務，並自動串接日誌與監控。
* **實務案例與應用**：
  * 以前工程師要手動寫 Dockerfile、配置 Cloud Run、寫 Vertex AI API 串接代碼、配置 IAM 權限；現在透過 Agents CLI 與 Coding Agent 的對話，這一切在數分鐘內自動完成並回報部署網址。

---

## Page 39
* **分類**：多代理協同與經濟學 (Multi-Agent & Economics)
* **標題**：多代理協同實例與 AI 經濟學
* **副標題**：Anthropic 編譯器實驗與 TCO
* **核心要點**：
  1. Anthropic 實驗：多個 Agent 協同在兩週內使用 Rust 寫出了一個運作良好的 C 編譯器，人類僅負責高階審查與方向引導。
  2. 核心評估指標是 **TCO (整體擁有成本)**，而非單純的開發速度。
  3. AI 時代的財務負擔從手寫代碼的 CapEx 移轉至 Token OpEx，而 OpEx 受制於 **Token 經濟學**。
* **詳細說明**：
  AI 雖然能以極快速度產出代碼，但如果每次微小的改動都重新將整個代碼庫（Codebase）丟給 Frontier 大模型，所產生的 Token 帳單費用會呈指數級成長。因此，如何聰明地管理 Context 與路由模型，成為了企業必須考量的財務決策。
* **實務案例與應用**：
  * **TCO 分析**：
    * *傳統開發 TCO*：主要是工程師的薪資（CapEx）。
    * *AI 時代開發 TCO*：前期架構設計與測試建置的人力成本（CapEx）+ 運行 Agent 每次 API 呼叫所消耗的 Token 帳單與雲端執行期維護費（OpEx）。

---

## Page 40
* **分類**：AI 開發經濟學 (AI Economics)
* **標題**：Vibe Coding 的隱性債務
* **副標題**：低 CapEx 與高 OpEx 的交叉點 (圖表九)
* **核心要點**：
  1. Vibe Coding 看起來成本極低（CapEx 幾乎為零，只需月租費與隨性 prompt）。
  2. 但它隱藏了巨大的、會隨時間滾雪球般增加的 **OpEx 負擔**。
  3. **Token Burn Rate**（Token 燃燒率）：反覆貼大檔案與錯誤訊息，陷入低首發成功率的「提示詞地獄循環（Prompting loops）」。
* **詳細說明**：
  圖表九揭示，當專案規模變大、發佈功能增多時，Vibe Coding 的累積成本會迅速飆升，並與 Agentic Engineering 交叉。Vibe Coding 因為缺乏系統設計，每次改 bug 都會引入新 bug，導致 Token 燃燒率與維護成本（Maintenance Tax）呈 3-10 倍爆發式成長。
* **實務案例與應用**：
  * **真實財務慘案**：某新創團隊不寫單元測試也不做 Context 工程，完全用 Vibe Coding 拼湊出一個複雜系統。後期因為系統處處報錯，每次對話都要把 50 個檔案貼給模型，單月 API 帳單飆破數千美元，且系統依然不穩定。

---

## Page 41
* **分類**：AI 開發經濟學 (AI Economics)
* **標題**：Agentic Engineering 的投資回報
* **副標題**：高 CapEx 與低 OpEx 的經濟優勢
* **核心要點**：
  1. Agentic Engineering 翻轉了經濟模型：它要求在生成第一行生產代碼前，先進行大量的 **CapEx 投入**（設計 API Schema、建立測試套件、結構化 Agent 上下文）。
  2. 一旦此工廠系統建立，發佈新功能與後續維護的 **邊際成本（OpEx）會急劇下降**。
  3. Context Engineering 是降低 token 成本、提高首發成功率的最佳「財務槓桿（Financial Lever）」。
* **詳細說明**：
  將整個 100,000-token 的 repository 塞進每一次 prompt 是財務上不可持續的。有效的上下文工程能確保模型每次只接收到高信噪比的、精確的 context（例如精準的 `AGENTS.md` 與當前修改檔案），從而將 token 消耗降至最低。
* **實務案例與應用**：
  * **省錢對比**：
    * *隨性 Dump*：傳送 100k tokens 專案給 GPT-4o 以修正一個 typo，單次花費約 **1.5 美元**。
    * *Context 工程*：利用 RAG 搭配動態 Skill 載入，每次只傳送相關的 2k tokens 內容，單次花費僅 **0.03 美元**，省下 98% 的費用，且因為雜訊少，AI 修正的成功率更高。

---

## Page 42
* **分類**：AI 開發經濟學 (AI Economics)
* **標題**：智慧模型路由與動態上下文
* **副標題**：混合模型生態系的成本控制
* **核心要點**：
  1. 進階的 agentic engineering 依賴動態上下文（Dynamic Context）與 Skills/MCP 來徹底優化 OpEx。
  2. **Intelligent Model Routing**（智慧模型路由）：避免用最貴的 Frontier 大模型去處理所有簡單任務。
  3. 將高複雜度任務（需求規劃、架構設計）路由給大型 Frontier 模型；將低複雜度任務（單元測試生成、代碼審查、CI/CD 監控）路由給小巧、便宜、快速的模型。
* **詳細說明**：
  透過裝具層（Harness）自動進行任務分類與路由，企業能在維持極佳代碼品質的同時，系統化地壓低 API Token 支出。
* **實務案例與應用**：
  * **路由規則實作**：
    * *架構變更 / 需求設計* -> 路由至 `Gemini 1.5 Pro` (強大推理，處理複雜脈絡)。
    * *生成 `test_user.py` / 跑 `linter` 除錯* -> 路由至 `Gemini 1.5 Flash` (快速、便宜，單價僅 Pro 的十分之一)。

---

## Page 43
* **分類**：行動指南 (Action Guide)
* **標題**：給個人開發者的起步建議 (I)
* **副標題**：將 Vibe Coding 轉化為 Agentic Engineering 的五個習慣
* **核心要點**：
  1. **設置專案 `AGENTS.md`**：寫入 Stack、開發規範與硬性規則，每當 Agent 犯錯就往裡面加一條規則。
  2. **安裝專業 Skills**（如 Agents CLI），擴充 Coding Agent 的雲端整合能力。
  3. **挑選單一重複流程做為第一個 Agent**（如 RAG 週報生成、PR 自動審查），親自走過一遍 build-to-deploy 流程。
  4. **先寫 Tests & Evals，再生代碼**：這是你與 AI 之間的「合約」。
  5. **嚴格審查每一行要 Ship 的代碼**：保持懷疑，代碼庫一旦充斥團隊看不懂的 AI 代碼，維護稅會把你壓垮。
* **詳細說明**：
  這五點是個人程式設計師在 AI 時代保持競爭力的黃金法則。不要讓 AI 牽著你走，你要成為寫下 Spec 與 Test 的合約發起人，讓 AI 成為執行合約的工人。
* **實務案例與應用**：
  * **AGENTS.md 實例**：
    ```markdown
    # 專案規範
    - 語言: Python 3.11
    - 框架: FastAPI
    - 規則 1: 一律在 API 函數中加上 type annotations。
    - 規則 2: 嚴禁硬編碼任何密鑰，密鑰必須從 `config.settings` 讀取。
    ```
    當 Agent 讀取此文件後，產出的代碼品質會立即符合團隊的最低限度要求。

---

## Page 44
* **分類**：行動指南 (Action Guide)
* **標題**：給個人開發者與工程主管的實踐 (II)
* **副標題**：保持本職技能與將 Context 視為代碼
* **核心要點**：
  1. **保持開發者的本職技能**（Foundational Skills）：AI 處理 routine，你需要精進 system design、debugging 與效能直覺。
  2. 主管實踐：**將 Context Engineering 視為一等公民工程實踐**。
  3. 將 `AGENTS.md`、system prompts、eval suites 納入 Git 版本控制，並像正式程式碼一樣進行 PR 審查。
* **詳細說明**：
  如果工程主管不對 Prompt 和 Context 進行版本控制，團隊的裝具（Harness）就會逐漸飄移，導致不同開發者的 AI 助手表現出截然不同的行為，程式碼風格走向混亂，專案變得不可重現。
* **實務案例與應用**：
  * **主管規範實作**：團隊在 GitHub 規定，任何修改專案架構規範 `.agents/AGENTS.md` 的行為，必須提交 PR，並至少獲得兩位資深工程師的 Approve 才能 merge。

---

## Page 45
* **分類**：行動指南 (Action Guide)
* **標題**：給主管與組織的系統化建議
* **副標題**：以 Eval 為標準與投資生產基底
* **核心要點**：
  1. **以 Eval 為標準，而不是以 Demo 為標準**：一個會動的 demo 只能證明 Agent 成功了一次；通過 Eval 套件才能證明它可靠。
  2. **在規模化前先投資生產基底**（Production Substrate）：包含 CI 中的軌跡評估、Agent 軌跡追蹤、細粒度的 API 權限管理。
  3. **採用開放標準**：工具存取採用 MCP (Model Context Protocol)，代理間通信採用 A2A。
* **詳細說明**：
  主管應要求，任何 Agent 要發佈到團隊工作流中，必須附帶明確的 Eval 評分標準（Rubrics），這與微服務上線前需要通過測試是一樣的道理。組織應將 AI 輔助開發視為一項「工程投資」，而非單純買個月租帳號的「效率工具」。
* **實務案例與應用**：
  * **組織策略**：某中型企業搭建了自己的內部 MCP Server。當任何研發團隊的 AI Agent 需要查詢公司的訂單 API 或客戶 CRM 時，一律透過此統一的 MCP Server，既安全又實現了權限的細粒度控管，避免 Agent 因為 prompt 注入（Prompt Injection）而洩露敏感資料。

---

## Page 46
* **分類**：行動指南 (Action Guide)
* **標題**：重塑人機混合團隊與招聘標準
* **副標題**：判斷力（Judgment）是新的核心工藝
* **核心要點**：
  1. **規劃人機混合團隊（Hybrid Teams）**：Agent 不再只是個工具，而是團隊的參與者。重新設計 code review 流程、on-call 輪值與團隊架構。
  2. **圍繞「判斷力」而非「實施力」來重塑招聘與技能培養**。
  3. 未來數年內最珍貴的工程師，是能夠精確引導代理、釐清規格與驗證代碼的人，而非寫最多代碼的人。
* **詳細說明**：
  「代碼生成（Generation）」的問題已經被解決了。未來的瓶頸在於「驗證（Verification）、判斷（Judgment）與方向（Direction）」。招聘時，考 LeetCode 語法背誦的價值正急劇下降，取而代之的是考察候選人如何撰寫精確的 Spec、如何設計測試以框限 AI、以及如何在 AI 產出麵條代碼時進行正確性審查。
* **實務案例與應用**：
  * **新型面試題設計**：面試官給候選人一個帶有 bug 的老舊系統，並配給他一個 AI Coding Agent。面試官要求：「請在 30 分鐘內引導 AI Agent 完成這個系統的重構。你需要寫出規格書、新增 Evals 測試以防止 regression，並在最後審查 Agent 提交的代碼變更。」這能完美考驗候選人的高階引導與驗證能力。

---

## Page 47
* **分類**：結論 (Conclusion)
* **標題**：意圖作為新介面
* **副標題**：AI 時代的三大永續原則
* **核心要點**：
  1. **結構能擴展，Vibes 不行**：Vibe coding 適合個人與原型，但生產級軟體必須依賴嚴格的 Agentic Engineering（規格、測試、護欄）。
  2. **AI 會放大你的工程文化**：如果團隊原本測試與 CR 做得好，AI 會讓你十倍速變強；如果原本就混亂無序，AI 只會讓你十倍速製造出更多技術垃圾。
  3. **人類角色在演進，而非消失**。
* **詳細說明**：
  語法已經降級，意圖升級為我們與機器溝通的新介面。但這並不代表人類程式設計師失業，相反地，具備良好系統架構直覺與嚴格驗證習慣的工程師，其價值被無限放大。
* **實務案例與應用**：
  * **文化放大器效應**：
    * *優秀文化團隊*：引進 AI 後，AI 自動為每個 PR 生成完善的測試，團隊得以專注在重大的架構優化，產品發佈速度提升 5 倍，且零技術債。
    * *差勁文化團隊*：沒有測試習慣，引進 AI 後，AI 瘋狂生成了幾萬行「看起來會動但充滿 memory leak」的程式，三個月後專案徹底崩潰，沒人敢動。

---

## Page 48
* **分類**：結論 (Conclusion)
* **標題**：新時代的工藝
* **副標題**：個人與小團隊的黃金時代
* **核心要點**：
  1. 「代碼生成」已是解決的問題。驗證、判斷與引導才是新的工藝技術（New craft）。
  2. 變革將重塑軟體的可能性：小團隊能解決大問題，個人能建立與維護過去需要一整條部門才能支撐的複雜系統。
  3. 勝出的將是那些「既擁抱 AI 的高效，又維持傳統工程高標準紀律」的人。
* **詳細說明**：
  這是一個給予有品味、有紀律的工程師的最佳時代。AI 抹平了打字的瓶頸，讓一個人的頭腦可以指揮一個由多個 Agent 組成的虛擬開發工廠。
* **實務案例與應用**：
  * **小團隊大事業**：一位資深獨立開發者，搭配一組配置了完善測試與 GCP Deployment Harness 的 AI 代理人，在短短一個月內建立並上線了一套包含高併發交易、客服機器人、報表自動生成的跨國 SAS 服務，這在過去需要 15 人的研發團隊開發半年。

---

## Page 49
* **分類**：尾註 (Endnotes)
* **標題**：關鍵參考文獻 - 第一部分
* **副標題**：產業數據與 Vibe Coding 起源查證
* **核心要點**：
  1. 引用 GetPanto 與 Index.dev 關於 2025-2026 開發者使用 AI 統計數據。
  2. 收錄 Andrej Karpathy 於 2025 年 2 月發表的「Vibe Coding」X 貼文與維基百科條目。
  3. 收錄 Addy Osmani 關於「Agentic Engineering」與「The Factory Model」的個人部落格文獻。
* **詳細說明**：
  提供本白皮書所引用之統計數據與心智模型的出處。讀者可點擊鏈接深入研究 Karpathy 當初對 vibe coding 的原始論述，以及業界對 2026 年 AI Native SDLC 的討論。
* **實務案例與應用**：
  * 當企業內部需要撰寫導入 AI 代理的商業論證報告（Business Case）給決策層時，這些文獻提供了極佳的產業數據與權威理論支持。

---

## Page 50
* **分類**：尾註 (Endnotes)
* **標題**：關鍵參考文獻 - 第二部分
* **副標題**：技術標準與多代理協定
* **核心要點**：
  1. 收錄 Google Jules（AI 編程代理）發表公告與 Google Agent Development Kit (ADK) 官方文檔。
  2. 引用 Anthropic 關於 A2A (Agent-to-Agent) 協定的研究與多代理協同開發編譯器的實驗。
  3. 引用關於 Model Context Protocol (MCP) 與 IDE 競爭（Cursor vs Claude Code vs Windsurf）的產業分析。
* **詳細說明**：
  此頁尾註著重於技術實作層面。特別是 ADK (Agent Development Kit)、A2A 協議以及 MCP。這些是目前（2026年）建立互操作性多代理系統的關鍵底層協定標準。
* **實務案例與應用**：
  * 開發者若想自行開發可以與 Cursor 或 Claude Code 對接的內部工具，應深入研讀本頁提到的 MCP 規格，這能讓你的內部資料庫或 API 瞬間成為 AI 代理可以呼叫的工具。

---

## Page 51
* **分類**：尾註 (Endnotes)
* **標題**：關鍵參考文獻 - 第三部分
* **副標題**：安全風險、Token 經濟學與未來趨勢
* **核心要點**：
  1. 收錄 Lawfare 關於 AI 生成代碼的安全性風險（When the vibes are off）與 Slopsquatting 威脅分析。
  2. 引用 O'Reilly Media 關於「Beyond Vibe Coding」的專著。
  3. 收錄 Addy Osmani 關於「My LLM Coding Workflow Going Into 2026」的實務分享。
* **詳細說明**：
  最後一頁尾註聚焦於 AI 開發的負面效應防範（如安全漏洞、惡意依雜項注入、token 帳單飆升）以及未來程式設計趨勢。
* **實務案例與應用**：
  * 資訊安全部門（DevSecOps）在評估 AI 生成代碼的安全管控時，應研讀此處引用的 Lawfare 安全風險分析，以建立對應的靜態掃描與沙箱隔離規範。
