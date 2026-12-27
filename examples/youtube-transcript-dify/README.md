# Turn a YouTube transcript into practice questions with quotes in Dify

A photography teacher says, “Put the camera on a tripod before taking the shot.” A student asks which tripod to buy. A useful study card should leave the model name blank.

This Dify workflow makes **one practice card per run**. Paste a transcript and leave the question blank to generate one. Or supply your own question to test what the excerpt actually supports.

**[Download the Dify app package](https://raw.githubusercontent.com/Mira-AI-Tools/mira-mcp/main/examples/youtube-transcript-dify/youtube-study.ifpkg)** · [Inspect the YAML](youtube-study.yml) · [Get the sample transcript](https://raw.githubusercontent.com/Mira-AI-Tools/mira-mcp/main/examples/youtube-transcript-dify/lesson.txt)

## Import the app and try a two-sentence lesson

1. In Dify Studio, [import the package as a new app](https://docs.dify.ai/en/cloud/use-dify/workspace/export-import-apps). Use the standalone YAML if your workspace expects a DSL file. Import just one format.
2. In **Ask about the excerpt**, select a chat model that can return JSON. The exported workflow uses the OpenAI integration with `gpt-4o-mini`. You need access to a model in your own workspace. No credentials are included.
3. Paste the following passage into **Transcript excerpt**. Leave **Question** blank and run the test.

> Put the camera on a tripod before taking the shot. Use the timer to avoid touching the camera.

In our test the app asked “What should you do before taking the shot with the camera?” and answered “Put the camera on a tripod.” The supporting sentence was the first line of the lesson. Generated wording can vary.

## Ask the question the speaker never answers

Keep the excerpt fixed for the first two runs. For the third, clear the transcript field. These are the results we saw in Dify Studio with the sample above.

| Input | Result | Supporting text |
| --- | --- | --- |
| Why does the instructor use the timer? | To avoid touching the camera. | “Use the timer to avoid touching the camera.” |
| Which tripod model does the instructor use? | Not stated in this excerpt. | Empty |
| Same lesson with no transcript supplied | Transcript unavailable. No exercise created. | Empty. The model was skipped. |

The distinction matters in a study app. An unanswered question is a cue to look elsewhere in the lesson. A missing transcript means the exercise has no source.

## Decide whether to keep a card

The workflow checks whether a proposed quote occurs in the excerpt character for character. For a useful counterexample, pair the answer “Model A” with the real sentence about the timer. The sentence occurs in the lesson, yet it says nothing about a particular tripod. **Read the quote with the question in front of you** before adding the card to a deck.

| Output | What to do next |
| --- | --- |
| `status = quote_found` | Underline the words supporting the answer. Reject the card if you cannot find them. |
| `status = not_stated` | Keep the quote empty. Try a longer passage if the excerpt cuts off early. |
| `status = review` | Inspect the response. A missing quote, invalid JSON or a paraphrase presented as a quotation can trigger review. |
| `input_status = no_transcript` | Supply speech text before trying again. |

## Use your own YouTube lesson

Copy a passage from YouTube’s transcript panel if available. To start from a public link in Claude or ChatGPT, [get the YouTube transcript with Mira](https://mira-ai-skill.pro/youtube-transcript/?source=gh&utm_campaign=dify-youtube-cards) and paste the spoken excerpt into Dify. The app accepts up to 10,000 characters and a question of up to 400 characters.

The workflow takes text as input. A Mira account is optional when you already have the transcript. Only send excerpts you are allowed to share with your chosen model provider. A number shown only on a slide needs a separate visual check.

**Test scope.** We ran all four paths in Dify Studio using the sample text, then exported the app. A fresh import in a second workspace and automatic video retrieval were outside that test.

For the Python check behind this example, read [Testing YouTube Transcript Q&A in Dify](https://mira-ai-tools.hashnode.dev/youtube-transcript-qa-dify-python).
