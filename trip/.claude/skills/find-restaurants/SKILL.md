---
name: find-restaurants
description: 找餐廳並加進行程頁的 Tabelog 餐廳地圖（`FOOD` 陣列）。使用者要加某間店、補某類料理或某個價位帶、或要整理某城市的餐廳清單時使用。
---

# find-restaurants

餐廳資料在行程頁的 `FOOD` 陣列，表格與地圖由 JS 產生；分類與價位帶門檻在 `FOOD_CATS`，城市與住宿在 `FOOD_CITIES`。以 `京都/index.html` 為準。

## 1. 找出缺口

使用者指定店名時，跳到第 3 步。

要補清單時，先列出「城市 × 料理 × 價位帶（低／中／高）」哪些格子是空的。價位帶依各料理自己的門檻（`FOOD_CATS` 第 4 欄，晚餐一人），用 Tabelog 標示的晚餐預算下限判斷；只有午餐的店用午餐預算。完成條件：每格都知道目前有幾間。

## 2. 找候選

用 `WebSearch` 並加 `allowed_domains: ["tabelog.com"]`，查詢詞放城市／車站、料理、「食べログ」、預算或「百名店」，例如 `京都 焼肉 百名店 食べログ 予算 ¥5,000～¥5,999 四条`。搜尋摘要通常會帶分數、預算、定休日。

- Tabelog 的排行榜頁（`/rstLst/`）會被 WebFetch 擋（403），不要派 agent 去抓；英文版店家頁（`tabelog.com/en/...`）抓得到
- Firecrawl 的額度可能已用完，先用 WebSearch

挑選原則：每格 1–2 間，優先選分數高、有百名店的，再選住宿附近或當天行程順路的。某格真的找不到合適的店就留空，頁面圖例會顯示「無合適店家」，並在回報裡說明。

## 3. 查證每一間

用店名再搜一次，從結果的網址取得店家頁 `https://tabelog.com/<都道府縣>/Axxxx/Axxxxxx/<店家ID>/`（日文版、去掉 `dtlrvwlst` 之類的子路徑）。每間都要有：

- 分數、晚餐預算（Tabelog 店家資訊的預算，不用「口コミ集計」）、定休日、是否百名店、名物或預約限制
- 標題有【閉店】就換一間；有【移転】的話，舊 ID 是移轉前的頁面，要用新 ID
- 同一家有好幾間分店時，選順路的那間，其他分店寫在備註並附連結
- 不同頁面的數字對不上時，用最新的那個，並在回報裡列出差異

查不到的值寫「—」，不要用記憶填。

## 4. 寫進 `FOOD`

```js
{c:'kyoto',k:'yakiniku',n:'店名',s:'地圖短標籤（店名太長才加）',u:'Tabelog 網址',r:'3.46',a:'區域',t:'從住宿（推估）',p:'¥5,000–6,000',m:'備註',lat:35.006,lng:135.761}
```

- `p` 一定要有 `¥數字`，價位帶靠它判斷；只有午餐的店寫 `午 ¥…`
- `lat`／`lng`、`t` 是從地址和最近車站推估的，交通時間以 `FOOD_CITIES` 的住宿為起點
- 頁首說明的查詢日期要一起更新

## 5. 驗證

用 headless Chrome 確認沒有 JS 錯誤、新店有出現在表格和地圖上：

```bash
C="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
"$C" --headless=new --virtual-time-budget=8000 --enable-logging=stderr --v=0 --dump-dom "file://$PWD/京都/index.html" 2>console.log >dom.html
grep CONSOLE console.log | grep -v CORS   # 應該沒有輸出
```

手機版要用 390px 寬的 `<iframe>` 包住頁面來截圖；直接設 `--window-size=390,…` 不準，Chrome 視窗有最小寬度。

## 6. 回報

告訴使用者：加了哪些店、在哪個價位帶，哪幾格沒找到合適的店，哪些值是推估的（座標、交通時間），哪些值不同頁面對不上，最後附上 Tabelog 來源連結。
