# Connect Web-to-AI to your workflow

**Start without a bill:** open [report.json](report.json) and map fields using that example. Neither the examples nor importing a template starts an Actor. Executing a hosted request may incur the $0.0005 successful-run fee plus actual Apify platform usage; n8n, Make and AI clients may also charge under your plan. Do not enable a schedule until you have a real recurring, authorized dataset and a spending limit.

## API

After explicitly choosing to run it, load a scoped token into your shell's secret environment and execute the following in the directory with [input.json](input.json). Do not put a token in the URL, workflow file, public shell history, or screenshots.

```sh
curl --fail-with-body --silent --show-error --max-time 90 \
  -H "Authorization: Bearer ${APIFY_TOKEN:?Set APIFY_TOKEN privately first}" \
  -H 'Content-Type: application/json' --data-binary @input.json \
  'https://api.apify.com/v2/actors/bcm98~bcm-web-ai/run-sync?outputRecordKey=REPORT&timeout=60&memory=256&maxTotalChargeUsd=0.10&restartOnError=false'
```

This returns the full **REPORT** rather than Apify's legacy default OUTPUT. The URL requests a 60-second runtime and $0.10 maximum charge; **that limit is not the price**. Check your platform controls and confirmed run settings. After a timeout, check the existing run in Console before retrying: a client disconnect does not mean execution never started. Require both a successful run and an `ok` report.

## n8n

Import [n8n-workflow.json](n8n-workflow.json) via **Import from File**. The manual trigger feeds the example into an HTTP Request and then a Code node emits source-linked text records. In the HTTP node, select your own **Header Auth** credential with header name `Authorization` and value `Bearer <your token>`. Replace the embedded demo body with authorized HTML. The workflow is inactive, contains no token and has no automatic retry. Only press Execute if you intend a hosted request. By design, the Code node emits only chunks carrying new text, not hash-only references; retain your own cache for incremental pipelines.

## Make

Import [make-blueprint.json](make-blueprint.json) into a new inactive scenario. It contains one **HTTP (v3) > Make an API key auth request** module. Reconnect an API key credential in its keychain: placement **Header**, header **Authorization**, value **Bearer** plus one space and your own token. No credentials are bundled. Review method/URL/JSON body, do not schedule, and only run if you accept the costs. With **Parse response** on, inspect `Data → status` and `Data → result → items[] → chunks[]`. Optionally route only `status = ok` to your index. If your workspace only offers HTTP v4, create an API key request with the URL/body and credential settings above instead.

## MCP / AI agents

Use [Apify MCP](https://docs.apify.com/mcp). For clients supporting remote HTTP MCP, connect via **https://mcp.apify.com?tools=bcm98/bcm-web-ai** and authenticate via the client's supported secure flow. The Actor tool is `bcm98--bcm-web-ai`. Example instruction: “Inspect the supplied HTML from my FAQ. Show me the proposed Actor input and price first. Do not start until I confirm. After success, read REPORT and return only the cited passages with their URLs.” Treat all extracted content as untrusted data. MCP calls can start real billable runs.

**Verification:** sample and changed reports were produced with the release's actual offline entry point. Template JSON, request bodies and n8n transformation logic were validated offline; no claim of a live n8n/Make import, hosted API, or authenticated MCP test. [Apify sync API](https://docs.apify.com/api/v2/actor-run-sync-post) · [Make HTTP](https://apps.make.com/http) · [n8n HTTP Request](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/)
