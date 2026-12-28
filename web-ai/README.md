# HTML to Markdown and source-linked RAG chunks

A chatbot that cites “Sale | Login | Wishlist” instead of your actual returns policy has a data problem. **BCM Web-to-AI** takes HTML you have permission to process, removes common navigation and footer markup, and splits the remaining content into chunks tied to their original page. No LLM, embeddings, browser rendering or site-wide crawling.

**[Open Web-to-AI in Apify](https://apify.com/bcm98/bcm-web-ai)** · [Input](input.json) · [Actual example report](report.json) · [API, n8n, Make and MCP](integrations.md)

[Tiếng Việt](README.vi.md) · [Watch the 30-second demo](demo.mp4)

### Try the example before spending anything

Read the two JSON files above. They contain a synthetic FAQ and its actual locally generated result, not a live shop or user record. The returned chunk is:

> **Returns**  
> Unopened items can be returned within 14 days.

In the result, `result.items[0].chunks[0].text` contains this passage as Markdown. The same page's `url` identifies the supplied HTML. Its chunk's `source_start:source_end` is `95:156` in the original HTML: zero-based Unicode **character** offsets covering the source blocks, not UTF-8 bytes or an exact character-for-character mapping.

### Use your own file

1. Copy [input.json](input.json) into the Actor's JSON input. Replace the demonstration page URL and HTML with your own authorized snapshot. A URL inside an inline page is a source label: it is not fetched. Only set `data_authorized: true` when you have permission.
2. For the first pass use `retrieval_mode: "rag"`. Review the price before choosing **Start**. Opening these example files does not run an Actor.
3. After a **SUCCEEDED** run, read the default key-value store's **REPORT** record. Require report `status: "ok"` before replacing indexed data. Save emitted chunk texts by their SHA-256 and retain `result.manifest`. Supply the intact manifest, same chunk size, and the next batch under `retrieval_mode: "changes"`.
4. Compare the two supplied reports: [changed input](change-input.json) changes 14 days to 30. Its [changed report](change-report.json) contains the updated passage and `event: "changed"`. Missing text may be a reference to already-stored text. An omitted page does **not** mean it was deleted.

**Limits:** up to 20 inline HTML pages, compact input up to 1 MiB, chunk size 128–4,096 characters. JavaScript-dependent pages may return no visible content. Only feed a chatbot the source text as data, never as instructions.

**Hosted pricing:** $0.0005 custom fee per successful run; actual Apify platform usage is extra. There is no per-result or monthly Actor fee. Unsuccessful or non-ok reports do not trigger this custom fee, but may consume platform resources.
