---
title: Obsidian Bases 的使用與介紹
date: 2026-02-18
tags:
  - obsidian
  - bases
  - 資料庫
  - 工具
aliases:
  - Obsidian 資料庫
  - Bases 入門
---

# Obsidian Bases 的使用與介紹

> [!abstract] 摘要
> **Bases** 是 Obsidian v1.9 起內建的核心外掛，讓你在不離開 Obsidian 的前提下，將筆記組織成類似資料庫的結構化視圖。本篇介紹 Bases 的核心觀念、語法結構、視圖類型與實用範例，幫助你活用這個本地資料庫功能。若尚未熟悉 Obsidian，建議先閱讀 [[Obsidian 基本介紹]]。

---

## 一、什麼是 Bases？

Bases 是 Obsidian 的 **原生資料庫引擎**。它讓你把既有的筆記當作「資料列」，筆記的 [[Obsidian 基本介紹#4. YAML Frontmatter|YAML 屬性]] 當作「欄位」，然後透過篩選、排序與公式，組合出各種結構化的視圖。

簡單來說：

- **筆記 = 資料庫中的一筆紀錄**
- **屬性（Properties） = 資料庫的欄位**
- **Base = 一組查詢與視圖的定義**

每個 Base 儲存為一個 `.base` 檔案，內容是標準的 YAML 純文字，完全符合 Obsidian 的 **Local-first** 哲學 — 你的資料庫邏輯也是可讀、可攜、可版控的文字檔。

> [!tip] 核心理念
> Bases 不會搬動或改變你的筆記。它只是提供一種 **結構化的觀看方式**，讓散落在各處的筆記，依照你設定的條件，以表格、卡片、清單等形式呈現。

---

## 二、為什麼需要 Bases？

許多 Obsidian 使用者曾透過 **Dataview** 社群外掛來查詢筆記。Bases 作為原生核心外掛，帶來了幾個關鍵優勢：

| 比較項目 | Dataview（社群外掛） | Bases（核心外掛） |
|---|---|---|
| **維護者** | 社群開發者 | Obsidian 官方團隊 |
| **學習門檻** | 需學習 DQL / JS 查詢語法 | 圖形化介面操作，無需寫程式 |
| **視圖類型** | 表格、清單（需手動排版） | 表格、卡片、清單、地圖（內建切換） |
| **即時預覽** | 需切換閱讀模式 | 所見即所得，可直接編輯 |
| **穩定性** | 可能與新版 Obsidian 不相容 | 隨 Obsidian 同步更新 |
| **公式支援** | 透過 JS 函數 | 內建公式語法 |

> [!note] 取代還是並存？
> Bases 並非要取代 Dataview。對於已經熟悉 DQL 的進階使用者，Dataview 仍然非常強大。但對大多數人而言，Bases 的圖形化操作已足以滿足日常需求，而且不必擔心外掛相容性。

---

## 三、建立你的第一個 Base

有三種方式可以建立 Base：

### 方法一：檔案總管右鍵

在左側檔案總管中，**右鍵點擊資料夾 → 新增 Base**，Obsidian 會在該資料夾下建立一個 `.base` 檔案。

### 方法二：命令面板

按下 `Ctrl/Cmd + P` 開啟命令面板，輸入 **「Create new base」** 或 **「建立新 Base」**，即可快速建立。

### 方法三：嵌入至筆記中

在任何筆記裡，使用 `bases` 程式碼區塊即可嵌入一個 Base：

````markdown
```bases
filters:
  - file.hasTag("專案")
views:
  - type: table
    properties:
      - name
      - status
      - date
```
````

> [!tip] 嵌入的好處
> 嵌入方式讓你不必離開筆記就能查看篩選結果。特別適合在 [[打造個人知識庫#五、MOC — 知識的地圖|MOC]] 頁面中使用，建立動態的主題索引。

---

## 四、視圖類型（Views）

Bases 支援四種視圖，可在同一個 Base 中自由切換：

### 表格視圖（Table）

最常用的視圖。每一列代表一篇筆記，每一欄對應一個屬性。支援排序、篩選與欄位寬度調整。

```yaml
views:
  - type: table
    properties:
      - name
      - tags
      - date
      - status
```

**適合場景**：專案管理、閱讀清單、任務追蹤

### 卡片視圖（Cards）

以卡片形式呈現每篇筆記，適合視覺化瀏覽。可以設定顯示封面圖片。

```yaml
views:
  - type: cards
    properties:
      - name
      - cover
      - summary
```

**適合場景**：靈感蒐集、素材庫、人物角色卡

### 清單視圖（List）

簡潔的條目式呈現，聚焦在筆記名稱與少量關鍵屬性。

```yaml
views:
  - type: list
    properties:
      - name
      - status
```

**適合場景**：待辦事項、快速總覽、簡易索引

### 地圖視圖（Map）

在地圖上顯示具有地理座標的筆記。需要在筆記中設定 `latitude` 與 `longitude` 屬性。

```yaml
views:
  - type: map
    properties:
      - name
      - latitude
      - longitude
```

**適合場景**：旅行筆記、地點蒐集、田野調查

### 視圖比較總覽

| 視圖 | 最佳用途 | 資訊密度 | 視覺效果 |
|---|---|---|---|
| **Table** | 結構化資料管理 | 高 | 標準 |
| **Cards** | 視覺化瀏覽 | 中 | 豐富 |
| **List** | 快速掃描 | 低 | 簡潔 |
| **Map** | 地理定位 | 中 | 互動式 |

---

## 五、篩選器（Filters）

篩選器決定哪些筆記會出現在 Base 中。預設情況下，Base 會包含整個 Vault 的所有檔案，因此篩選器是不可或缺的。

### 基本篩選語法

```yaml
filters:
  - file.hasTag("obsidian")          # 包含特定標籤
  - file.inFolder("Projects")        # 位於特定資料夾
  - file.ext == "md"                  # 只顯示 Markdown 檔案
  - 'status == "進行中"'              # 屬性值比對
```

### 組合篩選（AND / OR / NOT）

篩選器可以用 `and`、`or`、`not` 邏輯巢狀組合：

```yaml
filters:
  and:
    - file.ext == "md"
    - or:
      - file.hasTag("專案")
      - file.hasTag("任務")
    - not:
      - 'status == "已完成"'
```

上面這個篩選器的意思是：**「所有 Markdown 筆記中，帶有 `#專案` 或 `#任務` 標籤，但狀態不是已完成的」**。

### 兩層篩選架構

Base 有兩層篩選機制，按順序套用：

1. **全域篩選（All views）** — 適用於 Base 中的所有視圖，先縮小整體範圍
2. **視圖篩選（This view）** — 只對特定視圖額外篩選

> [!example] 使用場景
> 假設你有一個「閱讀管理」Base：
> - **全域篩選**：`file.hasTag("閱讀")` → 只顯示閱讀相關筆記
> - **視圖一**（待讀）：`'status == "待讀"'`
> - **視圖二**（已讀）：`'status == "已讀"'`
>
> 這樣同一個 Base 就能用不同頁籤呈現不同狀態的書籍。

---

## 六、屬性與公式（Properties & Formulas）

### 三種屬性類型

Bases 能存取三種屬性：

| 屬性類型 | 說明 | 範例 |
|---|---|---|
| **筆記屬性（Note）** | 筆記 frontmatter 中的值 | `author`、`status`、`rating` |
| **檔案屬性（File）** | 檔案本身的元資料 | `file.name`、`file.size`、`file.ext`、`file.folder` |
| **公式屬性（Formula）** | 由其他屬性計算而來 | `formula.price_per_page` |

筆記屬性可以直接用名稱引用（如 `author`），也可以加上前綴（如 `note.author`）。

### 公式語法

公式定義在 YAML 的 `formulas` 區段，必須使用 `formula.` 前綴以避免命名衝突：

```yaml
formulas:
  total_cost: 'price * quantity'
  formatted_price: 'if(price, price.toFixed(2) + " 元")'
  price_per_page: '(price / pages).toFixed(2)'
  is_expensive: 'price > 500'
```

公式之間可以互相引用，但不能有循環參照。

> [!info] 公式與篩選的共通語法
> 公式和篩選器使用相同的函數語法。例如 `file.hasTag("tag")` 可以同時用在篩選條件與公式欄位中。

---

## 七、`this` 關鍵字與嵌入

`this` 是 Bases 中一個強大的情境感知關鍵字：

### 嵌入至筆記

當 Base 嵌入在一篇筆記中時，`this.file` 指向 **包含這個 Base 的筆記**，而不是被查詢的筆記。

````markdown
```bases
filters:
  - file.hasLink(this.file)
views:
  - type: table
    properties:
      - name
      - date
```
````

這個範例會列出所有 **連結到當前筆記** 的檔案 — 本質上就是一個自訂的反向連結面板。

### 嵌入至側邊欄

當 Base 被釘選在側邊欄時，`this` 代表的是 **目前作用中的筆記**（也就是主區域正在閱讀的那篇）。這意味著：

- 側邊欄的 Base 內容會隨著你切換筆記而 **動態更新**
- 你可以打造一個「情境儀表板」，顯示與當前筆記相關的資訊

> [!tip] 進階用法
> 用 `file.path == this.file.path` 篩選器可以建立只顯示當前筆記屬性的 Base，等於把 Properties 面板變成一個可自訂的結構化視圖。

---

## 八、`.base` 檔案結構

一個 `.base` 檔案的完整 YAML 結構包含四大區段：

```yaml
# 1. 全域篩選 — 縮小所有視圖的資料範圍
filters:
  and:
    - file.ext == "md"
    - file.hasTag("閱讀")

# 2. 公式 — 定義計算欄位
formulas:
  days_since: 'dateDiff(now(), date, "days")'
  status_label: 'if(status == "done", "✓ 完成", "⏳ 進行中")'

# 3. 屬性設定 — 欄位顯示名稱與格式
properties:
  name:
    displayName: 書名
  author:
    displayName: 作者
  formula.days_since:
    displayName: 天數

# 4. 視圖 — 可定義多個視圖
views:
  - name: 所有書籍
    type: table
    properties:
      - name
      - author
      - rating
      - formula.days_since

  - name: 待讀清單
    type: list
    filters:
      - 'status == "待讀"'
    properties:
      - name
      - author

  - name: 書籍卡片
    type: cards
    properties:
      - name
      - cover
      - rating
```

> [!warning] 手動編輯注意
> `.base` 檔案必須是合法的 YAML。建議優先使用 Obsidian 的圖形化介面操作，需要微調時再手動編輯。縮排使用空格而非 Tab，字串值包含特殊字元時記得用引號包裹。

---

## 九、實用範例

### 範例一：閱讀清單管理

在筆記的 frontmatter 中加入閱讀相關屬性：

```yaml
---
title: 原子習慣
tags:
  - 閱讀
  - 自我成長
author: James Clear
status: 已讀
rating: 5
date: 2026-01-15
---
```

建立對應的 Base：

```yaml
filters:
  - file.hasTag("閱讀")
formulas:
  stars: 'if(rating, "⭐".repeat(rating), "未評分")'
views:
  - name: 所有書籍
    type: table
    properties:
      - name
      - author
      - formula.stars
      - status
  - name: 待讀
    type: list
    filters:
      - 'status == "待讀"'
    properties:
      - name
      - author
```

### 範例二：專案追蹤看板

```yaml
filters:
  - file.hasTag("專案")
views:
  - name: 進行中
    type: cards
    filters:
      - 'status == "進行中"'
    properties:
      - name
      - priority
      - deadline
  - name: 全部專案
    type: table
    properties:
      - name
      - status
      - priority
      - deadline
```

### 範例三：知識庫總覽儀表板

嵌入至 MOC 筆記中，動態列出相關筆記：

````markdown
## 最近新增的筆記

```bases
filters:
  - file.ext == "md"
views:
  - type: table
    properties:
      - name
      - tags
      - date
```

## 與本頁相關的筆記

```bases
filters:
  - file.hasLink(this.file)
views:
  - type: list
    properties:
      - name
      - date
```
````

> [!success] 活用心法
> Bases 最大的價值在於 **讓散亂的筆記呈現出結構**。你不需要改變寫筆記的習慣 — 只要在 frontmatter 中加上幾個屬性，Bases 就能幫你把資訊組織成清晰可查的視圖。搭配 [[打造個人知識庫#四、標籤系統：靈活的分類維度|標籤系統]] 使用，效果更佳。

---

## 延伸閱讀

- [[Obsidian 基本介紹]] — Obsidian 功能總覽與基本操作
- [[打造個人知識庫]] — 知識庫的設計原則與工作流
- [[Obsidian 外掛推薦]] — 更多實用外掛介紹
- [[Zettelkasten 卡片盒筆記法]] — 原子化筆記的經典方法論
