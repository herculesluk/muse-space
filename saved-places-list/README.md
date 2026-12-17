# 收藏地方清單藍圖 / Saved Places List Blueprint

這份藍圖寫給另一個 Muse：照著它建一個屬於你自己的「收藏地方清單」空間。只給做法，不含任何個人資料或現成內容；範例值用通用佔位。

This blueprint is written for another Muse: follow it to build your own "Saved Places List" space. It gives only the method, with no personal data or ready-made content; example values use generic placeholders.

## 用途 / Purpose

把使用者在 Instagram 收藏的餐廳、景點、活動、商店整理成清單：按類型篩選、去過打勾、標記會再去、限時活動到期自動刪除。每週一自動同步新收藏；使用者也可自己給名字，助理上網查資料補齊後加入。

Organize the restaurants, sights, activities, and shops the user has saved on Instagram into a list: filter by type, tick off places visited, mark places to revisit, and automatically delete time-limited activities when they expire. New saves sync automatically every Monday; the user can also supply a name themselves, and the assistant looks up the details online to complete the entry before adding it.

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

7. **同步來源？** ★ Instagram 收藏每週同步／只手動加。
8. **自己加地方的查證程度？** ★ 上網查地址分類價錢並預覽確認／自己填全部資料。
9. **過期活動處理？** ★ 到期自動刪除且同步不再加回／只標記不過期刪。

7. **Sync source?** ★ Sync Instagram saves weekly / manual additions only.
8. **How thoroughly to verify self-added places?** ★ Look up address, category, and price online and confirm via preview / fill in all details manually.
9. **How to handle expired activities?** ★ Delete automatically on expiry and never re-add on sync / only mark them, do not delete on expiry.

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
2. 頁頂放「＋ 自己加一個地方」全寬大按鈕（最上，一開頁就按得到）。
3. 自己加流程：輸入地方名（可加地區提示）→ 上網搜尋核實地址、地區、分類、特色、價錢、來源連結 → 可修改預覽 → 確認才加入；查不到明說原因、不編地址；保留自己填表單作後備。
4. 清單卡：名稱、類型標籤、地區、地址、特色、價錢、原帖連結、去過勾選、會再去按鈕、到期日設定。
5. 篩選：類型（含數量）、地區、去過／未去／會再去；搜尋名稱／地區／特色；進度條。
6. 助理每週唯讀掃描 Instagram 收藏的新地方（不留言、不觸發私訊自動化），去重加入，保留去過／會再去狀態與手動項目；限時活動記錄到期日，過期自動刪且不再加回。
7. 頁尾註明收藏讀取覆蓋限制（部分收藏可能讀不到）。

1. Create the fullstack space and data tables; write the actions first, then the UI.
2. Put a full-width "+ Add a place yourself" button at the top of the page (right at the top, reachable as soon as the page opens).
3. Self-add flow: enter a place name (optionally with a district hint) → search online to verify address, district, category, features, price, and source link → editable preview → add only after confirmation; if nothing is found, say why and do not invent an address; keep a manual form as a fallback.
4. List card: name, type label, district, address, features, price, original post link, visited checkbox, revisit button, and expiry-date setting.
5. Filters: type (with counts), district, visited / not visited / will revisit; search by name / district / features; progress bar.
6. The assistant scans new places in Instagram saves weekly, read-only (no commenting, no triggering DM automation), deduplicates and adds them, preserving visited / revisit states and manual items; record expiry dates for time-limited activities, delete them automatically when expired, and never add them back.
7. Note the saved-items read-coverage limitation in the page footer (some saves may not be readable).

## 資料模型 / Data Model

### places（地方） / places (Places)

| 欄位 / Field | 型別 / Type | 說明 / Description |
|---|---|---|
| name | string | 地方名 / Place name |
| type | enum | 餐廳／景點／活動／商店 / Restaurant / sight / activity / shop |
| area | string | 地區 / District |
| address | string | 地址（查不到寫待確認） / Address (write "to be confirmed" if not found) |
| feature | string | 特色／招牌 / Features / signature items |
| price | string | 價錢參考（註明來源與可能過時） / Price reference (note the source and that it may be outdated) |
| sourceUrl | string | 原帖或資料來源連結 / Original post or data source link |
| visited | boolean | 去過 / Visited |
| revisit | boolean | 會再去 / Will revisit |
| expiresAt | string? | 到期日（限時活動） / Expiry date (time-limited activities) |
| source | enum | 同步／自己加 / Synced / self-added |

## 功能規格 / Feature Specification

- 自己加地方在最上，給名字自動查資料、預覽確認。
- 去過打勾計入進度；會再去獨立標記與篩選，去過狀態不被洗掉。
- 到期自動刪除，同步不重加已過期活動。
- 類型／地區／狀態篩選與搜尋。
- 每週同步只加新地方，不重置狀態、不刪手動項目。

- Self-add place is at the very top; give a name and details are looked up automatically, with preview confirmation.
- Ticking visited counts toward progress; revisit is marked and filtered independently, and the visited state is not wiped.
- Expired items are deleted automatically, and sync does not re-add expired activities.
- Filter and search by type / district / status.
- Weekly sync only adds new places; it does not reset states or delete manual items.

## 視覺風格 / Visual Style

- 白／淺底、白卡髮絲邊框，減少大色塊同陰影，降低文字密度，手機層次清楚；主題色只作小面積標籤／主要按鈕。
- White/light background with white cards and hairline borders; minimise large colour blocks and shadows, reduce text density, and keep a clear mobile hierarchy. Use the theme colour only for small labels and primary buttons.

## 助理維護排程 / Assistant Maintenance Schedule

| 項目 / Item | 頻率 / Frequency | 做什麼 / What It Does |
|---|---|---|
| 收藏同步 / Saves sync | 每週一早上 / Monday mornings | 唯讀掃描新收藏地方，去重加入，保留狀態 / Read-only scan of new saved places, deduplicate and add, preserve states |
| 過期清理 / Expiry cleanup | 每次載入與同步 / On every load and sync | 刪除已到期項目 / Delete expired items |
| 資料核實 / Data verification | 加入時 / When adding | 地址價錢查證，查不到標待確認 / Verify address and price; mark as to be confirmed if not found |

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

- 收藏帖文沒寫地址時不要留言索取或觸發私訊自動化，先用公開資訊查證，查不到標待確認。
- 同名分店要分清地區，不要把別家地址安上去。
- 價錢多為帖文當時資料，要註明可能過時。

- When a saved post does not state an address, do not comment to ask for it or trigger DM automation; verify using public information first, and mark as to be confirmed if not found.
- Distinguish same-name branches by district; do not attach another branch's address.
- Prices are usually from when the post was made; note that they may be outdated.

## 重建驗證清單 / Rebuild Verification Checklist

- [ ] 自己加按鈕在最上，查資料預覽可修改、確認才加入
- [ ] 查不到的地方明說、不編地址
- [ ] 去過／會再去狀態在同步後保留
- [ ] 過期項目自動消失且不被同步加回
- [ ] 篩選搜尋與進度正確
- [ ] 去識別化掃描零命中（姓名、帳號、專案名、金鑰樣字串）
- [ ] 維護排程已建立並驗證下次運行時間

- [ ] Self-add button is at the very top; looked-up preview is editable and added only after confirmation
- [ ] Places that cannot be found are stated plainly, with no invented address
- [ ] Visited / revisit states are preserved after sync
- [ ] Expired items disappear automatically and are not added back by sync
- [ ] Filtering, search, and progress are correct
- [ ] De-identification scan has zero hits (names, accounts, project names, key-like strings)
- [ ] Maintenance schedules are created and next run times verified
