

## How to install these skills

### Content Forge: install from a link (no download)

**Claude Code:** paste this into a Claude Code session:

```
/plugin install content-forge --marketplace ummeisbuilding/claude-skills
```

On an older Claude Code version, run these two lines instead:

```
/plugin marketplace add ummeisbuilding/claude-skills
/plugin install content-forge@ummeisbuilding-skills
```

Then use it with `/content-forge:content-forge`, or just ask for content ideas for a client.

**Claude (claude.ai or the desktop app):** go to **Customize > Plugins > Add > Add marketplace**, enter `ummeisbuilding/claude-skills`, then add **content-forge**. It also syncs to Claude Code if you're signed in with the same account.

### Any skill: upload the ZIP

1. Download the skill's ZIP from the [`zips`](zips) folder.
2. In Claude, go to **Customize > Skills**.
3. Click **+**, then **+ Create skill**, then **Upload a skill**.
4. Upload the ZIP and turn the skill on.

---

## Content Forge

**Install:** see [above](#content-forge-install-from-a-link-no-download) · **ZIP:** [`zips/content-forge.zip`](zips/content-forge.zip) · **Skill file:** [`plugins/content-forge/skills/content-forge/SKILL.md`](plugins/content-forge/skills/content-forge/SKILL.md)

Turns proven viral X post formats into posts for a client. It works inside a client's project: it reads the client's brief and voice from there, suggests ideas built on formats from its library, scores them, drafts the ones you pick, and writes visual briefs.

| Step | What it does | Your part |
|---|---|---|
| 1. Idea table | Ideas, each with the literal first line, the format it borrows, the original post, what changes, and fit scores | Pick the ones you want |
| 2. Drafts | Full posts in the client's voice. Anything it can't find in the project shows up as `[NEEDS: ...]`, never made up | Fill the gaps |
| 3. Visuals | HTML for tier lists, icebergs, charts and carousels, or a design brief for photos and video | Export or hand off |

**What's inside:** 60 format families (tier lists, "{Famous name} on how to {outcome}" doc pages, launch videos, icebergs, resource dumps and more) pulled from 200 viral X posts. Each one comes with its template, slot questions, what must stay, what kills it, and links to the original posts.

**Borrow the format, not the words.** Before showing you a draft, it checks the draft against the original post: no sentence, coined name or visual gets lifted. The method draws on Raymond Loewy's MAYA principle (via Derek Thompson's *Hit Makers*), Kirby Ferguson, James Webb Young, Paddy Galloway, Nicolas Cole and Dickie Bush, and Austin Kleon.

---

## Punchy Tweet Writer

**ZIP:** [`zips/punchy-tweet-writer.zip`](zips/punchy-tweet-writer.zip)

A Claude skill that writes, edits and remixes short social posts (X/Twitter, Threads, short LinkedIn posts) in **anyone's voice**, so they read sharp, specific and worth sharing.



---

### What it can do

| Mode | You give it | You get back |
|---|---|---|
| **Edit** | Your own draft + "rewrite / punch up / tighten / fix" | Your post, sharper. Same structure, same voice, same beats. Wrong facts fixed, filler cut, the strongest word moved to the end. |
| **Write** | A topic, a story, an opinion or rough notes | 4–8 different posts, each with its own angle and shape (story, list, comparison, one-liner, challenge question…) |
| **Mine** | A transcript, interview, podcast or YouTube video text | Posts pulled from the strongest lines in it, each with a takeaway for a stranger (not a retelling of the talk) |
| **Remix** | A post that already did well, or any post + "different versions / same message, new words" | Fresh versions that keep every point of the original but use new words, new examples, new angles and different lengths |
| **Rephrase** | A message + "say the same thing in different ways" | 6–10 versions of the exact same message, each carried a different way (analogy, a new name for the thing, a number you can picture, a contrast…), labelled by technique |
| **Hook** | A post or idea + "give me hooks / first lines" | 3+ opening lines, each scored on benefit, relevance, credibility and effort, with a pick |
| **Voice** | 3–5+ posts from one person + "learn my voice" | A voice profile (sentence length, casing, slang, values, how they open and close) for future posts |

It also figures out the mode on its own from how you ask. "Make this hit harder" is Edit. "Turn this into a post" is Write. "Give me other angles" is Edit first, then Remix.

---

### Inputs it accepts

- **Your own draft** (any length, any casing, lowercase included)
- **A rough idea or opinion** in one line ("people won't support you until others do")
- **A story or moment** you want turned into a post
- **Notes or bullet points**
- **Transcripts**: YouTube videos, podcasts, interviews, keynotes, calls
- **Old posts that performed well**, to remix
- **Other people's viral posts**, to borrow the *mechanics* (never the words)
- **Example posts from a person**, to learn their voice
- **Instructions on tone**: "Hormozi tone", "casual", "for tech founders", "lowercase", "make it punchier", "more like this one"
- **Feedback on a previous batch**: "I like #3, give me more of that angle", "too template-y", "you missed the point"

---

### What it outputs

**Edit mode**
1. The edited post, in your structure
2. One line on what changed
3. Optional: 2–4 alternative angles, each keeping every point

**Write / Remix / Mine mode**
1. One line naming the core message and the target emotion
2. 4–8 posts, best first, each labelled with its angle (e.g. "reframe", "story gap", "challenge", "fragment stack")
3. Always one **"Reworded (your shape)"** version that keeps your original structure
4. A recommended pick and why, plus flags for anything risky (claims to check, lines that could get mutes, borrowed quotes)

**Mine mode also adds** a short mining table first: the line from the transcript, the reaction it would get, the opinion underneath it, and the angle used.

**Hook mode**: 3+ first lines with a quick score each, and a pick.

**Voice mode**: a filled-in voice profile (see `punchy-tweet-writer/references/voice-profile.md`).

---

Every post is checked before you see it:

- Does it say one idea?
- Does it keep every point of your draft?
- Could any guru have written it? (If yes, it gets tied to a real story, number or method.)
- Would someone send it to a friend?
- Are all facts true? (No invented stats, quotes or stories. Real examples are fact-checked.)
- Does it avoid AI tells? (No "Here's the thing", "Read that again", "Let that sink in", em-dash drama or fake "it's not X, it's Y" lines.)

---

### Example

**Input**
> rewrite this: Human nature 101: People won't support you until they see others do it first.

**Some outputs**
> Most people don't bet on you. They bet on whoever already bet on you.

> Nobody wants to be your first fan. Everybody wants to be your tenth.

> lesson one about people: they'll clap for you. Just never before somebody else does.

---

### What it's not for

- **Long LinkedIn posts meant to bring a client leads** (250–450 words, funnel stages, case studies). Use a LinkedIn writing system for those.
- **Threads**, unless you ask for one. When you do, it writes the whole thread, not just the hook.
- **Making things up.** If a post needs a fact about you that it doesn't have, it leaves a clearly marked `[placeholder]` or asks.

---

### It learns from feedback

When you say which posts you used, cut or liked, it names the pattern and writes more like the winners next time. The skill keeps a running record of real misses ("Bad output vs good output") and real picks ("Liked outputs") so future batches match your taste.

---

### Files

| File | What's in it |
|---|---|
| `punchy-tweet-writer/SKILL.md` | The full instructions Claude follows |
| `punchy-tweet-writer/references/examples.md` | Real posts with real numbers, remixes and before/after rewrites |
| `punchy-tweet-writer/references/research.md` | The evidence behind each rule, by named source |
| `punchy-tweet-writer/references/voice-profile.md` | A fill-in template for capturing someone's voice |
