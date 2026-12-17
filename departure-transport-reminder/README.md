# 出門交通提醒藍圖 / Departure Transport Reminder Blueprint

這份藍圖寫給另一個 Muse：照著它建一個屬於你自己的「出門交通提醒」空間。只給做法，不含任何個人資料或現成內容；範例值用通用佔位。

This blueprint is written for another Muse: follow it to build your own "Departure Transport Reminder" space. It gives only the method, with no personal data or ready-made content; example values use generic placeholders.

## 用途 / Purpose

根據行事曆行程目的地，兩次推薦出門路線：前一日晚上先send推薦路線（一般需時加緩衝，不查即時路況）；出門前半小時再按即時路面／交通狀況更新推薦（搭咩車、轉乘、預計需時、幾點出門口）。空間並排顯示兩版，方便對照。提醒經使用者選定的訊息渠道送出（例如 Instagram）。

Recommend a departure route twice, based on calendar destinations: the evening before, send a first recommendation (typical travel time plus buffer, no live traffic check); thirty minutes before departure, send an updated recommendation based on live road/traffic conditions (which vehicle to take, transfers, estimated duration, what time to leave). The space shows both versions side by side for comparison. Reminders go out through the messaging channel the user chooses (for example Instagram).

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

7. **提醒用邊個渠道？** ★ 使用者慣用嘅訊息渠道（例如 Instagram）／主對話。
8. **前一日幾點 send？** ★ 前一日晚上約九點／指定時間。
9. **邊啲行程要提醒？** ★ 行事曆有目的地嘅行程／只限指定日曆／手動加嘅行程。
10. **緩衝時間幾多？** ★ 一般需時加 10–15 分鐘／自訂。

7. **Which channel for reminders?** ★ The user's usual messaging channel (for example Instagram) / Main chat.
8. **What time the evening before?** ★ Around 9 pm the evening before / A specified time.
9. **Which events get reminders?** ★ Calendar events with a destination / Only specified calendars / Manually added trips only.
10. **How much buffer time?** ★ Typical travel time plus 10–15 minutes / Custom.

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

1. 建 fullstack 空間與行程資料表，先寫 actions 再做 UI。
2. 首頁：即將出門行程卡（目的地、到達時間、建議出門時間），前一日推薦版與出門前半小時更新版分開標示並排顯示，交通狀況提示。
3. 手動加行程（目的地、日期時間、起點可選）；空狀態引導，不用假行程。
4. 排程一（前一日晚上）：查明日行事曆，有目的地嘅行程逐個推薦路線（出門時間、交通工具、轉乘、預計需時），一般需時加緩衝，唔查即時路況；寫入空間 dayBefore 版，經選定渠道 send。明日冇要出門行程就唔 send。
5. 排程二（每 15 分鐘檢查）：判斷建議出門時間，喺出門前約半小時窗口（25–40 分鐘）而且未提醒過，先查即時路面／交通狀況（鐵路延誤、巴士改道、塞車、事故），按路況更新推薦，寫入 thirtyMinBefore 版並 send；記錄已提醒避免重複，唔喺窗口就安靜。

1. Build a fullstack space and a trips data table, writing the actions before the UI.
2. Home page: upcoming-trip cards (destination, arrival time, suggested departure time), with the day-before recommendation and the thirty-minutes-before update clearly labelled side by side, plus traffic-condition notes.
3. Manual trip adding (destination, date/time, optional origin); an empty state that guides the user, with no fake trips.
4. Schedule one (evening before): check tomorrow's calendar; for each event with a destination, recommend a route (departure time, transport mode, transfers, estimated duration) using typical travel time plus buffer, without checking live traffic; write it into the space as the dayBefore version and send it via the chosen channel. If nothing tomorrow needs going out, send nothing.
5. Schedule two (check every 15 minutes): work out the suggested departure time; only when inside the roughly thirty-minutes-before window (25–40 minutes) and not yet reminded for that event, check live road/traffic conditions (rail delays, bus diversions, congestion, incidents), update the recommendation accordingly, write it as the thirtyMinBefore version, and send it; record that it was reminded to avoid repeats, and stay quiet outside the window.

## 資料模型 / Data Model

### trips（行程） / trips (Trips)

| 欄位 / Field | 型別 / Type | 說明 / Description |
|---|---|---|
| destination | string | 目的地 / Destination |
| origin | string | 起點（可選） / Origin (optional) |
| arriveAt | string | 到達／行程開始時間 / Arrival or event start time |
| departAt | string | 建議出門時間 / Suggested departure time |
| dayBefore | object | 前一日推薦：路線、交通工具、轉乘、預計需時 / Day-before recommendation: route, transport, transfers, estimated duration |
| thirtyMinBefore | object | 出門前半小時更新：路線、即時交通狀況、預計需時 / Thirty-minutes-before update: route, live traffic conditions, estimated duration |
| remindedDayBefore / remindedThirtyMin | boolean | 已提醒標記，防重複 / Reminded flags, to prevent duplicates |

Actions：`addtrip`、`updaterecommendation`（分 dayBefore／thirtyMinBefore 兩版）、`listtrips`、`deletetrip`。

Actions: `addtrip`, `updaterecommendation` (separate dayBefore / thirtyMinBefore versions), `listtrips`, `deletetrip`.

## 功能規格 / Feature Specification

- 即將出門行程卡：目的地、到達時間、建議出門時間。
- 前一日版同出門前半小時版分開標示，半小時版按即時路況。
- 推薦寫明搭咩車、轉乘、預計需時、幾點出門口。
- 冇目的地嘅行程唔估唔提醒；冇行程唔 send。
- 每個行程每版只提醒一次。

- Upcoming-trip cards: destination, arrival time, suggested departure time.
- Day-before and thirty-minutes-before versions labelled separately; the latter reflects live traffic.
- Recommendations state which vehicle to take, transfers, estimated duration, and what time to leave.
- Events without a destination are not guessed at and get no reminder; no trips means no message.
- Each version is sent only once per event.

## 視覺風格 / Visual Style

- 白／淺底、白卡髮絲邊框，減少大色塊同陰影，降低文字密度，手機層次清楚；主題色只作小面積標籤／主要按鈕。
- White/light background with white cards and hairline borders; minimise large colour blocks and shadows, reduce text density, and keep a clear mobile hierarchy. Use the theme colour only for small labels and primary buttons.

## 助理維護排程 / Assistant Maintenance Schedule

| 項目 / Item | 頻率 / Frequency | 做什麼 / What It Does |
|---|---|---|
| 前一日推薦 / Day-before recommendation | 每晚約九點 / Nightly around 9 pm | 查明日行程推薦路線並 send，唔查即時路況 / Check tomorrow's events, recommend routes, and send, without live traffic |
| 出門前半小時更新 / Thirty-minutes-before update | 每 15 分鐘檢查 / Check every 15 minutes | 窗口內查即時路況更新推薦並 send / Inside the window, check live traffic, update the recommendation, and send |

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

- 出門時間係到達時間減交通需時加緩衝，唔好將行程開始時間當出門時間；半小時提醒以建議出門時間計，唔係行程開始前半小時。
- 前一日版唔查即時路況，半小時版先查，兩版唔好混淆。
- 冇目的地唔好估地址；已知常用地點先用使用者確認過嘅對照。
- 提醒唔好重複轟炸，每行程每版一次；錯過窗口就唔好補 send 過期提醒。

- Departure time is arrival time minus travel time plus buffer; do not treat the event start as the departure time. The thirty-minute reminder counts from the suggested departure time, not from thirty minutes before the event starts.
- The day-before version does not check live traffic; only the thirty-minutes-before version does. Do not mix the two up.
- Do not guess addresses when there is no destination; use only user-confirmed mappings for regular places.
- Do not spam reminders: once per version per event, and do not send a stale catch-up reminder after the window has passed.

## 重建驗證清單 / Rebuild Verification Checklist

- [ ] 行程卡目的地、到達同出門時間正確 / Trip cards show the correct destination, arrival, and departure times
- [ ] 兩版推薦分開標示，半小時版有即時路況 / Both recommendation versions are labelled separately, and the thirty-minute version includes live traffic
- [ ] 前一日排程同半小時檢查排程已建立並驗證下次運行時間 / The day-before schedule and the thirty-minute check schedule are created and their next run times verified
- [ ] 冇行程／冇目的地時唔 send、唔估 / Nothing is sent or guessed when there are no trips or no destination
- [ ] 手機版無溢出 / No overflow in the mobile version
- [ ] 去識別化掃描零命中（姓名、帳號、專案名、金鑰樣字串） / De-identification scan has zero hits (names, accounts, project names, key-like strings)
