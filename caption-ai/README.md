# Turn WebVTT and SRT subtitles into timestamped chunks for RAG

Which label should a customer keep with a returned parcel? A flattened transcript can answer “the blue dispatch label,” but cannot show where the speaker said it. [BCM Caption-to-AI on Apify](https://apify.com/bcm98/bcm-caption-ai) produces short passages with the cue timestamps and source spans attached. Use it when you already have permission to process an SRT, WebVTT or timed JSON caption track. It neither downloads a video nor transcribes audio.

## See the answer before running anything

[Open the four-cue caption file](examples/parcel-handoff.vtt) and compare it with the [actual sample output](examples/dataset.json). These are local demonstration files; viewing them does not start an Actor.

| Original caption evidence | What the output keeps |
|---|---|
| Two speakers talk between 2s and 7s. One of the cues is repeated exactly. | Chunk 1, 2–7s: Mira asks which label to keep. Ren answers: “Keep the original blue dispatch label.” The full report retains both source references for the duplicated answer cue (4–7s). |
| There are no supplied captions from 7s to 12s. | A 5-second gap splits the next instruction into another passage. Missing captions do **not** establish that the audio was silent. |
| At 12–15s Mira adds a scanning instruction. | Chunk 2, 12–15s: “Scan the label before moving the parcel to bay seven.” No timestamps, speaker names or words are invented. |

**Try your own track.** Open the [Actor](https://apify.com/bcm98/bcm-caption-ai), select its JSON input editor, and paste [the example input](examples/input.json). Replace the `captions` value with the text of an authorized file, choose its format, and keep `data_authorized` true only if you have that right. A file path or video URL is not subtitle text. The sample uses `split_gap_ms: 5000`, a 220-character chunk budget, and full dataset delivery without duplicate export strings. Start a hosted run **only** if you accept its charges.

Open the dataset from the completed run. First inspect the `summary` row, then the `item` rows for `text`, `start_ms`, `end_ms`, and `spans`. For the duplicate's exact source lines and time range, use the same run's key-value store record `REPORT`; [an example is included](examples/report.json). An AI assistant can quote “Keep the original blue dispatch label” and cite **4–7s** from the matching cue, not claim a word-level timestamp.

**Cost and limits.** The Actor fee is **USD 0.0005 per successful run**, plus actual Apify platform usage billed separately. Unsuccessful processing does not earn that custom fee, but platform usage can still apply. No third-party AI service is called. Up to 1 MiB input / 6,000 cues; batch mode separates up to 32 tracks. Character limits are not token limits. Timestamps come from your file, not a media player; the tool is not a vector database, an embedding service, translation or automatic speaker identification.

[Watch the 30-second silent walkthrough](caption-30s.mp4) · [Vietnamese subtitle file](caption-demo.vi.srt)

## Connect it once

- [Integration recipes: n8n, Make, REST and MCP](integrations.md)
- [n8n workflow JSON](workflows/caption.n8n.json) and [Make blueprint JSON](workflows/caption.make.blueprint.json)
- Tiếng Việt: xem hướng dẫn ngay bên dưới.

### Dùng nhanh bằng tiếng Việt

Có sẵn phụ đề buổi học, video hướng dẫn hoặc buổi họp mà bạn được phép xử lý? Mở [mẫu đầu vào](examples/input.json), thay phần `captions` bằng nội dung SRT/VTT của bạn và chọn đúng định dạng. Sau khi chạy thành công trên Apify, lấy đoạn lời thoại và mốc thời gian trong dataset; mở `REPORT` nếu cần dẫn chứng theo từng câu. Mẫu có 4 câu đầu vào, 1 câu trùng, trả về 2 đoạn có mốc thời gian. Bạn có thể xem trước [kết quả mẫu](examples/dataset.json) mà không cần chạy app. Giá USD 0,0005/lượt thành công, chưa gồm phí sử dụng nền tảng Apify.
