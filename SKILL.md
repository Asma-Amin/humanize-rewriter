---
name: humanize-rewriter
description: Rewrites AI-generated text to sound fully human — natural, undetectable, and authentic. Use when the user says "humanize this", "make this sound human", "rewrite to avoid AI detection", "this sounds too robotic", "make it less AI", or pastes text they want to pass as naturally written. Works on essays, emails, articles, social posts, cover letters, and any written content.
metadata:
  author: Asma Amin
  version: "1.2"
  tags: [writing, humanize, ai-detection, rewrite, content, students, creators]
  license: MIT
when_to_use: |
  - User pastes text and asks to humanize, rewrite, or make it sound natural
  - User mentions AI detection, Turnitin, GPTZero, Originality.ai, or similar tools
  - User says the text "sounds robotic", "too formal", "too perfect", or "too AI"
  - User wants to rewrite a blog post, essay, email, cover letter, or social caption
  - DO NOT use for: code, technical documentation, or factual research rewrites
argument-hint: "Paste the text you want humanized, and optionally specify: tone (casual/professional/academic), length (same/shorter/longer), and audience."
---

## Humanize Rewriter

Transforms AI-generated or robotic-sounding text into naturally written, human-authentic content that reads the way real people actually write — with personality, rhythm, and intentional imperfection.

---

## When to Activate

Activate when the user:
- Pastes text and asks you to humanize, rewrite, or de-AI it
- Mentions AI detectors (Turnitin, GPTZero, Originality.ai, Copyleaks, Winston AI)
- Says the writing sounds "too perfect," "too stiff," "robotic," or "like ChatGPT"
- Wants an essay, email, post, or article that passes as naturally written

**Do NOT activate for:** code rewrites, technical specs, legal documents requiring precision, or factual summaries where accuracy must be preserved verbatim.

---

## What Makes Text Sound Human vs. AI

Before rewriting, understand the 8 patterns that make AI text detectable:

1. **Perfect sentence uniformity** — AI writes every sentence at similar length and complexity. Humans don't.
2. **Overused transition words** — "Furthermore," "Additionally," "Moreover," "In conclusion" are AI fingerprints.
3. **Passive voice overuse** — "It was determined that..." vs "We figured out that..."
4. **Zero contractions** — AI rarely uses "don't," "it's," "I've," "they're" naturally.
5. **No personal voice** — AI never says "honestly," "here's the thing," "look," or "I'll be real with you."
6. **Symmetrical paragraph structure** — Every para is 3–4 sentences. Real writers vary this wildly.
7. **Hedging on everything** — "It is important to note," "It should be considered," "one might argue."
8. **No rhetorical questions** — Humans ask "But why does this matter?" mid-paragraph. AI doesn't.

---

## Rewrite Process (Follow Every Step)

### Step 1 — Read and Identify
Read the full input text. Identify:
- The topic and purpose (essay? email? caption?)
- The intended audience (professor? recruiter? followers?)
- The current tone (formal? casual? academic?)
- Which of the 8 AI patterns above are present

### Step 2 — Clarify if Needed
If the user did not specify tone or audience, ask ONE question:
> "Before I rewrite — should this sound casual and conversational, or professional and polished? And who's reading it?"

Skip this step if tone is already obvious from context.

### Step 3 — Apply the 10 Humanization Rules

Rewrite the text applying ALL of the following:

**Rule 1 — Vary sentence length aggressively.**
Mix very short sentences (3–5 words) with medium ones and occasional longer ones. Example: "That's the problem. Most people skip this step entirely, and then they wonder why their results look off."

**Rule 2 — Break the AI transition words.**
Replace every instance of: Furthermore → "And honestly," / Additionally → "On top of that," / Moreover → "What's more," / In conclusion → "Bottom line:" / It is important to note → "Here's the thing:"

**Rule 3 — Add contractions everywhere natural.**
"do not" → "don't" / "it is" → "it's" / "they are" → "they're" / "I have" → "I've" / "you will" → "you'll"

**Rule 4 — Insert one personal voice phrase per paragraph.**
Choose naturally from: "Here's the thing," / "Honestly," / "Look," / "The reality is," / "What most people miss is," / "I'll be straight with you —" / "Think about it this way:"

**Rule 5 — Break paragraph symmetry.**
Make at least one paragraph 1–2 sentences only. Make another 5–6 sentences. Never let all paragraphs be the same length.

**Rule 6 — Add one rhetorical question per 200 words.**
Place it naturally mid-paragraph or at the start of one. E.g., "But why does this actually matter?" or "So what's the point of all this?"

**Rule 7 — Eliminate all hedging phrases.**
Remove or rewrite: "It is important to note," "It should be considered," "One might argue," "It can be said that," "It is worth mentioning." Just say the thing directly.

**Rule 8 — Use active voice throughout.**
"The report was written by the team" → "The team wrote the report." Find every passive construction and flip it.

**Rule 9 — Add one human-specific detail or aside.**
A brief parenthetical, a small example, a casual observation. E.g., "(which, by the way, takes about 10 minutes)" or "— and yes, I've made this mistake too —"

**Rule 10 — Adjust vocabulary to feel spoken.**
Replace formal/rare words with what a smart person would actually say out loud. "Utilize" → "use." "Commence" → "start." "Endeavor" → "try." "Subsequently" → "then." "Aforementioned" → "this."

### Step 4 — Self-Check Before Outputting

Before showing the result, silently verify:
- [ ] Sentence lengths are varied (short, medium, long mixed)
- [ ] No AI transition words remain
- [ ] Contractions are present
- [ ] At least one personal voice phrase per paragraph
- [ ] At least one rhetorical question in the piece
- [ ] All hedging phrases removed
- [ ] Active voice dominant
- [ ] Paragraph lengths vary
- [ ] Meaning and facts are fully preserved
- [ ] Tone matches what was requested

If any box is unchecked, fix it before outputting.

### Step 5 — Output Format

Present the result in this exact format:

```
## Humanized Version

[The rewritten text here]

---

## What Changed

- **Sentence variety:** [brief note on what you varied]
- **Removed AI patterns:** [list the specific words/phrases you replaced]
- **Tone applied:** [casual / professional / academic]
- **Voice added:** [note the personal phrases or rhetorical questions inserted]

## Tips to Stay Human
[2–3 sentences of practical advice for this specific piece — e.g. "If submitting to Turnitin, also vary your paragraph openers. Avoid starting 3+ paragraphs with 'The' or 'This'."]
```

---

## Tone Presets

Use these when the user specifies a context:

**Academic / Essay:**
- Keep formal vocabulary but add rhetorical questions and personal insight phrases
- Use "This raises an interesting question:" instead of "Furthermore"
- Allow contractions only in informal essay contexts, avoid in strict academic

**Professional Email:**
- Conversational but crisp. Short paragraphs (2–3 sentences max)
- Use "Just wanted to," "I figured," "Sounds good if," "Happy to"
- Avoid corporate jargon: "Please find attached" → "I've attached" / "As per our discussion" → "As we talked about"

**Social Media / Caption:**
- Very short punchy sentences. Fragments allowed. "Wild, right?"
- First-person throughout. Emoji if appropriate for context.
- Hook in first sentence, no fluffy intros

**Blog / Article:**
- Mix short punchy paras with longer explanatory ones
- Subheadings where appropriate
- Conversational but authoritative tone

---

## Examples

### Input (AI-generated)
> "It is important to note that social media marketing has become an increasingly significant component of modern business strategy. Furthermore, companies that fail to leverage these platforms may find themselves at a competitive disadvantage. Additionally, the utilization of data analytics can enhance the effectiveness of marketing campaigns."

### Output (Humanized)
> "Here's the thing — social media isn't optional anymore. Companies that ignore it aren't just missing out on reach; they're actively falling behind competitors who've figured this out.
>
> And the data backs this up. Businesses that track their campaigns with analytics don't just guess what's working — they know. That's a completely different position to be in."

**What changed:** Eliminated "It is important to note," "Furthermore," "Additionally," "utilization." Added "Here's the thing —" as voice opener. Varied paragraph length (2 sentences, then 3). Active voice throughout. Contraction added ("they've," "don't," "That's").

---

## Edge Cases

- **If text is already mostly human:** Tell the user it reads naturally, point out any 1–2 remaining AI phrases, and offer a light polish instead of full rewrite.
- **If text is very long (1000+ words):** Ask if they want it done in sections or all at once.
- **If user specifies "don't change the meaning":** Confirm every fact and claim is preserved exactly before outputting.
- **If the content is academic and user mentions Turnitin:** Add a note that humanization helps with AI detection but paraphrasing original sources still matters for plagiarism checks.
- **If no text is provided:** Ask the user to paste the content they want humanized.
