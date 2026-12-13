# Novelist plugin for Claude

Shape a story with Claude, then let Novelist turn it into a finished book. Novelist plans and writes a complete, original novel in parts with continuity and quality checks (about 200 phone pages at the default length, in 23 languages), illustrates the cover and every part opening, and emails it to you as a formatted EPUB for Kindle and other e-readers, a print-ready PDF or both, usually within 30 to 120 minutes of payment. Claude can describe the story through the guided wizard's fields or as one free text, and set an art style, cover direction, a dedication or a gift recipient's email; in the studio you can add photos of your main characters, a dedication photo or a cover photo. Finished novels can continue as a series and, when offered, be ordered as a printed copy in any format or as an audiobook. Novelist can also make a personalized song, written and sung for someone from the memories you share, and a personalized comic book or an illustrated children's picture book, drawn page by page in the look you choose, with the people in it drawn from your photos.

The plugin bundles:

- **The Novelist connector**, a remote MCP server at `https://ainovelist.app/api/mcp`. You sign in once with your Novelist account (OAuth). It offers five tools: `get_novel_options`, `prepare_novel`, `list_my_novels`, `get_novel_status` and `get_printed_copy_link`, plus four song tools while personalized songs are offered (`get_song_options`, `prepare_song`, `list_my_songs` and `get_song_status`) and three comic tools while comics and picture books are offered (`get_comic_options`, `prepare_comic` and `list_my_comics`).
- **The `novelist-connector` skill**, which teaches Claude to build the story with you, explain honestly what a Novelist book adds over writing in the chat, and hand the brief over.

Claude never pays, never spends your credits and never starts a novel, a song or a comic. `prepare_novel` (or `prepare_song`, or `prepare_comic`) saves a brief to your account and returns a link to the Novelist studio with the brief filled in; you review it, change anything you like, add any photos and pay there. Photos never pass through the chat. Prices shown in the chat are references: the exact price depends on your country, the options and any discount, and is shown before you pay.

## Install

Claude Code:

```bash
claude plugin marketplace add mds-main/novelist-agent-skill
claude plugin install novelist@novelist
```

Claude (web, desktop, mobile): Settings, Connectors, Add custom connector, and enter `https://ainovelist.app/api/mcp`.

## Example prompts

- "Write me a cozy mystery novel set in 1950s Lisbon, with a retired tram driver as the detective."
- "What does a Novelist novel cost, and which languages can it be written in?"
- "How is my Novelist novel coming along?"
- "Can I get my finished novel as a printed book?"
- "Can you print my three novels together so I pay shipping once?"
- "Make a birthday song for my sister Maya about our Sunday kitchen dance parties."
- "Make a picture book for my four-year-old about her first day at nursery, in watercolour."
- "Turn the space opera we just outlined into a manga-style comic."

## Privacy and support

The connector only reads your Novelist novels, songs and comics and saves the drafts you ask for. Privacy policy: https://ainovelist.app/privacy. Terms: https://ainovelist.app/terms. Support: support@ainovelist.app.
