# 日月潭立槳巴士 — 網站專案規範

> 這份檔是**此案專屬補充**。工作站通用規範在 `~/web-studio/CLAUDE.md`，全域紀律在 `~/.claude/CLAUDE.md`。三層疊加。

## 專案資訊

- **客戶 / 業主**：自有事業（Leo）
- **業務內容**：Taipei / Taichung ↔ 日月潭 一條龍 SUP 體驗服務。早上從台北或台中背包客棧出發，巴士接送至日月潭，安排立槳體驗，當日返回。
- **目標客群**：住在台北 / 台中背包客棧或旅店的**外國觀光客**，喜歡戶外活動但不一定是極限運動咖。年齡 22–40，英文為主要溝通語言。
- **核心轉換動作**：英文網路預約（具體 channel 待定：自家表單 / LINE Official / Klook / GetYourGuide / Airbnb Experiences）
- **次要轉換動作**：加 LINE / Instagram、訂閱 newsletter
- **正式上線網域**：（待定，建議：sunmoonlakesup.com / supbus.tw）
- **GitHub repo**：（建立後填入）
- **Vercel 專案**：（建立後填入）

## 語言策略（重要）

- **英文為主，中文為輔**。網站預設語言 EN，提供 ZH 切換。
- 文案英文版本要先寫，中文是翻譯不是源頭。
- SEO 雙語：英文針對 backpacker / hostel / Sun Moon Lake SUP / Taipei day trip 關鍵字；中文版針對在台外國人查詢。

## 品牌方向（要點摘要，完整版在 brand_assets/brand_guidelines.md）

- **品牌個性**：在地誠懇 + 戶外活力 + 自然編輯感
- **視覺方向**：Lake-Adventure Editorial（湖光冒險編輯體）— 自然色為底、運動感為動能、排版走雜誌風格
- **主色**：深湖青 #1E5F6E
- **語氣關鍵字**：直白、具體、有時間感、背包客式幽默

## 此案專屬技術決定

- **Framework**：Next.js 15（App Router）— 因需要 i18n 雙語切換 + SSR for SEO
- **i18n**：next-intl 或 next-i18next
- **CMS**：暫無 — 文案直接寫進 code（少量內容，不值得接 CMS）
- **表單後端**：Formspree（免費 50 件 / 月，足夠初期）
- **支付 / 預約**：第一階段用 LINE Official + 外部 Klook 連結；第二階段再做自有預約系統
- **分析**：Plausible（隱私友善、外國客人不會被擋）+ GA4（行銷對接需要）
- **地圖**：Mapbox（嵌 Sun Moon Lake 實景）或 Google Maps Embed

## 此案專屬設計決定

- **Hero 必須是真實日出 SUP 影片或圖片**（自然光、有人物、湖面如鏡），禁用 stock 與 AI 生成圖
- **第一個資訊區塊必須是時間軸**：`06:00 Taipei pickup → 09:30 Lake → 10:00 SUP → 17:00 Back at hostel`，這個時間軸是品牌差異化武器，不能被砍
- **保留 editorial 風格**：大標 ≥ 72px、行距寬、區塊間留白比 SaaS 模板多 30–50%
- **動效克制**：滾動 reveal、hover 微移可，hero 飄字 / 彩虹按鈕 / 滑鼠跟隨 NO

## 必含內容區塊（依重要順序）

1. **Hero**：滿版日出 SUP 圖／影片 + 一句英文 tagline + 主 CTA
2. **One-Day Timeline**：06:00 → 17:00 的時間軸（差異化武器）
3. **What You Get**：3–4 個賣點（含交通 / 含裝備 / 含教練 / 含保險）
4. **Real Photos Gallery**：真實客人玩 SUP 的照片牆
5. **Pickup Locations**：台北 / 台中接送點地圖
6. **Pricing**：簡單透明，最好一個價格搞定
7. **FAQ**：英文為主（外國客人最在意 — 不會游泳行不行？需要帶什麼？下雨怎麼辦？）
8. **Hostel Partners**：合作背包客棧 logo 牆（社會證明）
9. **Booking CTA**：表單 / LINE / Klook 連結
10. **Footer**：聯絡資訊、社群、語言切換、網域

## 完成定義（Definition of Done）

- [ ] 首頁能在 3 秒內讓外國訪客理解「這是做什麼的、怎麼預約」
- [ ] 中英雙語完整可切換，所有文案英文版優先
- [ ] 時間軸區塊清楚呈現一日流程
- [ ] 手機版（375px 寬）排版完整，timeline 改成垂直版
- [ ] Lighthouse Performance ≥ 90、Accessibility ≥ 95、SEO ≥ 95
- [ ] 圖片優化（WebP，懶加載），Hero 影片 ≤ 3MB
- [ ] 部署到 Vercel 並可用真實網域訪問
- [ ] 業主（Leo）確認上線
