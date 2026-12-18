[README.md](https://github.com/user-attachments/files/36527403/README.md)
# Research Agent Pathfinder

Most AI research tools hand you a finished assistant. Pathfinder helps you work out what you need from one, then build your own.

You paste a prompt into an AI assistant. It interviews you about your research: your questions, the kinds of sources you rely on, your languages, your privacy limits, how much independence you want the assistant to have. Then it helps you choose sources and writes your method down as a skill, a plain-text file you can read, edit and take with you.

This repository has two parts:

| Folder | What it is | Start here if |
|---|---|---|
| [`pathfinder/`](pathfinder/) | The prompt and its reference file | You want to build your own research assistant |
| [`mycroft/`](mycroft/) | A finished research skill, built separately for one researcher's needs | You want to see how detailed a research method can get, or adapt one |

## Use Pathfinder

1. Open [`Pathfinder-prompt.md`](pathfinder/Pathfinder-prompt.md) and use GitHub's "Copy raw file" button.
2. Download [`Pathfinder-reference.md`](pathfinder/Pathfinder-reference.md).
3. Start a new conversation in your AI app. Attach the reference file, paste everything below the line marked COPY EVERYTHING BELOW THIS LINE, and send.
4. Answer the questions, and correct the assistant when it gets you wrong.

Allow 30 to 60 minutes. You can stop after any stage and pick up later. The prompt is written for paid or institutional AI plans that can search the web and create files.

## Look at Mycroft

Mycroft runs a literature search as a consultation. It shows you a plan before searching, checks in on what it found and what looks thin, and ends with a report that includes a search log and a coverage statement. Gaps are graded, so "we didn't look" is never mistaken for "nothing exists."

It is written for Claude and works best with `academic_search`, a companion server for scholarly databases that isn't published yet. Without it, Mycroft falls back on other search tools, with weaker coverage. The details are in [`tool-notes.md`](mycroft/references/tool-notes.md).

To try it, zip the `mycroft` folder and upload it as a skill in an AI app that supports them.

## What the project holds to

- **You set the terms.** The assistant follows your method, and you can read and change every line of it.
- **Show the work.** Plans come before searches, and searches are logged.
- **Say what's missing.** Reports state what was not searched.
- **Sources come from records, never from the model's memory.**
- **Diverse sources, not just more of them.** Books, theses, reports, archives, data and work in other languages count. This draws on Michael Fosmire et al.'s Information-Rich Engineering Design approach.
- **It is not a librarian.** It sends questions about access, licensing and search strategy to library staff.

## Status and known limits

This is early work. Pathfinder has been tested mostly with simulated users, and the assistants it builds still miss a lot: in the latest test they kept 14 of 45 works a good search should have found. See [TESTING.md](TESTING.md) for the results and what comes next.

## License

[MIT](LICENSE). Use it, change it, share it.

Created by Alfred Wallace, with drafting, testing and review help from AI tools (Claude and OpenAI Codex).
