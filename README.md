# BCM AI DataBridge: examples and workflows

Five affordable tools for authorized data snapshots on Apify. Browse these free learning resources before you run anything. **No Actor implementation source, customer data, or credentials included.** The demo inputs are synthetic; example results were generated offline with the released implementation. Videos are illustrated walkthroughs of those samples.

| Tool | Use case | Examples and integrations | Apify Actor fee* |
|---|---|---|---:|
| HTML to Markdown & RAG chunks | Convert supplied HTML to clean, source-tied chunks | [Guide, data, video, templates](web-ai/README.md) · [Open on Apify](https://apify.com/bcm98/bcm-web-ai) | $0.0005/run |
| Sitemap & internal link auditor | Detect sitemap/noindex and supplied HTTP evidence conflicts | [Guide, data, video, templates](site-index/README.md) · [Open on Apify](https://apify.com/bcm98/bcm-site-index) | $0.001/run |
| Product price & offer change tracker | Compare offers and review candidate prices against declared costs | [Guide, data, video, templates](product-offer/README.md) · [Open on Apify](https://apify.com/bcm98/bcm-product-offer) | $0.001/run |
| Ad creative change & deduplication | Compare authorized ad snapshots | [Guide, data, video, templates](ad-compact/README.md) · [Open on Apify](https://apify.com/bcm98/bcm-ad-compact) | $0.001/run |
| SRT & WebVTT to AI chunks | Turn supplied captions into timestamped retrieval passages | [Guide, data, video, templates](caption-ai/README.md) · [Open on Apify](https://apify.com/bcm98/bcm-caption-ai) | $0.0005/run |

\*Actor fee per successful run **plus actual Apify platform usage**. Failed, non-ok and blocked reports do not trigger the custom successful-run event; platform usage may still be billed. No subscription or per-row custom fee. Always review charges before running. Reading these examples does not incur an Actor run.

## Getting started

- [English introduction](GUIDE.md) · [Hướng dẫn tiếng Việt](GUIDE.vi.md).
- Each guide includes a free-to-read example input, actual offline report and video. n8n/Make examples are inactive/manual; configure your own securely stored credentials only if you choose a billed hosted call. Templates have been checked offline; live connector import and execution are not certified.
- API and MCP examples illustrate authorized use with the Apify platform. These tools do not independently crawl sites, download video, transcribe audio, predict advertising revenue, or change customer storefront prices.
- Use synthetic or authorized data only; do not send private data or tokens in JSON inputs. Review costs and rights before scheduling repeat runs.

For product questions use the corresponding Actor page. Five separate hosted Actors are offered by BCM98; this repository is documentation and examples only.
