# ThreadBrief

ThreadBrief turns copied GitHub issue discussions, release conversations, and meeting notes into a handoff for maintainers. It organizes explicit decisions, committed actions, and open questions. Each item includes a line number and a verbatim excerpt so the reader can trace it back to the conversation.

## Run the demo

Python 3.9 or later is sufficient. The demo replays a hand-written fixture for a fictional release discussion and runs the same citation verification as a live request.

```sh
python3 threadbrief.py examples/release-discussion.txt --replay examples/release-handoff.json
```

In the example, the team decides to keep the existing default cache location, Maya commits to documenting the migration, and the removal of the legacy path reader remains open.

## Generate a handoff with Grok

Set `XAI_API_KEY` in your shell using a key from the xAI console, then run:

```sh
python3 threadbrief.py path/to/discussion.txt
```

The CLI sends the discussion to the [xAI Responses API](https://docs.x.ai/developers/rest-api-reference/inference/responses) with structured output and `store: false`. Use discussions you have permission to share. The default model is `grok-4.7`. Pass `--model` to select another compatible model, or `--json` to export a verified response for replay.

## What the verifier checks

ThreadBrief checks that every item has a valid category, cites a real line, and quotes text that occurs verbatim on that line. If any citation fails, the command exits with an error before producing a handoff. A valid quote can still be paired with a misleading summary, so review each item against its excerpt before acting on it.

## Next milestone

Build a labeled set of public, permissioned issue discussions and measure extraction precision and recall by category, plus the rate of invalid citations before verification. Include reversed decisions, tentative proposals, and actions whose owners are unclear.
