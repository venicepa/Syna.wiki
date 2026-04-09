# NLWeb 本地端建置避坑指南 (Troubleshooting Guide)

歡迎來到 NLWeb 專案！在本地端建置 Agentic RAG（檢索增強生成）環境時，由於套件相依性與環境設定的複雜度，開發者常會遇到一些連線與資料庫錯誤。這份指南記錄了本地端建置過程中常見的五大關卡與完整的破解步驟。


install guide
https://github.com/nlweb-ai/NLWeb/blob/main/docs/nlweb-hello-world.md


## 📑 目錄

1. [Qdrant 版本衝突 (API 不相容)](#1-qdrant-版本衝突-api-不相容)
2. [幽靈資料庫作祟 (降級後依然報錯)](#2-幽靈資料庫作祟-降級後依然報錯)
3. [虛擬環境迷航記 (找不到套件)](#3-虛擬環境迷航記-找不到套件)
4. [消失的 AI 大腦 (遺漏依賴套件)](#4-消失的-ai-大腦-遺漏依賴套件)
5. [空白資料庫的假警報 (No valid output)](#5-空白資料庫的假警報-no-valid-output)
6. [開發者除錯心法總結](#6-開發者除錯心法總結)

---

## 1. Qdrant 版本衝突 (API 不相容)

**🔴 症狀：**
啟動伺服器或執行測試腳本時，終端機出現以下錯誤：
* `1 validation error for CreateCollection (Extra inputs are not permitted)`
* `'AsyncQdrantClient' object has no attribute 'search'`

**🔍 原因：**
Qdrant 官方發布了 1.16.0 以上的新版本，大幅修改了底層的 API 和 metadata 格式。NLWeb 既有的程式碼無法辨識新格式，也找不到舊版的 `.search` 指令。

**✅ 解法：**
強制將虛擬環境中的 `qdrant-client` 降級回相容的版本。
```bash
pip install "qdrant-client<1.16.0"
```

## 2. 幽靈資料庫作祟 (降級後依然報錯)
🔴 症狀：
即使套件已經降級，測試時仍然噴出 1 validation error for CreateCollection。

🔍 原因：
雖然程式碼的套件換成了舊版，但硬碟裡還殘留著剛才用「新版」建立的資料庫實體檔案。舊程式看不懂新檔案的格式而崩潰。

注意： NLWeb 預設將本地資料庫存在上層目錄的 data/db，而不是目前的 AskAgent/python 目錄下。

✅ 解法：
跨目錄進行徹底大掃除，刪除殘留檔案，讓降級後的系統自動重建乾淨的資料庫。
確保你目前在 AskAgent/python 目錄下
```bash
rm -rf ../data/db
```

## 3. 虛擬環境迷航記 (找不到套件)
🔴 症狀：
明明已經執行過 pip install，執行腳本時卻跳出：
ModuleNotFoundError: No module named 'aiohttp'

🔍 原因：
在啟動了虛擬環境（如 (myenv) 或 nlweb）的狀態下，習慣性輸入了 python3 script.py。指定 python3 會導致系統越過虛擬環境，跑去呼叫系統全域（未安裝套件）的乾淨 Python。

✅ 解法：
謹記虛擬環境黃金守則：只要看到終端機前面有虛擬環境的標誌，執行程式時一律只能打 python，絕對不要加 3。
```bash
# ❌ 錯誤用法
python3 test_query.py

# ✅ 正確用法
python test_query.py
```

## 4. 消失的 AI 大腦 (遺漏依賴套件)
🔴 症狀：
在測試連線 (check_connectivity.py) 時，LLM 和 Embedding 全部亮紅燈，顯示：
No module named 'google.generativeai'

🔍 原因：
建立或切換到新的虛擬環境時，沒有安裝到 google.generativeai。雖然該套件已被 Google 標記為過期 (Deprecated)，但 NLWeb 目前的底層實作依然強制依賴它。

✅ 解法：
手動補齊關鍵依賴套件。
```bash
pip install google-generativeai
```

## 5. 空白資料庫的假警報 (No valid output)
🔴 症狀：
LLM 和資料庫都已連線成功 (✅)，但測試腳本或網頁搜尋卻回報 No valid output received 或找不到資料。

🔍 原因：
這是預期中的正常現象。因為我們在除錯過程中（步驟 2）把舊資料庫砍掉重建了，裡面是全空的，系統自然撈不到任何文件。

✅ 解法：
執行「資料灌入 (Ingestion)」程序。透過官方提供的腳本，將目標資料（如 Podcast 的 RSS feed）轉換成向量並寫入資料庫：
```bash
# 進入資料夾
cd data_loading

# 匯入範例 RSS 資料 (格式: python -m db_load <RSS網址> <自訂網站名稱>)
python -m data_loading.db_load [https://feeds.megaphone.fm/VMP5705694065](https://feeds.megaphone.fm/VMP5705694065) Today-Explained
```

💡 進階提示： 如果只是為了驗證連線，不需要等幾百集全部跑完。只要確認終端機已經開始處理並寫入（約 10-20 秒），即可按 Ctrl+C 中斷，此時資料庫已有足夠資料供前端測試搜尋。


## 6. 開發者除錯心法總結

未來在開發或修改 NLWeb 專案時，若遇到不明錯誤，請依序檢查這四個核心問題：

📍 「我在哪個虛擬環境？」 (是否啟動了正確的環境？)

⌨️ 「我呼叫的指令是不是加了 3？」 (在虛擬環境內只能用 python)

📦 「套件版本是否跟專案要求的一致？」 (特別是 qdrant-client 等經常改版的核心套件)

🧹 「是否有舊版髒資料殘留？」 (刪除 data/db 重來治百病)