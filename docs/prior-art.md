# 用到的公開先前技術

依交接文件 §2.4，新架構只用公開的一般性技術。下面每一項都是憑通用知識實作的，沒有為了這個專案另外去查文獻或程式碼；出處列的是該技術的原始發表。

| 技術 | 用在哪裡 | 出處 |
|---|---|---|
| BM25 | 詞彙召回的計分（SQLite FTS5 內建的 `bm25()`，k1=1.2、b=0.75） | Robertson、Walker 等人，Okapi at TREC-3（1994） |
| BM25F（欄位加權） | `title`、`cjk_bigram`、`cjk_word`、`latin`、`ids` 五個欄位各有權重，先把各欄位的詞頻加權相加再算 BM25 | Robertson、Zaragoza、Taylor，Simple BM25 Extension to Multiple Weighted Fields（CIKM 2004） |
| Rocchio 式的查詢擴展加權 | 下一輪查詢 = 原查詢分數 + β × 選中橋接詞的分數（`Index.fused_search`） | Rocchio，Relevance Feedback in Information Retrieval（1971） |
| 偽相關回饋（RM3 的想法） | 從已判成證據的段落抽出擴展詞。和 RM3 不同的是：擴展詞不是靠詞頻模型選，而是程式列候選、判官選（N1），或直接取 IDF 最高的（N1c） | Lavrenko、Croft，Relevance-Based Language Models（SIGIR 2001）；Abdul-Jaleel 等人，UMass at TREC 2004 |
| 迭代式檢索（IRCoT 的想法） | 「檢索 → 讀 → 決定下一步查什麼 → 再檢索」的多輪迴圈。和 IRCoT 不同的是：不生成推理文字，每一步都是讀選項字母的機率 | Trivedi 等人，Interleaving Retrieval with Chain-of-Thought Reasoning（ACL 2023） |
| 依題型決定檢索策略（Adaptive-RAG 的想法） | N2 的「證據是否足夠」決定要不要再跑一輪；N3 的題型四選一決定路線 | Jeong 等人，Adaptive-RAG（NAACL 2024） |
| CJK 字元 bigram 與詞典斷詞並用 | `cjk_bigram`、`cjk_word` 兩個欄位 | 中文資訊檢索的通用做法（例如 Lucene 的 CJKAnalyzer、NTCIR 的各屆結論）；斷詞用 jieba |
| Snowball（Porter2）詞幹 | `latin` 欄位 | Porter，Snowball: A language for stemming algorithms（2001） |
| 繁簡正規化後再比對 | 比對用的鍵值用 OpenCC 統一成同一種字體 | OpenCC 專案（BYVoid） |
| 配對 bootstrap | 所有比較的信賴區間（`evalkit`，Session A 交付） | Efron、Tibshirani，An Introduction to the Bootstrap（1993） |
| 讀第一個 token 的選項字母機率當判斷 | 所有判官呼叫 | Clarence 自己的 jevlike 專案（`clarencechien/jevlike`） |
| EmbeddingGemma 2 的非對稱檢索前綴 | N4 的 EG2 補充召回（查詢端 `task: search result \| query:`，文件端 `title: … \| text: …`） | 模型卡的建議用法，寫法取自 jevlike `bench/embed_route.py` |

S7b 之後沒有跑，所以沒有用到其他技術。

## 還沒採用、規劃 RAG 前後兩端時參考的做法（2026-12-04 加）

Clarence 請我看 [layaAsRagJudge](https://github.com/vishalmysore/layaAsRagJudge)（`ef92f02`，Apache-2.0）和 Taguri 有什麼異同。查閱紀錄在 [`clean-room-log.md`](clean-room-log.md)。這一節記比較的結果，以及哪些想法排進了 `TODO.md`。**目前沒有採用任何程式碼或設定。**

**它在做什麼**：一個全部跑在瀏覽器裡的 RAG 示範。用 MiniLM 向量撈前 3 段，用 Laya（ConvAI Innovations 的開源「typed decisions」模型，ModernBERT-large）當判官。判官只回答選擇題，每個選項得到一個機率，不生成文字。它有兩個用途：

- 檢查一句話有沒有證據支持，依機率分成自動通過、擋下、留給人看三種。
- 決定問題該送去哪個知識庫（或不用查），檢索完再問「這些段落有沒有回答這個問題」。

**和 Taguri 一樣的地方**

- 判官只做選擇題，讀選項的機率，拿到的是可以設門檻的數字。
- 全部在本機跑，不呼叫外部服務。
- 題目的寫法會影響結果，而且「直接選最高分的那個」常常行不通，要拆成幾個決定、各設門檻。

**不一樣的地方**

| | layaAsRagJudge | Taguri |
|---|---|---|
| 判官放在哪 | 檢索之前（路由）和之後（答案檢查、逐句檢查） | 檢索裡面：逐段判、選下一輪要查的詞 |
| 檢索 | 一次，前 3 段，主要靠向量 | 多輪，主要靠關鍵字，向量只補撈 |
| 判官 | 約 4 億參數，瀏覽器 CPU 上每次約 2.6 秒 | Gemma 4 26B，GPU 上每題 143 次判斷 |
| 一次判多少 | 一句話或一個問題配 3 段一起判 | 一次一段，帶著目前已有的證據 |
| 評測 | 自己寫的 72 句和 32 題，門檻在同一批題目上調 | 公開題組上千題，門檻事先寫好，配對檢定 |

**排進 TODO 的想法**

| 想法 | 對應 | 它的數字（自己的小題組，只當方向） |
|---|---|---|
| 生成之後逐句檢查，三個選項（支持／矛盾／沒提到），分成自動、擋下、待人看 | F1 | 三個選項讓錯放的比例從 28% 降到 11% |
| 檢索之後問「這些段落有沒有回答這個問題」，低於門檻就說找不到 | F2 | 32 題對 96% |
| 「信心門檻對自動處理比例」的表，換門檻不用重跑模型 | F3 | |
| 路由拆成「要不要查」和「查哪裡」，沒把握時多查一個 | F8 | 從 78% 到 94% |
| 用小的判官模型當第一關 | B11 | |

**不打算借的**

- 只靠向量撈前 3 段。Taguri 的數據顯示，問題會講出名字時關鍵字比較好。
- 向量和關鍵字的分數各自正規化後加權混合。Taguri 刻意不讓向量的分數進排序。
- 它的準確率和門檻數值。題目少，門檻又在同一批題目上調，作者自己也說數字偏樂觀。
