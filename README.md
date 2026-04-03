# AORUS MASTER 16 AM6H 規格 RAG 檢索系統

本專案實作了一個自動化 RAG (Retrieval-Augmented Generation) 流程，能從技嘉 (GIGABYTE) 官網即時爬取最新筆電規格，並透過本地端大型語言模型回答複雜的硬體諮詢問題。

## 啟動步驟

1. **安裝環境管理工具**:
使用 `uv` 快速安裝所有依賴：Bash
    
    `pip install uv
    uv pip install --system llama-cpp-python sentence-transformers beautifulsoup4 numpy scikit-learn requests curl_cffi`
    
2. **執行爬蟲與模型載入**:
執行腳本後，系統會自動透過 `curl_cffi` 模擬瀏覽器行為抓取 AORUS 官網規格分頁，並下載經過量化的 Gemma-2-2B 模型檔案。
3. **Query 預處理**：
在進行 Query 前先將中文慣用語統一縮寫，例如：作業系統 -> OS；硬碟、儲存容器 -> storage，
增加 key 的一致性，減少SLM 在參數邏輯上偏移的錯誤。
4. **進行提問**:
系統初始化完成後，會針對預設的 20+ 個硬體問題進行測試（包含規格比對、數值檢索及遊戲建議）。

---

## 模型選擇理由：為何符合 4GB 限制？

本專案選用 **Gemma-2-2B-it (Q8_0 量化版)** 作為核心推理引擎，理由如下：

- **極低顯存占用**:
    - Gemma-2-2B 模型擁有約 26 億個參數。在 **Q8_0 (8-bit)** 量化下，模型權重大小約為 **2.7GB**。
    - 加上 KV Cache 與系統預留空間，總顯存需求穩定控制在 **3.5GB ~ 3.8GB** 之間，完美符合 **4GB VRAM**（如 RTX 3050/4050 筆電等級）的運行環境。
- **強大的上下文理解**:
    - 儘管體積小，Gemma-2 系列在邏輯推理上優於同等級的 Llama-3-8B 剪裁版，能精確區分 BZH/BYH/BXH 等不同型號間的細微差異。
- **多語言與格式支持**:
    - 搭配 `paraphrase-multilingual-MiniLM-L12-v2` Embedding 模型，系統能處理中文提問並從英文規格書中檢索正確資訊。

---

## 評測結果分析

根據 Benchmark 測試數據，系統表現如下：

### 1. 效能指標 (Quantitative)

- **TTFT (首字延遲)**: 約 10000ms ~ 50000ms。回應延遲高，使用者感受會比較慢。可能原因在 Pipeline 中 Embedding 或檢索階段耗時。
- **TPS (推論速度)**: 2-3 tokens/s。文字流暢度和生成速度慢。
- **檢索準確度**: 透過將 HTML 標籤清洗為「產品 | 規格項目 | 詳細內容」的結構化 Chunk，成功避免了小型模型常見的「變壓器與作業系統混淆」問題。

### 2. 邏輯表現 (Qualitative)

- **精準檢索**: 能正確區分 BZH (RTX 5090) 與 BXH (RTX 5070 Ti) 的 GPU 功耗與型號差異。
- **語義理解**: 當被問到「適不適合打 Valorant」時，模型能結合 240Hz 螢幕與高階 GPU 規格給出具備邏輯的正面建議，而非僅僅複述規格。
- **穩定性**: 在 1.0M:1 對比度與 500nits 峰值亮度等細節參數上，Q8 量化版保持了極高的數值精確度，未出現幻覺 (Hallucination)。

---

## 技術關鍵點

- **HTML 精煉**: 使用 `BeautifulSoup` 針對 `.spec-item-list` 進行定向爬取，解決了傳統 RAG 容易抓到無意義導覽列的問題。
- **GPU 加速**: 透過 `llama-cpp-python` 的 `n_gpu_layers=-1` 參數，將所有運算層完全卸載至 GPU，極大化推論效率。

---

## 其他觀察

1. 在製作 Chunk 時， chunk 內容愈簡短愈明瞭容易被 SLM 搜索到，同時 SLM 比較不會邏輯分析 Chunk 與 chunk 之間的關係，反而大機率會根據單一 Chunk 內容回答。
2. 在進行 Query 時，文字越簡短效果越好，例如：
詢問 " BZH 這台電腦的作業系統"可以得到正確的回覆，但詢問 "BZH 這台電腦支援什麼樣的作業系統" 時，則可能得到錯誤的回答。
推估可能因為 "支援"、"甚麼樣的" 這些字句容易模糊檢索焦點，而導致向量檢索偏移，顧可以利用 Query Refining 等方式去 Query 雜質。