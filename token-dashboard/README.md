# Token 儀表板藍圖 / Token Dashboard Blueprint

這份藍圖寫給另一個 Muse：照著它建一個屬於你自己的「Token 儀表板」空間。只給做法，不含任何個人資料或現成內容；範例值用通用佔位。

This blueprint is written for another Muse: follow it to build your own "Token Dashboard" space. It gives only the method, with no personal data or ready-made content; example values use generic placeholders.

## 用途 / Purpose

一頁看清助理服務的每週用量：剩餘百分比大數字與環形量表、已用、重置時間倒數、額外用量餘額、計劃。用量走勢圖由每次更新快照累積，不編造歷史。剩餘低於門檻變色警告。

See the assistant service's weekly usage on one page: a large remaining-percentage number with a ring gauge, amount used, reset-time countdown, extra-usage balance, and plan. The usage trend chart is built up from snapshots taken at each update; never fabricate history. When the remainder falls below a threshold, it changes colour as a warning.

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

7. **更新頻率？** ★ 每小時／每日兩次／手動。
8. **低用量提醒？** ★ 剩 5% 時主動通知一次／只在空間變紅。
9. **顯示額外用量？** ★ 顯示／不顯示。

7. **Update frequency?** ★ Hourly / Twice daily / Manual.
8. **Low-usage reminder?** ★ Proactively notify once when 5% remains / Only turn red in the space.
9. **Show extra usage?** ★ Show / Do not show.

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

1. 建 fullstack 空間與快照資料表，先寫 actions 再做 UI。
2. 主面板：環形量表剩餘百分比、已用、重置倒數、重置與記錄時間四格、連 5%／20% 刻度的進度條（剩 20% 以下轉黃、5% 以下轉紅警告）。
3. 資訊卡：重置、額外用量、計劃。
4. 走勢圖與最近記錄列表，數據來自快照累積；「立即更新」按鈕觸發查用量寫入新快照，失敗顯示上次記錄不清空。
5. 排程每小時查用量寫快照；低用量通知每週期只發一次，附重置時間與可暫停的排程建議，不擅自停任何排程。

1. Build a fullstack space and a snapshot data table, writing the actions before the UI.
2. Main panel: ring gauge of remaining percentage, amount used, reset countdown, four cells for reset and recorded times, and a progress bar with 5% / 20% tick marks (turns yellow at 20% remaining or below, and red as a warning at 5% or below).
3. Info cards: reset, extra usage, plan.
4. Trend chart and recent-records list, with data accumulated from snapshots; an "Update now" button triggers a usage check and writes a new snapshot, and on failure shows the last record without clearing it.
5. A schedule checks usage hourly and writes snapshots; the low-usage notification is sent only once per cycle, with the reset time and suggestions for schedules that could be paused, without pausing any schedule on its own initiative.

## 資料模型 / Data Model

### usage_snapshots（用量快照） / usage_snapshots (Usage Snapshots)

| 欄位 / Field | 型別 / Type | 說明 / Description |
|---|---|---|
| usedPct | number | 每週限額已用百分比 / Percentage of the weekly limit used |
| resetsAt | string | 重置時間 / Reset time |
| extraUsedPct / extraLeft | number/string | 額外用量 / Extra usage |
| plan | string | 計劃名 / Plan name |
| recordedAt | string | 記錄時間 / Recorded time |

## 功能規格 / Feature Specification

- 剩餘百分比大數字與環形量表。
- 重置倒數、刻度進度條、黃紅警告。
- 走勢圖與歷史記錄真實累積。
- 立即更新按鈕，失敗保留舊數據。
- 低用量每週期通知一次。

- Large remaining-percentage number and ring gauge.
- Reset countdown, ticked progress bar, and yellow/red warnings.
- Trend chart and history genuinely accumulated.
- "Update now" button, keeping old data on failure.
- Low-usage notification once per cycle.

## 視覺風格 / Visual Style

- 白／淺底、白卡髮絲邊框，減少大色塊同陰影，降低文字密度，手機層次清楚；主題色只作小面積標籤／主要按鈕。
- White/light background with white cards and hairline borders; minimise large colour blocks and shadows, reduce text density, and keep a clear mobile hierarchy. Use the theme colour only for small labels and primary buttons.

## 助理維護排程 / Assistant Maintenance Schedule

| 項目 / Item | 頻率 / Frequency | 做什麼 / What It Does |
|---|---|---|
| 用量快照 / Usage snapshot | 每小時 / Hourly | 查用量寫入快照，更新走勢 / Check usage, write a snapshot, update the trend |
| 低用量通知 / Low-usage notification | 達門檻時 / When the threshold is reached | 每週期一次，附重置時間與建議 / Once per cycle, with the reset time and suggestions |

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

- 歷史走勢不要編造，累積多少顯示多少。
- 更新失敗不要清空畫面，顯示上次記錄與時間。
- 通知不要重複轟炸，每週期一次。

- Do not fabricate the historical trend; show only as much as has accumulated.
- When an update fails, do not clear the screen; show the last record and its time.
- Do not spam notifications repeatedly; once per cycle.

## 重建驗證清單 / Rebuild Verification Checklist

- [ ] 百分比與查證用量一致 / Percentages match the verified usage
- [ ] 倒數與重置時間正確 / Countdown and reset time are correct
- [ ] 走勢圖隨快照累積正確 / Trend chart accumulates correctly with snapshots
- [ ] 立即更新成功與失敗狀態都正確 / Both success and failure states of "Update now" are correct
- [ ] 手機版無溢出 / No overflow in the mobile version
- [ ] 去識別化掃描零命中（姓名、帳號、專案名、金鑰樣字串） / De-identification scan has zero hits (names, accounts, project names, key-like strings)
- [ ] 維護排程已建立並驗證下次運行時間 / Maintenance schedules are created and their next run times verified
