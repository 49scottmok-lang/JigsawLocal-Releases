# 拼圖助手 · JigsawLocal

[下載最新 Android 安裝檔](https://github.com/49scottmok-lang/JigsawLocal-Releases/releases/latest/download/JigsawLocal.apk) · [版本紀錄](https://github.com/49scottmok-lang/JigsawLocal-Releases/releases)

Android 9 或以上。呢個係 **Windows 版 JigsawLocal 嘅手機用戶端**，需要電腦開住拼圖助手。只喺可信任嘅私人網絡配對，圖片同配對資料經區域網絡 HTTP 傳送。拼圖識別同進度儲存由電腦負責。

1. 用手機下載並開啟 `JigsawLocal.apk`，核對來源後依照 Android 提示安裝。
2. Windows 電腦雙擊 `Start Puzzle.cmd`，按「手機連線」。手機同電腦要連接同一可信任網絡。
3. 手機打開「拼圖助手」，按「掃描二維碼」或貼上電腦顯示嘅完整網址。請勿分享配對碼。每次重啟電腦服務都要重新配對。
4. 選取完成圖、設定網格同上載散件相片。候選分數只供排序，請逐片核對。

## Android 更新

每次冷啟動及相隔約六小時再返回 App 時，會向本庫檢查更新。亦可按「檢查更新」。新版本會自動下載，核對簽署、SHA‑256、檔案大小、版本同套件名稱後，先會提示安裝。最後一步需要喺 Android 確認。GitHub 暫時不可用時，區域網絡配對仍然可以使用。更新只涵蓋手機用戶端。

- 套件名稱為 `hk.jigsawlocal`。
- 簽署憑證 SHA‑256 為 `0916b0b763690540b687d2561908f344f7cd2d257641ebdb0cc481779c125e83`。
- 相機只用嚟掃描 QR 碼。相片由系統選擇器提供。GitHub 只供取得版本資料及安裝檔。
- App 包含 [ZXing Core 3.5.3](https://github.com/zxing/zxing/tree/zxing-3.5.3)，Apache License 2.0 全文隨安裝檔附上。
