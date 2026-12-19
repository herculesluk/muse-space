# 食物熱量記錄藍圖 / Food Calorie Tracker Blueprint

這份藍圖寫給另一個 Muse：照著它建一個屬於你自己的「食物熱量記錄」空間。只給做法，不含任何個人資料、相片或現成餐飲記錄；範例值用通用佔位。

This blueprint is written for another Muse: follow it to build your own "Food Calorie Tracker" space. It gives only the method, with no personal data, photos, or ready-made meal records; example values use generic placeholders.

## 用途 / Purpose

同一餐可影／上載多張相（多選或逐張加，最多 10 張）後先停低確認，唔好即刻分析：顯示相片問使用者「有冇嘢補充先？」，俾佢打補充（例如走甜／正常甜、少飯、只食一半、幾多人分、冇食某樣）或撳快捷選項，亦可重新影／換相／取消；使用者撳確認開始分析，先由 AI 辨認餐點內容，逐項估算食物名稱、份量、熱量（kcal）、蛋白質、碳水化合物、脂肪、糖、鈉同纖維。使用者可以修改份量、刪除誤認項目、補加漏認食物，確認後儲存為一餐（早餐／午餐／晚餐／小食／宵夜）。宵夜係獨立餐類，唔好併入晚餐或小食；儲存前俾使用者揀餐類，可按進食時間建議（例如深夜時段建議宵夜）但以使用者選擇為準，之後可改。宵夜熱量同營養素照計入當日總攝取、卡路里 range 位置、推薦攝取、每週總結同歷史分析，健康評級同其他餐一樣。首頁顯示今日總熱量、每日卡路里 range（按健康活動數據估算，顯示已食落喺 range 邊個位置）、蛋白質進度、三大營養素、餐次記錄同近 7 天走勢；另設 widget，一眼睇今日熱量、蛋白質同最近一餐。空間亦要寫埋推薦使用者應該攝取啲咩：根據今日已食、卡路里 range 剩餘空間、蛋白質同其他營養素缺口，推薦下一餐／餘下時間食咩、份量大約幾多、預計熱量同蛋白質，邊啲要避（例如糖、鈉已高就避甜飲同加工食物），飲品繼續預設走甜。每個禮拜要有飲食總結：嗰個禮拜平均熱量、蛋白質、超 range 日數、營養素趨勢同下星期建議。推薦同總結要跟以往數據分析，唔係齋睇今日：分析歷史記錄（例如近 7／30 日同全部記錄）嘅模式，包括經常超標嘅營養素、蛋白質不足嘅日子、平日／週末差異、餐次時間同最常食食物，據此調整推薦；記錄太少時要明講數據不足，唔好扮有結論。每一餐要加健康評級：按嗰餐營養組成俾 A–E 等級（A 最健康、E 最唔健康）同 0–100 分，寫明加分／扣分理由（例如蛋白質同纖維足、蔬菜多加分；糖、鈉、飽和脂肪、油炸同加工食物多扣分），評級要跟份量修改即時重算，儲存後喺餐次記錄同 widget 最近一餐顯示；評級只係相對參考，唔係醫療判斷。已儲存嘅餐可以改進食日期、時間同餐類（例如將今日誤記嘅一餐改返尋日夜晚／晚餐或宵夜），改完要即時搬去正確日子並重算當日總攝取、卡路里 range 位置、蛋白質進度、近 7 天走勢、推薦攝取、每週總結、歷史分析同 widget，唔好重複計或留喺舊日子。多張相一齊分析合併成一餐，同一樣食物唔同角度唔好重複計；確認步顯示全部縮圖可逐張刪／再加相，儲存後顯示相數同相簿。所有數字係相片估算，誤差可能幾大，唔係醫療或營養診斷。

One meal can have multiple photos (multi-select or add one by one, up to 10); pause for confirmation instead of analysing immediately: show the photo and ask "Anything to add first?", letting the user type a supplement (for example unsweetened / normal sweetness, less rice, ate only half, shared by how many people, did not eat an item) or tap quick options, and also retake / replace the photo / cancel; only when the user confirms to start analysis does AI identify the meal, estimating each item's name, portion, calories (kcal), protein, carbohydrates, fat, sugar, sodium, and fibre. The user can adjust portions, remove misidentified items, add missed foods, and save the confirmed result as a meal (breakfast / lunch / dinner / snack / late-night meal). Late-night meal （宵夜） is its own meal type — do not merge it into dinner or snack; let the user choose the meal type before saving, optionally suggesting late-night based on the eating time (for example during late-night hours) while the user's choice prevails, and allow changing it afterwards. Late-night calories and nutrients count toward the day's totals, calorie-range position, recommended intake, weekly summary, and historical analysis, with the same health grade as other meals. The home page shows today's total calories, a daily calorie range (estimated from health activity data, showing where intake sits within the range), protein progress, macronutrients, meal records, and the last-7-days trend; a widget shows today's calories, protein, and the latest meal at a glance. The space must also state what intake it recommends: based on what was eaten today, the remaining room in the calorie range, and protein and other nutrient gaps, recommend what to eat for the next meal / rest of the day, approximate portions, expected calories and protein, and what to avoid (for example, if sugar or sodium is already high, avoid sweet drinks and processed foods), with drinks still defaulting to unsweetened. Every week there must be a dietary summary: that week's average calories and protein, days over the range, nutrient trends, and suggestions for the next week. Recommendations and summaries must be analysed from historical data, not just today: analyse patterns in past records (for example the last 7 / 30 days and all records), including nutrients that frequently run over, days with insufficient protein, weekday / weekend differences, meal timing, and most frequently eaten foods, and adjust recommendations accordingly; when there are too few records, say plainly that the data is insufficient instead of pretending there is a conclusion. Every meal must carry a health grade: grade A–E (A healthiest, E least healthy) with a 0–100 score based on that meal's nutrient composition, stating the reasons for points gained/lost (for example, enough protein and fibre and plenty of vegetables gain points; high sugar, sodium, saturated fat, fried and processed foods lose points); the grade must recalculate immediately when portions are edited, and after saving it shows on the meal record and the widget's latest meal; the grade is only a relative reference, not a medical judgement. A saved meal's eating date, time, and meal type can be edited (for example, moving a meal mistakenly logged today back to last night as dinner or a late-night meal); after editing it must move to the correct day immediately and recalculate that day's totals, calorie-range position, protein progress, last-7-days trend, recommended intake, weekly summary, historical analysis, and widget, without double-counting or leaving it on the old day. Analyse all photos together as one meal; the same food from different angles must not be counted twice. The confirmation step shows all thumbnails with per-photo delete / add-more, and the saved meal shows the photo count and a gallery. All figures are photo-based estimates with potentially large error, not medical or nutrition diagnosis.

## 製作前先詢問使用者（情境式問卷） / Ask the User First (Scenario Questionnaire)

照藍圖製作前，先詢問下列條件，依回答調整後再開始，不要直接照抄原版。**所有回答都做成可點選的選項按鈕，不要讓使用者打字。一步一步來，不要一次丟全部問題**：第一步先問需求技能要不要學習（選項：「先學習」「不用，直接做」），選完才進下一步；第二步起逐題問設定（每題附預設 ★ 與捷徑「都用預設」），一題選完再問下一題。沒回答的用預設。全部問完彙整成設定摘要給使用者確認，確認後才開工。

Before building from this blueprint, ask about the conditions below, adjust according to the answers, and only then start — do not copy the original as-is. **Make every answer a tappable option button; do not make the user type. Go step by step; do not throw all the questions at once**: first ask whether to learn the required skills (options: "Learn first" / "No, just build it"), and only move on after that choice; from the second step, ask the settings one question at a time (each with a default marked ★ and a shortcut "Use all defaults"), moving to the next question only after one is answered. Use the default for anything unanswered. When all questions are done, summarise the settings for the user to confirm, and start work only after confirmation.

### 通用狀況 / General Situation

1. **你是新手，還是已有類似空間？** ★ 新手照藍圖新建，資料從空開始／已有類似空間 → 追問新建還是改造、資料搬不搬，改造保留資料只改差異。
2. **使用時區與排程時間？** ★ 使用者所在時區、排程放早上／指定其他時間照指定排。
3. **排程回報偏好？** ★ 只報有變化／每次都報／盡量安靜（只在失敗或需決定時報）。
4. **介面語言與風格？** ★ 繁體中文、簡潔／簡體或英文、活潑風格照選調整。
5. **主題色與風格？** ★ 清新綠色加暖色食物感／藍色俐落專業／自訂色，功能不變。
6. **主要用手機還是電腦？** ★ 手機為主（底部導航、拇指熱區、≥44px）／電腦為主（放寬密度，手機版仍可用）。

1. **Are you new to this, or do you already have a similar space?** ★ New: build fresh from the blueprint, starting with empty data / Already have a similar space → ask whether to build new or remodel, and whether to migrate data; remodelling keeps the data and changes only the differences.
2. **Timezone and schedule times?** ★ The user's timezone, schedules in the morning / schedule at another specified time as requested.
3. **Schedule reporting preference?** ★ Report only changes / report every time / stay as quiet as possible (report only on failure or when a decision is needed).
4. **Interface language and style?** ★ Traditional Chinese, concise / Simplified Chinese or English, playful style — adjust as chosen.
5. **Theme colour and style?** ★ Fresh green with warm food tones / blue, sharp and professional / custom colour; functionality unchanged.
6. **Mainly phone or computer?** ★ Phone-first (bottom navigation, thumb zone, ≥44px) / computer-first (relaxed density, phone version still usable).

### 本空間專屬狀況 / Space-Specific Situation

7. **每日目標？** ★ 每日卡路里用一個 range 顯示，按使用者健康活動數據（基礎消耗＋活動消耗／步數）估算每日總消耗再定 range，顯示已食／range 位置同仲可以食幾多，超咗標示；唔係單一上限數字／自訂 range 同蛋白質目標（唔好做醫療建議）。飲品預設走甜（無糖）計，除非使用者講明有糖。
8. **要追蹤邊啲營養素？** ★ 熱量、蛋白質、碳水、脂肪、糖、鈉、纖維／只睇熱量同蛋白質。
9. **相片點處理？** ★ 分析後可保留縮圖方便回顧，使用者可刪／分析完即刪相，只留數字。
10. **Widget 顯示咩？** ★ 今日熱量、蛋白質、最近一餐／只顯示今日熱量同目標進度。
11. **每一餐健康評級？** ★ 每餐顯示 A–E 等級加 0–100 分同加／扣分理由，改份量即時重算／只顯示等級唔顯示分數。
12. **餐類包括宵夜？** ★ 餐類有早餐／午餐／晚餐／小食／宵夜，宵夜獨立一類、可按時間建議但使用者可改，照計入當日總攝取同所有分析／唔分宵夜，併入小食。
13. **改餐次日期時間？** ★ 已儲存餐可改進食日期、時間同餐類，改完即時重算所有統計／唔俾改，要刪咗再入。
14. **推薦、每週總結同歷史分析？** ★ 寫埋推薦攝取（下一餐食咩、份量、避咩），每星期一份總結，推薦跟以往數據（近 7／30 日同全部記錄）分析模式先俾，數據不足明講／只睇今日唔做歷史分析。

7. **Daily targets?** ★ Show daily calories as a range estimated from the user's health activity data (basal + active energy / steps) for total daily expenditure, showing intake position within the range and how much room remains, flagging over-range; not a single cap / custom range and protein target (no medical advice). Drinks default to unsweetened （走甜） unless the user says otherwise.
8. **Which nutrients to track?** ★ Calories, protein, carbohydrates, fat, sugar, sodium, and fibre / calories and protein only.
9. **How are photos handled?** ★ Keep a thumbnail after analysis for review, deletable by the user / delete the photo right after analysis and keep only the numbers.
10. **What does the widget show?** ★ Today's calories, protein, and latest meal / today's calories and target progress only.
11. **Per-meal health grade?** ★ Show an A–E grade plus a 0–100 score with reasons for points gained/lost on every meal, recalculated immediately when portions change / show the grade only, without the score.
12. **Include a late-night meal type?** ★ Meal types are breakfast / lunch / dinner / snack / late-night meal, with late-night as its own type, optionally suggested by time but changeable by the user, counted in the day's totals and all analysis / do not separate late-night meals, merge them into snack.
13. **Edit a meal's date and time?** ★ A saved meal's eating date, time, and meal type can be edited, with all statistics recalculated immediately / no editing; delete and re-enter instead.
14. **Recommendations, weekly summary, and historical analysis?** ★ Include recommended intake (what to eat next, portions, what to avoid), a summary every week, and base recommendations on historical data (last 7 / 30 days and all records) pattern analysis first, saying plainly when data is insufficient / look at today only with no historical analysis.

## 製作時用到的技能（開工前先詢問是否學習） / Skills Used to Build It (Ask Before Starting Whether to Learn Them)

**開工前助理必須先詢問使用者：「要先學習這些需求技能嗎？」並列出清單與用途，用選項按鈕讓使用者選（「先學習」「不用，直接做」）。**選「先學習」：逐一讀技能說明、存成自己的 custom skill，並在製作時實際套用（附「技能→套用在哪→改了什麼」對照），學完才開工。選「不用，直接做」：先講明代價——觸控熱區與安全區可能沒處理好、驗證只看 code 沒實測、細節容易差一截——再照規格製作。

**Before starting, the assistant must first ask the user: "Should I learn these required skills first?" and list them with their purposes, using option buttons for the user to choose ("Learn first" / "No, just build it").** If they choose "Learn first": read each skill description one by one, save them as your own custom skills, and actually apply them while building (with a "skill → where applied → what changed" mapping), finishing the learning before starting work. If they choose "No, just build it": first state the cost — touch targets and safe areas may not be handled well, verification may only look at code without real testing, and details may fall short — then build to the spec.

| 技能 / Skill | 用途 / Purpose |
|---|---|
| mobile-design-system | 手機硬規則：44px 觸控熱區、安全區避讓、底部操作列不蓋內容 / Mobile hard rules: 44px touch targets, safe-area avoidance, bottom action bar must not cover content |
| mobile-app-ui-design | 8 點網格、拇指熱區、60/30/10 配色等行動介面設計律 / Mobile interface design rules such as the 8-point grid, thumb zone, and 60/30/10 colour scheme |
| browser-testing-with-devtools | 真瀏覽器實測：console/network/DOM 證據確認頁面行為 / Real-browser testing: confirm page behaviour with console/network/DOM evidence |
| verify_production_delivery | 正式環境驗證：交付前查正式資料筆數與手機版面 / Production verification: check live data counts and mobile layout before delivery |

## 製作方法（順序） / Build Method (In Order)

1. 飲品預設走甜：分析飲品時預設無糖／走甜計熱量同糖，除非使用者補充講明有糖或正常甜度，介面要標示呢個預設俾使用者改。
2. 定分析流程：使用者影相／上載 → 停喺確認步顯示相片，問有冇補充（文字輸入＋快捷選項，可重新影／換相／取消），唔好一擺相就直接分析 → 使用者確認開始分析 → AI 辨認逐項食物同估算份量（補充內容要傳入分析，例如走甜、少飯、幾多人分、冇食某樣） → 回傳每項熱量、蛋白質、碳水、脂肪、糖、鈉、纖維同信心程度 → 使用者逐項改份量（營養素按比例即時重算）、刪誤認、補漏認 → 確認先儲存。唔好未確認就自動入帳。
2. 份量估算要俾參照：用常見單位（碗、件、克、毫升）同食物大小參照（例如掌心、拳頭），並顯示估算範圍或信心程度，唔好扮精確。
3. 建 fullstack 空間，先寫 actions 再做 UI：影相／上載大按鈕、分析結果逐項卡片、今日總攝取、蛋白質進度條、餐次列表、近 7 天走勢圖、刪除記錄。
4. Widget：細尺寸顯示今日熱量同蛋白質；中／大尺寸加目標進度、最近一餐同近 7 天小圖。撳 widget 入返空間影相記錄。
5. 空狀態引導：未有記錄時顯示點樣影第一餐，唔放假餐飲數字。
6. 推薦攝取：每次儲存一餐後同開首頁時，按今日已食、range 剩餘、蛋白質／纖維等缺口同糖／鈉等已超標項目，生成推薦：下一餐食咩、建議份量、預計熱量同蛋白質、要避嘅嘢；已超 range 就推薦輕食／唔好再加餐，唔好推薦食到爆。
7. 每週總結：每星期固定生成一份（可喺空間睇返過往週次），含平均熱量、平均蛋白質、超 range 日數、營養素平均同趨勢、做得好／要改善同下星期具體建議；嗰個禮拜冇記錄就寫冇記錄，唔湊數。
8. 健康評級：分析結果同每餐記錄都要計 A–E 等級同 0–100 分，計分要透明：蛋白質、纖維、蔬菜／原型食物比例加分，糖、鈉、飽和脂肪、油炸／加工食物同熱量密度扣分；列出主要加分同扣分理由，改份量／刪補項目即時重算，儲存時一齊存低；同一餐唔好俾假精確，分數只作相對比較。
9. 宵夜餐類：餐類選項要有早餐／午餐／晚餐／小食／宵夜；儲存前可按進食時間預選建議（深夜建議宵夜），使用者可改，唔好自動鎖死。宵夜照計入當日總熱量、range 位置、蛋白質進度、推薦攝取、每週總結同歷史分析（包括宵夜次數、平均熱量、常見食物同時間模式），健康評級同 widget 最近一餐都要顯示餐類係宵夜。
10. 改餐次日期時間類型：每餐記錄要有編輯入口，可改進食日期、時間同餐類（早餐／午餐／晚餐／小食／宵夜），亦可提供快捷選項（例如尋日夜晚、今日午餐）；儲存前顯示新日期時間俾使用者確認，唔好改食物項目同營養數字。改完即時更新 dayKey／分組同所有衍生統計，舊日子同新日子都要重算。
11. 歷史數據分析：推薦同每週總結生成前，先讀以往記錄做分析（近 7／30 日同全部），計模式：經常超標營養素、蛋白質不足日數、平日／週末差異、餐次時間、最常食食物同份量趨勢；結論要引用實際數字同記錄日數，記錄太少（例如少過 7 日）要標示數據不足、只俾初步觀察，唔好作結論。

1. Drinks default unsweetened: estimate drink calories and sugar as unsweetened （走甜） unless the user notes sugar/normal sweetness; label this default in the UI so it can be changed.
2. Define the analysis flow: the user takes/uploads a photo → pause on a confirmation step showing the photo and asking for any supplement (text input plus quick options, with retake / replace / cancel); never analyse immediately on upload → the user confirms to start analysis → AI identifies each food item and estimates portions (pass the supplement into the analysis, for example unsweetened, less rice, shared by how many people, did not eat an item) → returns calories, protein, carbohydrates, fat, sugar, sodium, fibre, and a confidence level per item → the user adjusts each portion (nutrients recalculate proportionally in real time), removes misidentifications, and adds missed items → only save after confirmation. Never auto-log before confirmation.
2. Give portion references: use common units (bowls, pieces, grams, millilitres) and size references (for example palm or fist), and show an estimated range or confidence level instead of pretending to be precise.
3. Build a fullstack space, writing the actions before the UI: a large take/upload photo button, per-item analysis cards, today's total intake, a protein progress bar, the meal list, a last-7-days trend chart, and record deletion.
4. Widget: the small size shows today's calories and protein; medium/large sizes add target progress, the latest meal, and a small last-7-days chart. Tapping the widget opens the space to log a meal.
5. Empty-state guidance: before any record exists, show how to photograph the first meal; never show fake meal numbers.
6. Recommended intake: after each meal is saved and when the home page opens, generate a recommendation from today's intake, remaining range room, protein / fibre and other gaps, and sugar / sodium or other items already over: what to eat next, suggested portions, expected calories and protein, and what to avoid; if already over the range, recommend eating lightly / not adding another meal instead of recommending eating past the limit.
7. Weekly summary: generate one on a fixed weekly cadence (past weeks viewable in the space), covering average calories, average protein, days over the range, nutrient averages and trends, what went well / what to improve, and concrete suggestions for the next week; if that week has no records, say so instead of padding.
8. Health grade: analysis results and every meal record must compute an A–E grade and a 0–100 score with transparent scoring: protein, fibre, and vegetable / whole-food proportion gain points; sugar, sodium, saturated fat, fried / processed foods, and calorie density lose points; list the main reasons for points gained and lost, recalculate immediately on portion edits / item removal or addition, and store it with the meal when saving; do not give false precision for a single meal — the score is only for relative comparison.
9. Late-night meal type: meal-type options must include breakfast / lunch / dinner / snack / late-night meal; before saving, a type may be pre-suggested from the eating time (late-night hours suggest late-night meal), but the user can change it — never lock it automatically. Late-night meals count toward the day's total calories, range position, protein progress, recommended intake, weekly summary, and historical analysis (including late-night frequency, average calories, common foods, and timing patterns), and both the health grade and the widget's latest meal must show the meal type as late-night.
10. Edit meal date, time, and type: every meal record needs an edit entry to change its eating date, time, and meal type (breakfast / lunch / dinner / snack / late-night meal), optionally with shortcuts (for example last night, today lunch); show the new date and time for confirmation before saving, without changing food items or nutrient figures. After saving, immediately update the day grouping and all derived statistics, recalculating both the old and new days.
11. Historical data analysis: before generating recommendations and the weekly summary, first read past records and analyse them (last 7 / 30 days and all records) for patterns: nutrients frequently over, days with insufficient protein, weekday / weekend differences, meal timing, most frequently eaten foods, and portion trends; conclusions must cite actual figures and the number of recorded days, and with too few records (for example fewer than 7 days) label the data insufficient and give only preliminary observations, not conclusions.

## 資料模型 / Data Model

### meals（餐次記錄） / meals (Meal Records)

| 欄位 / Field | 型別 / Type | 說明 / Description |
|---|---|---|
| id | string | 記錄編號 / Record ID |
| eatenAt | string | 進食日期時間；已儲存後可改，改完即時重算分組同統計 / Date and time eaten; editable after saving, with grouping and statistics recalculated immediately |
| mealType | string | 早餐／午餐／晚餐／小食／宵夜（lateNight）；可按時間建議、儲存後可連同日期時間一齊改 / Breakfast / lunch / dinner / snack / late-night meal (lateNight); may be suggested by time and edited after saving together with the date and time |
| items | array | 逐項食物：名稱、份量、單位、熱量、蛋白質、碳水、脂肪、糖、鈉、纖維、信心程度 / Per-item foods: name, portion, unit, calories, protein, carbohydrates, fat, sugar, sodium, fibre, confidence |
| totals | object | 全餐總熱量同各營養素 / Whole-meal totals for calories and each nutrient |
| photoThumb | string（可選） | 相片縮圖（依問卷設定保留或唔保留） / Photo thumbnail (kept or not, per questionnaire setting) |
| note | string（可選） | 使用者備註 / User note |
| healthGrade | object | 健康評級：grade（A–E）、score（0–100）、reasons（加分／扣分理由陣列）；改份量即時重算，儲存時一齊存 / Health grade: grade (A–E), score (0–100), reasons (array of points gained/lost); recalculated immediately on portion edits and stored with the meal |

Actions：`addmeal`（確認後儲存一餐）、`listmeals`（餐次列表）、`deletemeal`（刪除記錄）、`editmeal`／`updatemeal`（改已儲存餐嘅進食日期、時間同餐類，唔改食物營養，改完重算統計）、`dailysummary`（今日總攝取、蛋白質進度、近 7 天走勢，供首頁同 widget 用）、`recommendedintake`（按今日缺口同歷史模式推薦下一餐攝取咩、份量同要避嘅嘢）、`weeklysummary`（每星期總結：平均熱量／蛋白質、超 range 日數、趨勢、下星期建議，可查過往週次）、`healthgrade`（按一餐營養組成計 A–E 等級、0–100 分同加／扣分理由，改份量即時重算）、`historyanalysis`（以往數據分析：近 7／30 日同全部記錄嘅營養素、餐次時間、常食食物等模式，附記錄日數同數據是否足夠）。

Actions: `addmeal` (save a confirmed meal), `listmeals` (meal list), `deletemeal` (delete a record), `editmeal`/`updatemeal` (edit a saved meal's eating date, time, and meal type without changing its foods or nutrients, recalculating statistics afterwards), `dailysummary` (today's totals, protein progress, and last-7-days trend, for the home page and widget), `recommendedintake` (recommend what to eat next, portions, and what to avoid, from today's gaps and historical patterns), `weeklysummary` (weekly summary: average calories / protein, days over the range, trends, next-week suggestions, with past weeks viewable), `healthgrade` (compute an A–E grade, 0–100 score, and reasons for points gained/lost from a meal's nutrient composition, recalculated immediately on portion edits), `historyanalysis` (historical data analysis: nutrient, meal-timing, and frequent-food patterns over the last 7 / 30 days and all records, with recorded-day count and whether the data is sufficient).

## 功能規格 / Feature Specification

- 影相／上載後先確認補充：顯示相片問「有冇嘢補充先？」，可打補充或撳快捷選項（走甜、少飯、只食一半、幾多人分等），可重新影／換相／取消，確認先開始分析；分析失敗或睇唔到食物時相片留喺確認步，可補充再試。
- 影相／上載分析：逐項食物、份量、熱量、蛋白質、碳水、脂肪、糖、鈉、纖維、信心程度。
- 份量可改，營養素按比例即時重算；可刪誤認項目、補加漏認食物；確認先儲存。
- 今日總熱量、每日卡路里 range（健康活動數據估算，低過／入面／超咗標示）、蛋白質進度、三大營養素、餐次記錄（早餐／午餐／晚餐／小食／宵夜，宵夜獨立顯示同可篩選）、刪除記錄。飲品預設走甜。宵夜照計入當日總攝取同所有分析，唔好漏計或重複計。
- 改餐次日期時間類型：已儲存餐可改進食日期、時間同餐類（連快捷選項如尋日夜晚），確認先儲存；改完即時搬去正確日子，重算舊／新日子總攝取、range 位置、蛋白質、走勢、推薦、每週總結、歷史分析同 widget，唔重複計。
- 近 7 天熱量同蛋白質走勢。
- 每一餐健康評級：A–E 等級加 0–100 分，寫明加分／扣分理由，改份量即時重算；餐次記錄同 widget 最近一餐都顯示等級。
- 推薦攝取：寫明下一餐／餘下時間應該攝取啲咩、建議份量、預計熱量同蛋白質、要避嘅嘢，理由要連到今日缺口（例如蛋白質仲差幾多、糖／鈉已超）。
- 每週總結：每星期一份，平均熱量／蛋白質、超 range 日數、營養素趨勢、做得好／要改善、下星期建議；過往週次可回顧。
- 歷史數據分析：推薦同總結跟以往數據（近 7／30 日同全部記錄）分析模式先俾，引用實際數字同記錄日數；數據不足明講，唔作結論。
- Widget：今日熱量、蛋白質、最近一餐（中／大尺寸加進度同走勢小圖），撳入空間。
- 標明係相片估算、誤差可能大；冇記錄顯示空狀態，唔用假數字。

- Confirm supplements after photo upload: show the photo and ask "Anything to add first?"; the user can type a supplement or tap quick options (unsweetened, less rice, ate only half, shared by how many, etc.), retake / replace / cancel, and analysis starts only after confirmation; if analysis fails or no food is seen, the photo stays on the confirmation step so the user can add a supplement and retry.
- Photo analysis: per-item foods, portions, calories, protein, carbohydrates, fat, sugar, sodium, fibre, and confidence.
- Editable portions with proportional real-time nutrient recalculation; remove misidentified items and add missed foods; save only after confirmation.
- Today's total calories, daily calorie range (from health activity data; below/within/over flagged), protein progress, macronutrients, meal records (breakfast / lunch / dinner / snack / late-night meal, with late-night shown separately and filterable), and record deletion. Drinks default unsweetened. Late-night meals count toward the day's totals and all analysis — never omit or double-count them.
- Edit meal date, time, and type: a saved meal's eating date, time, and meal type can be edited (with shortcuts such as last night), saving only after confirmation; it then moves to the correct day immediately, recalculating old/new day totals, range position, protein, trend, recommendations, weekly summary, historical analysis, and widget, with no double-counting.
- Last-7-days calorie and protein trend.
- Per-meal health grade: an A–E grade plus a 0–100 score with stated reasons for points gained/lost, recalculated immediately on portion edits; the grade shows on meal records and the widget's latest meal.
- Recommended intake: state what to eat for the next meal / rest of the day, suggested portions, expected calories and protein, and what to avoid, with reasons tied to today's gaps (for example how much protein is still short, or sugar / sodium already over).
- Weekly summary: one every week, with average calories / protein, days over the range, nutrient trends, what went well / what to improve, and next-week suggestions; past weeks can be reviewed.
- Historical data analysis: recommendations and summaries are based on analysing historical data first (last 7 / 30 days and all records), citing actual figures and recorded-day counts; say plainly when data is insufficient and draw no conclusion.
- Widget: today's calories, protein, and latest meal (medium/large sizes add progress and a small trend chart), tapping opens the space.
- Label figures as photo-based estimates with potentially large error; show an empty state when there are no records, never fake numbers.

## 視覺風格 / Visual Style

- 白／淺底、白卡髮絲邊框，減少大色塊同陰影，降低文字密度，手機層次清楚；主題色只作小面積標籤／主要按鈕。
- White/light background with white cards and hairline borders; minimise large colour blocks and shadows, reduce text density, and keep a clear mobile hierarchy. Use the theme colour only for small labels and primary buttons.

## 助理維護排程 / Assistant Maintenance Schedule

| 項目 / Item | 頻率 / Frequency | 做什麼 / What to Do |
|---|---|---|
| 每日更新 / Daily update | 每晚 23:45 / Every night 23:45 | 讀當日健康活動數據更新每日卡路里 range 同今日攝取位置；只讀一次，配合健康資料讀取限制 / Read that day's health activity data once to update the daily calorie range and intake position, respecting health-data read limits |
| 每日小結（可選） / Daily summary (optional) | 每晚 / Every evening | 依問卷回報偏好，send 今日總熱量同蛋白質；冇記錄就唔好湊數 / Per the reporting preference, send today's total calories and protein; do not pad when nothing was logged |
| 每週總結 / Weekly summary | 每星期一次（固定日子） / Once a week (fixed day) | 生成嗰個禮拜總結：平均熱量／蛋白質、超 range 日數、營養素趨勢、跟以往數據分析模式、下星期建議；依回報偏好通知，冇記錄唔湊數，唔做醫療判斷 / Generate that week's summary: average calories / protein, days over the range, nutrient trends, pattern analysis from historical data, and next-week suggestions; notify per the reporting preference, do not pad when nothing was logged, and make no medical judgement |

## 去識別化要求 / De-identification Requirements

藍圖永遠不含個人資訊：不得出現使用者姓名、帳號、個人專案名、金鑰、食物相片或任何可識別個人的內容；範例值一律用通用佔位（例如「使用者」「<你的帳號>」）。分享或 push 前後各掃描一次（姓名、帳號、專案名、金鑰樣字串），零命中才算完成。空間內的個人資料同相片只留在使用者自己的空間，永不寫進藍圖。

The blueprint must never contain personal information: no user name, account, personal project name, key, food photo, or anything that could identify an individual; example values always use generic placeholders (for example "使用者" / "the user", "<你的帳號>" / "<your account>"). Scan once before and once after sharing or pushing (names, accounts, project names, key-like strings); only zero hits count as done. Personal data and photos inside the space stay only in the user's own space and are never written into the blueprint.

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

- 相片估算誤差大：隱藏嘅油、醬汁、糖、飲品同份量深度都睇唔到，要顯示信心程度同估算範圍，唔好俾假精確感。
- 混合菜式（例如炒飯、咖喱、火鍋）逐項拆解容易漏，俾使用者補加同改名。
- 營養目標由使用者自己定；助理唔好代定醫療目標，異常情況建議諮詢專業人士。
- 相片私隱：依問卷設定決定保留縮圖定分析完即刪，刪除記錄要連相一齊刪。
- 唔好一上載相就自動分析：必須先俾使用者確認補充先，否則走甜、份量、幾多人分等關鍵資訊會漏，估算更唔準又要重做。
- 同一餐唔好重複入帳：儲存後鎖定該次分析，重新分析要開新記錄。
- 推薦唔好同今日數據打架：已超 range／糖鈉已高時唔好再推薦高熱量、甜飲或加工食物；推薦份量要計入剩餘空間。
- 健康評級唔好扮醫療結論：分數係按估算營養計嘅相對參考，理由要講得出邊啲食物／營養素加扣分，唔好淨係俾個字母；評級唔好用嚟羞辱使用者，語氣中性。
- 宵夜唔好自動歸類錯：按時間建議餐類只係預選，使用者改咗就跟使用者；跨午夜進食要跟實際進食日期時間入帳同顯示，唔好因為係宵夜就擅自搬去前一日或重複計入兩日。
- 改日期唔好只改顯示：eatenAt、dayKey／分組、餐類同所有衍生統計要一齊更新；跨午夜改去尋日夜晚時要跟使用者揀嘅實際日期時間，唔好自動再搬一日。改錯要俾使用者再改返，唔使刪餐重入。
- 歷史分析唔好過度解讀：記錄日數少、缺餐（冇影相嗰餐唔等於冇食）都會令平均失真，要標示記錄覆蓋率，唔好將估算講成事實或醫療結論。

- Photo estimates have large error: hidden oil, sauces, sugar, drinks, and portion depth are invisible, so show confidence and an estimated range instead of false precision.
- Mixed dishes (for example fried rice, curry, hotpot) are easy to under-break-down; let the user add items and rename them.
- Nutrition targets are set by the user; the assistant must not set medical targets for them, and should suggest professional advice for abnormal situations.
- Photo privacy: keep thumbnails or delete after analysis per the questionnaire setting, and delete the photo together with its record.
- Do not auto-analyse as soon as a photo is uploaded: the user must confirm any supplement first, otherwise key facts such as sweetness, portion, and sharing are missed, making estimates less accurate and forcing a redo.
- Do not double-log the same meal: lock an analysis once saved, and start a new record for a re-analysis.
- Recommendations must not contradict today's data: when already over the range or sugar/sodium is high, do not recommend high-calorie food, sweet drinks, or processed food; recommended portions must fit the remaining room.
- Do not present the health grade as a medical conclusion: the score is a relative reference computed from estimated nutrients, and the reasons must name which foods/nutrients gained or lost points instead of showing only a letter; do not use the grade to shame the user — keep the tone neutral.
- Do not misclassify late-night meals automatically: a time-based meal-type suggestion is only a pre-selection, and the user's change prevails; meals eaten across midnight are logged and shown by their actual eating date and time — do not move them to the previous day just because they are late-night meals, and do not count them in two days.
- Editing the date must not change only the display: eatenAt, day grouping, meal type, and all derived statistics must update together; when moving a meal across midnight to last night, follow the actual date and time the user chose and do not shift it another day automatically. Let the user edit it back if wrong instead of deleting and re-entering the meal.
- Do not over-interpret historical analysis: few recorded days and missing meals (a meal not photographed does not mean not eaten) distort averages, so label record coverage and do not present estimates as facts or medical conclusions.

## 重建驗證清單 / Rebuild Verification Checklist

- [ ] 影相／上載後先停喺確認步問補充，唔會即刻分析；確認後先分析，補充內容有傳入分析 / After taking/uploading a photo, the flow pauses on the confirmation step asking for supplements and does not analyse immediately; analysis starts only after confirmation, with the supplement passed into it
- [ ] 影相／上載後逐項分析正確顯示，含熱量、蛋白質同其他營養素 / Photo analysis displays per-item results correctly, including calories, protein, and other nutrients
- [ ] 改份量後營養素按比例重算，刪／補項目正常 / Portion edits recalculate nutrients proportionally; removing/adding items works
- [ ] 確認先儲存，今日總攝取、卡路里 range 位置同蛋白質進度正確；飲品預設走甜 / Saving happens only after confirmation; today's totals, calorie-range position, and protein progress are correct; drinks default unsweetened
- [ ] 已儲存餐可改進食日期、時間同餐類（例如今日改尋日夜晚），改完正確搬日、舊／新日子統計同 widget 即時重算、唔重複計 / A saved meal's eating date, time, and meal type can be edited (for example today to last night); it moves to the correct day, old/new day statistics and the widget recalculate immediately, with no double-counting
- [ ] 近 7 天走勢同餐次記錄一致，刪除記錄正常 / Last-7-days trend matches meal records; record deletion works
- [ ] 餐類有宵夜並獨立顯示／可篩選，可按時間建議但使用者可改；宵夜計入當日總攝取、推薦、每週總結同歷史分析，跨午夜唔重複計 / Late-night meal is its own meal type, shown separately and filterable, optionally suggested by time but changeable by the user; it counts toward the day's totals, recommendations, weekly summary, and historical analysis, with no double-counting across midnight
- [ ] 每一餐有 A–E 健康評級、0–100 分同加／扣分理由，改份量即時重算，餐次記錄同 widget 顯示一致 / Every meal has an A–E health grade, a 0–100 score, and reasons for points gained/lost, recalculated immediately on portion edits, shown consistently on meal records and the widget
- [ ] 推薦攝取有寫下一餐食咩、份量、預計熱量／蛋白質同要避嘅嘢，同今日缺口一致 / Recommended intake states what to eat next, portions, expected calories/protein, and what to avoid, consistent with today's gaps
- [ ] 每週總結按星期生成，平均、超 range 日數、趨勢、下星期建議齊，過往週次可睇 / Weekly summary is generated weekly with averages, days over the range, trends, and next-week suggestions, and past weeks are viewable
- [ ] 推薦同總結有跟以往數據分析（引用數字同記錄日數），數據不足時明講唔作結論 / Recommendations and summaries analyse historical data first (citing figures and recorded-day counts), and say plainly when data is insufficient without drawing conclusions
- [ ] Widget 今日熱量、蛋白質、最近一餐正確，撳入空間 / Widget shows today's calories, protein, and latest meal correctly and opens the space
- [ ] 冇記錄時空狀態，冇假數字；估算誤差提示存在 / Empty state with no records and no fake numbers; estimate-error notice is present
- [ ] 手機版無溢出 / No overflow on mobile
- [ ] 去識別化掃描零命中（姓名、帳號、專案名、金鑰樣字串） / De-identification scan has zero hits (names, accounts, project names, key-like strings)
