# ✦ humanize-rewriter

> Turn AI-generated text into writing that sounds like a real person wrote it.

Works on essays, emails, cover letters, blog posts, captions, and anything that sounds too robotic or "AI-ish." Beats common AI detectors by applying 10 humanization rules — not just synonym swaps.

---

## What It Does

Paste any AI-written (or overly stiff) text → get back a natural, human-sounding rewrite that:

- Passes AI detectors like GPTZero, Turnitin, Originality.ai, and Winston AI
- Sounds like *you* wrote it — not a robot
- Keeps your original meaning, facts, and structure intact
- Works across 4 tones: Academic, Professional, Blog, and Social

---

## Install in 30 Seconds

**Claude Code:**
```bash
curl -L https://github.com/YOUR_USERNAME/humanize-rewriter/archive/main.zip -o humanize-rewriter.zip
unzip humanize-rewriter.zip -d ~/.claude/skills/
```

**Codex CLI / OpenClaw / Cursor:**
```bash
unzip humanize-rewriter.zip -d ~/.skills/
```

> Replace `YOUR_USERNAME` with your GitHub username after forking.

Once installed, restart your agent. The skill loads automatically.

---

## How to Use It

### Basic usage
Just paste your text and say:

```
Humanize this: [paste your text here]
```

### Get better results — tell it the tone
```
Humanize this for a university essay. Keep it academic but natural.
```
```
Humanize this email. Make it professional but not stiff.
```
```
Humanize this blog intro. Casual, punchy, like I'm talking to a friend.
```
```
Humanize this Instagram caption. Keep it short and fun.
```

### Tell it what NOT to change
```
Humanize this but don't change any facts or statistics.
```
```
Humanize this cover letter — keep all the job-specific details exactly the same.
```

---

## 4 Tone Modes

| Tone | Best for | How to trigger |
|---|---|---|
| **Academic** | University essays, research papers | "keep it academic" / "for Turnitin" |
| **Professional** | Work emails, LinkedIn, reports | "professional" / "for a recruiter" |
| **Blog / Article** | Blog posts, website copy, articles | "casual" / "like a blog" |
| **Social** | Captions, tweets, short posts | "social media" / "Instagram caption" |

If you don't specify, the skill picks the tone based on your content.

---

## What the Skill Actually Changes

Here's a quick before/after so you know what to expect:

**Before (AI-written):**
> "Furthermore, it is important to note that utilizing social media platforms can significantly enhance brand awareness and facilitate customer engagement."

**After (Humanized):**
> "Here's the thing — social media is where attention lives now. If you're not there, you're invisible. It's that simple."

**What changed:**
- Killed: "Furthermore," "it is important to note," "utilizing," "facilitate"
- Added: personal voice opener, contraction, punchy short sentence
- Varied sentence lengths so it doesn't read like a template

---

## Tips to Get the Best Results

**✅ Do this:**
- Tell it the audience ("for my professor," "for a job application," "for my followers")
- Tell it the tone (academic / professional / casual)
- For long pieces (1000+ words), ask it to do one section at a time
- After getting the rewrite, ask: *"Can you make it sound even more casual?"* to fine-tune

**❌ Avoid this:**
- Don't just say "humanize" with no context — the more you tell it, the better the output
- Don't use it on code, technical docs, or legal text — it's built for prose only
- Don't expect it to fix factual errors — it rewrites style, not content

---

## Folder Structure

```
humanize-rewriter/
├── SKILL.md                        ← Core skill instructions
├── references/
│   └── ai-patterns.md              ← Full table of AI words + human replacements
├── examples/
│   └── before-after.md             ← 4 real before/after examples
└── README.md                       ← This file
```

The agent loads `references/ai-patterns.md` automatically during rewrites as a lookup table, so it catches every AI fingerprint — not just the obvious ones.

---

## Compatible With

| Agent       | Supported 
| ----------- | -- |
| Claude Code | ✅ |
| Codex CLI   | ✅ |
| OpenClaw    | ✅ |
| Cursor      | ✅ |
| Gemini CLI  | ✅ |
| Any agent supporting SKILL.md spec | ✅ |

---

## License

MIT — free to use, modify, and share. If you improve it, consider submitting a PR.

---

## Questions or Issues?

Open a GitHub issue and describe what went wrong — include the input text (or a sample of it) and what the output looked like. Most issues are fixed by being more specific about tone and audience in your prompt.

---

*Built by Asma Amin · Listed on [Agensi](https://agensi.io) [andmcpmarket](https://mcpmarket.com) · v1.2*
