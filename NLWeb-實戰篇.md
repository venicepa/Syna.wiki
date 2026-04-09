# NLWeb 本地端建置避坑指南 (Troubleshooting Guide)

歡迎來到 NLWeb 專案！在本地端建置 Agentic RAG（檢索增強生成）環境時，由於套件相依性與環境設定的複雜度，開發者常會遇到一些連線與資料庫錯誤。這份指南記錄了本地端建置過程中常見的五大關卡與完整的破解步驟。

## 📑 目錄

1. [Qdrant 版本衝突 (API 不相容)](#1-qdrant-版本衝突-api-不相容)
2. [幽靈資料庫作祟 (降級後依然報錯)](#2-幽靈資料庫作祟-降級後依然報錯)
3. [虛擬環境迷航記 (找不到套件)](#3-虛擬環境迷航記-找不到套件)
4. [消失的 AI 大腦 (遺漏依賴套件)](#4-消失的-ai-大腦-遺漏依賴套件)
5. [空白資料庫的假警報 (No valid output)](#5-空白資料庫的假警報-no-valid-output)
6. [💡 開發者除錯心法總結](#-開發者除錯心法總結)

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


## 2. 幽靈資料庫作祟-降級後依然報錯