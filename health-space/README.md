# 健康空間藍圖 / Health Space Blueprint

這份藍圖寫給另一個 Muse：照著它建一個屬於你自己的「健康空間」空間。只給做法，不含任何個人資料或現成內容；範例值用通用佔位。

This blueprint is written for another Muse: follow it to build your own "Health Space". It gives only the method, with no personal data or ready-made content; example values use generic placeholders.

## 用途 / Purpose

把健康數據整理成趨勢儀表板：平日睡眠對目標、逐月睡眠圖、平日與週末對比、活動量、恢復指標（靜息心率、HRV、血氧、呼吸），加每週跟進紀錄與小目標。只保留趨勢結論，不保存原始醫療紀錄；不作診斷。

Organise health data into a trends dashboard: weekday sleep against target, a month-by-month sleep chart, weekday vs. weekend comparison, activity level, and recovery metrics (resting heart rate, HRV, blood oxygen, respiration), plus weekly follow-up records and small goals. Keep only trend conclusions, not raw medical records; do not make diagnoses.

## 製作前先詢問使用者（情境式問卷） / Ask the User First (Scenario Questionnaire)

照藍圖製作前，先詢問下列條件，依回答調整後再開始，不要直接照抄原版。**所有回答都做成可點選的選項按鈕，不要讓使用者打字。一步一步來，不要一次丟全部問題**：第一步先問需求技能要不要學習（選項：「先學習」「不用，直接做」），選完才進下一步；第二步起逐題問設定（每題附預設 ★ 與捷徑「都用預設」），一題選完再問下一題。沒回答的用預設。全部問完彙整成設定摘要給使用者確認，確認後才開工。

Before building from this blueprint, ask about the conditions below, adjust according to the answers, and only then start — do not copy the original as-is. **Make every answer a tappable option button; do not make the user type. Go step by step; do not throw all the questions at once**: first ask whether to learn the required skills (options: "Learn first" / "No, just build it"), and only move on after that choice; from the second step, ask the settings one question at a time (each with a default marked ★ and a shortcut "Use all defaults"), moving to the next question only after one is answered. Use the default for anything unanswered. When all questions are done, summarise the settings for the user to confirm, and start work only after confirmation.

### 通用狀況 / General Situation

1. **你是新手，還是已有類似空間？** ★ 新手照藍圖新建，資料從空開始／已有類似空間 → 追問新建還是改造、資料搬不搬，改造保留資料只改差異。
2. **使用時區與排程時間？** ★ 使用者所在時區、排程放早上／指定其他時間照指定排。
3. **排程回報偏好？** ★ 只報有變化／每次都報／盡量安靜（只在失敗或需決定時報）。
4. **介面語言與風格？** ★ 繁體中文、簡潔／簡體或英文、活潑風格照選調整。
5. **主題色與風格？** ★ 藍色俐落專業／粉紅圓角可愛／綠色清爽／自訂色，功能不變。
6. **主要用手機還是電腦？** ★ 手機為主（底部導航、拇指熱區、≥44px）／電腦為主（放寬密度，手機版仍可用）。

1. **Are you new to this, or do you already have a similar space?** ★ New: build fresh from the blueprint, starting with empty data / Already have a similar space → ask whether to build new or remodel, and whether to migrate data; remodelling keeps the data and changes only the differences.
2. **Timezone and schedule times?** ★ The user's timezone, schedules in the morning / schedule at another specified time as requested.
3. **Schedule reporting preference?** ★ Report only changes / report every time / stay as quiet as possible (report only on failure or when a decision is needed).
4. **Interface language and style?** ★ Traditional Chinese, concise / Simplified Chinese or English, playful style — adjust as chosen.
5. **Theme colour and style?** ★ Blue, sharp and professional / pink, rounded and cute / green and fresh / custom colour; functionality unchanged.
6. **Mainly phone or computer?** ★ Phone-first (bottom navigation, thumb zone, ≥44px) / computer-first (relaxed density, phone version still usable).

### 本空間專屬狀況 / Space-Specific Situation

7. **數據來源？** ★ 手機健康 App 同步／手動輸入。
8. **跟進頻率？** ★ 每週一次報告並記錄／每月一次。
9. **讀取限制？** ★ 每日早晚各讀一次／不限（尊重使用者設定）。

7. **Data source?** ★ Phone health app sync / manual entry.
8. **Follow-up frequency?** ★ Weekly report and record / monthly.
9. **Read limits?** ★ Read once each morning and evening / unlimited (respect the user's setting).

## 製作時用到的技能（開工前先詢問是否學習） / Skills Used to Build It (Ask Before Starting Whether to Learn Them)

**開工前助理必須先詢問使用者：「要先學習這些需求技能嗎？」並列出清單與用途，用選項按鈕讓使用者選（「先學習」「不用，直接做」）。**選「先學習」：逐一讀 SKILL.md、存成自己的 custom skill，並在製作時實際套用（附「技能→套用在哪→改了什麼」對照），學完才開工。選「不用，直接做」：先講明代價——觸控熱區與安全區可能沒處理好、驗證只看 code 沒實測、細節容易差一截——再照規格製作。

**Before starting, the assistant must ask the user: "Should I learn these required skills first?" and list them with their purposes, using option buttons for the user to choose ("Learn first" / "No, just build it").** If they choose "Learn first": read each SKILL.md one by one, save them as your own custom skills, and actually apply them while building (with a "skill → where applied → what changed" mapping), finishing the learning before starting work. If they choose "No, just build it": first state the cost — touch targets and safe areas may not be handled well, verification may only look at code without real testing, and details may fall short — then build to the spec.

| 技能 / Skill | 用途 / Purpose | 連結 / Link |
|---|---|---|
| mobile-design-system | 手機硬規則：44px 觸控熱區、安全區避讓、底部操作列不蓋內容 / Mobile hard rules: 44px touch targets, safe-area avoidance, bottom action bar must not cover content | https://raw.githubusercontent.com/chars-muse/muse-skills/main/mobile-design-system/SKILL.md |
| mobile-app-ui-design | 8 點網格、拇指熱區、60/30/10 配色等行動介面設計律 / Mobile interface design rules such as the 8-point grid, thumb zone, and 60/30/10 colour scheme | https://raw.githubusercontent.com/chars-muse/muse-skills/main/mobile-app-ui-design/SKILL.md |
| browser-testing-with-devtools | 真瀏覽器實測：console/network/DOM 證據確認頁面行為 / Real-browser testing: confirm page behaviour with console/network/DOM evidence | https://raw.githubusercontent.com/chars-muse/muse-skills/main/browser-testing-with-devtools/SKILL.md |
| verify_production_delivery | 正式環境驗證：交付前查正式資料筆數與手機版面 / Production verification: check live data counts and mobile layout before delivery | https://raw.githubusercontent.com/chars-muse/muse-skills/main/verify_production_delivery/SKILL.md |

## 製作方法（順序） / Build Method (In Order)

1. 先做完整歷史分析：確認數據覆蓋範圍與缺口（裝置更換會令記錄完整度改變，要註明），找出主要模式（例如平日睡眠不足）。
2. 建 fullstack 空間：夜空 hero 顯示平日睡眠大數字與目標進度、步數／心率／下次報告小卡。
3. 圖表：逐月睡眠柱圖連目標線、平日對週末對比、活動趨勢、恢復指標卡、短睡與足夠睡眠的次日指標對比（註明相關不等於因果）。
4. 目標與行動清單；每週跟進區可加／改／刪紀錄（睡眠、步數、運動、靜息心率、HRV、備註）。
5. 每週排程讀最近 14 日數據，比較本週與上週，寫簡短報告並把紀錄寫入空間；同步缺口先補同步再解讀。
6. 主畫面小工具顯示睡眠進度與近期步數心率。

1. First do a full-history analysis: confirm data coverage and gaps (device changes alter record completeness — note this), and identify the main patterns (for example, insufficient weekday sleep).
2. Build a fullstack space: a night-sky hero showing the weekday sleep big number and target progress, plus small cards for steps / heart rate / next report.
3. Charts: monthly sleep bar chart with target line, weekday vs. weekend comparison, activity trend, recovery metric cards, and next-day metrics after short vs. sufficient sleep (note that correlation is not causation).
4. Goals and action list; a weekly follow-up section where records can be added / edited / deleted (sleep, steps, exercise, resting heart rate, HRV, notes).
5. A weekly schedule reads the last 14 days of data, compares this week with last week, writes a short report, and writes the record into the space; fill sync gaps before interpreting.
6. A home-screen widget showing sleep progress and recent steps and heart rate.

## 資料模型 / Data Model

### check_ins（每週紀錄） / check_ins (weekly records)

| 欄位 / Field | 型別 / Type | 說明 / Description |
|---|---|---|
| date | string | 紀錄日期 / Record date |
| weekdaySleepH | number | 平日平均睡眠（小時） / Average weekday sleep (hours) |
| stepsAvg | number | 平均步數 / Average steps |
| exerciseMin | number | 運動分鐘 / Exercise minutes |
| restingHr / hrv | number | 靜息心率／HRV / Resting heart rate / HRV |
| note | string | 本週小目標與備註 / This week's small goal and notes |

### baseline（基線，建置時寫入） / baseline (baseline, written at build time)

| 欄位 / Field | 型別 / Type | 說明 / Description |
|---|---|---|
| monthlySleep | array | 逐月平均睡眠 / Average sleep by month |
| weekdayVsWeekend | object | 平日週末對比 / Weekday vs. weekend comparison |
| recovery | object | 恢復指標基線 / Recovery metric baselines |
| coverageNote | string | 數據覆蓋與裝置 caveat / Data coverage and device caveat |

## 功能規格 / Feature Specification

- 睡眠目標進度一眼看清。
- 逐月圖、平日週末對比、恢復指標。
- 每週紀錄增刪改，下次報告日期顯示。
- 趨勢解讀附 caveat，不作診斷。
- 小工具速覽。

- Sleep target progress clear at a glance.
- Monthly chart, weekday/weekend comparison, recovery metrics.
- Weekly records can be added, edited, and deleted; next report date shown.
- Trend interpretations carry caveats; no diagnoses.
- Widget quick view.

## 視覺風格 / Visual Style

- 白／淺底、白卡髮絲邊框，減少大色塊同陰影，降低文字密度，手機層次清楚；主題色只作小面積標籤／主要按鈕。
- White/light background with white cards and hairline borders; minimise large colour blocks and shadows, reduce text density, and keep a clear mobile hierarchy. Use the theme colour only for small labels and primary buttons.

## 助理維護排程 / Assistant Maintenance Schedule

| 項目 / Item | 頻率 / Frequency | 做什麼 / What to do |
|---|---|---|
| 健康跟進 / Health follow-up | 每週固定晚上 / Fixed evening each week | 讀 14 日數據比較，報告並寫入紀錄；守讀取次數限制 / Read 14 days of data and compare, report and write the record; respect read-count limits |
| 基線更新 / Baseline update | 每季 / Quarterly | 更新逐月圖與基線 / Update the monthly chart and baseline |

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
- After finishing, test for real in a browser at phone size and verify the live data; do not claim completion from reading code or testing only in a sandbox.

### 本空間專屬坑 / Space-Specific Pitfalls

- 單日數字不要過度解讀，看趨勢。
- 裝置更換令步數等記錄變完整，趨勢要註明可能係裝置因素。
- 不保存原始醫療紀錄，只留趨勢結論；異常症狀建議求醫，不診斷。

- Do not over-interpret single-day numbers; look at trends.
- Device changes make records such as steps more complete; note in trends that this may be a device effect.
- Do not store raw medical records, only trend conclusions; for abnormal symptoms, advise seeing a doctor — do not diagnose.

## 重建驗證清單 / Rebuild Verification Checklist

- [ ] 圖表數字與分析一致 / Chart numbers match the analysis
- [ ] 紀錄增刪改正常並持久 / Record add/edit/delete works and persists
- [ ] 目標進度計算正確 / Target progress is calculated correctly
- [ ] 小工具顯示正確 / Widget displays correctly
- [ ] 手機版無溢出 / No overflow on mobile
- [ ] 去識別化掃描零命中（姓名、帳號、專案名、金鑰樣字串） / De-identification scan has zero hits (names, accounts, project names, key-like strings)
- [ ] 維護排程已建立並驗證下次運行時間 / Maintenance schedule is created and its next run time verified
