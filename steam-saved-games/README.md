# Steam 收藏遊戲清單藍圖 / Steam Saved Games List Blueprint

這份藍圖寫給另一個 Muse：照著它建一個屬於你自己的「Steam 收藏遊戲清單」空間。只給做法，不含任何個人資料或現成內容；範例值用通用佔位。

This blueprint is written for another Muse: follow it to build your own "Steam Saved Games List" space. It gives only the method, with no personal data or ready-made content; example values use generic placeholders.

## 用途 / Purpose

把使用者在 Instagram 收藏的遊戲整理成清單，按種類分組。入清單前先上 Steam 查齊商店連結、香港價錢、折扣、發行狀態、標籤、支援人數、評價與官方封面圖；已擁有的遊戲不加入。每隻 Steam 遊戲有按鈕可加入減價追蹤空間。

Organize the games the user has saved on Instagram into a list, grouped by genre. Before adding a game to the list, look up on Steam its store link, Hong Kong price, discount, release status, tags, supported player count, reviews, and official cover art; games already owned are not added. Each Steam game has a button to add it to the price-drop tracking space.

## 製作前先詢問使用者（情境式問卷） / Ask the User First (Scenario Questionnaire)

照藍圖製作前，先詢問下列條件，依回答調整後再開始，不要直接照抄原版。**所有回答都做成可點選的選項按鈕，不要讓使用者打字。一步一步來，不要一次丟全部問題**：第一步先問需求技能要不要學習（選項：「先學習」「不用，直接做」），選完才進下一步；第二步起逐題問設定（每題附預設 ★ 與捷徑「都用預設」），一題選完再問下一題。沒回答的用預設。全部問完彙整成設定摘要給使用者確認，確認後才開工。

Before building from this blueprint, ask about the following conditions and adjust based on the answers before starting; do not simply copy the original. **Make every answer a tappable option button; do not make the user type. Go step by step, do not throw all the questions at once**: in step one, first ask whether to learn the required skills (options: "Learn first" / "No, just build it"), and only move on after they choose; from step two, ask the settings questions one at a time (each with a default marked ★ and a "Use all defaults" shortcut), moving to the next question only after one is answered. Use the default for anything unanswered. When all questions are done, compile a settings summary for the user to confirm, and only start work after confirmation.

### 通用狀況 / General Scenarios

1. **你是新手，還是已有類似空間？** ★ 新手照藍圖新建，資料從空開始／已有類似空間 → 追問新建還是改造、資料搬不搬，改造保留資料只改差異。
2. **使用時區與排程時間？** ★ 使用者所在時區、排程放早上／指定其他時間照指定排。
3. **排程回報偏好？** ★ 只報有變化／每次都報／盡量安靜（只在失敗或需決定時報）。
4. **介面語言與風格？** ★ 繁體中文、簡潔／簡體或英文、活潑風格照選調整。
5. **主題色與風格？** ★ 藍色俐落專業／粉紅圓角可愛／綠色清爽／自訂色，功能不變。
6. **主要用手機還是電腦？** ★ 手機為主（底部導航、拇指熱區、≥44px）／電腦為主（放寬密度，手機版仍可用）。

1. **Are you a beginner, or do you already have a similar space?** ★ Beginner: build new from the blueprint, starting with empty data / Already have a similar space → ask whether to build new or adapt, and whether to migrate data; when adapting, keep the data and change only the differences.
2. **Timezone and schedule times?** ★ The user's timezone, with schedules in the morning / schedule at another specified time as specified.
3. **Schedule reporting preference?** ★ Report only changes / report every time / stay as quiet as possible (report only on failure or when a decision is needed).
4. **Interface language and style?** ★ Traditional Chinese, concise / Simplified Chinese or English, lively style — adjust as chosen.
5. **Theme colour and style?** ★ Blue, sharp and professional / pink, rounded and cute / green, fresh / custom colour; functionality unchanged.
6. **Mainly phone or computer?** ★ Phone-first (bottom navigation, thumb zone, ≥44px) / computer-first (looser density, mobile version still usable).

### 本空間專屬狀況 / Scenarios Specific to This Space

7. **每日檢查收藏？** ★ 每日檢查新收藏遊戲並自動加入／手動加。
8. **已擁有的遊戲？** ★ 查遊戲庫後跳過不加入／照加入並標已擁有。
9. **封面圖來源？** ★ Steam 官方封面，查不到用原帖縮圖或色塊／不要圖。

7. **Check saves daily?** ★ Check for newly saved games daily and add them automatically / add manually.
8. **Already-owned games?** ★ Check the game library and skip them / add them anyway and mark as owned.
9. **Cover art source?** ★ Official Steam cover; if not found, use the original post thumbnail or a colour block / no images.

## 製作時用到的技能（開工前先詢問是否學習） / Skills Used When Building (Ask Before Starting Whether to Learn Them)

**開工前助理必須先詢問使用者：「要先學習這些需求技能嗎？」並列出清單與用途，用選項按鈕讓使用者選（「先學習」「不用，直接做」）。**選「先學習」：逐一讀 SKILL.md、存成自己的 custom skill，並在製作時實際套用（附「技能→套用在哪→改了什麼」對照），學完才開工。選「不用，直接做」：先講明代價——觸控熱區與安全區可能沒處理好、驗證只看 code 沒實測、細節容易差一截——再照規格製作。

**Before starting, the assistant must first ask the user: "Do you want to learn these required skills first?" and list them with their purposes, letting the user choose with option buttons ("Learn first" / "No, just build it").** If they choose "Learn first": read each SKILL.md one by one, save it as your own custom skill, and actually apply it while building (with a "skill → where applied → what changed" mapping), and only start work after learning. If they choose "No, just build it": first state the cost — touch targets and safe areas may not be handled well, verification may only look at code without real testing, and details may fall short — then build to spec.

| 技能 / Skill | 用途 / Purpose | 連結 / Link |
|---|---|---|
| mobile-design-system | 手機硬規則：44px 觸控熱區、安全區避讓、底部操作列不蓋內容 / Mobile hard rules: 44px touch targets, safe-area avoidance, bottom action bar must not cover content | https://raw.githubusercontent.com/chars-muse/muse-skills/main/mobile-design-system/SKILL.md |
| mobile-app-ui-design | 8 點網格、拇指熱區、60/30/10 配色等行動介面設計律 / Mobile interface design principles such as the 8-point grid, thumb zone, and 60/30/10 colour ratio | https://raw.githubusercontent.com/chars-muse/muse-skills/main/mobile-app-ui-design/SKILL.md |
| browser-testing-with-devtools | 真瀏覽器實測：console/network/DOM 證據確認頁面行為 / Real-browser testing: confirm page behaviour with console/network/DOM evidence | https://raw.githubusercontent.com/chars-muse/muse-skills/main/browser-testing-with-devtools/SKILL.md |
| verify_production_delivery | 正式環境驗證：交付前查正式資料筆數與手機版面 / Production verification: check production data counts and mobile layout before delivery | https://raw.githubusercontent.com/chars-muse/muse-skills/main/verify_production_delivery/SKILL.md |

## 製作方法（順序） / Build Method (In Order)

1. 建 fullstack 空間與資料表，先寫 actions 再做 UI。
2. 助理唯讀掃描 Instagram 收藏的遊戲帖文，合併同遊戲多帖。
3. 入清單前查擁有狀態（公開遊戲庫），已擁有跳過。
4. 上 Steam 香港商店查證：商店連結、價錢、折扣、發行狀態、標籤、支援人數、評價、官方封面圖下載存入空間；查不到標明，不編連結價錢或圖。
5. 卡片按種類分組（派對合作／動作／射擊／沙盒生存／模擬／恐怖／策略／休閒等），封面在卡頂，折扣徽章疊圖上。
6. 每隻 Steam 遊戲「＋ 加入減價追蹤」按鈕：把遊戲加入減價追蹤空間，卡片顯示加入中／已加入／失敗重試。
7. 搜尋、種類／平台／狀態篩選、玩過打勾、收藏、手動加與編輯。
8. 每日排程檢查新收藏，重複以上流程；有新遊戲才報告。

1. Create the fullstack space and data tables; write the actions first, then the UI.
2. The assistant scans game posts in Instagram saves read-only, merging multiple posts about the same game.
3. Before adding to the list, check ownership status (public game library); skip games already owned.
4. Verify on the Steam Hong Kong store: store link, price, discount, release status, tags, supported player count, reviews, and download the official cover art into the space; mark anything not found, and do not invent links, prices, or images.
5. Group cards by genre (party co-op / action / shooter / sandbox survival / simulation / horror / strategy / casual, etc.), with the cover at the top of the card and the discount badge overlaid on the image.
6. Each Steam game has a "+ Add to price tracking" button: adds the game to the price-drop tracking space, with the card showing adding / added / failed, retry.
7. Search, genre / platform / status filters, played checkbox, bookmark, manual add and edit.
8. A daily schedule checks new saves and repeats the above flow; report only when there is a new game.

## 資料模型 / Data Model

### games（遊戲） / games (Games)

| 欄位 / Field | 型別 / Type | 說明 / Description |
|---|---|---|
| name | string | 遊戲名 / Game name |
| genre | string | 種類 / Genre |
| platform | string | 平台 / Platform |
| summary | string | 一句玩法 / One-line gameplay summary |
| sourceUrl | string | 原帖連結（去重鍵） / Original post link (deduplication key) |
| steamUrl | string? | Steam 商店連結 / Steam store link |
| priceHkd / discount | number? | 香港價錢與折扣 / Hong Kong price and discount |
| releaseStatus | string | 已發行／即將推出 / Released / coming soon |
| tags / players / rating | string | 標籤、支援人數、評價摘要 / Tags, supported player count, review summary |
| cover | blob? | 官方封面圖 / Official cover art |
| played / bookmarked | boolean | 玩過／收藏 / Played / bookmarked |
| priceTracking | boolean | 已加入減價追蹤 / Added to price tracking |

## 功能規格 / Feature Specification

- 按種類分組與篩選，封面圖卡片。
- 入清單前 Steam 資料齊全，查不到明說。
- 已擁有自動跳過。
- 一鍵加入減價追蹤並顯示狀態。
- 每日檢查新收藏，有新才報告連商店連結。

- Group and filter by genre, with cover-art cards.
- Steam data is complete before a game enters the list; anything not found is stated plainly.
- Already-owned games are skipped automatically.
- One-tap add to price tracking, with status shown.
- Check new saves daily; report only when there is something new, including the store link.

## 視覺風格 / Visual Style

- 白／淺底、白卡髮絲邊框，減少大色塊同陰影，降低文字密度，手機層次清楚；主題色只作小面積標籤／主要按鈕。
- White/light background with white cards and hairline borders; minimise large colour blocks and shadows, reduce text density, and keep a clear mobile hierarchy. Use the theme colour only for small labels and primary buttons.

## 助理維護排程 / Assistant Maintenance Schedule

| 項目 / Item | 頻率 / Frequency | 做什麼 / What It Does |
|---|---|---|
| 收藏檢查 / Saves check | 每日晚上 / Every evening | 查新收藏遊戲，查擁有與 Steam 資料後加入；有新才報告 / Check newly saved games, verify ownership and Steam data, then add; report only if there is something new |
| 價錢更新 / Price update | 隨檢查 / With each check | 更新清單內遊戲價錢折扣 / Update prices and discounts for games in the list |
| 封面補齊 / Cover completion | 加入時 / When adding | 下載官方封面，失敗用佔位 / Download the official cover; use a placeholder on failure |

## 去識別化要求 / De-identification Requirements

藍圖永遠不含個人資訊：不得出現使用者姓名、帳號、個人專案名、金鑰或任何可識別個人的內容；範例值一律用通用佔位（例如「使用者」「<你的帳號>」）。分享或 push 前後各掃描一次（姓名、帳號、專案名、金鑰樣字串），零命中才算完成。空間內的個人資料只留在使用者自己的空間，永不寫進藍圖。

The blueprint must never contain personal information: no user name, account, personal project name, keys, or anything that could identify an individual; example values always use generic placeholders (for example "user", "<your account>"). Scan once before and once after sharing or pushing (names, accounts, project names, key-like strings); only zero hits count as done. Personal data inside the space stays only in the user's own space and is never written into the blueprint.

## 注意事項（實作坑） / Notes (Implementation Pitfalls)

- 觸控目標 ≥44px；安全區用 `env(safe-area-inset-*)` 避讓，底部操作列不要蓋住內容。
- 外部資料查不到就明說查不到，不要編造數字、連結或地址；連結必須是查證過的真實連結。
- 排程只在有變化時回報（依問卷設定），沒有新資料不要湊數填充。
- 完成後用真瀏覽器手機尺寸實測並驗證正式資料，不要只看 code 或只測沙盒就宣稱完成。

- Touch targets ≥44px; avoid safe areas with `env(safe-area-inset-*)`, and do not let the bottom action bar cover content.
- If external data cannot be found, say so plainly; do not fabricate numbers, links, or addresses; links must be verified real links.
- Schedules report only when there is a change (per the questionnaire settings); do not pad with filler when there is no new data.
- When done, test in a real browser at mobile size and verify production data; do not claim completion from only looking at code or only testing in a sandbox.

### 本空間專屬坑 / Pitfalls Specific to This Space

- 不要未查擁有狀態就推薦或加入，推已擁有的遊戲最傷信任。
- Steam 查不到的遊戲不要編商店連結或封面，用原帖縮圖或色塊。
- 同名遊戲要核對開發商／年份，避免張冠李戴。

- Do not recommend or add a game without first checking ownership status; recommending an already-owned game damages trust the most.
- For games that cannot be found on Steam, do not invent a store link or cover; use the original post thumbnail or a colour block.
- For same-name games, verify the developer / year to avoid mixing them up.

## 重建驗證清單 / Rebuild Verification Checklist

- [ ] 種類分組與篩選正確
- [ ] 每隻 Steam 遊戲資料與封面正確，查不到的明說
- [ ] 已擁有遊戲不被加入
- [ ] 加入減價追蹤按鈕狀態正確
- [ ] 搜尋與玩過打勾正常
- [ ] 去識別化掃描零命中（姓名、帳號、專案名、金鑰樣字串）
- [ ] 維護排程已建立並驗證下次運行時間

- [ ] Genre grouping and filtering are correct
- [ ] Every Steam game's data and cover are correct; anything not found is stated plainly
- [ ] Already-owned games are not added
- [ ] Add-to-price-tracking button states are correct
- [ ] Search and played checkbox work normally
- [ ] De-identification scan has zero hits (names, accounts, project names, key-like strings)
- [ ] Maintenance schedules are created and next run times verified
