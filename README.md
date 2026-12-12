# NotionAgent

Memoryless Streamlit Q&A over a Notion page using Gemini 2.0 Flash (no session caching). Every question re-fetches and re-indexes the whole page, including subpages and child databases, and sends that text to Gemini; nothing is kept between questions.

> **Third-party API.** Inputs (the indexed Notion page text and your question) are sent to the third-party model API named above (Google Gemini). API keys belong in Streamlit secrets or environment variables and must never be committed.

Status: prototype (February 2025).

## What it does

- Takes a Notion page URL and a question, then walks the page recursively with the Notion API: blocks, nested blocks, child pages and child database entries (`fetch_block_children`, `fetch_database_entries` in `NotionAgent.py`).
- Re-indexes the page from scratch on every click of **Get Answer**; there is no caching of page content or chat history (`main` and `fetch_notion_content` in `NotionAgent.py`).
- Sends the full indexed text plus the question in a single prompt to Gemini, using the model id `gemini-2.0-flash-exp` through the `google-generativeai` SDK (`query_gemini` in `NotionAgent.py`).
- Shows a running count of indexed pages and database entries, and an optional expander with the exact text passed to the model.

## Quick start

Requires Python 3, a Notion integration token with read access to the target page, and a Gemini API key.

1. Create a virtual environment and install the dependencies.

   Windows (PowerShell):

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

   macOS / Linux:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

   `requirements.txt` lists `streamlit`, `openai`, `notion-client` and `google-generativeai` (unpinned). `openai` is not imported by the app.

2. Create `.streamlit/secrets.toml` (do not commit it). The app reads exactly these two keys from `st.secrets` at startup:

   ```toml
   NOTION_API_KEY = "your-notion-integration-token"
   GEMINI_API_KEY = "your-gemini-api-key"
   ```

   The app does not read environment variables directly; put the keys in Streamlit secrets.

3. In Notion, share the target page with your integration (the integration can only read pages it has been given access to).

4. Run the app:

   ```bash
   streamlit run NotionAgent.py
   ```

   Paste a Notion page URL, type a question, and click **Get Answer**.

## How it works

1. `extract_page_id` pulls the 32-character hex page ID out of the URL and formats it as a UUID.
2. `fetch_notion_content` retrieves the page title, then `fetch_block_children` pages through the block tree (100 blocks per request). Child pages are followed recursively, child databases are queried with `fetch_database_entries`, and blocks with children are descended into. A `visited` set prevents revisiting the same block or database.
3. Blocks are flattened to text with light Markdown-style formatting (headings, bullets, to-dos, code fences, quotes).
4. `query_gemini` builds one prompt ("indexed content + Question + Answer:") and calls `gemini-2.0-flash-exp`. The answer is shown below the input fields.

## Status and limitations

- **Experimental model id and legacy SDK.** The UI says "Gemini 2.0 Flash", but the code calls the experimental id `gemini-2.0-flash-exp` via the legacy `google-generativeai` package, not a GA model id or Google's newer `google-genai` SDK. If Google retires that id, every query returns an "Error querying Gemini: ..." message.
- **Unpinned dependencies.** `requirements.txt` has no versions, and the app has not been updated since February 2025; newer releases of `notion-client`, `google-generativeai` or `streamlit` may break it.
- **Unused dependency.** `openai` is installed by `requirements.txt` but never imported.
- **Cost and speed scale with page size.** Each question re-walks the entire page tree and sends all of its text in one prompt. There is no chunking, retrieval or truncation, so very large pages are slow, use many Notion API calls, and can exceed the model's input limit.
- **Silent Notion errors.** If the Notion token is missing (the code falls back to a placeholder string) or the page is not shared with the integration, block-fetch errors are only logged and the app typically shows "No content found in the page." instead of an authentication error.
- **No access control.** Keys come from the deployer's Streamlit secrets and there is no login or visitor-supplied key. If you deploy it publicly, anyone with the URL can read any page shared with your Notion integration and spend your Gemini quota.
- Answers are LLM output and can be wrong or incomplete; check them against the page (the "Show Indexed Content" expander shows exactly what the model saw).

## License

Released under the [MIT License](LICENSE).
