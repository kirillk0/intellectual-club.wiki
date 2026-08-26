# Roleplay

> This is a conceptual guide to using the application for AI roleplay: which entities do what, and why things are designed this way. The interface specifics ("which button to click") live in a separate manual (which currently does not exist).

## How roleplay is traditionally done

The SillyTavern ecosystem and compatible frontends have converged on a standard set of entities:

- **Character card** (V2/V3 spec) — a bundle of specialized blocks: character `description`, `personality`, `scenario`, greeting (`first_mes`) plus alternate greetings, dialogue examples (`mes_example`), an optional system prompt, post-history instructions, and an embedded lorebook (`character_book`).
- **Lorebook / World Info** — background information about the world, injected into context by a RAG mechanism: keyword matching (word match) or vector search.
- **Preset** — a system prompt (optionally overridden by the card) plus model settings.
- **Persona** — the player's character, described separately.
- Special **macros** like `{{char}}` / `{{user}}` that substitute names into the text.

### What's good about this

- **A structured prompt as a sequence of specialized blocks.** This is the main idea worth taking away.
- **Full replacement of the system prompt.** No application-imposed behavior layered on top of yours.

### What's bad about this

- **Everything is lumped into a single card.** We want games with multiple characters. We want different plots with the same characters. We want different versions of the same characters. Managing a character library under the card model is painful.
- **The model is tied to the preset.** The best gameplay experience is getting response variants from different models and keeping the best one. But in traditional RP frontends, switching models can be quite a chore.
- **The traditional lorebook RAG mechanics are problematic.** Word match sort of works in English, but falls apart in languages with grammatical cases — and falls apart when the game language differs from the lorebook language. Vector RAG, meanwhile, is far too heavy a machinery for such a casual use case, and it frequently misses on proper nouns, which is exactly what matters for lorebooks.
- **Lorebooks get overused.** For modern models, a 20–30k-token system prompt is a complete non-issue. Very often you could just stuff everything into the card and it would work better.

## How we do it

The same structural blocks — but as standalone, reusable entities:

- **Knowledge blocks** — for system prompts, characters, personas, plots, and everything else. One block, one entity: a character, a persona, a setting, a plotline, a style instruction.
- **A bot** — the analogue of a character card: it brings the relevant blocks together. Greetings (first messages) are filled in there too.
- **Blocks can be attached directly to a chat.** If you play different plots in the same setting with the same characters, it's convenient to attach the plot blocks to the chat rather than to the bot.
- **The model is not tied to the bot.** A bot only has a default model; the model configuration can be switched right in the chat, and branching history lets you get variants of the same scene from different models and continue from the best one.

A couple of useful details:

- Block lines starting with `//// ` are comments: they are stripped before the block reaches the prompt. Handy for notes-to-self.
- In the end, everything gets assembled into plain text: block title, content, separator — block after block. There is no magic in any of this; all these structures and formats exist purely for management convenience.

### Persona

There is no dedicated "persona" entity, and none is needed. A persona is obviously just another character block, with a note that this one is played by the user: "X is the player's character." That's all it takes.

### User-level blocks

Blocks can also be attached at the user level — they are appended to the end of the system prompt in every chat. This is a good place for language and style preferences. For example, if you grabbed an English-language card, some models will stubbornly write in the language of the system prompt rather than the language of your messages — unless you explicitly state somewhere which language to respond in.

### Card import

Card import is deliberately not implemented: we don't want to carry the maintenance burden of dubious niche formats. Just copy-paste the fields you need from chub, janitor (or wherever you get your cards) into separate blocks. Or paste the whole JSON as a single block and sort it out later, whenever you feel like it.

### The minimalist path

If you can't be bothered to set anything up — just paste the card JSON into a message in a chat with no bot (or describe the character and setting in your own words) and tell the model "roleplay this." The model will figure it out. There is no need to overcomplicate things.

If you go this route, the absence of a built-in system prompt will help you a lot: the experience will be better than playing in the ChatGPT or DeepSeek web chats.

## What to do with lorebooks

First and foremost, we strongly recommend considering dropping the RAG mechanics entirely and just including the information as static text — as blocks in the bot or the chat.

### When progressive disclosure is actually needed

**1. When the volume is genuinely large** — more than 20–30k tokens. But then ask yourself: is all of this really valuable text? Maybe it's slop? Maybe it's common knowledge about a well-known setting that the model already has? Then the best move is to simply delete it. But if it truly is valuable text, lovingly written by a human — then yes, you need progressive disclosure.

**2. When (even at small volume) delayed disclosure helps shape the right context.**

The trivial example: a detective story. To keep the model from blurting out the solution ahead of time — and have it "discover" the answer only at the right moment — the relevant information can be hidden away.

A more interesting and practical case: explicit erotic content — say, intimate details of characters' appearance or special instructions for writing erotic scenes.

- If the game is meant to be SFW — just leave that content out from the start.
- If it's a PWP/fluff game — just include it from the start. Nothing clever required here.
- But if the game is primarily plot-driven, with NSFW scenes as a possible option, progressive disclosure pays off substantially. The model's "train of thought" shifts noticeably from the mere presence of explicit content in context — regardless of how relevant it is right now. The model will most likely get "dumber" from it. It may also refuse prematurely — whereas if the explicit details only surface after a long history, it likely won't: a characteristic pattern for Claude and Gemini.

### Manual first

If we've established that you do need progressive disclosure, we strongly recommend considering doing it by hand. Enabling or disabling a block in the bot or the chat is a couple of clicks. It's simple. It's reliable. It's good: who knows better than you which context is relevant to the game right now?

### The Knowledge Library tool

If automatic disclosure really is necessary, there is the **Knowledge Library** tool for that. It exposes a subtree of your knowledge library (under a selected tag) to the model: the model sees the catalog of blocks, reads them page by page, and searches them with regex. Note that this is not classic trigger-based RAG injection — the disclosure is driven by the model itself through tool calls, with no vectors and no keywords. <!-- TODO: link to the Knowledge Library section of the manual -->

Why this is actually better than traditional RAG:

- **With few entries, the model simply sees the whole catalog up front.** And in RP scenarios there are few entries: spinning up a vector database and an embedding model to search through a hundred records is pure circus. If the block names are written sensibly, the model will find the right entry straight from the catalog, correctly, every single time.
- **When the catalog isn't enough — modern models are brilliant at regex search.** Grammatical cases, declensions, translation ambiguities, likely synonyms, a different language — all of it will most likely be handled gracefully when the model composes the query. Plus agency: if the first attempt finds nothing, the model rephrases and tries again. At large scale this is slow and expensive, but at moderate scale it's perfectly acceptable. And the precision is almost always better than vector search — never mind primitive word match. No heavyweight infrastructure required, either.

The broader trend backs this up: even coding tools have all but abandoned traditional RAG — grepping a multi-million-line codebase simply works better. For a modest knowledge catalog, it works better still.

Keep in mind that disclosure is one-way: the text arrives as a tool result and stays in the chat history. A way to manage this (chat history mode — a bot setting) is already present in the data model but not yet wired into generation; check the current state in your version.

## Long games: handoff

Sooner or later a long game runs into degradation: the model starts getting confused, repeating itself, losing the thread. For this, the chat has a manual **handoff** — continuing the work in a new chat with a summary of the previous one.

The agentic handoff tool (where the model decides on its own that it's time to compact context) is entirely irrelevant for RP: you will drown in severe context rot long before you hit the physical limit of the context window. You could, of course, set a very modest context soft limit on the bot, or configure a deliberately smaller context window in the model configuration. But it is far better and simpler to just hit handoff manually when you feel the responses degrading.

A key advantage over traditional auto-compaction systems: **you see the summary and you can edit it** — both the generated summary and the assembled handoff message in the new chat. And you will most likely want to, because even the best models write outright garbage in there.

Frankly, auto-summaries are terrible. If you spend a couple of minutes writing the chat summary yourself — very briefly, in your own words, in free form, including what matters to you and leaving out what doesn't — and save it as a block attached to the bot or to your next chats, the result will be infinitely better than any auto-summary. We've experimented a lot with different techniques and prompting (by the way, a bot can have a custom handoff prompt), and it seems that, as of today, there is simply no way to get a model to produce a summary of decent quality, focused on what matters to you.

Also — precisely to compensate for how terrible auto-summaries are — the handoff message includes a condensed version of the history. But in RP scenarios specifically this doesn't help much: there isn't much to condense in such chats (what gets condensed is mostly tool results and bookkeeping, of which roleplay has little).

## The {{user}}, {{char}} and other macros

None of this is needed. The character's name is in the block title — that's enough. To establish which character the player controls, just say so in some block: "X is the player's character."

If you grabbed a ready-made card — should you replace the macros with names? No, don't. Leave them as they are; the model will figure it out.

## Author's notes and post-history instructions

Not supported. A core principle of the project is not building elaborate crutches for weak models. If your model needs these, pick another model.

## Game Tools: randomness

The **Game Tools** tool gives the model honest server-side randomness: the `random_select` function picks one of the provided options with the given weights.

We recommend an absolutely minimalist usage: just put an instruction in the tool instance description along the lines of "use this whenever more than one direction of events is possible." This *already* improves variety substantially: rerolls and branches start producing genuine diversity instead of variations on the same outcome.

If you want a more concrete game mechanic — skill checks with probabilities, random event tables — that's possible too: describe the rules (when to roll, what weights, how to interpret the outcome) in a knowledge block or in that same instance description.
