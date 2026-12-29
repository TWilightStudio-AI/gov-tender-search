[English](README.md) | 繁體中文

# gov-tender-search

## 推廣重點 ／ Why & Highlights

> **別再一個個翻政府網站找標案和補助。**<br>
> **Stop checking dozens of government sites for tenders and grants.**

標案與補助公告散在各處，版面各異、沒有共同 API。<br>
Procurement and grant announcements are scattered, with different layouts and no shared API.

- **標案與補助進同一個可搜尋資料庫**<br>One searchable database for tenders and grants
- **AI 摘要可選且有快取，不開也能用**<br>Optional cached AI summaries; works fully without them
- **可自架，資料來源與弱點寫明白**<br>Self-hosted, with sources and weaknesses documented

## 快速上手

```powershell
git clone https://github.com/TWilightStudio-AI/gov-tender-search.git
cd gov-tender-search
.\run.ps1
```

在 `.env` 設定 `APP_PASSWORD` 與 `SECRET_KEY`；資料庫一開始是空的，接著跑爬蟲。介面為繁體中文。

---

## 完整說明

可自架的 FastAPI 服務：把台灣政府標案與各部會補助計畫收進同一個 SQLite 資料庫，用本機的 LLM CLI 做標籤與摘要，提供有密碼保護的搜尋看板。

## 做什麼／為什麼

台灣的政府採購公告在單一系統，補助計畫卻散在幾十個部會與縣市網站，版面不同、截止日寫法不同、沒有共同 API。要找和自己有關的，得反覆到很多地方查。本工具按排程把它們爬進同一張表，讓你用關鍵字、標籤與截止日搜尋；而且只有在你要求時，才花 LLM 用量把招標公告變成四個白話答案：給誰、門檻是什麼、何時截止、下一步做什麼。

- **標案**——關鍵字（標題、機關、案號）、標籤、截止日區間、「只看仍開放」。資料來自 g0v 的政府採購網鏡像。
- **補助**——關鍵字、標籤、適用對象、截止日。可插拔的來源框架，內含三個可用爬蟲與 JSON 種子匯入器。
- **AI 加值刻意吝嗇。** 標籤與摘要只在批次回填、或某筆詳情頁第一次打開時執行，結果快取在資料庫。一般搜尋不會呼叫模型。
- **存取控制**——單一共用密碼加簽章 session cookie，預期放在 Cloudflare Tunnel 後面。

## 環境需求

- Python 3.10 以上，Windows 或其他平台（`.ps1` 啟動腳本只限 Windows，程式本身不限）。
- `requirements.txt` 內的套件。
- 僅經濟部補助爬蟲需要：Playwright 與已安裝的 Google Chrome。其他來源都用一般 HTTP。
- 僅 AI 加值需要：`PATH` 上已登入的 `codex` CLI。**設 `CODEX_DISABLED=true` 整個應用仍可運作**——搜尋、爬取、瀏覽不受影響，只是沒有標籤與摘要。

## 安裝

```powershell
git clone https://github.com/TWilightStudio-AI/gov-tender-search.git
cd gov-tender-search
.\run.ps1
```

`run.ps1` 會建立 `.venv`、安裝相依、把 `.env.example` 複製為 `.env`、初始化資料庫並啟動伺服器。

手動方式：

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
python scripts\init_db.py
python -m uvicorn app.main:app --reload
```

### 設定

第一次使用前編輯 `.env`：

```ini
APP_PASSWORD=choose-a-password
SECRET_KEY=<a long random string>
```

用這行產生密鑰：

```
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

**`SECRET_KEY` 沒有預設值。** 設了 `APP_PASSWORD` 卻沒設 `SECRET_KEY` 時，程式拒絕啟動，不會退回可猜的金鑰。`APP_PASSWORD` 留空（完全沒有密碼閘）時每個程序產生隨機金鑰，本機用沒問題，代表 session 重啟後失效。

其他實用設定：`CODEX_DISABLED`、`CODEX_MODEL`、`CODEX_TIMEOUT`、`DB_PATH`、`COOKIE_SECURE`（HTTPS 後面設 `true`）、`SESSION_MAX_AGE`、`CRAWL_DELAY`、`PCC_API_BASE`。

## 用法

剛初始化的資料庫是空的。抓一些標案：

```powershell
python scripts\crawl_tenders.py --query 資安 --query 軟體 --pages 2
python scripts\crawl_tenders.py --queries 工程,顧問,雲端,醫療 --pages 3
python scripts\crawl_tenders.py --query 採購 --no-deadline   # list only, fastest, no deadlines
```

抓補助：

```powershell
python scripts\crawl_grants.py --all
python scripts\crawl_grants.py --source moc --pages 50
python scripts\crawl_grants.py --source startup_sme --pages 40
python scripts\crawl_grants.py --source moea                 # opens a real Chrome window
copy data\grants_seed.example.json data\grants_seed.json
python scripts\crawl_grants.py --seed data\grants_seed.json
```

回填標籤與摘要：

```powershell
python scripts\enrich_ai.py --kind tenders --do both --limit 50
python scripts\enrich_ai.py --kind grants  --do both --limit 50
```

然後打開 `http://127.0.0.1:8000`，輸入密碼即可搜尋。`launch_board.ps1` 會在 8011 埠沒有回應時啟動伺服器，並用預設瀏覽器開啟。

### 多台機器分攤加值工作

`scripts/dispatch_enrich.py` 把加值工作分給多個 `codex` worker——本機一個，加任意數量透過 SSH 連線的——含重試與健康檢查。

worker 寫在 `workers.json`，它**不進版本控制**，因為裡面是你自己的機器名稱。複製 `workers.example.json` 修改；想放別處就用 `GTS_WORKERS_FILE` 指定。沒有 `workers.json` 時只有一個本機 worker，不用任何設定。

worker 指令刻意不帶任何略過核准或沙盒的旗標。它們處理的是直接從招標公告爬來的文字，不要在沒考慮提示注入之前把那種旗標加回去。

## API

| 方法 | 路徑 | 用途 |
| --- | --- | --- |
| GET | `/api/search/tenders?q=&tags=&deadline_from=&deadline_to=&type=&only_active=&page=` | 搜尋標案 |
| GET | `/api/search/grants?q=&tags=&target=&deadline_from=&only_active=&page=` | 搜尋補助 |
| GET | `/api/tenders/{id}` · `/api/grants/{id}` | 詳情 |
| POST | `/api/tenders/{id}/summarize` · `/api/grants/{id}/summarize` | 產生或回傳快取的 AI 摘要 |
| GET | `/api/meta/tags` | 已知標籤 |
| GET | `/healthz` | 健康檢查，含 `codex` 是否可用 |

`tags` 以逗號分隔。

## 資料到底從哪來

這一節刻意直說，因為答案比「有 API」混亂得多。

- **標案**——`https://pcc-api.openfun.app`，g0v 維護的政府採購網鏡像（2026-06 驗證可用）。搜尋結果**不含**截止日，需另外呼叫 `/api/tender` 詳情端點解析「截止投標」（民國年，自動換算）。此 API 沒有瀏覽器 `User-Agent` 與 `Referer` 會回 403，兩者都有送。
- **補助**——沒有單一乾淨的 API，`data.gov.tw` 的 REST 端點測試時回 405/404。實作了三個來源（`crawl_grants.py --all`，2026-06 驗證）：
  - **新創圓夢網**（`startup.sme.gov.tw`）——中小企業主管機關的跨部會彙整，分頁 HTML，約 265 筆。
  - **文化部獎補助**（`grants.moc.gov.tw`）——其 `API/PointListData.jsp` JSON 端點（逆向取得），不需 viewstate，含起訖日，約 44 筆。
  - **經濟部入口**（`service.moea.gov.tw`）——在 Cloudflare 後面，需用 Playwright 驅動有畫面的真實 Chrome 通過驗證才能讀 `Plan/Plan` 清單，約 30 筆。無介面模式會被擋。通過後的權杖存在 `data/` 下的持久瀏覽器設定檔。
  - 政府網站常用 TWCA 憑證，`certifi` 沒有收，`httpx` 會驗證失敗；`app/httpclient.py` 改用 `truststore` 以作業系統憑證庫驗證。
  - 查過是空的：中小企業主管機關的 `list-tw-2411`「補助」清單確實回零筆，內容改由新創圓夢網取得。
  - 要加部會：在 `crawlers/grants.py` 填一個 `HtmlSource`，或用 `--seed` 匯入 JSON。

## 已知弱點

測試套件把知道的問題記成 `xfail`，而不是假裝不存在。剩下五個，屬正確性而非安全性：

- `upsert_tender` 與 `upsert_award` 用可為空的識別欄位，SQLite 的 `UNIQUE` 與 `=` 不會把兩列 NULL 鍵視為同一筆——可能重複。
- 分派器無條件寫入加值結果，兩個 worker 同時完成同一列時會互相覆蓋。
- `codex_client.extract_json` 回傳任意 JSON 值，呼叫端卻預期是物件。
- `summarize_tender` 在 SQLite 連線仍開啟時呼叫外部模型，整趟網路往返期間都佔著連線。

另有四個同樣記錄過的問題已修好，測試改為一般斷言：session 金鑰不再預設成可猜的值、worker 指令不再略過核准與沙盒、`db.set_tags`、`db.set_summary`、`search.get_one` 與 `dispatch_enrich.collect_jobs` 在進 SQL 前會用白名單驗證表名與類型。

## 其他限制

- **爬蟲來源會壞。** 這些是對會無預警改版網站的 HTML 爬蟲。某來源抓不到東西時，先假設版面改了。
- **單一共用密碼，沒有帳號、沒有限流。** 那是個人看板的門鎖，不是授權系統。對外之前請放在 Cloudflare Access 或同等機制後面。
- **介面、標籤與 AI 摘要是繁體中文。**
- **除了 `CRAWL_DELAY` 之外沒有逐站限速。** 請有禮貌，這些是公部門伺服器。
- **經濟部爬蟲會開出可見的瀏覽器視窗**，無法在無畫面主機上無人值守執行。
- **AI 輸出就是模型輸出。** 標籤與四段摘要可能有錯。每筆都連回原始公告；依截止日或資格行動前請先讀原文。

## 授權

MIT，見 [LICENSE](LICENSE)。
