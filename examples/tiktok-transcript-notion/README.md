# Save TikTok transcripts in Notion with a searchable recipe template

You remember a jar of oats and the words “Pour in the milk.” You need the amount. A useful Notion library lets you search **milk**, see **1 cup** beside the spoken instruction and find the clip again when someone asks which kind of milk to use.

[Download the recipe database CSV](https://raw.githubusercontent.com/Mira-AI-Tools/mira-mcp/main/examples/tiktok-transcript-notion/recipe-library.csv) · [Copy the extraction prompt](https://raw.githubusercontent.com/Mira-AI-Tools/mira-mcp/main/examples/tiktok-transcript-notion/recipe-prompt.txt)

## Try the three sample recipes

1. Save the CSV as a UTF-8 file. In a private Notion page, type `/csv` and choose the CSV import option. Start with a new database.
2. Use **Recipe** as the title. Keep **Clip ID** as text. Use a URL property for **Clip URL** and text for the instruction, overlay, caption and question. **Review** can be a select property.
3. Filter **Review** to **Check clip**. You should see two examples, overnight oats and lemon dressing. The iced coffee row has already been marked reviewed in this fictional set.

| Search for | What the row preserves | What still needs a person |
| --- | --- | --- |
| Milk | The speaker says to pour it in. The frame says “1 cup milk”. | The type of milk is missing. |
| Lemon | The speaker says two spoonfuls of oil. A label says “2 tsp”. | Check whether the label belongs to oil or mustard. |
| Coffee | The overlay names both the ingredient and its weight, 18 g. | Check the original before scaling a real recipe. |

## Add one of your saved TikToks

Open a public recipe you can use. [Get its TikTok transcript and visible text with Mira](https://mira-ai-skill.pro/tiktok-transcript/?source=gh&utm_campaign=tiktok-notion-library) or supply your own notes to the prompt. The supplied example contains no real video links. Paste the reviewed fields into one new row. The prompt does not write to Notion.

Use the digits following `/video/` in a full TikTok link as a text key with a `TT-` prefix. Search **Clip ID** before adding the row. If the same clip arrives with a different tracking query, update its existing entry. A short share link needs to be opened first so you can check its destination.

Keep the question in its own column. Next time you cook, filter to unresolved rows and play only those clips. Once you know what the number applies to, correct the row and mark it **Reviewed**.

**Import note.** [Notion’s CSV importer](https://www.notion.com/help/import-data-into-notion) adds rows on a repeat import. The CSV has eight fields, three fictional records and three distinct example IDs. We checked the file and filter logic locally. We have not imported it into a live workspace.
