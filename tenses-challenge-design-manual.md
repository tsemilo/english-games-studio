# Tenses Challenge — 題庫設計與校對規範手冊（給 Gemini 參考專用）

> 本手冊完整記錄 [tenses-challenge.html](./tenses-challenge.html) 內 7 大英文時態題庫（[tenses-challenge-question-bank.xlsx](./tenses-challenge-question-bank.xlsx)，目前共 **152 題**）的設計標準、時間提示字（Time Indicators）、句型比例、難度分級與干擾項規則。
> **給 Gemini 的最高原則**：檢視或新增任何題目時，必須 **100% 遵守以下欄位格式、時態規則與難度標準**，不得自行發明新代碼、更改標題列，或製造任何「兩個選項都說得通」的爭議題。

---

## 一、整體設計原則

1. **對象與語境**：貼近香港小學生（P.2–P.6）日常生活情境（學校、家人、寵物、海洋公園、迪士尼、食物、運動、天氣等），句子簡短自然、字彙淺白。
2. **句型黃金比例**：每個時態預設遵循 **70% 肯定（`aff`）／ 20% 否定（`neg`）／ 10% 疑問（`q`）**。
   - 20 題時態基準：`14 aff` / `4 neg` / `2 q`
   - 24 題時態基準（含高階陷阱／動詞三態加強）：`18 aff` / `4 neg` / `2 q`
3. **唯一正解原則（零歧義）**：
   - 每題必須包含明確線索詞，用方括號 `[...]` 標示。
   - 3 個干擾項 `d1`, `d2`, `d3` **必須全部明確錯誤**（時態錯誤、主詞動詞不一致、拼字錯誤如 `buyed`/`eated`/`stoped`、或助動詞結構錯誤如 `didn't went`）。
   - **禁止** `a` 與任何 `d` 重複，也**禁止**把「同一句也算合理」的時態當成干擾項。
4. **面對學生的提示語言（`c` 欄）**：
   - 遊戲內為**全英文、簡淺易明**提示，避免艱深文法術語（例如用 `"Feeling words like 'like' usually do NOT use -ing!"`，不用長篇語言學解釋）。

---

## 二、Excel 欄位格式硬規則（`Questions` 分頁）

**切勿修改第一列標題名稱：**

| 欄位 | 必填 | 格式與規則 | 範例 |
| :--- | :---: | :--- | :--- |
| `id` | 是 | 流水編號（匯回時會自動重編） | `1`, `2`, `3` |
| `t` | 是 | 時態代碼（只能使用第三節列出的 7 個精確英文代碼） | `simple_past` |
| `s` | 是 | 英文句子。**線索詞必須用 `[...]` 框起來**；**填空處必須用 3 個底線 `___`**。疑問句用兩個 `___`。 | `[Last week], we ___ apples on a farm.` |
| `b` | 是 | 題目顯示的動詞原形提示。否定句必須寫成 **`not / <verb>`**（斜線前後各一格空格）。 | `pick`、`not / forget`、`be` |
| `a` | 是 | 唯一正確答案。疑問句雙空格時，**必須用 ` … `（空格 + 全形刪節號 `…` + 空格）**分隔前後兩段。 | `picked`、`didn't forget`、`Did … finish` |
| `d1`, `d2`, `d3` | 是 | 3 個錯誤選項（干擾項）。疑問句雙空格一樣要使用 ` … `。 | `pick`、`picks`、`are picking` |
| `k` | 是 | 句型代碼，只接受：`aff`（肯定）、`neg`（否定）、`q`（疑問） | `aff` / `neg` / `q` |
| `lvl` | 是 | 難度等級，只接受數字：`1`（簡單）、`2`（中等）、`3`（挑戰／陷阱） | `1` / `2` / `3` |
| `c` | 選填 | 自訂學生提示句（英文短句）。只在陷阱題、動詞三態對比題、`when`/`while` 題填寫；一般題留空。 | `go → went (Past) → gone (Perfect). "Yesterday" needs went!` |
| `show` | 選填 | 若 `s` 欄已有完整動詞、或希望題目顯示更自然的句子位置時，覆蓋顯示給學生的句子。**一般題留空。** | `We ___ in Hong Kong [since 2018].` |
| `tiText` | 選填 | 搭配 `show` 使用，指定提示功能高亮的關鍵字文字（不加方括號）。一般題留空。 | `since 2018` |
| `blankText` | 選填 | 答對後填入空白處的覆蓋文字（僅少數特殊詞序題使用）。一般題留空。 | `has never eaten` |
| `review_note` | 選填 | 給老師檢閱的修改紀錄或備註（不會進入遊戲）。 | `Fixed distractor ambiguity` |

### 特別注意的標點與符號規則（含遊戲實際顯示邏輯）
- **否定縮寫**：統一使用英文縮寫形式（`don't`, `doesn't`, `isn't`, `aren't`, `wasn't`, `weren't`, `didn't`, `won't`, `haven't`, `hasn't`）。
- **雙空格符號**：疑問句必須是 **` … `**（Unicode `U+2026` 刪節號，前後各一個半形空格），**不要**用三個英文句點 `...`。
- **遊戲實際顯示邏輯（給 Gemini 必讀）**：
  - 遊戲載入題庫時只執行 `if (q.show) q.s = q.show;`，**沒有**自動刪除重複動詞的程式邏輯。
  - 答對時，遊戲會把 `a` 欄文字**原封不動填入 `___`**（例如 `___` 填上 `won't replace`）。
  - 因此判斷題目是否有重複／漏空時，**請以「實際顯示句子 = `show`（若有填）否則 `s`」為準**：
    1. **原本已正確（有 `show` 覆蓋，遊戲內不會重複／漏空）**：`#20`、`#139`、`#140`、`#148`。Gemini 若想讓 `s` 與 `show` 完全一致以便閱讀是可以的，但它們在遊戲內**原本就運作正常**。
    2. **真的會重複顯示動詞（無 `show` 覆蓋，務必移除 `___` 後面重複的動詞）**：`#21` (`have`)、`#84` (`replace`)、`#93` (`stay`)、`#104` (`stay`)、`#105` (`eat`)、`#106` (`wake`)、`#136` (`packed`)、`#149` (`seen`)、`#150` (`heard`)。
  - **正確寫法範例**：
    - ❌ `[Soon], robots ___ replace kind teachers.`（`b: not / replace`, `a: won't replace` → 遊戲會顯示 `won't replace replace`）
    - ✅ `[Soon], robots ___ kind teachers.`（`b: not / replace`, `a: won't replace` → 遊戲正確顯示 `won't replace`）

---

## 三、7 大時態逐一設計要求

### 1. `simple_present` — Simple Present（目前 24 題：`18 aff` / `4 neg` / `2 q`｜難度 `L1:9 / L2:10 / L3:5`）
- **遊戲內預設提示（`clue`）**：`Habit or routine — look for words like "every day", "usually", or "always".`
- **核准時間提示字（`[...]`）**：
  - 頻率／習慣：`[every day]`, `[every morning]`, `[every Sunday]`, `[every week]`, `[On Mondays]`, `[once a week]`, `[twice a week]`, `[always]`, `[usually]`, `[often]`, `[Sometimes]`, `[never]`
  - **特殊高階考點（`lvl: 3` Stative Verbs 狀態動詞陷阱題）**：刻意搭配 `[Right now]`, `[At the moment]`, `[Now]`，考學生 **feeling / thinking words（`like`, `love`, `want`, `know` 等）通常不加 `-ing`**！
- **難度分級**：
  - `lvl: 1`：基本第三人稱單數 `-s` / `-es` 與複數原形（配明顯習慣詞如 `every morning`、`On Mondays`）。
  - `lvl: 2`：否定句（`don't` / `doesn't + 原形`）、疑問句（`Do/Does … verb`）、頻率副詞位置較靈活的句子。
  - `lvl: 3`：**狀態動詞（Stative Verbs）陷阱題**（必須在 `c` 欄寫簡短提示）及 `not / be` + `never` 類句型。
- **範例**：
  - `aff / L1`：`My cat ___ milk [every morning].`｜`b: drink`｜`a: drinks`｜`d: drink | is drinking | drank`
  - `aff / L3 (Stative)`：`[At the moment], Sam ___ to drink some cold water.`｜`b: want`｜`a: wants`｜`d: is wanting | wanted | want`｜`c: "Want" is a state verb — use Simple Present, not -ing!`

---

### 2. `present_continuous` — Present Continuous（目前 20 題：`14 aff` / `4 neg` / `2 q`｜難度 `L1:10 / L2:8 / L3:2`）
- **遊戲內預設提示（`clue`）**：`Happening right now! Use am / is / are + verb-ing.`
- **核准時間提示字（`[...]`）**：
  - `[Look!]`, `[Listen!]`, `[Be quiet!]`, `[now]`, `[Now]`, `[right now]`, `[Right now]`, `[at the moment]`, `[At the moment]`
- **難度分級**：
  - `lvl: 1`：明顯正在發生的動作（`am/is/are + verb-ing`，一般 `-ing` 變化）。
  - `lvl: 2`：否定句（`isn't/aren't/am not + verb-ing`）、疑問句、雙寫子音或去 `e` 加 `-ing` 拼字變化（如 `running`, `swimming`, `making`）。
  - `lvl: 3`：較易混淆的主詞動詞搭配或否定／疑問變化。
- **避免事項**：**不可**在 `present_continuous` 放入狀態動詞（如 `like`, `love`, `want`, `know`），以免與 `simple_present` 的 L3 規則衝突。

---

### 3. `simple_past` — Simple Past（目前 24 題：`18 aff` / `4 neg` / `2 q`｜難度 `L1:7 / L2:10 / L3:7`）
- **遊戲內預設提示（`clue`）**：`Finished in the past! Use past form (or did / didn't + base verb).`
- **核准時間提示字（`[...]`）**：
  - `[Yesterday]`, `[yesterday]`, `[Yesterday morning]`, `[This morning]`, `[Last night]`, `[Last Sunday]`, `[last Sunday]`, `[Last week]`, `[Last year]`, `[An hour ago]`, `[Two days ago]`, `[In 2020]`
- **難度分級**：
  - `lvl: 1`：規則 `-ed` 動詞或極常見不規則動詞（如 `go → went`）。
  - `lvl: 2`：常見不規則動詞（`buy/bought`, `find/found`, `fly/flew`, `win/won`, `eat/ate`）、雙寫子音 `-ed`（`stopped`）、`didn't + 原形`、`Did … 原形`。
  - `lvl: 3`：**動詞三態防混淆題**（故意把過去分詞 `gone`, `eaten`, `seen`, `written` 放進干擾項！必須在 `c` 欄寫 `V1 → V2 (Past) → V3 (Perfect)` 提醒），以及 `wasn't` / `weren't` 陷阱題。
- **範例**：
  - `aff / L3`：`[Yesterday], Ben ___ to the Science Museum with Dad.`｜`b: go`｜`a: went`｜`c: go → went (Past) → gone (Perfect). "Yesterday" needs went!`
  - `neg / L2`：`[This morning], Mia ___ her lunch box.`｜`b: not / forget`｜`a: didn't forget`｜`d: didn't forgot | doesn't forget | isn't forgetting`

---

### 4. `future_will` — Future (will)（目前 20 題：`14 aff` / `4 neg` / `2 q`｜難度 `L1:10 / L2:9 / L3:1`）
- **遊戲內預設提示（`clue`）**：`Future prediction, promise, or decision — use will / won't + base verb.`
- **核准時間提示字（`[...]`）**：
  - 未來時間：`[Tomorrow]`, `[tomorrow]`, `[tomorrow morning]`, `[Next week]`, `[next week]`, `[Next Monday]`, `[Next year]`, `[In two days]`, `[Soon]`, `[Later]`, `[later]`, `[In the future]`, `[in the future]`
  - 語氣線索：`[I think]`（預測）、`[I promise]`（承諾）
- **設計重點**：
  - **必須與 `future_going_to` 區隔清楚！** `will` 強調「預測、承諾、未來趨勢或當下決定」。
  - 若句子同時有 `[I think]` 與 `tomorrow`，建議把 **`[I think]`** 放在提示線索（或用 `show` + `tiText: "I think"`）。
- **難度分級**：
  - `lvl: 1`：直白未來時間 + `will + 原形`、簡單請求疑問句。
  - `lvl: 2`：`[I think]` / `[I promise]`、否定 `won't + 原形`、一般 `Will … 原形` 疑問句。
  - `lvl: 3`：語境較細緻的否定預測（如 `won't eat`）。

---

### 5. `future_going_to` — Future (be going to)（目前 20 題：`14 aff` / `4 neg` / `2 q`｜難度 `L1:8 / L2:11 / L3:1`）
- **遊戲內預設提示（`clue`）**：`Already planned future! Use am / is / are going to + base verb.`
- **核准時間／計畫線索字（`[...]`）**：
  - **優先加入「已計畫」證據**：`[planned]`, `[bought tickets]`, `bought the cheese!`, 等情境提示。
  - 搭配未來時間：`[tonight]`, `[Tonight]`, `[tomorrow]`, `[Tomorrow]`, `[next weekend]`, `[Next weekend]`
- **設計重點**：
  - **關鍵原則**：不能只寫 `[Tomorrow]` 而沒有任何「計畫／準備」語境，否則學生會與 `future_will` 混淆！
  - 干擾項可針對 `am / is / are` 配錯、漏掉 `going to`、或錯用過去式／`will`（注意：若語境已明確寫 `[planned]` 或 `[bought tickets]`，則 `will` 才能算錯）。
- **範例**：
  - `aff / L1`：`We [bought tickets], so we ___ Disneyland [tomorrow].`｜`b: visit`｜`a: are going to visit`｜`d: visited | visit | were visiting`
  - `neg / L2`：`[Tonight], Leo ___ up late because he has school.`｜`b: not / stay`｜`a: isn't going to stay`｜`d: doesn't stay | didn't stay | aren't going to stay`

---

### 6. `past_continuous` — Past Continuous（目前 20 題：`14 aff` / `4 neg` / `2 q`｜難度 `L1:7 / L2:12 / L3:1`）
- **遊戲內預設提示（`clue`）**：`Long action in the past — look for "when" or "while"!`
- **核准時間提示字（`[...]`）**：
  - 明確過去時間點：`[At 8 o'clock last night]`, `[at 8 o'clock last night]`, `[At that time yesterday]`
  - 連接詞結構：`[when]`（長動作被短動作打斷）、`[while]` / `[While]`（兩個長動作同時進行）
- **設計重點**：
  - 每題**必須**有過去明確時間點，或另一個過去式動作（`Simple Past` 或 `Past Continuous`）作為錨點。
  - 涉及 `when` / `while` 區別時，可在 `c` 欄加上簡短英文提示，例如：
    - `Long action interrupted by a short action!`
    - `Two long actions happening at the same time!`
- **干擾項重點**：混淆 `was` / `were`、混用 `is/are + -ing`、混用 `Simple Past`、或漏掉 `-ing`。

---

### 7. `present_perfect` — Present Perfect（目前 24 題：`18 aff` / `4 neg` / `2 q`｜難度 `L1:4 / L2:13 / L3:7`）
- **遊戲內預設提示（`clue`）**：`Experience or result up to now — use have / has + past participle.`
- **核准時間提示字（`[...]`）**：
  - `[already]`, `[just]`, `[yet]`（否定／疑問）, `[since]` / `[since 2018]`（時間點）, `[for three years]` / `[for five years]`（一段時間）, `[never]`, `[once]`, `[twice]`, `[many times]`
- **重要結構規則（嚴格遵守）**：
  - **`has` / `have` 是 Present Perfect 的核心結構，禁止在句子中提前印出 `has` 或 `have`**（含肯定、否定與疑問句）。
  - **`just`、`already`、`never` 位置規定（嚴格遵守）**：**不可放在句子後方**！必須放在 `has / have` 與過去分詞中間，統一寫成雙空格：**`___ [just] ___`**、**`___ [already] ___`**、**`___ [never] ___`**（例如：`I ___ [just] ___ three dumplings — I am full!`），答案與 3 個干擾項皆以 ` … `（空格 + 全形刪節號 `…` + 空格）分隔。
- **難度分級**：
  - `lvl: 1`：基本 `have/has + V3` 與明顯線索詞。
  - `lvl: 2`：`since` vs `for`、`not / verb` + `[yet]`（`hasn't / haven't + V3`）、疑問句 `Have/Has … V3`。
  - `lvl: 3`：**動詞三態防混淆題**（如 `go → went → gone`, `eat → ate → eaten`, `see → saw → seen`, `write → wrote → written`, `drink → drank → drunk`），干擾項故意放入 `V2`（如 `has … went`, `have … ate`, `has … wrote`, `has … drank`），並**必須在 `c` 欄寫三態提示**；以及含 `[never]` 的雙空格題。
- **範例**：
  - `aff / L1 (雙空格)`：`Amy ___ [already] ___ her bedroom.`｜`b: clean`｜`a: has … cleaned`｜`d: have … cleaned | has … clean | is … clean`
  - `aff / L3 (動詞三態 + 雙空格)`：`I ___ [just] ___ three dumplings — I am full!`｜`b: eat`｜`a: have … eaten`｜`d: have … ate | has … eaten | am … eat`｜`c: eat → ate → eaten. Use have + just + eaten!`
  - `aff / L3 (雙空格 + never)`：`Ben ___ [never] ___ sushi before — this is his first time!`｜`b: try`｜`a: has … tried`｜`d: have … tried | did … try | is … trying`｜`c: Use has / have + never + past participle for life experiences!`

---

## 四、干擾項與品質檢核清單（Gemini 修改前必查）

- [ ] `t` 欄位只使用 7 個精確代碼之一：`simple_present`、`present_continuous`、`simple_past`、`future_will`、`future_going_to`、`past_continuous`、`present_perfect`。
- [ ] `k` 欄位只使用 `aff` / `neg` / `q`，且該時態維持約 **70% / 20% / 10%** 比例。
- [ ] `lvl` 欄位只使用數字 `1` / `2` / `3`。
- [ ] `s` 欄位（或 `show` 欄位）**沒有**不小心把答案直接印在句子裡；有重複字（如 `stay` 重複、`___ eat` 後面 `a` 又寫 `doesn't eat`）務必修正！
- [ ] 每個線索詞都用 `[...]` 標示；每個空格都是 `___`；雙空格答案／干擾項都使用 **` … `**（含前後空格與全形刪節號 `…`）。
- [ ] `a`、`d1`、`d2`、`d3` **4 個選項互不重複**，且**只有 `a` 完全正確**。
- [ ] `simple_present` 的 L3 狀態動詞題、`simple_past` 與 `present_perfect` 的 L3 動詞三態題，都保有簡淺的英文 `c` 提示。
- [ ] `present_perfect` 題目的句子中**沒有**提前印出 `has` 或 `have`；遇到 `already` / `just` / `never` 置中時，統一使用雙空格 `___ [副詞] ___` + 答案 ` … `。
- [ ] 所有修正與新增原因都清楚記在 `review_note` 欄（例如：`Fixed duplicate word "stay"` / `New question`）。

---

## 五、可直接貼給 Gemini 的指令範本

> 請**先完整閱讀我上傳的《Tenses Challenge — 題庫設計與校對規範手冊》(`tenses-challenge-design-manual.md`)**，再檢視與修改 `tenses-challenge-question-bank.xlsx` 的 `Questions` 分頁。
>
> 請嚴格遵守以下要求：
> 1. **不可更改第一列標題名稱**，也不可新增或改名 `t`、`k`、`lvl` 的代碼。
> 2. 逐題檢查：
>    - 句子有沒有提前洩漏或重複答案的字（例如句子已有 `stay` 但答案又含 `stay`）；
>    - 3 個干擾項 `d1/d2/d3` 是否全部明確錯誤、沒有重複、也沒有雙解；
>    - `future_going_to` 是否有清楚的「已計畫」語境，不會和 `future_will` 混淆；
>    - `simple_present` 的狀態動詞題與 `simple_past` / `present_perfect` 的動詞三態題是否有正確保留 `c` 提示；
>    - `present_perfect` 句子是否**沒有提前印出 `has`/`have`**（遇 `already`/`just`/`never` 置中請用雙空格 `___ [副詞] ___`）；
>    - 雙空格答案／干擾項是否使用 ` … `（空格 + `…` + 空格）。
> 3. 所有修改請在 **`review_note`** 欄簡短寫明修改原因。
> 4. 若要新增題目，請加在表格底部，每個時態遵守 **70% `aff` / 20% `neg` / 10% `q`** 的比例，並輸出為完整可下載的 `.xlsx` 檔案。
