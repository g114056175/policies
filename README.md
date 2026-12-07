# policies

<https://g114056175.github.io/policies/>

我自己開發的小工具，連接第三方服務（Google OAuth、其他平台的開發者應用程式）時需要的公開說明頁與隱私權政策。靜態 HTML，沒有建置步驟；放在 GitHub Pages（`g114056175.github.io/policies/`），不依賴自訂網域。

| 路徑 | 用途 |
|---|---|
| `youtube/` | YouTube Data API 用戶端說明（OAuth 同意畫面的「應用程式首頁」） |
| `youtube/privacy.html` | 隱私權政策（OAuth 同意畫面的「隱私權政策連結」） |

新增服務：開一個資料夾放 `index.html`（說明）和 `privacy.html`，再加進根目錄 `index.html` 的表格。工具新增用途或存取新資料時，先更新對應頁面與生效日。

不放任何密鑰、權杖或 client secret。
