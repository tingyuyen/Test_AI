---
title: AI 情緒分析助手
emoji: 🧪
colorFrom: indigo
colorTo: pink
sdk: static
pinned: false
license: mit
short_description: 在瀏覽器中使用 DistilBERT 分析英文句子的正面或負面情緒
---

# 🧪 Spaces Capabilities Demo

A dummy, hands-on sandbox for understanding what **Hugging Face Spaces** can do.

This is a **Static Space** — plain HTML/CSS/JS served straight from a git repo, free for
everyone, no GPU or paid plan required. Despite being "just static", it runs a **real
machine-learning model live in your browser** using
[🤗 Transformers.js](https://huggingface.co/docs/transformers.js) (WebGPU / WASM), with the
model weights streamed from the Hugging Face Hub CDN. No backend, no server code.

## What it demonstrates

- **In-browser ML** — sentiment analysis running client-side, zero server compute.
- **The three Space SDKs** — Static vs. Gradio vs. Docker, and when to reach for each.
- **Hardware tiers** — CPU, ZeroGPU, and dedicated GPUs, and what a free account can host.
- **The Space anatomy** — every Space is a git repo with a `README.md` frontmatter block
  that configures the runtime.

## How it was built

Created and deployed entirely from the command line with the `hf` CLI:

```bash
hf repos create <you>/spaces-capabilities-demo --type space --space-sdk static --public
hf upload   <you>/spaces-capabilities-demo . --repo-type space
```

The app uses [`index.html`](index.html) for the interface and in-browser model logic,
with [`app.css`](app.css) for the responsive visual design.

## 情緒分析功能增強

- 同時顯示正面與負面信心分數及視覺化進度條。
- 以 LocalStorage 保留最近 100 筆分析紀錄，支援刪除及確認後清空。
- 以圓環圖統計已儲存紀錄的正負面筆數與比例。
- 支援桌面及手機配置、鍵盤操作與減少動畫偏好。
- 沿用原本 DistilBERT、Transformers.js 與靜態 Space，不需要後端、資料庫或新增套件。

設計參考 Anthropic 的 [frontend-design Skill](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md)。
引用規範、實作細節與驗證方式請見[作業繳交說明](作業繳交說明.md)。
