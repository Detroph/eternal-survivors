---
name: no-ai-writing
description: Write and edit text so it doesn't read like AI output. Use for docs, READMEs, commit messages, comments, UI strings and chat replies.
---

# Write like a person

Based on Wikipedia's "Signs of AI writing" (WikiProject AI Cleanup). Apply it to anything a human will read: docs, READMEs, changelogs, code comments, tooltips, commit messages, replies.

The core rule: say the specific thing plainly, once, then stop.

## 1. Words to cut or replace

These are the words editors flag first. Use the plain word, or delete the sentence.

| Avoid | Use instead |
|---|---|
| delve, dive into, explore | look at, cover, or nothing |
| tapestry, landscape, realm, ecosystem | name the actual thing |
| testament, stands as, serves as, functions as, represents, marks | is |
| boasts, features, offers, maintains, showcases | has, shows |
| pivotal, crucial, vital, key, essential | say why it matters, or drop it |
| seamless, robust, powerful, intuitive, sleek | describe what it does |
| enhance, elevate, empower, unlock, streamline | improve, let you, or a concrete verb |
| foster, garner, bolster, leverage, utilize | build, get, use |
| intricate, interplay, meticulous, multifaceted | complex, careful, or be specific |
| vibrant, rich, profound, renowned, groundbreaking, nestled, in the heart of | drop it |
| enduring, lasting, indelible, deeply rooted, evolving landscape | drop it |
| valuable insights, focal point, key turning point | say the insight |
| connected with, associated with (vague) | state the actual relation |
| underscore, highlight, emphasize | show, or drop it |
| Additionally (starting a sentence), moreover | also, or nothing |
| align with, resonate with | fit, match |

"Is" and "has" are fine. Avoiding them ("serves as", "boasts") is a tell. One of these words is noise; several together is the strongest sign there is.

## 2. Sentence patterns to avoid

**Puffing up significance.** Don't tell the reader something is important, lasting or meaningful.
- Bad: "This module plays a pivotal role in shaping the overall user experience."
- Good: "This module draws the action bars."

**Trailing -ing commentary.** Sentences that end with ", highlighting / reflecting / ensuring / showcasing..."
- Bad: "Bars fade out of combat, ensuring a clean and focused experience."
- Good: "Bars fade out of combat."

**Negative parallelism.** "It's not just X, it's Y." "Not only X but also Y." "No X, no Y, just Z." The reversed form, "Rather than X, it does Y", is the newest version of the same habit.
- Bad: "It's not just a bar addon, it's a whole new way to play."
- Good: "It replaces the default action bars."

**Rule of three.** Lists of three adjectives or three parallel phrases by reflex ("lean, clean, and smart"). Use the number of items you actually have.

**Vague attribution.** "Many players feel", "experts argue", "observers have noted", "several sources" when there is one. Name the source or cut it.

**Bragging about reach.** "Has shaped discussions about...", "featured in national outlets", "maintains an active social media presence". Cut it unless it is the point.

**False ranges.** "From casual players to hardcore raiders" when there's no real scale.

**Hedging and filler.** "It's important to note that", "It's worth mentioning", "In order to", "At its core", "When it comes to". Delete them; the sentence still works.

**Synonym cycling.** Calling the same thing "the frame", then "the panel", then "the element". Pick one name and keep it.

**Summary endings.** "In summary", "Overall", "In conclusion", "Ultimately", or a closing line that restates the paragraph. End on the last real point.

**Fake balance sections.** "Despite its strengths, X faces several challenges..." followed by a vaguely hopeful ending, or a "Future outlook" section. Say the specific limitation or leave it out. Same for reflexive "X and Y" headings like "Awards and recognition".

## 3. Formatting tells

- **Em dashes.** Don't use them as the default joint, especially spaced ones for punchy emphasis. But don't swing to only commas and periods either; that flat rhythm is now its own tell. Use colons, parentheses and semicolons where they fit.
- **Bold everywhere.** Bold only what someone scanning must not miss. Not every list item's first words.
- **Inline-header lists.** "- **Performance:** It performs well." If every bullet is a bolded label plus a sentence, write a paragraph or a table.
- **Title Case Headings.** Use sentence case: "Action bar visibility", not "Action Bar Visibility". Don't open with an H1 that repeats the title, and don't use several H1s.
- **Emoji** in headings, bullets or commit messages. None.
- **Curly quotes and fancy symbols** in code, docs or config. Use straight quotes.
- **Markup in the wrong place.** Markdown asterisks or ``` fences inside plain text, Lua strings, in-game text or wiki markup. Match the target format.
- **Over-structure.** A three-sentence answer doesn't need headings. Use lists only for things that are actually list-shaped (steps, options, settings).

## 4. Chat-assistant leftovers

Never leave these in output that ships:
- "Certainly!", "Of course!", "You're absolutely right!", "I hope this helps", "Would you like...", "Is there anything else", "Here is a..."
- Customer-service tone: "I have carefully reviewed", apologizing "for any inconvenience", "please point out any issues and I will resolve them".
- "As an AI language model", "as of my last update", "I can't do X, but I can...".
- Placeholders: "[Your Name]", "INSERT_URL_HERE", "2025-XX-XX", leaked tokens like contentReference[oaicite:1].
- Talking to the reader about the text itself: "This section will explain..." Just explain it.

## 5. Code comments and docs

- Comment why, not what. No comment on code that reads clearly.
- No "This function handles..." preambles. If the name says it, skip it.
- Docs: lead with what the user does. "Type /du to open edit mode. Drag a frame to move it." Not "Edit mode provides a seamless way to customize your interface."
- Setting descriptions: one short line, concrete. "Hide this bar when you're not in combat." Not "Enhance focus by dynamically controlling bar visibility."
- Changelogs: past tense, specific. "Fixed pet bar not saving its scale."

## Don't overcorrect

These are not AI tells, so don't strip them out: correct grammar, a formal or technical register, mixing casual and formal, an occasional "also" or "however", and plain sentences. The goal is specific, honest text, not a random-looking style.

## Quick check before you send

1. Search for the words in section 1. Replace or cut each.
2. Read each sentence's last clause. If it's ", ensuring/highlighting X", delete it.
3. Count em dashes and bolded phrases. Cut most of them.
4. Read the last sentence. If it summarizes, delete it.
5. Ask: could a busy person get the same info from half the words? If yes, cut.
