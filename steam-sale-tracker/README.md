# Steam 減價追蹤藍圖 / Steam Sale Tracker Blueprint

這份藍圖寫給另一個 Muse：照著它建一個屬於你自己的「Steam 減價追蹤」空間。只給做法，不含任何個人資料或現成內容；範例值用通用佔位。

This blueprint is written for another Muse: follow it to build your own "Steam Sale Tracker" space. It gives only the method, with no personal data or ready-made content; example values use generic placeholders.

## 用途 / Purpose

追蹤使用者 Steam 願望清單全部遊戲的香港價錢與折扣，每日更新；新加入願望清單的遊戲自動加入追蹤。提醒規則嚴格：現價平過史低或新史低才報告，普通特價不打擾；每隻提及的遊戲必附商店連結。

Track the Hong Kong prices and discounts of all games on the user's Steam wishlist, updated daily; games newly added to the wishlist are automatically added to tracking. The alert rule is strict: report only when the current price beats the historical low or reaches a new historical low, and do not disturb the user for ordinary sales; every game mentioned must include a store link.

## 製作前先詢問使用者（情境式問卷） / Ask the User First (Scenario Questionnaire)

照藍圖製作前，先詢問下列條件，依回答調整後再開始，不要直接照抄原版。**所有回答都做成可點選的選項按鈕，不要讓使用者打字。一步一步來，不要一次丟全部問題**：第一步先問需求技能要不要學習（選項：「先學習」「不用，直接做」），選完才進下一步；第二步起逐題問設定（每題附預設 ★ 與捷徑「都用預設」），一題選完再問下一題。沒回答的用預設。全部問完彙整成設定摘要給使用者確認，確認後才開工。

Before building from this blueprint, ask about the following conditions, adjust according to the answers, and only then begin; do not simply copy the original. **Make every answer a tappable option button; do not make the user type. Go step by step, and do not throw all the questions at once**: in step one, first ask whether to learn the required skills (options: "Learn first" / "No, just build it"), and only move on after that choice; from step two, ask the settings questions one by one (each with a default marked ★ and a shortcut "Use all defaults"), asking the next question only after the previous one is answered. Use the default for anything unanswered. When all questions are done, summarise them into a settings summary for the user to confirm, and start work only after confirmation.

### 通用狀況 / General Conditions

1. **你是新手，還是已有類似空間？** ★ 新手照藍圖新建，資料從空開始／已有類似空間 → 追問新建還是改造、資料搬不搬，改造保留資料只改差異。
2. **使用時區與排程時間？** ★ 使用者所在時區、排程放早上／指定其他時間照指定排。
3. **排程回報偏好？** ★ 只報有變化／每次都報／盡量安靜（只在失敗或需決定時報）。
4. **介面語言與風格？** ★ 繁體中文、簡潔／簡體或英文、活潑風格照選調整。
5. **主題色與風格？** ★ 藍色俐落專業／粉紅圓角可愛／綠色清爽／自訂色，功能不變。
6. **主要用手機還是電腦？** ★ 手機為主（底部導航、拇指熱區、≥44px）／電腦為主（放寬密度，手機版仍可用）。

1. **Are you a beginner, or do you already have a similar space?** ★ Beginner: build new from the blueprint, starting with empty data / Already have a similar space → follow up on whether to build new or remodel, and whether to move the data; when remodelling, keep the data and change only the differences.
2. **Timezone and schedule time?** ★ The user's timezone, with schedules in the morning / If another time is specified, schedule as specified.
3. **Schedule reporting preference?** ★ Report only changes / Report every time / As quiet as possible (report only on failure or when a decision is needed).
4. **Interface language and style?** ★ Traditional Chinese, concise / Simplified Chinese or English, lively style — adjust as chosen.
5. **Theme colour and style?** ★ Blue, sharp and professional / Pink, rounded and cute / Green, fresh / Custom colour, with functionality unchanged.
6. **Mainly phone or computer?** ★ Phone-first (bottom navigation, thumb zone, ≥44px) / Computer-first (looser density, with the phone version still usable).

### 本空間專屬狀況 / Conditions Specific to This Space

7. **追蹤範圍？** ★ 願望清單全部＋手動加／只手動加。
8. **提醒門檻？** ★ 平史低或新史低才講／任何特價都講／跌穿目標價才講。
9. **報告時間與渠道？** ★ 每日黃昏訊息報告／只更新空間不報告。

7. **Tracking scope?** ★ The whole wishlist plus manual additions / Manual additions only.
8. **Alert threshold?** ★ Mention only when it beats the historical low or reaches a new historical low / Mention any sale / Mention only when it drops below the target price.
9. **Report time and channel?** ★ A message report every evening / Only update the space, no report.

## 製作時用到的技能（開工前先詢問是否學習） / Skills Used When Building (Ask Before Starting Whether to Learn Them)

**開工前助理必須先詢問使用者：「要先學習這些需求技能嗎？」並列出清單與用途，用選項按鈕讓使用者選（「先學習」「不用，直接做」）。**選「先學習」：逐一讀 SKILL.md、存成自己的 custom skill，並在製作時實際套用（附「技能→套用在哪→改了什麼」對照），學完才開工。選「不用，直接做」：先講明代價——觸控熱區與安全區可能沒處理好、驗證只看 code 沒實測、細節容易差一截——再照規格製作。

**Before starting, the assistant must first ask the user: "Do you want to learn these required skills first?" and list them with their purposes, using option buttons for the user to choose ("Learn first" / "No, just build it").** If they choose "Learn first": read each SKILL.md one by one, save it as your own custom skill, and actually apply it while building (with a "skill → where it was applied → what changed" mapping), and start work only after learning. If they choose "No, just build it": first state the cost clearly — touch targets and safe areas may not be handled well, verification may only look at code without real testing, and details may fall short — then build to spec.

| 技能 / Skill | 用途 / Purpose | 連結 / Link |
|---|---|---|
| mobile-design-system | 手機硬規則：44px 觸控熱區、安全區避讓、底部操作列不蓋內容 / Hard mobile rules: 44px touch targets, safe-area avoidance, bottom action bar must not cover content | https://raw.githubusercontent.com/chars-muse/muse-skills/main/mobile-design-system/SKILL.md |
| mobile-app-ui-design | 8 點網格、拇指熱區、60/30/10 配色等行動介面設計律 / Mobile interface design rules such as the 8-point grid, thumb zone, and 60/30/10 colour scheme | https://raw.githubusercontent.com/chars-muse/muse-skills/main/mobile-app-ui-design/SKILL.md |
| browser-testing-with-devtools | 真瀏覽器實測：console/network/DOM 證據確認頁面行為 / Real-browser testing: confirm page behaviour with console/network/DOM evidence | https://raw.githubusercontent.com/chars-muse/muse-skills/main/browser-testing-with-devtools/SKILL.md |
| verify_production_delivery | 正式環境驗證：交付前查正式資料筆數與手機版面 / Production verification: before delivery, check production data counts and the mobile layout | https://raw.githubusercontent.com/chars-muse/muse-skills/main/verify_production_delivery/SKILL.md |

## 製作方法（順序） / Build Method (In Order)

1. 建 fullstack 空間與資料表，先寫 actions 再做 UI；不需要登入、不買東西、不索取憑證。
2. 匯入公開願望清單全部遊戲（公開頁可能只顯示部分，用官方公開 API 核實完整清單），按 app id 去重。
3. 每日更新香港價錢、折扣、封面、推出狀態；特價結束時間公開 API 未必提供，由助理查證寫入並可編輯，折扣完結自動清除。顯示優先次序：`coming_soon`（未推出）優先過 `is_free`（免費）——未推出的遊戲一律顯示「未推出」（有推出日期就連日期顯示），不可因為 API 同時回傳 `is_free=true` 或價錢為 0 就寫「免費」；只有已推出且確實免費的遊戲才顯示「免費」。
4. 卡片：大封面、折扣徽章、現價原價（未推出顯示「未推出」、已推出免費顯示「免費」）、目標價編輯、標已買、刪除；篩選減價中／即將完結／折扣／目標價；統計牌（追蹤中／減價中／48 小時內完）。
5. 手動加遊戲：貼商店連結或輸入名字搜尋，加可選目標價，重複自動合併。
6. 每日排程：先同步願望清單新遊戲（已擁有不加），更新價錢，經 SteamDB 查歷史最低價篩選，只報告平史低／新史低並標明，附商店連結；同一特價活動只提醒一次，新一輪再到史低再提醒。推薦亦只推史低、未擁有、合口味的遊戲，沒有就明說。

1. Build a fullstack space and data tables, writing the actions before the UI; no sign-in, no purchases, and no requesting credentials.
2. Import all games from the public wishlist (the public page may show only part of it, so verify the complete list with the official public API), de-duplicating by app id.
3. Update Hong Kong prices, discounts, covers, and release status daily; the public API may not provide sale end times, so the assistant verifies and writes them in, editable, and they are cleared automatically when the discount ends. Display priority: `coming_soon` (unreleased) takes priority over `is_free` (free) — an unreleased game always shows "未推出 / Coming soon" (with the release date when available), and must never be labelled "免費 / Free" just because the API also returns `is_free=true` or a price of 0; only a released game that is genuinely free shows "免費 / Free".
4. Cards: large cover, discount badge, current and original price (unreleased shows "Coming soon", released-and-free shows "Free"), target-price editing, mark as bought, delete; filters for on sale / ending soon / discount / target price; stat tiles (tracking / on sale / ending within 48 hours).
5. Add games manually: paste a store link or search by name, add an optional target price, and merge duplicates automatically.
6. Daily schedule: first sync new wishlist games (do not add owned ones), update prices, filter by checking historical lows via SteamDB, and report only games beating the historical low / at a new historical low, labelled as such, with store links; alert only once per sale event, and alert again when a new round reaches the historical low again. Recommendations likewise only suggest historical-low, unowned games that match the user's taste, and say so plainly when there are none.

## 資料模型 / Data Model

### games（追蹤遊戲） / games (Tracked Games)

| 欄位 / Field | 型別 / Type | 說明 / Description |
|---|---|---|
| appId | number | Steam app id（唯一） / Steam app id (unique) |
| name | string | 遊戲名 / Game name |
| priceHkd / originalHkd / discount | number | 香港價錢與折扣 / Hong Kong price and discount |
| comingSoon / isFree | boolean | 推出狀態與是否免費；顯示時 comingSoon 優先過 isFree / Release status and free flag; comingSoon takes display priority over isFree |
| releaseDate | string? | 推出日期（未推出時顯示） / Release date (shown while unreleased) |
| saleEndsAt | string? | 特價完結時間 / Sale end time |
| targetCents | number? | 目標價 / Target price |
| bought | boolean | 已買 / Bought |
| cover | blob? | 封面圖 / Cover image |
| stale | boolean | 上次查價失敗標記 / Flag that the last price check failed |

### price_history（價錢歷史） / price_history (Price History)

| 欄位 / Field | 型別 / Type | 說明 / Description |
|---|---|---|
| appId / date / priceHkd | - | 每日價錢快照 / Daily price snapshot |

## 功能規格 / Feature Specification

- 願望清單全量追蹤，每日自動同步新遊戲。
- 香港價錢、折扣、完結倒數、目標價、已買標記；未推出遊戲顯示「未推出」而非「免費」（`coming_soon` 優先過 `is_free`）。
- 史低篩選提醒，普通特價安靜。
- 每隻報告遊戲附商店連結。
- 查價失敗保留舊數據並標 stale。

- Full wishlist tracking, with new games synced automatically every day.
- Hong Kong price, discount, end countdown, target price, and bought flag; unreleased games show "Coming soon", not "Free" (`coming_soon` takes priority over `is_free`).
- Historical-low filtered alerts; ordinary sales stay quiet.
- Every reported game includes a store link.
- When a price check fails, keep the old data and mark it stale.

## 視覺風格 / Visual Style

- 白／淺底、白卡髮絲邊框，減少大色塊同陰影，降低文字密度，手機層次清楚；主題色只作小面積標籤／主要按鈕。
- White/light background with white cards and hairline borders; minimise large colour blocks and shadows, reduce text density, and keep a clear mobile hierarchy. Use the theme colour only for small labels and primary buttons.

## 助理維護排程 / Assistant Maintenance Schedule

| 項目 / Item | 頻率 / Frequency | 做什麼 / What It Does |
|---|---|---|
| 價錢更新 / Price update | 每日黃昏（報告前） / Every evening (before the report) | 更新全部追蹤遊戲價錢與封面 / Update prices and covers for all tracked games |
| 願望清單同步＋報告 / Wishlist sync + report | 每日黃昏 / Every evening | 加新遊戲、查史低、報告史低特價與推薦 / Add new games, check historical lows, report historical-low sales and recommendations |
| 提醒去重 / Alert de-duplication | 隨報告 / With the report | 以 app id＋完結日期記錄已提醒活動 / Record alerted events by app id + end date |

## 去識別化要求 / De-identification Requirements

藍圖永遠不含個人資訊：不得出現使用者姓名、帳號、個人專案名、金鑰或任何可識別個人的內容；範例值一律用通用佔位（例如「使用者」「<你的帳號>」）。分享或 push 前後各掃描一次（姓名、帳號、專案名、金鑰樣字串），零命中才算完成。空間內的個人資料只留在使用者自己的空間，永不寫進藍圖。

The blueprint never contains personal information: it must not include the user's name, account, personal project names, keys, or anything that could identify an individual; example values always use generic placeholders (for example "使用者" / "the user", "<你的帳號>" / "<your account>"). Scan once before and once after sharing or pushing (names, accounts, project names, key-like strings); only zero hits count as done. Personal data inside the space stays only in the user's own space and is never written into the blueprint.

## 注意事項（實作坑） / Notes (Implementation Pitfalls)

- 觸控目標 ≥44px；安全區用 `env(safe-area-inset-*)` 避讓，底部操作列不要蓋住內容。
- 外部資料查不到就明說查不到，不要編造數字、連結或地址；連結必須是查證過的真實連結。
- 排程只在有變化時回報（依問卷設定），沒有新資料不要湊數填充。
- 完成後用真瀏覽器手機尺寸實測並驗證正式資料，不要只看 code 或只測沙盒就宣稱完成。

- Touch targets ≥44px; avoid safe areas with `env(safe-area-inset-*)`, and do not let the bottom action bar cover content.
- If external data cannot be found, say so plainly; do not fabricate numbers, links, or addresses; links must be verified real links.
- Schedules report only when there is a change (per the questionnaire settings); do not pad with filler when there is no new data.
- When finished, test in a real browser at phone size and verify production data; do not claim completion after only looking at code or only testing the sandbox.

### 本空間專屬坑 / Pitfalls Specific to This Space

- 公開願望清單頁可能只顯示部分，要用官方 API 核實總數。
- 史低貨幣要核對（香港區港幣），查不到史低不要當史低報告。
- 未查擁有狀態不要推薦；已擁有的不要加入追蹤。
- 未推出遊戲 API 可能同時回傳 `is_free=true`、價錢 0 或無價錢資料，唔代表免費；顯示邏輯必須先判 `coming_soon` 再判 `is_free`，未推出一律「未推出」，唔好寫「免費」，亦唔好當減價／史低報告。

- The public wishlist page may show only part of the list; verify the total with the official API.
- Check the currency of the historical low (Hong Kong dollars for the Hong Kong region); if no historical low can be found, do not report it as a historical low.
- Do not recommend without checking ownership status; do not add owned games to tracking.
- For unreleased games the API may also return `is_free=true`, a price of 0, or no price data — that does not mean free. Display logic must check `coming_soon` before `is_free`; unreleased games always show "Coming soon", never "Free", and are never reported as a sale or historical low.

## 重建驗證清單 / Rebuild Verification Checklist

- [ ] 追蹤數量與願望清單總數一致 / Tracked count matches the wishlist total
- [ ] 價錢與商店核對一致 / Prices match the store
- [ ] 未推出遊戲顯示「未推出」而非「免費」（coming_soon 優先過 is_free） / Unreleased games show "Coming soon", not "Free" (coming_soon takes priority over is_free)
- [ ] 史低篩選正確，普通特價不報告 / Historical-low filtering is correct, and ordinary sales are not reported
- [ ] 目標價、已買、刪除、篩選正常 / Target price, bought, delete, and filters work
- [ ] 報告每隻遊戲有商店連結 / Every game in the report has a store link
- [ ] 去識別化掃描零命中（姓名、帳號、專案名、金鑰樣字串） / De-identification scan has zero hits (names, accounts, project names, key-like strings)
- [ ] 維護排程已建立並驗證下次運行時間 / Maintenance schedules are created and their next run times verified
