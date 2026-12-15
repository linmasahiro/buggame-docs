# buggame-docs（GitHub Pages）

靜態隱私權政策與支援頁網站。

## 目錄

- `/` → 導向繁中隱私權頁
- `/privacy/zh-Hant.html`、`/privacy/en.html`、`/privacy/ja.html`
- `/support/` → 導向繁中支援頁（**App Store「支援 URL」建議填這個**）
- `/support/zh-Hant.html`、`/support/en.html`、`/support/ja.html`

### 上架建議填寫

- 支援 URL：`https://linmasahiro.github.io/buggame-docs/support/`
- 隱私權政策 URL：`https://linmasahiro.github.io/buggame-docs/privacy/zh-Hant.html`

## Pages 設定（重要）

此 repo **根目錄就是網站**，不是專案裡的 `/docs` 子資料夾。

請到 GitHub → **Settings → Pages**：

1. **Build and deployment → Source** 選 **GitHub Actions**
2. 推送後會跑 `.github/workflows/pages.yml`

若仍選「Deploy from a branch」：

- Branch: `main`
- Folder: 必須是 **`/ (root)`**，不要選 `/docs`（此 repo 沒有再下一層 docs，選了會建置失敗）
