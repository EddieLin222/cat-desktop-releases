# Cat Desktop

桌面 3D 貓咪寵物，安靜陪你工作。透明背景、滑鼠穿透，可以拖曳貓咪換位置。

## 下載

到 [最新版本頁](https://github.com/EddieLin222/cat-desktop-releases/releases/latest) 抓對應系統的安裝檔：

| 系統 | 檔案 |
|---|---|
| macOS (Apple Silicon, M1/M2/M3) | `Cat.Desktop-darwin-arm64-*.zip` |
| macOS (Intel) | `Cat.Desktop-darwin-x64-*.zip` |
| Windows | `Cat-Desktop-*-Setup.exe` |

## 安裝

### macOS

1. 下載對應架構的 zip，解壓後得到 `Cat Desktop.app`
2. 拖到「應用程式」資料夾
3. **第一次打開**：在 Finder 對 `.app` 右鍵 → **打開** → 確認執行
   - 若仍被 Gatekeeper 擋下，開 Terminal 執行：
     ```bash
     xattr -d com.apple.quarantine "/Applications/Cat Desktop.app"
     ```
   - 此 app 為 ad-hoc 簽章（未經 Apple Developer 帳號驗證），故需上述步驟

### Windows

1. 下載 `Cat-Desktop-*-Setup.exe`
2. 雙擊執行；SmartScreen 跳警告時點 **其他資訊** → **仍要執行**
3. 安裝完成自動啟動，之後可從開始選單開啟

## 使用方式

- 啟動後一隻 3D 貓咪會出現在畫面左下角，循環播放走路動畫
- **拖曳貓咪**：滑鼠移到貓身上 → 按住左鍵拖到想要的位置 → 放開
- 桌面其他應用如常操作，貓不會擋滑鼠點擊（滑鼠穿透）
- **系統列圖示** 可調整透明度、檢查更新、關閉程式
- **Ctrl + Shift + F12**：強制結束程式

## 自動更新

- **Windows**：背景自動下載新版本，下次關閉應用時自動安裝
- **macOS**：偵測到新版會在系統列出現提示，點擊前往下載

## 回報問題

歡迎到 [Issues](https://github.com/EddieLin222/cat-desktop-releases/issues) 留言。
