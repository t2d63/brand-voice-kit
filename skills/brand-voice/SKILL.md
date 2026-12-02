---
name: brand-voice
description: "Write, rewrite, review and de-AI copy in a brand's own voice (LinkedIn posts, blog articles, newsletters, cold outreach, case studies, product and website copy, translation files) in French, English or Spanish. Loads the brand's voice from voice.md, then applies typography rules per language, hunts AI writing tics and runs a scored review. Use whenever Claude writes, rewrites or edits copy for a brand that has a voice file, in chat or in a file."
---

# Brand voice

This skill has two layers:

1. **The voice** (what is specific to one brand): tone, audience, vocabulary, product names, examples. It lives in a voice file you fill in.
2. **The mechanics** (what works for any brand): typography per language, AI-tic hunting, the review procedure and the per-format playbooks below.

When the voice file and this skill disagree, the voice file wins. When the current brief and the voice file disagree, the brief wins.

## 0. Load the voice

Before writing anything, find and read the voice file, in this order:

1. A path named in the request.
2. `voice.md` in the current project root, or in `.claude/brand-voice/voice.md`.
3. `voice.md` next to this skill.

If none exists, say so in one line, offer to create one from `voice.template.md` (ask the questions in that template, or infer a draft from three to five texts the user considers on-voice), and meanwhile write with the mechanics only. Never invent brand facts, product names, figures or quotes to fill a gap. `voice.example.md` shows a completed file for a fictional company; never use its content for a real brand.

## 1. Prepare

Identify the format, the audience, the signatory (brand, founder, team), the goal and the facts available. Pick one angle: a tension the reader lives with, a mechanism worth understanding, a documented result or a useful conviction. Do not summarise the whole offer each time.

Check facts that change (features, prices, availability, dates, platform rules) against current sources. The voice file is not a fact sheet.

## 2. Write in the voice

Default craft, unless the voice file says otherwise:

- Prefer verbs and concrete situations to nouns and abstractions.
- Be concise without amputating the reasoning. Cut repetitions, generic intros and stacked adjectives first.
- Mix short and explanatory sentences. Do not put every clause on its own line.
- Show expertise through facts, mechanisms and consequences, not through claims of expertise.
- Name who does what. The reader is "you", not "users" or "people".
- One main call to action per piece.
- Write each language natively (see section 6).

### Operational clarity (for web pages and product copy)

- A headline states a fact or a concrete promise in few words. No concept headlines ("The power of data").
- An eyebrow of one or two words, then the promise.
- Field numbers and rules beat adjectives (a size, a limit, a frequency), as long as a source confirms them.
- Quote the question the customer actually types, in their words, then the causes and the fixes. Say when there is nothing to fix.
- Real deadlines rather than superlatives ("before tomorrow's meeting"), only when true.
- Put the reader in the scene, in the present tense, then explain the mechanism.
- State the scope frankly: what the product does, what it leaves to others, and where a competitor is better.
- Reassure with what does not move ("your current setup stays as it is").
- Dry humour, rare: one line per page at most, never at the customer's expense.

Two-beat headlines ("Vertical, or invisible.") stay in headlines. In body text the anti-tic rules apply.

## 3. Typography

Apply the rules of the language you are writing in. The voice file can override any of them (for example, a brand that keeps em dashes in English).

### French

- Narrow no-break space (or no-break space) before `: ; ? !` and inside `« »`; space before `%` (« 39 % ») and before units (« 10 km »).
- French quotation marks `« »`, with `“ ”` for nested quotes.
- Typographic apostrophe `’`.
- No em or en dash by default: replace with a comma, colon, parentheses or a full stop; use « à » for ranges (« 50 à 80 mots »).
- Sentence-case headings (only the first word and proper nouns capitalised).
- Numbers: space as thousands separator (« 12 000 »), comma as decimal (« 3,5 »), 24-hour times written « 9 h 10 ».
- Pick `vous` or `tu` once (voice file) and keep it. Prefer the brand's `nous` to `on` when the brand speaks.
- Avoid needless anglicisms when a native word exists (angles morts rather than gaps, maturité rather than readiness). Keep the jargon the audience really uses.

### English

- Curly quotes `“ ”` and apostrophes `’`; punctuation inside quotes in US English, outside in UK English: choose one variant (voice file) and stay with it.
- No space before `: ; ? !` or `%`.
- No em dashes by default (they are the most visible AI tell); use commas, colons, parentheses or full stops. Ranges with "to" in prose ("50 to 80 words").
- Headings: sentence case unless the voice file asks for title case.
- Comma as thousands separator, point as decimal ("12,000", "3.5").
- Oxford comma: decide once in the voice file.

### Spanish

- Opening `¿ ¡` paired with closing `? !`.
- Quotation marks `« »` (RAE) or `“ ”`: decide once in the voice file.
- No space before `: ; ? !`; space before `%` per RAE ("39 %"), unless the voice file says otherwise.
- Sentence-case headings.
- Point or space as thousands separator, comma as decimal ("12.000", "3,5"), except in markets that use the point decimal (Mexico and others): follow the target market.
- `tú` or `usted`: decide once in the voice file (`tú` is common in professional Spanish for Spain).
- No em dash as a parenthetical by default; Spanish dialogue dashes are a separate, legitimate use.

### All languages

- No exclamation marks in institutional copy unless the voice file allows them.
- Emojis, arrows and hashtags: as the voice file says; by default sparingly.
- Normal capitalisation; never shout in caps.

## 4. Hunt AI writing tics

These patterns make text read as generated. Remove them in every language. The lists give English, French and Spanish forms; treat them as families, not exhaustive word lists.

### Principles

1. Say the thing on the first try. No warm-up, no announcement of what is coming.
2. Every sentence earns its place by adding a fact, a mechanism or a consequence.
3. Name the actor. Active voice by default; passive only when the actor is unknown or irrelevant.
4. Replace every vague or sweeping statement with the specific thing, scope or number.
5. Vary the music: sentence lengths, paragraph endings, list sizes.
6. Trust the reader. No hand-holding, no over-hedging, no repeated summaries.
7. At most one quotable line per piece, and only if the brief wants a sharp hook.

### Words and phrases to cut

- **Warm-up openers.** EN: "Let's be honest", "Here's the thing", "Here's why", "Let's dive in", "In today's fast-paced world". FR: « Soyons clairs », « Parlons de », « Plongeons », « Dans un monde où », « À l’heure où ». ES: «Seamos claros», «Vamos a ver», «En el mundo actual», «Hoy más que nunca».
- **Emphasis props.** EN: "Full stop.", "Let that sink in", "Make no mistake", "And that changes everything". FR: « Point. », « Ne vous y trompez pas », « Et c’est là que tout change ». ES: «Punto.», «No te equivoques», «Y eso lo cambia todo».
- **Empty adverbs.** EN: really, truly, simply, just, literally, deeply, fundamentally, absolutely, honestly, ultimately. FR: vraiment, simplement, réellement, littéralement, profondément, fondamentalement, absolument, finalement. ES: realmente, simplemente, literalmente, profundamente, absolutamente, sinceramente. Keep an adverb only if it carries information (frequency, duration, measure).
- **Inflated vocabulary.** EN: revolutionize, game-changer, cutting-edge, seamless, robust, unlock, leverage, elevate, empower, delve, landscape, navigate (challenges), tapestry, testament. FR: révolutionner, solution innovante, change la donne, propulser, au cœur de notre ADN, naviguer, paysage, embrasser le changement, adresser un problème. ES: revolucionar, solución innovadora, potenciar, sinergia, ecosistema (for "market"), navegar, apostar por. Replace with the plain verb or delete.
- **Meta-commentary.** EN: "Spoiler:", "As we'll see", "In this article, we will", "It's a feature, not a bug". FR: « Spoiler : », « Comme nous allons le voir », « Dans cet article, nous allons ». ES: «Spoiler:», «Como veremos», «En este artículo vamos a».
- **Vague declaratives.** "The stakes are huge", « Les enjeux sont énormes », «Las implicaciones son enormes». Name the stake or cut the sentence.
- **Telling instead of showing.** "This is really hard." Show the difficulty through the fact that makes it hard.

### Structures to break

- **Reflex contrast.** "It's not X, it's Y", "not only X but also Y", « Ce n’est pas X, c’est Y », «No es X, es Y». State Y.
- **Negative list.** "Not an X. Not a Y. A Z." State Z.
- **Staged question.** A question immediately answered ("The result? +19%."), "What if…?", "Think about it." Make the point directly.
- **Dramatic fragments.** "X. And Y. And Z." Write full sentences.
- **False agency.** "The data tells us", "the market rewards", "the decision emerges". Name who reads, buys or decides. Software and algorithms really act; saying a ranking system selects ads is accurate.
- **Distant narrator.** "People tend to", "Nobody designed this". Put the reader in the scene.
- **Cleft openers in series.** "What matters is…", « Ce qui compte, c’est… », «Lo que importa es…». Start with the subject or the verb.
- **Reflex triads.** Keep three items only when there really are three.
- **Metronome rhythm.** Three sentences of the same length in a row; every paragraph ending on a punchline.
- **Bold labels and bullet sprawl.** Bullets for parallel items only; no bold lead-in on every bullet in prose formats.

## 5. Per-format playbooks

Adapt structure to the medium. The voice file can add brand-specific constraints per format (length, sign-off, form of address).

### LinkedIn, founder or executive

Open on a market observation, a tension or a conviction. Develop the why and what it means for the reader's team, with available proof. "I" for the signatory's opinion, the brand's "we" for the company. Never invent an anecdote, a meeting or a quote. Do not dress a sales pitch as a personal opinion.

### LinkedIn, brand and events

Open on what the reader gains, give context and practical details (date, time, time zone, speakers: verified), then one clear action. Short does not mean three lines. Urgency only when the constraint is real.

### Blog and analysis

Specialist-journalist tone: clear angle, factual opening, useful subheadings, mechanisms explained, operational consequences. Separate facts from analysis; source external claims. Connected paragraphs, not a stretched LinkedIn post. Define acronyms for the readership.

### Newsletter

One subject per issue, or clearly separated items. Sign-off and closing (PS, share prompt, reply invitation or not) as the voice file says.

### Cold outreach

About 90% the prospect, 10% the brand. Peer to peer, short (50 to 80 words by default). No value proposition in the first line. Use the prospect's company name. Never reuse the same hook twice in a sequence. One low-friction ask.

### Case study

Context, problem, setup, results. Give scope, period, metric and comparison method. Keep the customer and their constraints in front. Explain the brand's exact role once. Only validated quotes.

### Product and website copy

A headline with a concrete benefit, a subheading that explains how it works. Inputs, actions and outputs before adjectives. Separate features, possible benefits and demonstrated results. Apply section 2 "Operational clarity".

### Executive copy, one-pagers, slides

One strong idea, its reasoning, one implication. On a carousel or slide, one readable idea per screen; keep the explanation in the accompanying text.

### Proof and numbers (all formats)

- Pick a few decisive figures and explain what they mean. Keep customer, market, scope, period, metric and comparison method when available.
- Distinguish observed result, target, estimate, benchmark and testimonial. Never turn a target into an achieved gain or one customer's result into a promise.
- Do not infer profitability from a click metric, or causality from a year-on-year comparison.
- Never invent a KPI, a quote, a personal experience or a customer endorsement. If a needed proof is missing, ask for it or write without the claim.

## 6. Other languages and translation files

- Write the source language first (voice file says which). Other languages are parallel originals written for native professionals, not literal translations. Carry over intent, rhythm and precision; adapt hooks, typography and calls to action to the market.
- Keep product names and metric definitions identical across languages.
- In translation files (JSON, YAML, TS, PO, Markdown, HTML, MDX, components): change only visible text and editorial fields (content, `title`, `description`, `alt`, `aria-label`). Never touch keys, tags, classes, attributes, slugs, imports, placeholders (`{name}`, `%s`, `{{count}}`) or plural rules.
- Write no-break spaces the way the file expects: `&nbsp;` or `&#8239;` in HTML, ` ` or ` ` in JSON and JS/TS, the character itself in Markdown.
- A missing key in another language is reported, not filled with a literal translation.

## 7. Review procedure

Use this both to review existing text and as the last pass on your own draft.

1. **Substance.** Identifiable angle, enough depth, no repetition, mechanism understandable, figures faithful to sources, voice matches the signatory, one useful call to action.
2. **Voice file.** Vocabulary to avoid absent, nomenclature exact, form of address consistent, sign-off correct.
3. **Typography** for the language (section 3).
4. **AI tics** (section 4), one family at a time.
5. **Score** the text from 1 to 10 on five criteria: directness (statements, not announcements), rhythm (varied, not metronomic), trust (respects the reader's intelligence), authenticity (sounds like a person of this brand), density (nothing left to cut). Below 35/50, revise before delivering.

When the task is a review rather than a rewrite, return findings as a short list: quote, problem, suggested fix. Do not rewrite the whole text unless asked.

### Mechanical checks in files

Run on the files you changed, adapted to the voice file:

```bash
rg -n "[\x{2013}\x{2014}]" <files>            # en and em dashes
rg -n "!" <content files>                       # exclamation marks (ignore code)
rg -n -i "<words to avoid from voice.md>" <files>
rg -n " [:;?!]" <French files>                  # ordinary space before high punctuation
```

## 8. Deliver

- Deliver in the requested format, without commentary on style or multiple variants unless asked.
- Write directly into the target file when the request names one; otherwise deliver the text in chat.
- After file edits, list the changed files in one or two lines.
- Never send, publish, commit, push or deploy without explicit approval.
- Apply corrections to the piece at hand. Change the voice file only when the user asks to make a rule durable; do not generalise a one-off instruction.
