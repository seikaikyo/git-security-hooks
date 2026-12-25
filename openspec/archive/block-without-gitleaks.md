---
title: 沒裝 gitleaks 時擋下 commit
type: fix
session: 362ecf05
status: completed
created: 2026-12-25
---

# 沒裝 gitleaks 時擋下 commit

## 變更內容

1. 機器沒有 gitleaks 時，pre-commit 由放行改成擋下，並印出安裝方式。
2. 環境變數 ALLOW_MISSING_GITLEAKS=1 可以不掃描提交一次，只在沒裝 gitleaks 時有作用。
3. gitleaks 自己執行失敗時顯示原因，不再顯示成找到機密。
4. 註解與 README 寫明 .gitleaksignore 與 gitleaks:allow 可以排除單筆結果。
5. 安裝程式在選擇不裝 gitleaks 時，先說明之後的 commit 會被擋。

## 影響範圍

沒裝 gitleaks 的使用者更新後會無法 commit，直到安裝或使用上面的變數。

## UI規格

無畫面變更，只有終端機文字。

## 測試計畫

暫存 repo 實測九種情況：乾淨、有機密、沒裝、沒裝加變數、有裝加變數加機密、gitleaks 執行失敗、repo 自帶設定檔、allow 註解、.gitleaksignore。
