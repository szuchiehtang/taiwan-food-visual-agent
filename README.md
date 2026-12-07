# 統一風格圖像 Agent｜台灣美食系列

> 使用生成式 AI 建立一致的視覺語言，將知識筆記轉化為海報、學習圖卡與封面。

## 1. 使用的 AI 工具與專案指示

使用 **ChatGPT（OpenAI）** 進行內容整理、專案指示與 HTML 撰寫，並使用 **ChatGPT Images（OpenAI 圖像生成工具）** 製作 PNG 圖像。GitHub 用於成果展示與檔案管理。

風格名稱：**日系復古手繪筆記風（Japanese Retro Illustrated Journal Style）**。

### 風格設定

- 色調：米白紙底 `#F5EFE0`、墨黑 `#302C28`、芥末黃 `#E9BC42`、陶土橘 `#CC7849`、復古紅 `#A64F48`、孔雀綠 `#478F89`、橄欖綠 `#87934F`、焦糖棕 `#967151`。
- 筆觸：水彩、色鉛筆、自然不規則墨線與紙張顆粒，避免光滑向量、3D 和霓虹色。
- 角色：黑色長髮、大眼、紅潤雙頰、豹紋貝雷帽、復古時尚穿搭；允許姿勢與配件變動。
- 版面：粗筆手寫標題、手繪邊框、箭頭、旁註與局部色筆畫線；不同用途可調整構圖。
- 文字：繁體中文，內容正確性與可讀性優先；不得任意改變核定內容。

完整專案指示：[AGENT.md](AGENT.md)；詳細美術設定：[PNG 風格規範](styles/png-style.md)；[HTML 排版規範](styles/html-style.md)。

## 2. 製作流程

```mermaid
graph TD
    A["使用者輸入主題"] --> B["notes：Markdown 內容筆記"]
    B -->|Skill 01| C["html：單頁網頁"]
    C -->|Skill 02| D["png：最終圖像"]
    D --> E["品質檢查"]
```

先在 ChatGPT 專案中討論風格，制定 Agent 主指示及兩個 Skill 的文字規則，再依序生成內容筆記、無裝飾插畫的單頁 HTML，以及加入插畫的 PNG。這是對話式工作流程，並非已安裝的原生 Skill 或獨立部署的 Agent。

### 實際下達的指令

1. 使用統一風格 Agent，介紹台灣美食，依序完成 notes、html、png，製作一張海報。
2. 使用統一風格 Agent，製作一張介紹珍珠奶茶的學習圖卡，包含歷史、材料及特色。
3. 使用統一風格 Agent，製作台灣夜市文化的 16:9 封面。

### 調整過程

初期採用奶油粉彩教學風，但第一輪生成仍出現粉紅短髮女孩、機器人與制式粉彩卡片，未完全符合新提供的兩張參考圖。因此改用日系復古手繪美食誌風格，明確指定黑髮大眼角色、豹紋貝雷帽、粗筆標題與紙張質感，並排除舊角色及幼教模板。後續三件作品均沿用新版規則。

## 3. 作品展示

### 作品一｜台灣美食散步・海報（3:4）

介紹滷肉飯、牛肉麵、蚵仔煎、珍珠奶茶及鳳梨酥，以大型食物插畫搭配文字旁註。

<img src="png/taiwan-food-poster-v01.png" alt="台灣美食散步海報" width="600">

[原始筆記](notes/taiwan-food-poster-v01.md) · [HTML 原始檔](html/taiwan-food-poster-v01.html) · [PNG](png/taiwan-food-poster-v01.png)

### 作品二｜珍珠奶茶・學習圖卡（約 4:5）

以珍珠奶茶為主視覺，介紹歷史、主要材料與口感特色，保留起源存在不同說法的資訊。

<img src="png/bubble-tea-card-v01.png" alt="珍珠奶茶學習圖卡" width="600">

[原始筆記](notes/bubble-tea-card-v01.md) · [HTML 原始檔](html/bubble-tea-card-v01.html) · [PNG](png/bubble-tea-card-v01.png)

### 作品三｜台灣夜市文化・封面（16:9）

以暖色燈籠、夜市攤位、街頭小吃及固定角色呈現夜市日常，精簡文字以符合封面用途。

<img src="png/taiwan-night-market-cover-v01.png" alt="台灣夜市文化封面" width="900">

[原始筆記](notes/taiwan-night-market-cover-v01.md) · [HTML 原始檔](html/taiwan-night-market-cover-v01.html) · [PNG](png/taiwan-night-market-cover-v01.png)

## 4. 風格一致性與心得

三件作品共用暖米白紙張、墨黑粗筆標題、芥末黃與陶土橘點綴、色鉛筆及水彩質感、不規則手繪外框，以及黑色長髮、大眼、豹紋貝雷帽的角色。雖然海報著重多項資訊、圖卡聚焦單一知識、封面強調情境，但仍能辨識為同一系列。

風格跑掉時，應重申固定色彩、筆觸與角色特徵，使用原始參考圖與已確認作品作為視覺參考，明確排除舊版風格，再重新生成。若文字出現錯誤，應以 Markdown／HTML 核定內容為準進行修正，必要時改用程式排版合成。

本次成果為生成式近似控制，角色與色票並非像素級固定；HTML 尚未經瀏覽器渲染驗證，PNG 也不是 HTML 的直接截圖。原始風格參考圖未收入公開套件，避免在未確認授權時重新散布。

## 5. 專案檔案

```text
AGENT.md       # 主指示
README.md      # 繳交報告及作品展示
notes/         # Markdown 內容筆記
html/          # 單頁 HTML 原始檔
png/           # 三件最終圖像
styles/        # 風格規範
skills/        # 兩階段技能文字定義
```

- [Notes to HTML](skills/notes-to-html/SKILL.md)
- [HTML to PNG](skills/html-to-png/SKILL.md)

本專案圖像由 AI 生成，作為課程作業與視覺設計流程示範。
