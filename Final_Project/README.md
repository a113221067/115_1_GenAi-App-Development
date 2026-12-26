# 詐騙風險偵測系統

劉智嘉 · 2026-12-26 · [雲端 App](https://ai-fraud-detection-113221067.streamlit.app/) · [GitHub 專案](https://github.com/a113221067/115_1_GenAi-App-Development/tree/main/Final_Project)

[專題規格](SPEC.md) · [驗收題](questions.json) · [期末驗收表](期末驗收表.md) · [AI 使用紀錄](AI使用紀錄.md)

## 1 功能

收到陌生簡訊時，可以貼上已移除個資的文字，查看哪些原句值得注意、它們和哪些案例相似，以及可以怎麼查證。系統區分高、中、低風險、資訊不足與範圍外。

以「投資平台顯示獲利十萬，先繳兩萬才能提款，如何查證？」為例，重測時系統指出「先繳兩萬才能提款」，引用 I02 與 C03，顯示高風險。展開來源可以區分使用者原話和案例內的補充情境。

## 2 架構

| 元件 | 輸入與處理 | 輸出 |
|---|---|---|
| Streamlit | 檢查文字長度、金鑰、請求餘額 | 合格訊息交給 Agent |
| Agent | Responses API 根據訊息及前輪結果決定下一步，每輪最多使用一個工具 | 工具參數或最終結構化回答 |
| search_cases | 將查詢與 18 段虛構案例轉成向量，以餘弦相似度排序 | 取分數至少 0.2 的前 3 段 |
| get_checklist | 用查到的案例類別讀取本機查證指引 | 假客服、假包裹、假投資或假親友的指引 |
| check_answer | 核對原句、來源代號與查證步驟 | 通過後顯示結果、工具紀錄與 JSON 下載按鈕 |

案例與指引放在 [data](data/)，空白行分段。第一輪檢索合併處理文件與查詢，同一題再次檢索只處理新查詢。

## 3 成本估算

每題最多 4 次 Responses 和 2 次 Embedding。查證指引在本機讀取。工作階段上限 30 次，剩下不到 6 次即停止新提交。開發與驗收預算規劃為 300 次，須人工追蹤。

2026-12-26 查閱官方標準單價，以下金額為美元，每百萬 token 計算。

| 模型 | 輸入 | 輸出 |
|---|---:|---:|
| [gpt-5.4-mini](https://developers.openai.com/api/docs/models/gpt-5.4-mini) | 0.75 | 4.50 |
| [text-embedding-3-small](https://developers.openai.com/api/docs/models/text-embedding-3-small) | 0.02 | — |

假設一題各輪合計 6,000 個未快取輸入 token、600 個輸出 token、2,000 個向量輸入 token，估算費用為 (6000 × 0.75 + 600 × 4.50 + 2000 × 0.02) ÷ 1000000 = 0.00724 美元。驗收畫面共記錄 25 次 API 請求，實際費用需依各次 usage 計算。

## 4 使用方式

**雲端**　開啟頁首 App，貼上 1～1,000 字元的虛構訊息，按「開始分析」。展開引用段落與 Agent 執行紀錄，逐句核對。下載的 JSON 包含輸入文字，請勿公開私人對話。

**本機**　在 Windows 的 Repo 根目錄開啟 PowerShell，使用 Python 3.14。

```powershell
cd Final_Project
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py
```

啟動前在本機 Final_Project/.env 或 Streamlit Cloud Secrets 設定下列項目。真實金鑰、.env、.streamlit/secrets.toml 和 .venv/ 不可提交。

```toml
OPENAI_API_KEY = "填入自己的金鑰"
OPENAI_MODEL = "gpt-5.4-mini"
OPENAI_EMBEDDING_MODEL = "text-embedding-3-small"
```

部署使用 main 分支，入口為 Final_Project/app.py，套件清單為同層 requirements.txt。

## 5 限制與反思

輸入會送至 OpenAI，請先移除姓名、帳號、驗證碼等敏感內容。系統無法驗證發送者身分，低風險仍需自行查證。重新整理可能重設計數，公開部署時需另行追蹤帳號用量。

第二題第一次就找到了正確案例，卻把風險判低。這讓我發現，驗收時要分開看檢索結果和模型判斷。修正後兩次結果符合預期，仍無法保證每種改寫都能正確分類。
