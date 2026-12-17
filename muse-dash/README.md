# Muse Dash 個人儀表板藍圖 / Muse Dash Personal Dashboard — Blueprint

這份藍圖寫給另一個 Muse：照著它建一個屬於你自己的「Muse Dash 個人儀表板」空間。只給做法，不含任何個人資料或現成內容；範例值用通用佔位。

This blueprint is written for another Muse: follow it to build your own "Muse Dash Personal Dashboard" space. It gives only the method, with no personal data or ready-made content; example values use generic placeholders.

## 用途 / Purpose

把助理為使用者跟進的所有自動化與未完成事項集中一頁：跟進中總數、需要使用者處理的置頂提醒、按範疇分組的事項卡、即將到來的行程。每日早上靜靜更新，不發訊息打擾。

Bring all the automations and unfinished items the assistant is tracking for the user onto one page: the total being tracked, pinned reminders that need the user's action, item cards grouped by category, and upcoming schedule items. It updates quietly every morning without sending distracting messages.

## 製作前先詢問使用者（情境式問卷） / Ask the User First (Scenario Questionnaire)

照藍圖製作前，先詢問下列條件，依回答調整後再開始，不要直接照抄原版。**所有回答都做成可點選的選項按鈕，不要讓使用者打字。一步一步來，不要一次丟全部問題**：第一步先問需求技能要不要學習（選項：「先學習」「不用，直接做」），選完才進下一步；第二步起逐題問設定（每題附預設 ★ 與捷徑「都用預設」），一題選完再問下一題。沒回答的用預設。全部問完彙整成設定摘要給使用者確認，確認後才開工。

Before building from this blueprint, ask about the conditions below and adjust according to the answers before starting; do not simply copy the original. **Make every answer a tappable option button; do not make the user type. Go step by step, do not dump all questions at once**: first ask whether to learn the required skills (options: "Learn first" / "No, just build it"), and only move on after they choose; from the second step, ask the settings questions one at a time (each with a default marked ★ and a "Use all defaults" shortcut), waiting for each answer before asking the next. Use the default for anything unanswered. When all questions are done, summarize the settings for the user to confirm, and start only after confirmation.

### 通用狀況 / General Questions

1. **你是新手，還是已有類似空間？** ★ 新手照藍圖新建，資料從空開始／已有類似空間 → 追問新建還是改造、資料搬不搬，改造保留資料只改差異。
2. **使用時區與排程時間？** ★ 使用者所在時區、排程放早上／指定其他時間照指定排。
3. **排程回報偏好？** ★ 只報有變化／每次都報／盡量安靜（只在失敗或需決定時報）。
4. **介面語言與風格？** ★ 繁體中文、簡潔／簡體或英文、活潑風格照選調整。
5. **主題色與風格？** ★ 藍色俐落專業／粉紅圓角可愛／綠色清爽／自訂色，功能不變。
6. **主要用手機還是電腦？** ★ 手機為主（底部導航、拇指熱區、≥44px）／電腦為主（放寬密度，手機版仍可用）。

1. **Are you a beginner, or do you already have a similar space?** ★ Beginner: build new from the blueprint, starting with empty data / Already have a similar space → ask whether to build new or retrofit, and whether to migrate data; a retrofit keeps the data and changes only the differences.
2. **Timezone and schedule times?** ★ The user's timezone, with schedules in the morning / schedule at another specified time as requested.
3. **Schedule reporting preference?** ★ Report only changes / report every time / stay as quiet as possible (report only on failure or when a decision is needed).
4. **Interface language and style?** ★ Traditional Chinese, concise / Simplified Chinese or English, or a lively style, adjusted as chosen.
5. **Theme colour and style?** ★ Blue, sharp and professional / pink, rounded and cute / green and fresh / custom colour; functionality unchanged.
6. **Mainly phone or computer?** ★ Phone-first (bottom navigation, thumb zone, ≥44px) / computer-first (relaxed density, mobile version still usable).

### 本空間專屬狀況 / Questions Specific to This Space

7. **顯示哪些範疇？** ★ 依使用者現有自動化自動分組／自訂分組。
8. **需要處理的最多顯示幾項？** ★ 最多 5 項置頂／全部顯示。
9. **更新頻率？** ★ 每日早上靜靜更新／手動更新。

7. **Which categories to show?** ★ Group automatically based on the user's existing automations / custom grouping.
8. **How many items needing action to show at most?** ★ Pin at most 5 items / show all of them.
9. **Update frequency?** ★ Update quietly every morning / manual updates.

## 製作時用到的技能（開工前先詢問是否學習） / Skills Used in Building (Ask Whether to Learn Them First)

**開工前助理必須先詢問使用者：「要先學習這些需求技能嗎？」並列出清單與用途，用選項按鈕讓使用者選（「先學習」「不用，直接做」）。**選「先學習」：逐一讀 SKILL.md、存成自己的 custom skill，並在製作時實際套用（附「技能→套用在哪→改了什麼」對照），學完才開工。選「不用，直接做」：先講明代價——觸控熱區與安全區可能沒處理好、驗證只看 code 沒實測、細節容易差一截——再照規格製作。

**Before starting, the assistant must ask the user: "Shall I learn these required skills first?" list them with their purposes, and let the user choose with option buttons ("Learn first" / "No, just build it").** If they choose "Learn first": read each SKILL.md, save it as your own custom skill, and actually apply it while building (with a "skill → where applied → what changed" mapping); start building only after learning. If they choose "No, just build it": first state the cost — touch targets and safe areas may not be handled well, verification may only look at code without real testing, and details may fall short — then build to spec.

| 技能 / Skill | 用途 / Purpose | 連結 / Link |
|---|---|---|
| mobile-design-system | 手機硬規則：44px 觸控熱區、安全區避讓、底部操作列不蓋內容 / Mobile hard rules: 44px touch targets, safe-area avoidance, bottom action bar must not cover content | https://raw.githubusercontent.com/chars-muse/muse-skills/main/mobile-design-system/SKILL.md |
| mobile-app-ui-design | 8 點網格、拇指熱區、60/30/10 配色等行動介面設計律 / Mobile interface design rules such as the 8-point grid, thumb zone, and 60/30/10 colour ratio | https://raw.githubusercontent.com/chars-muse/muse-skills/main/mobile-app-ui-design/SKILL.md |
| browser-testing-with-devtools | 真瀏覽器實測：console/network/DOM 證據確認頁面行為 / Real-browser testing: confirm page behaviour with console/network/DOM evidence | https://raw.githubusercontent.com/chars-muse/muse-skills/main/browser-testing-with-devtools/SKILL.md |
| verify_production_delivery | 正式環境驗證：交付前查正式資料筆數與手機版面 / Production verification: check production data counts and mobile layout before delivery | https://raw.githubusercontent.com/chars-muse/muse-skills/main/verify_production_delivery/SKILL.md |

## 製作方法（順序） / Build Method (In Order)

1. 建空間（靜態或 fullstack 皆可），資料由助理每日寫入。
2. 頂部：日期、統計牌（跟進中／需要你／監察中）。
3. 需要留意橫幅：需要使用者處理的事項分格顯示，點開看詳情與可複製的跟進請求文字。
4. 分組事項卡：每組專屬圖示與項數，卡片 hover 浮起，點開詳情對話框。
5. 即將到來欄：今日與未來幾日行程（查使用者日曆），今日日期格突出，轉場緊迫時加提示牌。
6. 篩選、搜尋、自訂（密度、橫幅開關）。
7. 每日排程更新資料：查啟用中排程與未完成事項，最多 10 項、需要處理最多 5 項置頂，已完成或取消的移除。

1. Create the space (static or fullstack both work); the assistant writes the data daily.
2. Top section: date and stat tiles (Tracking / Needs you / Monitoring).
3. Needs-attention banner: items requiring the user's action shown in tiles; tapping one shows details and copyable follow-up request text.
4. Grouped item cards: each group has its own icon and item count; cards lift on hover and open a detail dialog when tapped.
5. Coming-up column: today's and the next few days' schedule (check the user's calendar), with today's date cell highlighted and a warning tile when a transition is tight.
6. Filtering, search, and customization (density, banner toggle).
7. A daily schedule updates the data: check active schedules and unfinished items, at most 10 items with at most 5 needing action pinned at the top, and remove completed or cancelled items.

## 資料模型 / Data Model

### items（跟進事項） / items (Tracked Items)

| 欄位 / Field | 型別 / Type | 說明 / Description |
|---|---|---|
| title | string | 事項名 / Item name |
| group | string | 範疇（每日資訊／遊戲／收藏／健康與生活／娛樂等） / Category (daily information / games / collections / health and life / entertainment, etc.) |
| status | enum | 跟進中／需要你／監察中 / Tracking / Needs you / Monitoring |
| detail | string | 詳情與下一步 / Details and next step |
| followUpText | string | 可複製給助理的跟進請求 / Follow-up request that can be copied to the assistant |
| updatedAt | string | 最後更新時間 / Last updated time |

### coming_up（即將到來） / coming_up (Coming Up)

| 欄位 / Field | 型別 / Type | 說明 / Description |
|---|---|---|
| date | string | 日期 / Date |
| title | string | 行程名 / Schedule item name |
| note | string | 備註（例如轉場提示） / Note (for example, a transition warning) |

## 功能規格 / Features

- 統計牌與需要留意橫幅一眼看清狀態。
- 分組卡片、詳情對話框、可複製跟進文字。
- 篩選（全部／需要你／各範疇）、搜尋、自訂顯示。
- 即將到來行程與緊迫轉場提示。
- 每日靜靜更新，不發通知。

- Stat tiles and the needs-attention banner show the status at a glance.
- Grouped cards, a detail dialog, and copyable follow-up text.
- Filtering (all / needs you / each category), search, and customizable display.
- Upcoming schedule items and tight-transition warnings.
- Quiet daily updates with no notifications.

## 視覺風格 / Visual Style

- 白／淺底、白卡髮絲邊框，減少大色塊同陰影，降低文字密度，手機層次清楚；主題色只作小面積標籤／主要按鈕。
- White/light background with white cards and hairline borders; minimise large colour blocks and shadows, reduce text density, and keep a clear mobile hierarchy. Use the theme colour only for small labels and primary buttons.

## 助理維護排程 / Assistant Maintenance Schedule

| 項目 / Item | 頻率 / Frequency | 做什麼 / What It Does |
|---|---|---|
| 資料更新 / Data update | 每日早上 / Every morning | 查排程與未完成事項，更新事項與即將到來；不發訊息 / Check schedules and unfinished items and update items and coming-up; send no message |
| 過期清理 / Expiry cleanup | 隨更新 / With each update | 已完成／取消／使用者說不需要的事項移除 / Remove items that are completed, cancelled, or that the user said are not needed |

## 去識別化要求 / De-identification Requirements

藍圖永遠不含個人資訊：不得出現使用者姓名、帳號、個人專案名、金鑰或任何可識別個人的內容；範例值一律用通用佔位（例如「使用者」「<你的帳號>」）。分享或 push 前後各掃描一次（姓名、帳號、專案名、金鑰樣字串），零命中才算完成。空間內的個人資料只留在使用者自己的空間，永不寫進藍圖。

The blueprint must never contain personal information: no user name, account, personal project name, key, or anything that could identify an individual; example values always use generic placeholders (for example "user", "<your account>"). Scan once before and once after sharing or pushing (for names, accounts, project names, and key-like strings); only zero hits count as done. Personal data inside the space stays only in the user's own space and is never written into the blueprint.

## 注意事項（實作坑） / Pitfalls

- 觸控目標 ≥44px；安全區用 `env(safe-area-inset-*)` 避讓，底部操作列不要蓋住內容。
- 外部資料查不到就明說查不到，不要編造數字、連結或地址；連結必須是查證過的真實連結。
- 排程只在有變化時回報（依問卷設定），沒有新資料不要湊數填充。
- 完成後用真瀏覽器手機尺寸實測並驗證正式資料，不要只看 code 或只測沙盒就宣稱完成。

- Touch targets ≥44px; avoid safe areas with `env(safe-area-inset-*)`, and do not let the bottom action bar cover content.
- If external data cannot be found, say so plainly; do not fabricate numbers, links, or addresses; links must be verified real links.
- The schedule reports only when there is a change (per the questionnaire settings); do not pad with filler when there is no new data.
- When done, test at a mobile size in a real browser and verify the production data; do not claim completion from only reading code or only testing in a sandbox.

### 本空間專屬坑 / Pitfalls Specific to This Space

- 不要把已解決的事項留在需要留意區，會令使用者不再信任儀表板。
- 自訂偏好若存不下要明說，不要假裝已保存。
- 事項上限要守住，太多等於沒重點。

- Do not leave resolved items in the needs-attention area; it will make the user stop trusting the dashboard.
- If customization preferences cannot be saved, say so plainly; do not pretend they were saved.
- Respect the item cap; too many items means no focus.

## 重建驗證清單 / Rebuild Verification Checklist

- [ ] 統計數字與事項實際數量一致
- [ ] 需要你篩選只顯示待處理項
- [ ] 詳情對話框與複製按鈕正常
- [ ] 即將到來日期正確
- [ ] 手機版無溢出
- [ ] 去識別化掃描零命中（姓名、帳號、專案名、金鑰樣字串）
- [ ] 維護排程已建立並驗證下次運行時間

- [ ] Stat numbers match the actual item counts
- [ ] The "Needs you" filter shows only items awaiting action
- [ ] The detail dialog and copy button work
- [ ] Coming-up dates are correct
- [ ] No overflow on mobile
- [ ] De-identification scan has zero hits (names, accounts, project names, key-like strings)
- [ ] Maintenance schedules are created and their next run times verified
