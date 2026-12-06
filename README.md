# ✦ AI Wrapped 2026

**Your year with AI, wrapped like your music year.**
One system prompt turns your AI conversation history into a shareable, Spotify-Wrapped-style card: archetype, obsessions, 2 AM rabbit holes, a gentle roast and an emoji TL;DR.

<p align="center">
  <img src="assets/preview.jpg" alt="AI Wrapped demo card" width="420">
</p>

<p align="center"><i>Demo card for a fictional user ("Alex Demo").</i></p>

---

## ✨ What you get

A single **1080×1920 HTML card** (Instagram/LinkedIn story size) with 8 tiles:

| # | Tile | What it shows |
|---|------|---------------|
| 01 | My AI archetype | A witty title + one punchy line |
| 02 | What kept me busy | 3–4 recurring tech themes |
| 03 | How we work together | Your "relationship status" with AI |
| 04 | Daytime me vs. 2 AM me | Serious query vs. late-night rabbit hole |
| 05 | My communication style | How you structure prompts |
| 06 | My growth journey | From early topics to advanced ones |
| 07 | My double life | A gentle, nerdy roast |
| 08 | My emoji journey | 5 emojis + a social hook |

Built in: **Download PNG** and **Copy caption** buttons, auto-fit text, and a fixed design the AI is not allowed to change.

## 🚀 How to use

1. Open an AI assistant that has **memory or your chat history** (ChatGPT with memory, Claude with memory, Gemini, etc.).
2. Copy the full prompt from [`prompt/system-prompt.md`](prompt/system-prompt.md) and paste it in.
   - No memory? Paste a summary of your year's chats, or export your history and attach it.
3. The AI returns **one HTML code block**. Copy it into a file, e.g. `my-wrapped.html`.
4. Open the file in your browser → click **Download PNG** → share it with `#AIWrapped`.

> 💡 Tip: If the assistant can render HTML (Claude artifacts, ChatGPT Canvas), you can preview it right in the chat.

## 🔒 Privacy by design

The prompt explicitly forbids:
- Personal life events, family, health, relationships or finances
- Invented numbers (no fake "you sent 12,483 prompts")
- Image generation and design changes

It sticks to **professional skills, tech hobbies and gaming/media**.

## 📁 Repository structure

```
ai-wrapped/
├── prompt/system-prompt.md          ← the full prompt (copy this)
├── template/ai-wrapped-template.html ← the raw template with [INSERT_...] placeholders
├── examples/demo-alex.html           ← a filled-in demo card
└── assets/preview.jpg                ← preview image
```

## 🧩 Placeholders

| Placeholder | Content |
|-------------|---------|
| `[INSERT_USER_NAME_ENGLISH]` / `_UPPERCASE` | Your name |
| `[INSERT_YEAR]` | e.g. `2026` |
| `[INSERT_ENGLISH_ARCHETYPE_TITLE]` / `_DESC` | Archetype |
| `[INSERT_ENGLISH_OBSESSIONS_LIST_AS_LI_TAGS]` | `<li>` items |
| `[INSERT_ENGLISH_RELATIONSHIP_TITLE]` / `_DESC` | Relationship |
| `[INSERT_ENGLISH_DAYTIME_QUERY_QUOTE]` | Daytime query |
| `[INSERT_ENGLISH_LATE_NIGHT_QUERY_QUOTE]` | 2 AM query |
| `[INSERT_ENGLISH_PROMPT_ANATOMY]` | Prompting style |
| `[INSERT_ENGLISH_KNOWLEDGE_PIVOT_TEXT]` | Growth journey |
| `[INSERT_ENGLISH_GENTLE_ROAST_PART_1]` / `_PART_2` | Roast |
| `[INSERT_5_EMOJIS_WITH_ARROWS]` | `📊 -> 🐍 -> 🧩 -> 🤖 -> 🚀` |
| `[INSERT_ENGLISH_EMOJI_SUMMARY_HOOK]` | One-line hook |

## 🤝 Contributing

Got a great card? Open a PR adding it to `examples/` (please remove anything personal first).
Ideas welcome: Hebrew/RTL version, more themes, a no-code web form.

## 👤 Author

Made by **Or Bilu** · [linkedin.com/in/biluor](https://www.linkedin.com/in/biluor)

## 📄 License

[MIT](LICENSE)
