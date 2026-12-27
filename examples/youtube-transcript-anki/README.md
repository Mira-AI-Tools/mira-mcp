# Make Anki flashcards from a YouTube transcript with evidence for each answer

“Which tripod model did the instructor recommend?” sounds like a sensible flashcard. The lesson says to use a tripod and never names a model. A useful deck needs a rule for throwing that question away.

[Download six Anki cards](https://raw.githubusercontent.com/Mira-AI-Tools/mira-mcp/main/examples/youtube-transcript-anki/flashcards.txt) · [Read the six-line sample lesson](https://raw.githubusercontent.com/Mira-AI-Tools/mira-mcp/main/examples/youtube-transcript-anki/lesson.txt)

## Import the sample in Anki Desktop

Save the card file as UTF-8 plain text. Choose **File → Import**, select the file and use a test deck with the **Basic** note type. The file sets the separator to Tab and marks the third column as tags. In the preview, check **Front**, **Back** and **Tags** in that order. Keep HTML off.

On a first import into a clean collection, expect six notes. The tags group the questions into camera setup, lighting and comparison. If you already imported the file, check the duplicate settings before updating any notes. See [Anki’s text import guide](https://docs.ankiweb.net/manual/importing/text-files).

## Check a card against its source

| Part | Example |
| --- | --- |
| Front | Why does the photographer use a timer in this exercise? |
| Back | To avoid touching the camera. |
| Evidence on the back | [L2] Use the timer to avoid touching the camera. |
| Reject | What delay did the photographer set? The passage gives no duration. |

The bracketed IDs are line numbers we added to a short example. They are useful even when you don’t have timestamps. The source line belongs on the back so it cannot give away the answer during review.

## Build a deck from another lesson

Copy an excerpt from a lesson you can use or [extract a YouTube transcript with Mira](https://mira-ai-skill.pro/youtube-transcript/?source=gh&utm_campaign=youtube-anki-cards). Check whether it covers the section you want. Number individual sentences and give the following instruction to your assistant.

> Make up to six flashcards from these numbered lines. Ask one concrete question per card. On the back give a short answer, the line ID and one exact sentence that supports it. If the sentence only mentions the topic, drop the question. Put the question, answer with evidence and topic tag in three tab-separated fields. Use a single line per note. Return plain text without a heading.

Read each answer alongside the cited sentence. A matching quotation can still support a different fact. Save the accepted rows with the same three header lines as the sample, then check the preview. For a second lesson, give similar questions distinct context so their fronts stay unambiguous.

**What we checked.** All six sample rows have three fields, unique fronts and a matching sentence at the stated line. The sample is original teaching material. We checked it locally without importing into an Anki collection.
