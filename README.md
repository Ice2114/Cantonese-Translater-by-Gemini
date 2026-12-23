# 🎙️ DeepSeek 多語言即時語音翻譯機

> 以 DeepSeek AI 驅動的瀏覽器端即時語音翻譯工具：講者說話 → 瀏覽器辨識語音 → DeepSeek 翻譯 → MQTT 雲端頻道即時推送給觀眾。**無需伺服器、無需安裝**，只需一個瀏覽器和一把 DeepSeek API Key。

---

## 📖 目錄

- [功能特點](#-功能特點)
- [運作原理](#-運作原理)
- [事前準備](#-事前準備)
- [快速開始（講者端）](#-快速開始講者端)
- [觀眾端使用方式](#-觀眾端使用方式)
- [檔案結構](#-檔案結構)
- [自訂設定](#-自訂設定)
- [安全與隱私](#-安全與隱私)
- [已知限制](#-已知限制)
- [疑難排解](#-疑難排解)
- [常見問題](#-常見問題)
- [English Quick Start](#-english-quick-start)
- [貢獻與授權](#-貢獻與授權)

---

## ✨ 功能特點

- **即時語音辨識**：使用瀏覽器內建 Web Speech API，支援廣東話、國語、英文、日文、韓文。
- **DeepSeek AI 翻譯**：呼叫 `deepseek-chat` 模型，將語音內容翻譯成目標語言。
- **自動分段翻譯**：每 15 秒自動將語音緩衝區送交翻譯，亦可按「⚡ 強制翻譯並發送」即時觸發。
- **雲端房間廣播**：透過 MQTT 公共 Broker 建立房間，觀眾用一條連結即可收看。
- **逐字翻譯紀錄**：每句原文與譯文即時顯示，可**編輯**、**撤回／恢復**，並一鍵下載 `.txt`。
- **手動輸入備援**：可手動輸入原文與譯文；填了譯文會跳過 DeepSeek 直接廣播。
- **API Key 本機保存**：Key 存在瀏覽器 Cookie，只會送往 DeepSeek 官方 API，不經本專案伺服器。
- **失敗自動重試**：DeepSeek 請求失敗時以指數退避重試（預設 3 次），失敗時保留原文並提示。
- **用量計數**：畫面顯示累積翻譯字數（僅供參考，實際收費以 DeepSeek 帳單為準）。

---

## ⚙️ 運作原理

```
講者瀏覽器 (index.html)
 ├─ Web Speech API ──► 語音辨識成文字
 ├─ DeepSeek API   ──► /chat/completions 翻譯
 └─ MQTT 發佈      ──► wss://broker.emqx.io:8084/mqtt
                                │
                                ▼
觀眾瀏覽器 (viewer.html?room=房間號) 訂閱並即時顯示
```

整個流程沒有自建後端；房間、翻譯、推送都由瀏覽器直接完成。

---

## 🧰 事前準備

| 項目 | 說明 |
| --- | --- |
| **DeepSeek API Key** | 前往 [platform.deepseek.com](https://platform.deepseek.com/) → API keys 建立，格式為 `sk-...`。帳戶需有可用餘額。 |
| **瀏覽器** | 建議 **Chrome 或 Edge（桌面版）**。Web Speech API 在其他瀏覽器支援有限。 |
| **麥克風權限** | 首次使用時瀏覽器會詢問，請按「允許」。 |
| **HTTPS 網址** | 建議部署到 GitHub Pages 等 HTTPS 靜態空間；以 `file://` 直接開啟無法正常使用麥克風／Cookie。 |
| **網路** | 需要連線至 DeepSeek API、公共 MQTT Broker 及語音辨識服務。 |

---

## 🚀 快速開始（講者端）

1. **取得 DeepSeek API Key**
   到 [DeepSeek 平台](https://platform.deepseek.com/api_keys) 建立並複製 Key（`sk-` 開頭）。

2. **開啟講者端頁面**
   開啟已部署的講者端網址（例如 `https://<你的帳號>.github.io/<你的專案>/`）。本機測試請見下方「本機測試」。

3. **建立房間**
   輸入房間號碼（預設隨機產生，如 `room1234`），按「**建立/開啟房間**」。
   成功後畫面會顯示綠字「🟢 房間【xxx】雲端頻道已建立」，並出現觀眾分享網址。

4. **輸入 API Key**
   貼上 DeepSeek API Key，按「**驗證並啟用 DeepSeek**」。成功後顯示「✅ 已成功綁定 DeepSeek Key」。
   Key 會以 Cookie 保存 365 日，下次開啟自動填入。

5. **選擇語言**
   - 「講者語言（辨識）」：廣東話／國語／普通話／英文／日文／韓文。
   - 「目標語言（翻譯）」：英文／廣東話／簡體中文／日文／韓文／法文／西班牙文。
   - 錄音中切換「講者語言」會自動重啟麥克風；切換「目標語言」即時生效。

6. **開始翻譯**
   按「**開始錄音翻譯**」，允許麥克風後即可說話。系統每 15 秒自動彙整翻譯，亦可隨時按「⚡ 強制翻譯並發送」。即時緩衝區與最新譯文會顯示在右上「即時狀態卡片」。

7. **分享給觀眾**
   將畫面上的「🔗 觀眾分享網址」傳給觀眾，例如：
   `https://<你的帳號>.github.io/<你的專案>/viewer.html?room=room101`

8. **結束與匯出**
   按「**停止並生成紀錄**」。在逐字紀錄中可「✏️ 編輯」或「❌ 撤回／↩️ 恢復」，最後按「**下載紀錄 (.txt)**」保存。

> 💡 播送中的訊息可直接在講者端編輯或撤回，變更會即時同步到已連線的觀眾端（需觀眾端支援 control 訊息）。

### 本機測試

```bash
# 任選一種靜態伺服器，不要直接雙擊 HTML（file://）
npx serve .
# 或使用 VS Code 的 Live Server
```

然後開啟 `http://localhost:3000/`（講者端）及 `http://localhost:3000/viewer.html?room=room101`（觀眾端）。
⚠️ 若用本機網址，講者端顯示的觀眾連結仍是寫死的 GitHub Pages 網址，需自行修改（見 [自訂設定](#-自訂設定)）。

---

## 👥 觀眾端使用方式

1. 開啟講者提供的連結：`viewer.html?room=<房間號>`。
2. 網址中的 `room` 必須與講者端設定的房間號**完全一致**。
3. 觀眾端無需輸入 API Key，只需保持頁面開啟即可接收即時翻譯。
4. 同一房間可容納多位觀眾；一個房間同一時間建議只有一位講者。

---

## 📁 檔案結構

```
.
├── index.html    # 講者端（收音、DeepSeek 翻譯、MQTT 發送）
├── viewer.html   # 觀眾端（訂閱房間、即時顯示）
└── README.md
```

> 本專案的講者端即為本次提供的 HTML；若你的專案使用其他檔名（例如 `speaker.html`），請一併更新觀眾連結。

---

## 🔧 自訂設定

所有設定都在講者端 HTML 的 `<script>` 內：

| 想改什麼 | 位置 / 關鍵字 | 預設值 |
| --- | --- | --- |
| 觀眾端網址 | `const baseURL = '...'` | `https://ice2114.github.io/Cantonese-Translater-by-Gemini/viewer.html` |
| MQTT Broker | `mqtt.connect('wss://broker.emqx.io:8084/mqtt')` | EMQX 公共 Broker |
| 房間 Topic | `company/trans/room/${roomVal}` | 見左 |
| 自動翻譯間隔 | `setInterval(..., 15000)` | 15 秒 |
| DeepSeek 模型 | `model: "deepseek-chat"` | `deepseek-chat` |
| API 端點 | `https://api.deepseek.com/chat/completions` | 官方 Chat Completions |
| 重試次數 | `translateWithRetry(text, retries = 3, delay = 1000)` | 3 次，起始延遲 1 秒 |
| 辨識語言清單 | `<select id="inputLang">` | 6 種 |
| 翻譯語言清單 | `<select id="outputLang">` | 7 種 |
| 翻譯提示詞 | `translateWithRetry()` 內的 `system` message | 專業即時口譯員角色 |
| 取樣溫度 | `temperature: 0.3` | 0.3 |

**重點提示**：若你要把專案部署在自己的 GitHub Pages／其他網域，**必須**將 `baseURL` 改成你的 `viewer.html` 位址，否則觀眾連結會指向錯誤的網站。

若要提高正式場合的可靠性，建議把公共 MQTT Broker 換成自架或商用 Broker（支援帳號密碼／TLS），並同步修改 `viewer.html` 的連線設定。

---

## 🔐 安全與隱私

- **API Key 僅存在你的瀏覽器**：以 Cookie 保存（365 日），只會發送到 `api.deepseek.com`，不會傳給本專案或房間其他使用者。但同網域下的其他腳本可讀取 Cookie，請勿在共用電腦上保存 Key；不用時可清除 Cookie。
- **公共 MQTT Broker 沒有存取控制**：房間 Topic（`company/trans/room/<房間號>`）可被猜測，任何知道 Topic 的人都能訂閱。**切勿傳送個人資料、機密內容或商業敏感資訊**。正式使用請改用有認證的 Broker。
- **翻譯內容會送往 DeepSeek**，受 DeepSeek 的服務條款與隱私政策約束。
- **紀錄只存在瀏覽器記憶體**：重新整理或關閉頁面即消失；請在結束前下載 `.txt`。本專案沒有後端資料庫。
- **翻譯準確度**：AI 翻譯可能出錯，重要場合請人手核對；本工具不保證即時性與 100% 準確。

---

## ⚠️ 已知限制

- **瀏覽器限制**：Web Speech API 以 Chrome／Edge 桌面版最穩定；手機及其他瀏覽器可能無法使用或功能受限。
- **需要網路**：語音辨識、DeepSeek 翻譯、MQTT 廣播全部依賴網路。
- **有延遲**：預設每 15 秒才送一次批次翻譯，加上模型回應時間，字幕會有數秒至數十秒延遲；可按「強制翻譯」或縮短間隔。
- **歷史不持久**：關閉頁面後紀錄消失（可手動下載）。
- **公共 Broker 穩定性**：`broker.emqx.io` 為免費公共服務，可能間歇不穩或限流；不適合正式公開活動。
- **房間無密碼、無佔用保護**：別人輸入同一房間號即可加入或讀取。
- **用量計數僅為字數估算**：DeepSeek 按 Token 計費，畫面數字不等於帳單金額。
- **瀏覽器直接呼叫 API**：若遇到跨域（CORS）或被網路環境阻擋，需要改用後端代理，屆時 API Key 亦應移離前端。

---

## 🛠️ 疑難排解

| 症狀 | 可能原因 | 解決方法 |
| --- | --- | --- |
| 彈出「瀏覽器不支援 Web Speech API」 | 非 Chrome／Edge 或版本太舊 | 改用最新版 Chrome／Edge 桌面瀏覽器 |
| 麥克風沒有反應／一直未授權 | 未允許權限；使用 `file://` 或非 HTTPS | 在網址列允許麥克風；改用 HTTPS 或本機伺服器 |
| 「🔴 雲端連線失敗」 | 網路問題、公共 Broker 不穩 | 檢查網路；稍後重試；改用其他 MQTT Broker |
| 按「驗證並啟用」沒有作用 | Key 不是 `sk-` 開頭或貼上了空白 | 重新複製完整 Key |
| 翻譯結果顯示「⚠️ DeepSeek 翻譯失敗」 | Key 無效、餘額不足、限流或網路錯誤 | 到 DeepSeek 平台檢查 Key 與帳單；看 Console 錯誤碼 |
| HTTP 401／402／429 | 401 Key 錯誤、402 餘額不足、429 速率限制 | 更正 Key、充值、稍後再試 |
| 觀眾看不到內容 | 房間號不一致、講者未成功建立房間、觀眾端斷線 | 確認網址 `room=` 與講者相同；重新整理觀眾端 |
| 觀眾連結 404 | `viewer.html` 不在同一 repo，或 `baseURL` 指向別人的網址 | 更新 `baseURL` 並確認 `viewer.html` 已部署 |
| 重新整理後紀錄不見 | 紀錄只存記憶體 | 先按「下載紀錄 (.txt)」再離開 |
| 頁面可以開但一直沒字幕 | 未按「開始錄音翻譯」、麥克風權限被拒、瀏覽器未收音 | 逐步檢查狀態提示與 Console |

> 偵錯時可以打開瀏覽器的開發者工具（F12）→ Console，查看 `DeepSeek 翻譯失敗`、MQTT 錯誤等訊息。

---

## ❓ 常見問題

**Q1. 需要付費嗎？**
DeepSeek API 按用量收費，你需要自行在 DeepSeek 平台充值。本專案本身免費，公共 MQTT Broker 亦是免費服務。

**Q2. API Key 會外洩嗎？**
Key 只存在你的瀏覽器 Cookie，並只送往 `api.deepseek.com`。但它是明文儲存於本機，請勿在別人的電腦使用；使用完可清除 Cookie。

**Q3. 可以多人同時觀看嗎？**
可以，同一房間可有多位觀眾；但建議同一時間只有一位講者，避免訊息混亂。

**Q4. 房間有密碼／私密性嗎？**
沒有。公共 Broker 的 Topic 沒有存取控制，只要有房間號就能訂閱，請勿傳送敏感內容。

**Q5. 支援手機嗎？**
以桌面版 Chrome／Edge 體驗最佳；手機瀏覽器的 Web Speech API 支援不一，可能無法使用。

**Q6. 可以改用其他模型或自架翻譯服務嗎？**
可以，在 `translateWithRetry()` 修改 API 端點、`Authorization` 與 payload；若要接自架後端，建議同時把 Key 移至後端。

**Q7. 紀錄可以永久保存嗎？**
本工具沒有雲端存檔；請在結束前「下載紀錄 (.txt)」自行保存。

**Q8. 為何房間號是隨機的？**
頁面每次載入會產生預設 `roomXXXX`，你可以改成易記的號碼，例如 `conf2025`。

---

## 🌍 English Quick Start

**DeepSeek Multi-language Real-time Voice Translator** — browser-only speech recognition + DeepSeek translation + MQTT room broadcast. No server, no installation.

1. Create a DeepSeek API Key at [platform.deepseek.com](https://platform.deepseek.com/api_keys) (`sk-...`). Your account needs credit.
2. Open the speaker page (the HTML in this project, served over **HTTPS**, e.g. GitHub Pages) in **Chrome or Edge** on desktop.
3. Enter a room ID (e.g. `room101`) and click **建立/開啟房間** (Create/Open room).
4. Paste and activate your DeepSeek API Key.
5. Choose the speaker language and the target language.
6. Click **開始錄音翻譯** (Start) and allow microphone access. Speech is batched and translated every 15 seconds; use **⚡ 強制翻譯並發送** to translate immediately.
7. Share the **viewer link** (`viewer.html?room=room101`) with your audience. The room ID must match.
8. Click **停止並生成紀錄** (Stop), then **下載紀錄 (.txt)** to export the transcript.

**Notes:** the public MQTT broker has no authentication — do not broadcast confidential content. The API key is stored in a browser cookie and is only sent to DeepSeek. For production, use a private broker and fix the hard-coded `baseURL` to your own `viewer.html`.

---

## 🤝 貢獻與授權

- 歡迎提交 Issue 或 Pull Request 回報問題、修正翻譯提示詞或改善介面。
本專案以 **MIT License** 開源，版權持有人為 **ice2114**。

```
Copyright (c) 2026 ice2114
```

意思是你可自由使用、修改、再發佈甚至商用，**唯一要求**是保留本專案的版權聲明與授權聲明（即 `LICENSE` 檔內容）。完整條款見專案根目錄的 [LICENSE](LICENSE)。

---

<p align="center">Made with ❤️ for live communication · Powered by DeepSeek AI</p>
