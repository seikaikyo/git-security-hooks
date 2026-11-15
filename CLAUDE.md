# git-security-hooks

全域 git pre-commit hook：每次 commit 前用 gitleaks 掃描已暫存的內容，掃到機敏資料就擋下 commit。

## 檔案

| 路徑 | 用途 |
|------|------|
| `hooks/pre-commit` | hook 本體，執行 `gitleaks protect --staged` |
| `hooks/gitleaks.toml` | hook 固定使用的 gitleaks 設定（沿用 gitleaks 預設規則） |
| `install.sh` | 檢查 gitleaks 是否安裝，把 `core.hooksPath` 設成這個 repo 的 `hooks/` |
| `README.md` | 使用說明（英文，內含正體中文與日文折疊區塊） |

## 設計約束

- hook 一律帶 `--config hooks/gitleaks.toml`，不採用被 commit 的 repo 自己的 `.gitleaks.toml`。
- `hooks/gitleaks.toml` 不存在時 hook 直接擋下 commit，不在沒有設定的情況下掃描。
- 安裝方式是全域 `core.hooksPath` 指向這個目錄，所以改 `hooks/` 內的檔案會立刻影響本機所有 repo。

## 驗證

沒有自動化測試。改 `hooks/pre-commit` 後在暫存 repo 手動驗三種情況：

1. 乾淨的 commit 通過（結束碼 0）。
2. 暫存一個假的權杖字串，commit 被擋（結束碼 1）。
3. 目標 repo 帶有放行所有路徑的 `.gitleaks.toml` 時，第 2 項仍然被擋。

## 部署

沒有線上服務。使用者 clone 後執行 `./install.sh`。
