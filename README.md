# 國小排課工作室・公開試用與問題回報

[開啟公開試用站](https://nheslai.github.io/course-scheduling-playground/) · [回報問題或建議](https://github.com/NhesLai/course-scheduling-playground/issues/new/choose) · [完整原始碼](https://github.com/NhesLai/course-scheduling-pages)

試用站使用虛構示範資料，每個人的修改各自保存在自己的瀏覽器，不會讀取或更動內湖國小正式資料庫。

可測試：三階段配課、一至六年級科目與節數、同格單雙週課程、拖曳排課、自動排課、衝堂檢查、教師鐘點 Excel、版本與備份。

## 回報方式

1. 在試用站重現問題，記下頁尾版本號與版本代碼。
2. 使用上方「回報問題或建議」，登入 GitHub 後選擇問題回報或功能建議。
3. 提供操作步驟、預期／實際結果、瀏覽器與示範資料截圖。

## 維護者發布試用版

Actions → Publish public trial → Run workflow，輸入原始儲存庫完整 source SHA；留白使用 main。測試通過後發布試用站。網站 release.json 與頁尾會顯示實際來源版本。

本儲存庫管理公開測試、Pages 發布與 Issues；程式碼在上方原始碼儲存庫統一維護。只有測試確認的版本，才另行手動發布 Cloudflare 正式站。

授權：網站原始碼為 AGPL-3.0-only，來源及授權見原始碼儲存庫 LICENSE 與 NOTICE.md。
