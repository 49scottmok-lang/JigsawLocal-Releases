# 拼圖助手 · JigsawLocal

[下載最新 Android 安裝檔](https://github.com/49scottmok-lang/JigsawLocal-Releases/releases/latest/download/JigsawLocal.apk) · [版本紀錄](https://github.com/49scottmok-lang/JigsawLocal-Releases/releases)

**v2.0.0 起可以完全離線使用，毋須電腦、Wi-Fi 或配對。** 支援 Android 9 或以上嘅 ARM64 手機，包括 Galaxy S24 Ultra。安裝包亦有 x86_64 版本供模擬器使用。已喺 Android 12 模擬器用合成相片測試，未喺 S24 Ultra 真機或實物千片拼圖驗證。

## 開始使用

1. 已裝舊版可按「檢查更新」。首次安裝請下載 `JigsawLocal.apk`，核對來源後跟 Android 提示安裝。毋須安裝 `update.json`。
2. 開啟 App，選擇手機內嘅完整拼圖參考相，拖動四角排除外框。輸入實際行列，25 × 40 只係預設。
3. 將 5–15 片散件正面向上放喺平坦淨色底，留空隙同清空相片四角。由上而下拍照，然後按「選取散件相片」。
4. 核對編號相片、候選行列同順時針角度。點候選會放大目標位置，亦可以手動輸入。分數只供排序，唔係機率。實際核對後先按「確認位置」。低紋理、重複圖案及重疊散件可能配錯，請特別留意。

## v2.1 重複圖案同低紋理

- 先確認容易認出嘅鄰片，核對方向。其餘散件會自動參考已確認位置嘅凸凹輪廓再排序。揀錯位置可以復原。
- 天空、牆身等低紋理區域建議喺柔光下拍攝，避免反光。完全相同嘅花紋有時仍然分唔到，分數高亦要核對。
- 升級後，喺原本嘅拼圖入面重新揀同一張散件原相，就可以用新版重新分析。原檔同每片輪廓必須一致，原有確認位置會保留。經通訊軟件壓縮、編輯或重拍嘅圖片會當新一批。

相片由 Android 系統選擇器提供，建議選本機 JPG、PNG 或 WebP，每檔最多 64 MiB。首次處理一幅拼圖需要建立索引，建議先試 12MP 相。App 本機執行 OpenCV 辨識，參考圖、編號相片、縮圖、候選同進度只存喺 App 私有空間。**清除 App 資料或解除安裝會刪除手機進度**。舊版電腦進度仍然留喺電腦，唔會自動同步或匯入。

## 更新及驗證

每次冷啟動及相隔約六小時再返回 App 時會檢查更新，亦可手動按「檢查更新」。有新版本就自動下載，核對簽署、SHA-256、大小、版本同套件名稱。最終安裝由 Android 提示確認。離線時只會暫停更新，解拼圖照常運作。

- 套件名稱 `hk.jigsawlocal`
- 簽署憑證 SHA-256 `0916b0b763690540b687d2561908f344f7cd2d257641ebdb0cc481779c125e83`
- 使用 [OpenCV](https://opencv.org/) 4.12.0、[Flux-15/jigsaw-solver](https://github.com/Flux-15/jigsaw-solver) 及 [texmex76/puzzle-piece-finder](https://github.com/texmex76/puzzle-piece-finder) 嘅方法。安裝檔附有 Apache 2.0 及 MIT 授權。
