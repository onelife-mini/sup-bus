# 日月潭立槳巴士 — 品牌指南

> 這份文件是**所有設計決策的單一真相來源**。Claude 寫前端時必須先讀這份。

## 1. 品牌核心

- **品牌名稱（中）**：日月潭立槳巴士
- **品牌名稱（英）**：Sun Moon Lake SUP Bus（暫定，可調整為 SUP Shuttle / Lake Day SUP）
- **一句話定位（EN）**：*Wake up in Taipei. SUP at sunrise. Back for dinner.*
- **一句話定位（ZH）**：早上六點從台北出發，七點半抵日月潭，晚上回來吃飯。一條巴士搞定。
- **品牌個性 3 個關鍵字**：
  - [x] **在地誠懇** — 不講套話，直接告訴你巴士幾點到、湖長什麼樣、不會游泳行不行
  - [x] **戶外活力** — 動感的影像、強動詞、清晨第一道光的能量
  - [x] **自然編輯感** — 不是 SaaS 模板、不是廉價旅遊網，是雜誌封面故事

## 2. 視覺風格方向

→ **本案選擇**：**Lake-Adventure Editorial（湖光冒險編輯體）**

特徵：
- 自然色彩當底色（深湖青、沙暖、白霧）
- 運動感當動能（強對比動作照、強動詞、清晨能量）
- Editorial 排版（大標題、寬行距、雜誌式留白）
- 一個強烈 accent（救生橘）做視覺記憶點

**參考品牌調性**（不抄視覺，抄精神）：
- Patagonia — 真實場景照、克制動效、有環境意識
- WeRoad（義大利青年旅遊品牌）— 編輯感、強色 accent
- Outside Magazine — 戶外雜誌排版、攝影為王

**避開的調性**：
- ❌ Klook / KKday 那種資訊密度過高、CTA 太多的 OTA 風
- ❌ 文青咖啡廳的低彩度米色 minimal
- ❌ 極限運動的黑底霓虹 / 火焰 / GoPro 廣告風
- ❌ 「探索台灣秘境」那種廉價旅遊局風

## 3. 配色系統

```css
/* 主色階 */
--lake-teal-900: #0F3F4A;  /* 深湖青暗調，文字、頁尾 */
--lake-teal-700: #1E5F6E;  /* 主色 — CTA、標題強調、品牌色 */
--lake-teal-500: #4A8C9C;  /* 輔助、icon、邊線 */
--lake-teal-100: #DCEAEE;  /* 淺背景塊 */

/* 暖色階 */
--sand-warm:    #E8DDC8;  /* 第二大面積背景，給溫度 */
--sand-light:   #F5EFE4;  /* 卡片、區塊 */

/* 強調色 */
--rescue-orange: #FF6A3D; /* 救生橘 — CTA 點綴、高亮、視覺記憶點 */

/* 中性色 */
--ink-900: #1A1A1A;  /* 主要文字 */
--ink-700: #404040;  /* 內文 */
--ink-500: #737373;  /* 次要文字 */
--ink-300: #D4D4D4;  /* 邊線 */
--ink-100: #F5F5F5;  /* 背景灰 */
--white:    #FFFFFF;
```

**主色佔比規則**：
- `lake-teal-700`（主色）：5–10% — 只用在 CTA、品牌字、icon
- `sand-warm`（暖底）：20–30% — 大面積區塊背景
- `rescue-orange`（強調）：1–3% — 用得越少越貴
- 中性色（黑白灰）：60–70%

**禁色**：紫色、粉色、霓虹綠、黑底配霓虹任何色。

## 4. 字體系統

### 英文（主場）

- **標題**：[Manrope](https://fonts.google.com/specimen/Manrope) — 700 / 800
- **內文**：[Inter](https://fonts.google.com/specimen/Inter) — 400 / 500
- **數字 / 時間軸**：Manrope tabular-nums

### 中文（輔位）

- **標題**：[Noto Serif TC](https://fonts.google.com/noto/specimen/Noto+Serif+TC) — 700（少量使用，做質感對比）
- **內文**：[Noto Sans TC](https://fonts.google.com/noto/specimen/Noto+Sans+TC) — 400 / 500

### 字級層級

```
H1: 72–96px  / line-height 1.02 / letter-spacing -0.03em / Manrope 800
H2: 48–60px  / line-height 1.10 / letter-spacing -0.02em / Manrope 700
H3: 28–36px  / line-height 1.25 / letter-spacing -0.01em / Manrope 700
H4: 20–24px  / line-height 1.35 / Manrope 600
Body L: 18–20px / line-height 1.65 / Inter 400
Body:   16–17px / line-height 1.7  / Inter 400
Small:  13–14px / line-height 1.5  / Inter 500
Eyebrow: 12px / letter-spacing 0.1em / UPPERCASE / Inter 600
```

## 5. 文案語氣規則

### ✅ 該怎麼寫（英文）

- 短句、強動詞、感官語言
- 具體時間 / 數字優於形容詞
- 背包客式幽默（自我消遣 OK，但不油）

範例：
- ✅ *"Wake up in Taipei. SUP at sunrise. Back for dinner."*
- ✅ *"6am pickup. We'll bring coffee. The lake will be glass."*
- ✅ *"Can't swim? Neither could half our customers. You'll be fine."*
- ✅ *"Skip the train station. Skip the maps. We do all that."*

### ✅ 該怎麼寫（中文）

- 第一人稱「我們」，不用「本店」「本公司」
- 具體有畫面：「清晨 6:30 的湖面像鏡子，最適合下水」
- 行動明確：「按這裡預約，10 秒搞定」
- 不要把英文版直譯，重新用中文思維寫

### ❌ 全案禁用詞彙

**英文 AI slop**：
- "Discover", "Embark on a journey", "Experience the magic"
- "Hidden gem", "Bucket list", "Once-in-a-lifetime"
- "Unleash", "Unlock", "Elevate your experience"

**中文 AI slop**：
- 「探索」「體驗」「感受」「沉浸」「邂逅」
- 「打造」「賦能」「賦予」「引領」「無與倫比」
- 「絕美」「絕讚」「不可錯過」「秘境」

**業務用詞限制**：
- 不要說「水上活動」（太籠統），說「立槳 SUP」
- 不要說「自然風光」（太空），說「清晨的日月潭」
- 不要說「專業教練」（人人都這樣寫），說「教練都是日月潭出身的當地人」

## 6. 圖片規範

### 主視覺類

- **必須是真實照片或影片**，禁用 AI 生成、禁用 stock photo
- 主場景：清晨 6:30–8:30 的日月潭 SUP 畫面
- 構圖：人 + 湖面 + 遠山霧氣
- 後製：自然光保留、輕微暖調、克制飽和、不要過度 HDR
- 不要：濾鏡感太重、過曝、人物 pose 假掰

### 人像

- 真實客人、真實員工，**禁用 model 擺拍**
- 多元代表性（不同國籍、年齡、體型）— 我們客人就是這樣
- 表情自然，笑容真實，不要 stock 風的「驚喜張嘴笑」

### 細節 / 裝備

- SUP 板 / 救生衣 / 巴士的近距離特寫（增加真實感）
- 早餐 / 接送過程 / 背包客棧合作場景

### 風格參考

- Patagonia 官方攝影風
- Outside Magazine 封面風
- @lonelyplanet IG 風

## 7. Logo 使用規則

- Logo 檔案：`brand_assets/logo.svg`（待補）
- 需要兩個版本：彩色（`lake-teal-700`）+ 白色（深底用）
- 安全空間：周圍至少留 logo 高度 50% 的留白
- 最小尺寸：寬度 ≥ 80px

> **暫無 logo 也可以開工** — 先用 wordmark（Manrope 800 字體拼出 "SUP BUS" 即可），上線前再補。

## 8. 必含內容區塊

依首頁順序：

1. [ ] **Hero**：滿版日出 SUP 圖／影片 + tagline + 預約 CTA
2. [ ] **One-Day Timeline**：06:00 Taipei → 09:30 Lake → 10:00 SUP → 17:00 Back（差異化武器）
3. [ ] **What's Included**：4 個賣點 icon 區
4. [ ] **Photo Gallery**：真實客人照片牆（masonry / scroll-snap）
5. [ ] **Pickup Map**：台北 / 台中接送點互動地圖
6. [ ] **Pricing**：透明簡單，一個價格
7. [ ] **FAQ**：6–8 題，英文先行
8. [ ] **Hostel Partners**：合作 logo marquee
9. [ ] **Booking**：表單 / LINE / Klook 三選一
10. [ ] **Footer**：聯絡 / 社群 / 語言切換

## 9. 動效規範

### 允許

- ✅ 滾動進場 reveal（fade + slight slide-up，cubic-bezier）
- ✅ Hover 圖片放大 1.05、按鈕陰影微升
- ✅ Hero 影片緩慢 ken-burns 推鏡
- ✅ Number ticker（時間軸數字 06:00 → 06:00 跳動進場）
- ✅ Logo marquee 緩慢無限滾動

### 禁止

- ❌ 滑鼠跟隨光標
- ❌ 飄字 / 打字機效果（除非客戶評價區）
- ❌ 視差捲動超過 1 個區塊
- ❌ 彩虹邊 / 霓虹 glow 按鈕
- ❌ 任何讓手機掉幀的效果

## 10. 國際化（i18n）注意事項

- 預設語言：**EN**（外國客人優先）
- 切換選項：EN / 繁中 / （日文未來考慮）
- URL 結構：`/en/...`、`/zh/...`
- meta tag、og:image 雙語版本各自設定
- 字體載入策略：先載當前語言字體，另一語言切換時再載
