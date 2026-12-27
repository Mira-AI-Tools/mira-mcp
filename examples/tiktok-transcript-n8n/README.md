# Turn a TikTok transcript into a Telegram draft with n8n and Google Sheets

A recipe clip says “Pour in the milk.” The words **1 cup** flash on screen. If you send the transcript straight to a writer, they have to guess the amount or watch the clip again. Give the editor one more field in the spreadsheet instead — the detail to check before posting.

This n8n workflow takes one public TikTok video and prepares a draft for human review. It ends in Google Sheets. There is no Telegram connection or send action.

| Choose a file | What you can do |
| --- | --- |
| [Download the offline n8n demo](https://raw.githubusercontent.com/Mira-AI-Tools/mira-mcp/main/examples/tiktok-transcript-n8n/offline-demo.json) | Try a fictional clip and a duplicate submission. No credentials or external calls. |
| [Download the full workflow JSON](https://raw.githubusercontent.com/Mira-AI-Tools/mira-mcp/main/examples/tiktok-transcript-n8n/tiktok-review.json) | Connect Mira MCP, a chat model and Google Sheets. |
| [Download the sheet headers](https://raw.githubusercontent.com/Mira-AI-Tools/mira-mcp/main/examples/tiktok-transcript-n8n/review.csv) | Create an empty review queue with the exact column names. |

If your browser displays a file as text, save it with its original extension. In n8n, open a blank workflow and [import the JSON file](https://docs.n8n.io/workflows/export-import/).

## Try the same clip twice without connecting accounts

1. Import `offline-demo.json` and execute the whole workflow. Open **Check the draft**.
2. Look at the example row below. The spoken opening and the suggested copy are separate. The question points the reviewer back to the overlay.
3. In **Sample clip and reviewer**, change `already_reviewed:false` to `already_reviewed:true`. Run the workflow again. **Skip existing rows** should return zero items. In this example you manually simulate a sheet that already contains the clip.

| Column | Sample output |
| --- | --- |
| `source` | Full TikTok URL with the tracking query removed |
| `opening_line` | Toast the oats. |
| `draft` | Toast the oats, then pour in the milk. The video overlay shows one cup. |
| `fact_to_check` | Does the one-cup label refer to milk or oats? |
| `reviewer` | Editor |
| `status` | draft |

The example simulates the lookup, video extract and model response. It uses the same URL normalization, duplicate check, transcript parser and draft validation as the connected workflow.

## Connect a real TikTok video to Google Sheets

Import `tiktok-review.json` into a separate workflow. Use a public video you have permission to process.

1. **Create the queue.** Import the [CSV](review.csv) into a private Google spreadsheet. Name the tab `Review`. In **Find existing source** and **Append review row**, select the same spreadsheet, tab and Google credential. Keep the lookup filter on `source`.
2. **Connect the transcript tool.** [Set up Mira MCP and check your access](https://mira-ai-skill.pro/docs/mcp/?source=gh&utm_campaign=n8n-tiktok-draft). You need a Mira key with available analyses. In both [MCP Client nodes](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.mcpClient/), select the same private Bearer credential. The public endpoint is already set. Keep the key out of the workflow file.
3. **Choose a writer.** The template has an Ollama Chat Model node. Select a model your n8n instance can reach or connect another compatible chat model. It receives speech, on-screen text and the caption. Review what your model provider can store before using customer material.
4. **Submit one link.** In **Paste a video and reviewer**, enter a full TikTok video URL and reviewer initials. Open shortened links first. Run manually, review the six fields in Sheets and check the flagged claim against the video.

## What happens if Mira is still processing?

```mermaid
flowchart LR
  A[Video URL] --> B{Already in Review?}
  B -->|Yes| C[Stop]
  B -->|No| D[parse_video]
  D --> E{Ready?}
  E -->|Pending| F[Wait and read the same job]
  F -->|Up to 3 checks| E
  E -->|Yes| G[Draft and validate]
  G --> H[Append one review row]
```

A pending response contains a `job_id`. The workflow waits five seconds and calls `get_result` with that ID up to three times. If the last check is still pending, keep the ID for a later lookup. The workflow stops without writing a partial draft. Missing or truncated speech also stops this version.

## The acceptance test for your sheet

After the first successful run, change the status to `approved` and edit the draft by hand. Submit the same full link with a different tracking query. The original edit should survive, and there should still be one row. Run one submission at a time. Two concurrent runs can both finish the lookup before either writes a row.

**Test scope.** We checked both files with the n8n workflow SDK and ran the example logic locally. The connected template still needs an end-to-end run with your own credentials. Its sample text is illustrative.

For a separate study workflow, see [YouTube transcript to practice questions in Dify](../youtube-transcript-dify/).
