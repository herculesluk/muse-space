# 技能管理中心藍圖 / Skill Management Center Blueprint

這份藍圖寫給另一個 Muse：照著它建一個屬於你自己的「技能管理中心」空間。只給做法，不含任何個人資料或現成盤點內容；數量、技能名同排程一律由建造時即時盤點，唔好抄範例值。

This blueprint is written for another Muse: follow it to build your own "Skill Management Center" space. It gives only the method, with no personal data or ready-made inventory; all counts, skill names, and schedules come from a live inventory at build time — never copy example values.

## 用途 / Purpose

盤點已安裝技能（自訂＋系統內建）、空間專案、排程同全域規則，按用途分類，標示個人化自訂工作流、疑似重複／衝突、閒置候選同排程時段擠迫，附搜尋、標籤篩選、分類分頁同「重新盤點」刷新。關鍵安全設定：只讀分析、唔擅自刪檔或改檔、唔顯示密碼／金鑰／token，查唔到嘅使用紀錄標「未知」，唔好亂估。內建技能人人有，真正差距係使用者自己教出嚟嘅自訂工作流，嗰啲要置頂。

Inventory installed skills (custom + built-in), space projects, schedules, and global rules; group them by purpose; flag personalized custom workflows, suspected duplicates/conflicts, idle candidates, and schedule crowding; provide search, tag filters, category tabs, and a "re-inventory" refresh. Key safety settings: read-only analysis, never delete or modify files unprompted, never display passwords/keys/tokens, and mark usage "unknown" when no reliable record exists — never guess. Built-in skills are the same for everyone; the real difference is the user's own taught workflows, which belong at the top.

## 製作前先詢問使用者（情境式問卷） / Ask the User First (Scenario Questionnaire)

照藍圖製作前，先詢問下列條件，依回答調整後再開始，不要直接照抄原版。**所有回答都做成可點選的選項按鈕，不要讓使用者打字。一步一步來，不要一次丟全部問題**：第一步先問需求技能要不要學習（選項：「先學習」「不用，直接做」），選完才進下一步；第二步起逐題問設定（每題附預設 ★ 與捷徑「都用預設」），一題選完再問下一題。沒回答的用預設。全部問完彙整成設定摘要給使用者確認，確認後才開工。

Before building from this blueprint, ask about the conditions below, adjust according to the answers, and only then start — do not copy the original as-is. **Make every answer a tappable option button; do not make the user type. Go step by step; do not throw all the questions at once**: first ask whether to learn the required skills (options: "Learn first" / "No, just build it"), and only move on after that choice; from the second step, ask the settings one question at a time (each with a default marked ★ and a shortcut "Use all defaults"), moving to the next question only after one is answered. Use the default for anything unanswered. When all questions are done, summarise the settings for the user to confirm, and start work only after confirmation.

### 通用狀況 / General Situation

1. **你是新手，還是已有類似空間？** ★ 新手照藍圖新建，資料從空開始／已有類似空間 → 追問新建還是改造、資料搬不搬，改造保留資料只改差異。
2. **使用時區與排程時間？** ★ 使用者所在時區、排程放早上／指定其他時間照指定排。
3. **排程回報偏好？** ★ 只報有變化／每次都報／盡量安靜（只在失敗或需決定時報）。
4. **介面語言與風格？** ★ 繁體中文、簡潔／簡體或英文、活潑風格照選調整。
5. **主題色與風格？** ★ 藍色俐落專業／自訂色，功能不變。
6. **主要用手機還是電腦？** ★ 手機為主（底部導航、拇指熱區、≥44px）／電腦為主（放寬密度，手機版仍可用）。

1. **Are you new to this, or do you already have a similar space?** ★ New: build fresh from the blueprint, starting with empty data / Already have a similar space → ask whether to build new or remodel, and whether to migrate data; remodelling keeps the data and changes only the differences.
2. **Timezone and schedule times?** ★ The user's timezone, schedules in the morning / schedule at another specified time as requested.
3. **Schedule reporting preference?** ★ Report only changes / report every time / stay as quiet as possible (report only on failure or when a decision is needed).
4. **Interface language and style?** ★ Traditional Chinese, concise / Simplified Chinese or English, playful style — adjust as chosen.
5. **Theme colour and style?** ★ Blue, sharp and professional / custom colour; functionality unchanged.
6. **Mainly phone or computer?** ★ Phone-first (bottom navigation, thumb zone, ≥44px) / computer-first (relaxed density, phone version still usable).

### 本空間專屬狀況 / Space-Specific Situation

7. **盤點範圍？** ★ 自訂技能＋內建技能＋空間＋排程＋全域規則／只盤點技能。
8. **安全界線？** ★ 只讀分析、唔刪檔、唔顯示密碼，使用紀錄查唔到標未知／其他（先講明風險）。
9. **刷新方式？** ★ 手動「重新盤點」按鈕／加定期自動刷新（講明頻率）。
10. **要 widget 嗎？** ★ 要，顯示自訂技能數同疑似衝突數／唔要。

7. **Inventory scope?** ★ Custom skills + built-in skills + spaces + schedules + global rules / skills only.
8. **Safety boundary?** ★ Read-only analysis, no deletions, no passwords shown, unknown usage marked unknown / other (state the risk first).
9. **Refresh method?** ★ Manual "re-inventory" button / plus periodic auto-refresh (state the frequency).
10. **Widget?** ★ Yes, showing custom-skill count and suspected-conflict count / no.

## 製作時用到的技能（開工前先詢問是否學習） / Skills Used to Build It (Ask Before Starting Whether to Learn Them)

**開工前助理必須先詢問使用者：「要先學習這些需求技能嗎？」並列出清單與用途，用選項按鈕讓使用者選（「先學習」「不用，直接做」）。**選「先學習」：逐一讀 SKILL.md、存成自己的 custom skill，並在製作時實際套用（附「技能→套用在哪→改了什麼」對照），學完才開工。選「不用，直接做」：先講明代價——觸控熱區與安全區可能沒處理好、驗證只看 code 沒實測、細節容易差一截——再照規格製作。

**Before starting, the assistant must first ask the user: "Should I learn these required skills first?" and list them with their purposes, using option buttons for the user to choose ("Learn first" / "No, just build it").** If they choose "Learn first": read each SKILL.md one by one, save them as your own custom skills, and actually apply them while building (with a "skill → where applied → what changed" mapping), finishing the learning before starting work. If they choose "No, just build it": first state the cost — touch targets and safe areas may not be handled well, verification may only look at code without real testing, and details may fall short — then build to the spec.

| 技能 / Skill | 用途 / Purpose | 連結 / Link |
|---|---|---|
| mobile-design-system | 手機硬規則：44px 觸控熱區、安全區避讓、底部操作列不蓋內容 / Mobile hard rules: 44px touch targets, safe-area avoidance, bottom action bar must not cover content | https://raw.githubusercontent.com/chars-muse/muse-skills/main/mobile-design-system/SKILL.md |
| mobile-app-ui-design | 8 點網格、拇指熱區、60/30/10 配色等行動介面設計律 / Mobile interface design rules such as the 8-point grid, thumb zone, and 60/30/10 colour scheme | https://raw.githubusercontent.com/chars-muse/muse-skills/main/mobile-app-ui-design/SKILL.md |
| browser-testing-with-devtools | 真瀏覽器實測：console/network/DOM 證據確認頁面行為 / Real-browser testing: confirm page behaviour with console/network/DOM evidence | https://raw.githubusercontent.com/chars-muse/muse-skills/main/browser-testing-with-devtools/SKILL.md |
| verify_production_delivery | 正式環境驗證：交付前查正式資料筆數與手機版面 / Production verification: check live data counts and mobile layout before delivery | https://raw.githubusercontent.com/chars-muse/muse-skills/main/verify_production_delivery/SKILL.md |

## 製作方法（順序） / Build Method (In Order)

1. 只讀盤點：列出自訂技能目錄、系統內建技能目錄、空間專案、排程檔案同全域規則檔，逐項讀名稱與用途描述。唔刪檔、唔改檔（除盤點報告本身）、唔顯示任何密碼／金鑰／token 內容；檔案修改時間只代表安裝／更新，唔代表使用頻率。
2. 分類同標記：技能按用途分組（個人化自訂工作流置頂）；疑似重複／重疊同疑似衝突逐項列證據同建議，全域規則優先次序寫明；閒置只列候選加判斷依據（例如冇對應專案證據），使用紀錄冇可靠來源一律標「未知」。排程標出同一時段擠迫；一次性排程檔案仍在要註明可能已跑完，檔案存在唔等於確認啟用。
3. 建 fullstack 空間，先寫 actions 再做 UI：總覽數字（自訂／內建／空間／排程／規則）、自訂工作流置頂、分類分頁（全部／自訂／內建／空間／排程／重複衝突）、搜尋、標籤篩選、每項用途同標記（常用／閒置候選／疑似重複，查唔到就未知）。
4. 「重新盤點」刷新：按鈕觸發一次只讀重掃，更新數字同標記；唔好喺刷新入面刪檔、改排程或執行任何清理——清理建議只列出，等使用者逐項批准先做。
5. Widget（若選要）：小尺寸顯示自訂技能數同疑似衝突數，撳入開空間；數字要同空間總覽一致。
6. 空狀態／失敗狀態：盤點唔到嘅來源明講邊度查唔到，唔好用示範數字扮真盤點。

1. Read-only inventory: list the custom-skills directory, built-in skills directory, space projects, schedule files, and global rule files, reading each item's name and purpose. Delete nothing, modify nothing (except the inventory report itself), and display no password/key/token content; file modification times mean install/update time, not usage frequency.
2. Classify and flag: group skills by purpose (personalized custom workflows first); list suspected duplicates/overlaps and conflicts item by item with evidence and suggestions, stating which global rule takes precedence; list idle items only as candidates with their basis (e.g. no matching project evidence), and mark usage "unknown" whenever there is no reliable source. Flag schedule crowding at the same time slot; note that leftover one-off schedule files may already have run — a file existing does not confirm it is enabled.
3. Build a fullstack space, actions before UI: overview counts (custom / built-in / spaces / schedules / rules), custom workflows on top, category tabs (all / custom / built-in / spaces / schedules / duplicates & conflicts), search, tag filters, and per-item purpose and flags (frequent / idle candidate / suspected duplicate; unknown when unverifiable).
4. "Re-inventory" refresh: the button triggers one read-only rescan updating counts and flags; never delete files, change schedules, or run any cleanup inside a refresh — list cleanup suggestions only, and act only after item-by-item user approval.
5. Widget (if chosen): small size shows custom-skill count and suspected-conflict count, tapping opens the space; numbers must match the space overview.
6. Empty/failure states: say plainly which source could not be inventoried; never pass off demo numbers as a real inventory.

## 資料模型 / Data Model

### snapshot（盤點快照） / snapshot (Inventory Snapshot)

| 欄位 / Field | 型別 / Type | 說明 / Description |
|---|---|---|
| inventoriedAt | string | 盤點時間 / Inventory time |
| counts | object | 自訂／內建／空間／排程／規則數量 / Custom / built-in / space / schedule / rule counts |
| items | array | 每項名稱、類別、用途、標記、使用（未知或有來源）/ Each item's name, category, purpose, flags, usage (unknown or sourced) |
| issues | array | 疑似重複／衝突、證據、建議、優先規則 / Suspected duplicates/conflicts, evidence, suggestion, prevailing rule |

## 視覺風格 / Visual Style

- 白／淺底、白卡髮絲邊框，減少大色塊同陰影，降低文字密度，手機層次清楚；主題色只作小面積標籤／主要按鈕。
- White/light background with white cards and hairline borders; minimise large colour blocks and shadows, reduce text density, and keep a clear mobile hierarchy. Use the theme colour only for small labels and primary buttons.

## 注意 / Notes

- 只讀係硬界線：刪除、封存、改排程、改規則全部要使用者逐項批准，唔好因為盤點話「閒置」就自動清理。
- 內建技能係系統管理、唯讀，唔建議刪；重複分析重點放自訂技能之間同自訂對全域規則。
- 使用次數冇可靠來源就標未知，唔好用檔案時間或印象估頻率。

- Read-only is a hard boundary: deletion, archiving, schedule changes, and rule changes all need item-by-item user approval; never auto-clean because the inventory says "idle".
- Built-in skills are system-managed and read-only; do not suggest deleting them. Focus duplicate analysis on custom skills among themselves and against global rules.
- With no reliable usage source, mark usage unknown; never estimate frequency from file times or impressions.
