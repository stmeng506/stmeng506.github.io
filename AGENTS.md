# 幼兒遊戲樂園 — Kids Games Playground

## 專案結構

```
index.html       → 主選單（6 個連結）
memo.html        → 🧠 記憶翻牌
pair.html        → 🌓 影子配對
count.html       → 🔨 打地鼠
shape.html       → 🔍 找不同
review.html      → 📝 製作心得（可編輯）
```

所有檔案都是獨立 HTML，無建置工具、無依賴、無後端。

## 如何執行

用瀏覽器開啟 `index.html` 即可。每個遊戲也可直接開啟個別檔案。

## 各檔案功能

| 檔案 | 遊戲 | 特色 |
|------|------|------|
| `memo.html` | 記憶翻牌 | 3 級難度（6/8/10 對）、翻牌計數、配對計數、灑花 |
| `pair.html` | 影子配對 | 同 emoji 灰階暗化，左彩右影完全對應、8 組隨機、進度條 |
| `count.html` | 打地鼠 | 3x3 地洞、3 級難度（速度 600/900/1200ms）、30 秒計時、連擊加分 |
| `shape.html` | 找不同 | 3 幅 SVG 繪圖場景（花園/海底/太空），基本幾何形狀構圖，透明可點擊疊層偵測差異 |
| `review.html` | 製作心得 | `contenteditable` 頁面，點擊即可編輯內容 |

所有遊戲共用：語音回饋（Web Speech API）、動畫特效、「回主頁」按鈕、回應式設計。

## 開發備忘

- **memo**: 修改 `ALL_EMOJIS` 陣列改牌面內容，`levelSelect` 控制難度
- **pair**: 修改 `ITEMS` 陣列（`{ emoji, name }`），右邊影子用 canvas 繪製 emoji → 偵測邊緣 → 黑色填滿 + 灰色輪廓線，配對成功後換回彩色 emoji 文字
- **count**: 調整 `difficulty` 間距值（600/900/1200ms 出鼠間隔），修改 `MOLE_EMOJIS` 換地鼠外觀
- **shape**: 修改 `SCENES` 陣列增減關卡。`elements` 為 SVG 基本形狀（rect/circle/ellipse/polygon/line/star），`diffs` 標註 `{ idx, attrs }` 改變屬性。點擊區域用 `diffOverlays` 透明 div 疊層定位，需手動設定 `area: [x, y, w, h]`（相對 500x375 viewBox）
- **review**: 全部文字可直接在瀏覽器中點擊編輯（`contenteditable`）
- 語速 (`rate: 0.85`) / 音高 (`pitch: 1.15`) 可在各檔 `speak()` 調整
- 新增遊戲：建立獨立 HTML，在 `index.html` 加入卡片連結
