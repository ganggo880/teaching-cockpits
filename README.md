# 教學駕駛艙集合 · teaching-cockpits

用 Claude Code + NotebookLM 打造的互動教學頁面，統一收納各主題的「教學駕駛艙」，以 GitHub Pages 部署。

## 線上瀏覽
- 首頁：`https://ganggo880.github.io/teaching-cockpits/`
- 三角形的基本性質：`https://ganggo880.github.io/teaching-cockpits/triangle/`

## 目錄結構
```
teaching-cockpits/
├── index.html        # 入口首頁（列出所有駕駛艙）
├── .nojekyll         # 停用 Jekyll，靜態檔（含中文檔名）原樣提供
├── triangle/         # 三角形的基本性質駕駛艙
│   ├── index.html
│   └── assets/…
└── （未來主題）/
```

## 每個駕駛艙的共同特色
- 黑板粉筆風格、響應式（RWD）
- 各教學重點：NotebookLM 簡報輪播 ＋ 互動視覺化 ＋ 形成性評量 ＋ 資訊圖表
- 右側浮動工具：抽籤 · 計時器 · 畫筆
- 教師／學生模式切換
- YouTube 教學影片嵌入

## 新增一個駕駛艙
1. 新增一個主題子資料夾（例如 `circle/`），放入該駕駛艙的 `index.html` 與 `assets/`。
2. 在根目錄 `index.html` 複製一張卡片、指向新資料夾。
3. commit 後推上 GitHub，Pages 會自動更新。

## 部署設定
GitHub Pages：**Settings → Pages → Deploy from a branch → `main` / `(root)`**。
