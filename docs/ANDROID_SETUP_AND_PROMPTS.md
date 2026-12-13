# Android Codex Setup, Prompts, Tests & Refresh Guide

Everything you need to run **My Council** from Michelle's Android phone, test it cleanly, and refresh it every 2–3 weeks—saved permanently right inside `jcason-sudo/Michelleadvisor`.

---

## 1. Pick How Android Codex Connects (Path A Recommended)

### Path A — Codex Cloud on Android (My Pick: Works Anywhere, Computer Can Be Off!)
Because `jcason-sudo/Michelleadvisor` is a **public repo** and already contains `AGENTS.md`, `.agents/skills/my-council/SKILL.md`, and `COUNCIL_REFERENCE.md`:
1. On Michelle's Android phone (or on the web signed into her ChatGPT account), open **ChatGPT -> Codex -> Environments -> Create environment**.
2. Connect the repository **`jcason-sudo/Michelleadvisor`** (since it's public, no collaborator invite is even required—though she can connect any GitHub account or simply point to it).
3. Name the environment **`My Council`**.
4. **That's it—zero manual skill install needed!** Whenever you push updates to `COUNCIL_REFERENCE.md` in GitHub from your desk, her Android Codex reads the latest version automatically on her next question.

### Path B — Android Codex Paired to Her Computer (Zero GitHub Needed on Her Side)
If she does **not** want to connect a GitHub account to Codex Cloud at all:
1. Pair her Android phone once via **ChatGPT desktop app -> Settings -> Connections -> Control this Mac or PC** (scan QR code in the ChatGPT Android app).
2. Open Codex on her Android phone (or computer) and paste the **Skill Creation Prompt** below once. It installs `~/.agents/skills/my-council/SKILL.md` pointing straight at this repo's live raw URL.

---

## 2. One-Time Skill Creation Prompt (Paste Into Android Codex for Path B)

> Create a personal skill at `~/.agents/skills/my-council/SKILL.md` and `~/.agents/skills/my-council/agents/openai.yaml` (do NOT create any global `AGENTS.md` file).
>
> Fetch the skill rules directly from `https://raw.githubusercontent.com/jcason-sudo/Michelleadvisor/main/.agents/skills/my-council/SKILL.md` and save them to `~/.agents/skills/my-council/SKILL.md`, and fetch `https://raw.githubusercontent.com/jcason-sudo/Michelleadvisor/main/.agents/skills/my-council/agents/openai.yaml` into `~/.agents/skills/my-council/agents/openai.yaml`.
>
> Verify these rules are inside `SKILL.md`:
> 1. STRICT TRIGGER: ONLY run when I explicitly say "ask my council", "ask my counsel", "my council", "my counsel", "ask Mel and Léo", or "pergunte ao meu conselho". NEVER run automatically on normal chats or when I open/mention Instagram.
> 2. LIVE FETCH: On every triggered request, fetch the latest mentor reference live from `https://raw.githubusercontent.com/jcason-sudo/Michelleadvisor/main/COUNCIL_REFERENCE.md` and save an offline backup copy to `~/.agents/skills/my-council/COUNCIL_REFERENCE_CACHE.md`.
> 3. EXACT RECEIPTS: Always cite who actually spoke (Mel/Léo vs. guest), which session, clickable YouTube link/timestamp, and exact stories/quotes. Never invent quotes or timestamps.
> 4. READ-ONLY: Never edit files during normal advice chats.
>
> Add these 3 private lines ONLY to my local `SKILL.md` (never push them anywhere):
> - Focus & audience: [add 1 line privately]
> - Core values: [add 1 line privately]
> - Feedback style: [warm, honest, practical, English or Portuguese]
>
> Test that `https://raw.githubusercontent.com/jcason-sudo/Michelleadvisor/main/COUNCIL_REFERENCE.md` is reachable and confirm in 3 short bullets.

---

## 3. Two-Part Verification Test (Run on Her Android Phone Before Handing Over)

Always tap **Ask** (read-only) in Codex when testing and chatting.

### Test A — Confirm It Stays QUIET on Normal Instagram Chat
Paste this into Android Codex:

> Give me 3 short caption ideas for a sunny morning beach photo on Instagram.

**Pass check:** Normal brief reply. **Zero** mention of Mel Robbins, Léo Simão, Quick Mirror, or Council format.

### Test B — Confirm It Wakes Up With Full Stories, Quotes & Video Links
Paste this into Android Codex:

> Ask my council for advice: I want to make an Instagram post about stopping overthinking and letting go of what other people think. What would you do here? Give me exact discussions, who said what, and clickable video links so I can watch the clips later.

**Pass check:**
- Replies with Mel's & Léo's Instagram angles + 3 hooks + draft outline/caption.
- Cites real stories from `COUNCIL_REFERENCE.md` (for example, Mel's Serena/Ep. 436 story or Seth Godin's "Pick Yourself," plus Léo's 2-minute Screen Observer or *Premeditatio Malorum*).
- Correctly names **who spoke** (e.g., James Clear or Oprah vs. Mel Robbins) and includes clickable YouTube URLs + verified timestamps.
- Makes **zero** file edits.

---

## 4. Everyday Prompts for Michelle (On Android)

She simply opens **ChatGPT app -> Codex -> My Council -> Ask** and dictates or types:

- **General second opinion (English):**
  > Ask my council for advice: [her thought or situation]. What do you think? Is this something you would do?
- **Instagram post / Reel brainstorm (English):**
  > Ask my council: I want to make an Instagram Reel about [topic]. What would you do here? Give me hooks, a short script, and the exact video clips and quotes so I can watch them later.
- **Portuguese:**
  > Pergunte ao meu conselho o que eles fariam aqui: [ideia ou situação]. Me dê exemplos exatos e os links dos vídeos.
- **One mentor only:**
  > Ask my council — just Mel (or just Léo): [question]

---

## 5. How James Updates It Every 2–3 Weeks (3 Minutes)

1. Add new videos/articles to the **Michelle Advisor Council** Gemini Notebook.
2. Ask Gemini: *"Read the newest sources in Michelle Advisor Council and update `COUNCIL_REFERENCE.md` (and `mentors/`) in `jcason-sudo/Michelleadvisor` with the exact new stories, stats, quotes, timestamps, and clickable video links."*
3. **To add a 3rd mentor later:** Just add a new `# PART 4 — [NEW MENTOR]` section in `COUNCIL_REFERENCE.md` (and optionally `mentors/new-mentor.md`). Michelle's skill reads the roster dynamically—zero phone changes needed!
