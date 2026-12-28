# 英雄命運 Heroes' Fate（Web 原型）

聚會用動畫抽籤原型。完整說明與給 AI Agent 的交接請讀：

👉 **[BRAIN.md](./BRAIN.md)** — 共用腦，濃縮過的地雷與經驗，先讀這份  
👉 [PROJECT_NOTES.md](./PROJECT_NOTES.md) — 目前狀態與變更日誌  
👉 [CLAUDE.md](./CLAUDE.md) — 專案鐵則（每個 session 自動載入）

## 快速啟動

```bash
cd /Users/longxia7hao/Heroes_Fate
python3 -m http.server 8888 --bind 0.0.0.0
```

開：http://127.0.0.1:8888/index.html

手機請用區網 IP，**不要用 127.0.0.1**。

正式網址（push 到 `main` 就自動上線）：<https://longxia7hao-dev.github.io/heroes-fate/>
