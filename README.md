# n8n AI Search Visibility & Competitive Gap Tracker

Reusable **n8n** workflow template for tracking brand visibility (GEO) and true competitive losses across four AI answer engines (**ChatGPT**, **Gemini**, **Google AI Mode**, and **Bing AI Mode**) via the [cloro](https://cloro.dev) API.

![Workflow Architecture](assets/workflow-architecture.png)

## What it does

- Runs a balanced suite of **12 buyer prompts** across three funnel stages: **Research** (4 unbranded problem-space prompts), **Consideration** (4 shortlisting prompts), and **Shopping** (4 comparison and TCO prompts).
- Queries **4 AI answer engines** per prompt (48 total calls per full run).
- Computes deterministic visibility metrics inspired by [`geo-tracker`](https://github.com/victorkzam/geo-tracker):
  - **Named %**: brand mention rate across answers.
  - **Cited %**: domain and subdomain citation rate.
  - **Avg First Position**: character offset of first brand mention.
  - **Funnel & Engine Splits**: visibility by buyer stage and answer engine.
  - **True Competitive Losses vs. Conceptual Noise**: separates prompts where a tracked competitor won while your brand missed from pure conceptual answers where no competitor appeared.

## Architecture highlights

1. **0-Credit Pre-Flight Guard**: Calls `GET /v1/credits` (0 credits) before spending budget and stops cleanly if remaining credits are below the run threshold.
2. **Free-Plan Concurrency Safety**: Uses `SplitInBatches` (`batchSize: 1`) with retry resilience so the workflow runs reliably within cloro's 1-concurrent-job Free Plan limit (204 credits per 48-call run, fitting comfortably inside the 500-credit free trial).
3. **Deterministic Extraction**: Uses longest-term-first, non-overlapping regex matching for brand mentions and normalized domain/subdomain matching for citations, avoiding LLM-judge drift.
4. **Competitive-Loss Filtering**: Flags third-party cited pages only when a tracked competitor was actually named or cited in the same answer, keeping GTM action lists free of non-competitive noise.

## Quick start

1. **Import the workflow**: Open n8n, choose **Import from File**, and select `workflow.json`.
2. **Set environment variables** in your n8n instance:
   - `CLORO_API_KEY`: Your cloro API key from `cloro.dev`.
   - `SMOKE_TEST`: Set to `true` for a 1-prompt × 4-engine smoke test (17 credits) before running all 12 prompts.
   - `SPREADSHEET_ID` *(optional)*: Target Google Sheet ID if you connect a Google Sheets output node.
3. **Configure your brands & prompts**:
   - Edit the `prompts` array in **Load 12 Prompts x 4 Engines**.
   - Edit the `BRANDS` array in **Compute GEO Visibility & Gaps** with your brand name, domains, aliases, and competitors.
4. **Execute**: Run with `SMOKE_TEST=true` first to verify credentials and parsing, then set `SMOKE_TEST=false` for the full 48-call benchmark.

## License

MIT
