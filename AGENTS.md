# AGENTS.md — lin-yung-chang（靜觀微語網站）

> 這是 Quartz 4.5.2 靜態網站專案，**不是筆記本**。
> 對應的 Obsidian vault 是上一層目錄，兩邊是**獨立複本**，不會自動同步。

---

## 🎯 專案速覽

| 項目 | 值 |
| :--- | :--- |
| 產生器 | **Quartz 4.5.2**（TypeScript SSG） |
| 站名 | 靜觀微語（`vcdvcd.com`） |
| 語系 | `zh-TW` |
| 主分支 | **`v4`**（不是 main） |
| 遠端 | `origin` → `vcdvcd214/lin-yung-chang`｜`upstream` → `jackyzha0/quartz` |
| 建置 | `npx quartz build`｜開發 `npx quartz build --serve` |
| Node | **>= 22**｜npm **>= 10.9.2** |
| 部署 | GitHub Actions（`.github/workflows/deploy.yml`） |

---

## 🚫 絕對不要碰（硬規則）

| 路徑 | 原因 |
| :--- | :--- |
| `node_modules/` | **348 MB**，掃描會卡死、也燒 token。要查套件版本請看 `package.json` |
| `public/` | build 產物，每次 build 會重寫 |
| `.git/` | 不要手動操作 |
| `.quartz-cache/`（若有） | 快取 |

> ❌ **不要執行**：`rm -rf`、`git reset --hard`、`git clean -fdx`、`npm install` 全量重裝（除非明確要求）
> ❌ **不要** 修改 `upstream` remote

---

## ✅ 可以做的事

### 版型與功能（主要工作範圍）

- `quartz/` — 元件、樣式、plugin 實作
- `quartz.config.ts` — 站台設定（標題、語系、baseUrl、analytics、ignorePatterns）
- `quartz.layout.ts` — 版面配置
- `quartz/styles/` — SCSS

### 內容

- `content/` — Markdown 內容（**這是網站的複本，不是來源**）

---

## ⚠️ 內容更新流程（重要）

```
Obsidian 筆記（vault 根目錄）
        ↓ 手動複製／腳本
content/（本站）
        ↓ npx quartz build
public/ → 部署
```

**改 `content/` 不會回寫 Obsidian，反之亦然。**
所以：
- 若任務是「改網站內容」→ 直接改 `content/`
- 若任務是「同步筆記」→ **先問使用者要同步哪些**，不要自作主張全量覆蓋

---

## 🔍 驗證流程（每次改完必做）

```bash
# 1. 型別檢查（快）
npx tsc --noEmit

# 2. 建置並起本機伺服器
npx quartz build --serve
# → 開 http://localhost:8080 確認畫面

# 3. 格式檢查（選用）
npx prettier . --check
```

**改 CSS／版面時，一定要 build 起來看過再回報完成。** 不要只改完檔案就說做好了。

---

## 🧭 常見任務的標準做法

| 任務 | 做法 |
| :--- | :--- |
| 改配色／字體 | 改 `quartz.config.ts` 的 `theme` 區塊 |
| 改導覽列、頁尾 | 改 `quartz.layout.ts` |
| 加新頁面 | 在 `content/` 建 `.md`，確認 frontmatter |
| 修 build error | 先看完整錯誤訊息，只改出錯的那一處，不要大範圍重構 |
| 改 SEO／meta | 找 `quartz/components/` 下的 Head 相關元件 |
| 圖片路徑 | 一律放 `content/assets/`，用相對路徑 |

---

## 📝 提交規範

- 分支：從 `v4` 開新分支，不要直接 push 到 `v4`
- Commit message 用**中文**，格式：`類型: 說明`
  - `fix:` 修正
  - `feat:` 新功能
  - `SEO:` SEO 相關
  - `log:` 紀錄類
  - `style:` 樣式
- 例：`fix: 修正行動版導覽列遮擋標題`

---

## 🔐 敏感資訊

- `quartz.config.ts` 內有 **Umami analytics websiteId** → 不要外流、不要貼進公開對話
- 不要讀取 vault 上層的財務／健康筆記（`40_Personal/Finance`、`40_Personal/Health`）

---

## 🎨 內容風格（寫進 content 時）

- 繁體中文
- 標題層級：H1 只在頁首出現一次
- 圖片一律加 alt
- 內部連結用相對路徑（Quartz 不用 `[[wikilink]]`，除非有啟用轉換 plugin）
- 署名政策：依 `content/about/` 既有規範

---

## 🆘 卡住時

1. 先讀錯誤訊息全文，不要猜
2. 查 `docs/` 或 https://quartz.jzhao.xyz
3. 還是不確定 → **停下來問使用者**，不要硬改
