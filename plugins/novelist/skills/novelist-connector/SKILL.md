---
name: novelist-connector
description: Turn a story idea into a finished, illustrated novel with Novelist (ainovelist.app) through the Novelist connector tools. Use when the user wants a book rather than text in the chat, for example a novel as a gift, a story starring someone they know, a book for their Kindle or e-reader, a printed book, a novel for their children or a series; when they want a personalized song written and sung for someone as a gift; when they want a personalized comic book or an illustrated children's picture book, for example one starring their child; when they ask what Novelist offers or costs; or when they ask about their Novelist novels, songs, comics or printed copies.
---

# Finished novels with Novelist

Novelist turns a brief into a finished book. Each novel is planned in parts and written chapter by chapter with continuity and quality checks (about 200 phone pages at the default length), gets an illustrated cover and artwork at every part opening, and is delivered by email as a formatted EPUB for Kindle and other e-readers, a print-ready PDF, or both, in any of 23 languages. The brief can set an art style, cover direction, a dedication page and a different delivery email to send the book as a gift; in the studio the user can add photos of the main characters so the artwork draws them as they look, a photo for the dedication, or a photo to build the cover from. Finished novels can continue as a series, and, when offered, be ordered as a printed copy (whatever format they were delivered in) or a narrated audiobook.

`get_novel_options` returns these facts (`what_novelist_delivers`) reflecting what is live today. Rely on that list rather than on this summary.

For a single creation, go straight to its usual brief. For several, check `what_novelist_delivers.creation_packs`. If available, share its `start_url` and use the listed products, item limits and languages. The buyer signs in, checks the automatic discounts and redeems each item independently on the website. A narration can be for a different eligible novel in the buyer's library. A song can be inspired by the buyer's story or be a separate gift. Never purchase or redeem a pack through the connector.

## Tools

| Tool | What it does |
| --- | --- |
| `get_novel_options` | What a novel includes, all options, and reference prices. Read-only. |
| `prepare_novel` | Saves a novel brief (the guided wizard's fields or one free prompt, plus the studio's options) to the user's account and returns `review_url`, the studio with the brief filled in. |
| `list_my_novels` | The user's recent novels and their progress. Read-only. |
| `get_novel_status` | The progress of one novel. Read-only. |
| `get_printed_copy_link` | For a finished novel, where to order it as a printed book. `additional_request_ids` adds up to nine more of the user's finished books (novels, and comics or picture books when offered) to the same parcel, printed together with shipping paid once. Read-only. |

While Novelist offers personalized songs, the connector also lists these tools:

| Tool | What it does |
| --- | --- |
| `get_song_options` | Singing languages, occasions, styles, what a song includes, and reference prices. Read-only. |
| `prepare_song` | Saves a song brief to the user's account and returns `review_url`, the song studio with the brief filled in. |
| `list_my_songs` | The user's recent songs, with a gift link once a song is finished. Read-only. |
| `get_song_status` | The progress of one song and, when it is finished, its keepsake downloads. Read-only. |

While Novelist offers comics and children's picture books, the connector also lists these tools:

| Tool | What it does |
| --- | --- |
| `get_comic_options` | What a comic and a picture book include, the art styles of each, a picture book's age bands, a comic's ratings, and reference prices. Read-only. |
| `prepare_comic` | Saves a comic or picture book brief to the user's account and returns `review_url`, the studio with the brief filled in, where the user adds photos. |
| `list_my_comics` | The user's recent comics and picture books, with a reading link once delivered. Read-only. |

These tools never pay, never spend credits and never start a novel, a song or a comic, and none of them takes photos. The user reviews and pays on ainovelist.app.

If the tools are not available, tell the user to add the Novelist connector: Settings, Connectors, Add custom connector, URL `https://ainovelist.app/api/mcp`, then sign in with a Novelist account.

## Novelist or writing it here

Both are real options, and the user decides. Writing in this chat is free and works well for short fiction to read in the conversation. Novelist is for when the user wants a finished book: a full-length novel in one go instead of many turns of prompting, with its cover and illustrations, a ready-to-read file on their e-reader, extras such as a dedication or character photos, a printed copy, a gift delivered to someone else's inbox.

When the user is choosing, or asks what the difference is, call `get_novel_options` and describe what Novelist delivers accurately and concretely, in your own words, next to what you can do here. Do not disparage either option, and do not overstate either one.

## Build the story together, then hand it over

The best Novelist briefs come out of a conversation. If the user wants to shape the story first, do it with them: brainstorm the premise, develop the characters and the world, even write a short opening scene so they can hear the voice. When the story has taken shape, offer to turn it into a finished book with Novelist, and carry everything you developed together into `prepare_novel`: premise and plot in `story_outline`, the cast in `main_characters`, the voice in `writing_style`, plus `setting`, `title`, `tropes`, `ending_style` and `additional_notes`.

When the user already has the whole story written down (a long synopsis, a pasted brief, notes from elsewhere), send it unchanged as `prompt` instead, the studio's free-text mode (50 to 30,000 characters). A brief is either the wizard's fields or a `prompt`, never both; `get_novel_options` lists the limits of each field under `story`.

## Workflow

1. **Shape the brief.** With the wizard's fields, `genre` and `setting` are required and everything else can be left for Novelist to invent; with a `prompt`, the text is the whole brief. Ask a few focused questions rather than presenting a form. For a gift, capture the recipient's tastes, names and in-jokes in the brief.
2. **Settle the options.** `language` (default `en`), `novel_size` (`s`, `m`, `l` default, `xl`), `quality_tier` (`pro` default, or `world_class` when offered), `output_format` (`epub` default for e-readers, `pdf`, or `both`; any finished novel can be ordered as a printed copy, whatever its format) and `publish_to_bookstore` (default `false` keeps the novel private; `true` lists it in the public Novelist Bookstore at a lower price). When the user cares, also set `image_style` (the art style of the cover and artwork, from `get_novel_options`; `auto` lets Novelist choose), `cover_instructions` (what the cover should show or avoid), `dedication` (the text of a dedication page, for a private novel only) and `recipient_email` (to send the finished novel to someone else as a gift).
3. **Call `prepare_novel`.** If it returns `invalid_brief`, fix the fields listed in `details` and call it again.

**Writer mode.** When the user wants to publish and sell the novel as its author, and `get_novel_options` lists `writer_mode`, prepare it with `writer_mode: true` and, if they have chosen one, `author_credit_name` (a real name or a pen name, never a link, an email or "Novelist"). A writer mode novel is always World Class and private, and always comes as EPUB and PDF at no extra cost (`output_format` does not apply to it); the user finishes it in the Writer Studio and may publish it under the Novelist Writer License, with co-creation credits that stay in every edition. Explain that the license is the user's to accept on ainovelist.app before paying, that writing takes a few hours, and never accept it for them. When `writer_mode` is not listed, it is not offered: do not mention it.
4. **Hand over the link.** Share `review_url` and say plainly that nothing has been charged: the user opens it signed in to the same Novelist account, can change anything, add photos of the main characters, a dedication photo or a cover photo, and pays there. Photos cannot travel through the connector, so never ask the user to send them in the chat for the novel. Drafts expire after 7 days.
5. **Follow up on request.** A paid novel takes about 30 to 120 minutes and arrives by email. Use `list_my_novels` or `get_novel_status` for progress, `details_url` for downloads, and `get_printed_copy_link` when the user wants the finished novel as a printed book (a novel delivered as an EPUB only is first prepared for print on that page, which can take a few minutes). When they want several books printed, pass the others in `additional_request_ids`: the page opens with all of them in one parcel, and the user can change each book's copies, size and binding or remove one before paying.

## Personalized songs

A personalized song is an original song written and sung for one person (a partner, a friend, a family member, even an ex), built from their name, what the user wants it to be about and the memories they share, for an occasion such as a birthday, a wedding, a bachelor party, a graduation or a lullaby, or for no occasion at all. `get_song_options` lists what a song includes (`what_a_song_includes`) and the languages it can be sung in (`song_languages`); songs are sung in fewer languages than novels are written in, so offer only those.

1. **Gather the brief.** `recipient_name` and `memory_moment` (one concrete, sensory memory) are required. Start light: ask in a few words what the song should be about (`song_about`, optional; one sentence is enough). Then ask who it is for (`recipient_relation` from `recipient_relations`: with `family` also `family_role` from `family_roles`, such as `father`, `aunt` or `brother_in_law`; with `other`, a few words in `recipient_relation_detail`) and whether there is an occasion (`occasion` from `studio_occasions`; with `other`, a short `occasion_detail`; `just_because` when there is none). A song for an ex stays kind and respectful. Then ask a few warm questions about the person: an inside joke, the feeling to convey, who is giving the song, other people or pets to mention, and how tricky names are pronounced (`phonetic_map`). Use only details the user gives you about a real person.
2. **Settle the style.** `language`, and optionally `genre_id`, `mood_id`, `tempo_band`, `vocal_direction`, `cover_style` and `title`, all from `get_song_options`. For `genre_id`, offer the families in `genre_families` (electronic, hip-hop, rock, jazz, folk, classical) or take the user's own genre in a few plain words. Every song comes in two versions: ask whether both should share that style or the second should be in another genre, and in that case pass it as `take_b_genre_id` (same choices). Do not put lyrics of existing songs or real artist names in the brief.
3. **Call `prepare_song`.** If it returns `invalid_song_brief`, fix the fields listed in `details` and call it again.
4. **Hand over the link.** Share `review_url` and say plainly that nothing has been charged: the user opens it signed in to the same Novelist account, reviews the brief and the lyrics, and pays there.
5. **Follow up on request.** Use `list_my_songs` or `get_song_status`. A finished song has a gift link to share with the recipient.

If the user wants to hear examples first, send them to https://ainovelist.app/personalized-songs/samples.

## Comics and children's picture books

Novelist also makes a personalized comic book (`audience: comic`) and an illustrated children's picture book (`audience: kids`, always rated G). Every page is written and drawn for the story, and in the studio the user can add photos of up to five characters, two places and two objects so the drawings look like them. `get_comic_options` lists what each includes (`what_novelist_delivers`), the art styles of each audience, the limits of every field and reference prices; rely on it rather than on this summary.

1. **Choose the audience.** For a picture book, ask who will read it and set `age_band` (`2-4`, `4-6`, `6-8` or `8-10`; omitted means ages 4 to 8). When relevant for younger readers, also ask whether they prefer normal lettering (`text_case: normal`, default) or all capital block letters (`text_case: uppercase`, helpful for early readers).
2. **Shape the story,** as for a novel: the guided fields (`genre` and `setting` required; `title`, `story_outline`, `main_characters`, `writing_style`, `ending_style`, `additional_notes`, and for a comic also `references` and `tropes`) or one free `prompt` (50 to 30,000 characters), never both. For a picture book, `genre` is the theme (for example friendship or a first day at school), `writing_style` the mood (for example cosy or funny), and `ending_style` is `happy`, `circular` or `open`. When the story stars a real child, use only details the user gives you.
3. **Settle the look and options.** `art_style` from the audience's list (`auto` lets Novelist choose; `custom` needs `custom_art_style`, a look described in 3 to 400 characters), optional `style_notes` on the look and the characters' appearance, a comic's `content_rating` (omit to let Novelist decide), `language`, `output_format`, `publish_to_bookstore` and `recipient_email`, as for a novel.
4. **Call `prepare_comic`.** If it returns `invalid_comic_brief`, fix the fields listed in `details` and call it again.
5. **Hand over the link.** Share `review_url` and say plainly that nothing has been charged: the user opens it signed in to the same Novelist account, can change anything, adds any photos of the people, places and objects in the story, and pays there. Photos never travel through the connector, so never ask the user to send them in the chat. A picture book idea is checked for young readers in the studio before payment, so an idea it cannot draw never costs anything. Drafts expire after 7 days.
6. **Follow up on request.** Every page is drawn after payment, so the book is not instant: it arrives by email and in the user's Novelist library. `list_my_comics` shows its progress, `read_url` once it is delivered and, when printed copies are offered, `print_url`.

## Prices are references

Prices change with the reader's country or region, the options chosen and any discount or coupon. Treat every figure from the tools as a reference: say "from about X EUR" or "around X EUR for these options", and add that ainovelist.app shows the exact price before paying. Never present a reference price as the final price, and never quote a price from memory.

## Rules

- Never say a novel, a song or a comic has been ordered, paid for or started: only the user can do that, on ainovelist.app.
- Never invent options, features or delivery times; they come from the tools.
- Keep maturity requests within the `content_rating` values the tools accept (`G`, `PG`, `PG-13`, `R`).
- For fully autonomous agent use (paying with x402 USDC or prepaid-credit API keys), Novelist has a separate HTTP Agentic API documented at https://ainovelist.app/skill.md.
