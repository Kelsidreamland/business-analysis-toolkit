# Business Analysis Toolkit

把產品、商業模式、競品、定價或通路問題，路由到 31 個商業分析框架中的 3–5 個，輸出可執行的商業判斷卡。

## 內容

```text
business-analysis-toolkit/
├── SKILL.md
├── references/
│   └── 31-frameworks.md
├── tests/
│   └── smoke-tests.md
├── LICENSE
└── README.md
```

## 安裝到 Hermes Agent

### 從資料夾安裝

把整個 `business-analysis-toolkit` 資料夾複製到目標 profile：

```bash
mkdir -p ~/.hermes/profiles/<profile-name>/skills/business-analysis-toolkit
cp -R business-analysis-toolkit/* ~/.hermes/profiles/<profile-name>/skills/business-analysis-toolkit/
```

重新開始 session 後載入：

```text
/skill business-analysis-toolkit
```

或啟動時預載：

```bash
hermes -s business-analysis-toolkit
```

### 從 GitHub 安裝

若 repo 根目錄就是本套件，可使用 raw `SKILL.md` URL：

```bash
hermes skills install https://raw.githubusercontent.com/<owner>/<repo>/main/SKILL.md --name business-analysis-toolkit
```

注意：這種單檔安裝方式未必會一起帶入 `references/31-frameworks.md`。要保留完整 31 框架，建議 clone／下載整個 repo，再複製整個資料夾。

## 使用範例

```text
請用 business-analysis-toolkit 快速篩選：
我們想做一個替自由工作者自動追客戶款項的 SaaS，月費 12 美元，先從台灣市場開始。
```

```text
請用 Offer 拆解模式評估：
這三個功能應該綁成同一訂閱，還是拆成一個主產品加兩個 add-on？
```

```text
請用競品／平台判斷模式評估：
我們是否該把產品上架某 Marketplace？平台抽成 30%，但有現成流量。
```

## 核心原則

- 不會機械式套完 31 個框架。
- 每次只選 3–5 個最能改變決策的框架。
- 強制分開已知事實、假設與缺口。
- 結論必須附最小驗證、繼續條件與退出條件。
- 預設繁體中文，可依使用者要求切換語言。

## License

MIT
