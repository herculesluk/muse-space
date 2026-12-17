# 壓力指數藍圖 / Stress Index Blueprint

這份藍圖寫給另一個 Muse：照著它建一個屬於你自己的「壓力指數」空間。只給做法，不含任何個人資料或現成內容；範例值用通用佔位。

This blueprint is written for another Muse: follow it to build your own "Stress Index" space. It gives only the method, with no personal data or ready-made content; example values use generic placeholders.

## 用途 / Purpose

用手機／手錶健康數據估算壓力分數（0–100）：以 HRV（SDNN）為主、靜息心率同昨晚睡眠為輔，計出目前壓力、今日平均、近 7 天平均同爆表天數。首頁大圓環顯示分數同狀態（例如平穩／偏高／超標）、距超標門檻幾分、SDNN 量測值、昨晚睡眠時長同效率、今日逐小時走勢條（紅線＝超標門檻 75）、近 7 天每日色塊。每 30 分鐘檢查一次，分數 ≥75 就經使用者選定渠道（例如 Instagram）send 提醒。分數係估算，唔係醫療診斷。

Estimate a stress score (0–100) from phone/watch health data: mainly HRV (SDNN), supported by resting heart rate and last night's sleep, producing the current stress, today's average, the last-7-days average, and the number of over-threshold days. The home page shows a large ring with the score and status (for example steady / elevated / over threshold), points below the threshold, the SDNN reading, last night's sleep duration and efficiency, an hourly trend bar for today (red line = over-threshold line at 75), and daily blocks for the last 7 days. Check every 30 minutes, and if the score is ≥75, send an alert through the channel the user chooses (for example Instagram). The score is an estimate, not a medical diagnosis.

## 製作前先詢問使用者（情境式問卷） / Ask the User First (Scenario Questionnaire)

照藍圖製作前，先詢問下列條件，依回答調整後再開始，不要直接照抄原版。**所有回答都做成可點選的選項按鈕，不要讓使用者打字。一步一步來，不要一次丟全部問題**：第一步先問需求技能要不要學習（選項：「先學習」「不用，直接做」），選完才進下一步；第二步起逐題問設定（每題附預設 ★ 與捷徑「都用預設」），一題選完再問下一題。沒回答的用預設。全部問完彙整成設定摘要給使用者確認，確認後才開工。

Before building from this blueprint, ask about the conditions below, adjust according to the answers, and only then start — do not copy the original as-is. **Make every answer a tappable option button; do not make the user type. Go step by step; do not throw all the questions at once**: first ask whether to learn the required skills (options: "Learn first" / "No, just build it"), and only move on after that choice; from the second step, ask the settings one question at a time (each with a default marked ★ and a shortcut "Use all defaults"), moving to the next question only after one is answered. Use the default for anything unanswered. When all questions are done, summarise the settings for the user to confirm, and start work only after confirmation.

### 通用狀況 / General Situation

1. **你是新手，還是已有類似空間？** ★ 新手照藍圖新建，資料從空開始／已有類似空間 → 追問新建還是改造、資料搬不搬，改造保留資料只改差異。
2. **使用時區與排程時間？** ★ 使用者所在時區、排程放早上／指定其他時間照指定排。
3. **排程回報偏好？** ★ 只報有變化／每次都報／盡量安靜（只在失敗或需決定時報）。
4. **介面語言與風格？** ★ 繁體中文、簡潔／簡體或英文、活潑風格照選調整。
5. **主題色與風格？** ★ 深藍底加藍色圓環／藍色俐落專業／自訂色，功能不變。
6. **主要用手機還是電腦？** ★ 手機為主（底部導航、拇指熱區、≥44px）／電腦為主（放寬密度，手機版仍可用）。

1. **Are you new to this, or do you already have a similar space?** ★ New: build fresh from the blueprint, starting with empty data / Already have a similar space → ask whether to build new or remodel, and whether to migrate data; remodelling keeps the data and changes only the differences.
2. **Timezone and schedule times?** ★ The user's timezone, schedules in the morning / schedule at another specified time as requested.
3. **Schedule reporting preference?** ★ Report only changes / report every time / stay as quiet as possible (report only on failure or when a decision is needed).
4. **Interface language and style?** ★ Traditional Chinese, concise / Simplified Chinese or English, playful style — adjust as chosen.
5. **Theme colour and style?** ★ Dark navy background with a blue ring / blue, sharp and professional / custom colour; functionality unchanged.
6. **Mainly phone or computer?** ★ Phone-first (bottom navigation, thumb zone, ≥44px) / computer-first (relaxed density, phone version still usable).

### 本空間專屬狀況 / Space-Specific Situation

7. **數據來源？** ★ 手機健康 App 同步（HRV SDNN、靜息心率、睡眠）／手動輸入。
8. **檢查頻率？** ★ 每 30 分鐘檢查一次／每日早晚各一次。
9. **超標門檻同提醒？** ★ ≥75 經選定渠道（例如 Instagram）提醒／自訂門檻／唔提醒只顯示。
10. **健康資料讀取限制？** ★ 壓力檢查做例外（每 30 分鐘只讀 HRV／靜息心率／睡眠），其他健康讀取跟返使用者原有限制／不限（尊重使用者設定，衝突先問清楚）。

7. **Data source?** ★ Phone health app sync (HRV SDNN, resting heart rate, sleep) / manual entry.
8. **Check frequency?** ★ Check every 30 minutes / once each morning and evening.
9. **Over-threshold line and alerts?** ★ Alert via the chosen channel (for example Instagram) at ≥75 / custom threshold / display only, no alerts.
10. **Health-data read limits?** ★ Stress checks are the exception (every 30 minutes, reading only HRV / resting heart rate / sleep), other health reads follow the user's existing limit / unlimited (respect the user's setting; ask first if it conflicts).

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

1. 確認數據覆蓋：健康 App 有冇 HRV SDNN、靜息心率、睡眠記錄，最新量測幾時；同步缺口先補同步，冇數據就明說，唔好用示範數字扮真數據。
2. 定分數公式並寫明係估算：以 SDNN 相對個人基線（近 7–14 日中位數）為主，SDNN 越低分數越高；靜息心率高過基線加分；昨晚睡眠越短／效率越低加分；結果夾喺 0–100。門檻 75＝超標。
3. 建 fullstack 空間，先寫 actions 再做 UI：深藍底、大圓環分數同狀態標籤、距超標幾分、今日平均、近 7 天平均同爆表天數、SDNN 卡、昨晚睡眠卡、今日逐小時走勢條（紅線 75）、近 7 天每日色塊。
4. 排程每 30 分鐘：讀最新 HRV／靜息心率／睡眠，計分，寫入空間快照；分數 ≥75 先經選定渠道提醒（附分數、SDNN、建議休息一句），同一段超標唔好每 30 分鐘重複轟炸，設冷卻（例如 2 小時內只提醒一次，跌返門檻下再升先再提醒）。
5. 空狀態引導：未有快照時顯示點樣同步健康數據，唔放假分數。

1. Confirm data coverage: whether the health app has HRV SDNN, resting heart rate, and sleep records, and when the latest reading was; fill sync gaps first, and if there is no data, say so — do not pass off demo numbers as real data.
2. Define the score formula and label it an estimate: mainly SDNN relative to the personal baseline (median of the last 7–14 days), lower SDNN meaning a higher score; resting heart rate above baseline adds points; shorter or less efficient sleep last night adds points; clamp the result to 0–100. The over-threshold line is 75.
3. Build a fullstack space, writing the actions before the UI: dark navy background, large ring score with status label, points below threshold, today's average, last-7-days average and over-threshold days, SDNN card, last-night sleep card, hourly trend bar for today (red line at 75), and daily blocks for the last 7 days.
4. Schedule every 30 minutes: read the latest HRV / resting heart rate / sleep, compute the score, and write a snapshot into the space; only alert via the chosen channel when the score is ≥75 (with the score, SDNN, and one line suggesting rest), with a cooldown so one over-threshold stretch does not spam every 30 minutes (for example, at most once per 2 hours, and again only after dropping below and rising back over).
5. Empty-state guidance: before any snapshot exists, show how to sync health data; never show a fake score.

## 資料模型 / Data Model

### snapshots（壓力快照） / snapshots (Stress Snapshots)

| 欄位 / Field | 型別 / Type | 說明 / Description |
|---|---|---|
| recordedAt | string | 量測／計算時間 / Reading / computation time |
| score | number | 壓力分數 0–100 / Stress score, 0–100 |
| status | string | 狀態標籤（平穩／偏高／超標） / Status label (steady / elevated / over threshold) |
| sdnnMs | number | HRV SDNN（ms） / HRV SDNN (ms) |
| restingHr | number | 靜息心率 / Resting heart rate |
| sleepDuration / sleepEfficiency | string / number | 昨晚睡眠時長同效率 / Last night's sleep duration and efficiency |
| alerted | boolean | 呢次有冇 send 超標提醒，防重複 / Whether an over-threshold alert was sent this time, to prevent duplicates |

Actions：`recordsnapshot`（寫入一次檢查結果）、`listhistory`（今日走勢同近 7 天）。

Actions: `recordsnapshot` (write one check result), `listhistory` (today's trend and the last 7 days).

## 功能規格 / Feature Specification

- 大圓環目前壓力分數、狀態、距超標幾分、量測時間。
- 今日平均、近 7 天平均同爆表天數、SDNN、昨晚睡眠卡。
- 今日逐小時走勢條，紅線＝超標門檻 75；近 7 天每日色塊連平均。
- 每 30 分鐘自動檢查更新；≥75 經選定渠道提醒，冷卻防轟炸。
- 標明分數係估算、唔係醫療診斷；冇數據顯示空狀態，唔用假數字。

- Large ring showing current stress score, status, points below threshold, and reading time.
- Cards for today's average, last-7-days average and over-threshold days, SDNN, and last night's sleep.
- Hourly trend bar for today with the red line at the 75 threshold; daily blocks for the last 7 days with the average.
- Automatic check and update every 30 minutes; alert via the chosen channel at ≥75, with a cooldown against spam.
- Label the score as an estimate, not a medical diagnosis; show an empty state when there is no data, never fake numbers.

## 視覺風格 / Visual Style

- 白／淺底、白卡髮絲邊框，減少大色塊同陰影，降低文字密度，手機層次清楚；主題色只作小面積標籤／主要按鈕。
- White/light background with white cards and hairline borders; minimise large colour blocks and shadows, reduce text density, and keep a clear mobile hierarchy. Use the theme colour only for small labels and primary buttons.

## 助理維護排程 / Assistant Maintenance Schedule

| 項目 / Item | 頻率 / Frequency | 做什麼 / What to Do |
|---|---|---|
| 壓力檢查 / Stress check | 每 30 分鐘 / Every 30 minutes | 讀 HRV／靜息心率／睡眠計分寫入空間；≥75 先提醒，冷卻防重複 / Read HRV / resting heart rate / sleep, compute the score, write it to the space; alert only at ≥75, with a cooldown |
| 基線更新 / Baseline update | 每週 / Weekly | 更新 SDNN／靜息心率個人基線 / Refresh the personal SDNN / resting-heart-rate baseline |

## 去識別化要求 / De-identification Requirements

藍圖永遠不含個人資訊：不得出現使用者姓名、帳號、個人專案名、金鑰或任何可識別個人的內容；範例值一律用通用佔位（例如「使用者」「<你的帳號>」）。分享或 push 前後各掃描一次（姓名、帳號、專案名、金鑰樣字串），零命中才算完成。空間內的個人資料只留在使用者自己的空間，永不寫進藍圖。

The blueprint must never contain personal information: no user name, account, personal project name, key, or anything that could identify an individual; example values always use generic placeholders (for example "使用者" / "the user", "<你的帳號>" / "<your account>"). Scan once before and once after sharing or pushing (names, accounts, project names, key-like strings); only zero hits count as done. Personal data inside the space stays only in the user's own space and is never written into the blueprint.

## 注意事項（實作坑） / Notes (Implementation Pitfalls)

- 觸控目標 ≥44px；安全區用 `env(safe-area-inset-*)` 避讓，底部操作列不要蓋住內容。
- 外部資料查不到就明說查不到，不要編造數字、連結或地址；連結必須是查證過的真實連結。
- 排程只在有變化時回報（依問卷設定），沒有新資料不要湊數填充。
- 完成後用真瀏覽器手機尺寸實測並驗證正式資料，不要只看 code 或只測沙盒就宣稱完成。

- Touch targets ≥44px; use `env(safe-area-inset-*)` for safe-area avoidance, and do not let the bottom action bar cover content.
- If external data cannot be found, say so plainly; do not invent numbers, links, or addresses; links must be verified real links.
- Schedules report only when something changes (per the questionnaire settings); do not pad with filler when there is no new data.
- When finished, test for real in a browser at phone size and verify the live data; do not claim completion from reading code or testing only in a sandbox.

### 本空間專屬坑 / Space-Specific Pitfalls

- 分數係估算唔係診斷，介面同提醒都要寫明；異常症狀建議求醫，唔好用分數判斷病情。
- HRV 量測唔係連續嘅（手錶間歇量測），30 分鐘檢查可能讀到同一筆舊量測，要顯示量測時間，唔好扮即時。
- 運動、咖啡因、飲酒、病都會拉低 HRV，單次超標唔好過度解讀，睇趨勢。
- 健康資料讀取限制要尊重使用者設定；30 分鐘檢查同原有限制衝突時先問，攞到例外同意先行，例外只限壓力所需欄位。
- 超標提醒設冷卻，唔好每 30 分鐘轟炸；夜晚瞓覺時間可靜音。

- The score is an estimate, not a diagnosis; say so in the interface and in alerts. For abnormal symptoms, advise seeing a doctor; do not judge illness from the score.
- HRV readings are not continuous (the watch measures intermittently), so a 30-minute check may read the same older reading; show the reading time and do not pretend it is live.
- Exercise, caffeine, alcohol, and illness all lower HRV; do not over-interpret a single over-threshold reading — look at trends.
- Respect the user's health-data read limits; if 30-minute checks conflict with an existing limit, ask first and proceed only with an agreed exception, scoped to just the fields the stress score needs.
- Give over-threshold alerts a cooldown so they do not spam every 30 minutes; optionally mute them during sleep hours.

## 重建驗證清單 / Rebuild Verification Checklist

- [ ] 圓環分數、狀態、距超標、量測時間正確顯示 / Ring score, status, points below threshold, and reading time display correctly
- [ ] 今日平均、近 7 天、SDNN、睡眠卡數字同數據一致 / Today average, last 7 days, SDNN, and sleep card numbers match the data
- [ ] 今日走勢紅線 75、近 7 天色塊正確 / Today's trend red line at 75 and last-7-days blocks are correct
- [ ] 30 分鐘檢查排程已建立，≥75 提醒同冷卻驗證 / The 30-minute check schedule is created, and the ≥75 alert plus cooldown are verified
- [ ] 冇數據時空狀態，冇假分數 / Empty state when there is no data, with no fake score
- [ ] 手機版無溢出 / No overflow on mobile
- [ ] 去識別化掃描零命中（姓名、帳號、專案名、金鑰樣字串） / De-identification scan has zero hits (names, accounts, project names, key-like strings)
