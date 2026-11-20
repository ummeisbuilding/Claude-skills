# Claude skills

My custom Claude skills.

## How to install a skill in Claude

1. Download the skill's ZIP from the [`zips`](zips) folder.
2. In Claude, go to **Customize > Skills**.
3. Click **+**, then **+ Create skill**, then **Upload a skill**.
4. Upload the ZIP and turn the skill on.

---

## Punchy Tweet Writer

**ZIP:** [`zips/punchy-tweet-writer.zip`](zips/punchy-tweet-writer.zip)

A Claude skill that writes, edits and remixes short social posts (X/Twitter, Threads, short LinkedIn posts) in **anyone's voice**, so they read sharp, specific and worth sharing.

It works for your own posts and for clients. The person's voice stays the same. The craft is what changes.

---

### What it can do

| Mode | You give it | You get back |
|---|---|---|
| **Edit** | Your own draft + "rewrite / punch up / tighten / fix" | Your post, sharper. Same structure, same voice, same beats. Wrong facts fixed, filler cut, the strongest word moved to the end. |
| **Write** | A topic, a story, an opinion or rough notes | 4–8 different posts, each with its own angle and shape (story, list, comparison, one-liner, challenge question…) |
| **Mine** | A transcript, interview, podcast or YouTube video text | Posts pulled from the strongest lines in it, each with a takeaway for a stranger (not a retelling of the talk) |
| **Remix** | A post that already did well, or any post + "different versions / same message, new words" | Fresh versions that keep every point of the original but use new words, new examples, new angles and different lengths |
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

### How it makes posts punchier

The skill follows rules taken from named sources, not guesses:

- **Find the core first.** One idea per post (Heath brothers, *Made to Stick*).
- **Pick an emotion before writing.** High-arousal feelings like awe, amusement and "finally someone said it" get shared. Sad and wistful don't (Berger & Milkman).
- **Find the angle.** Reframe the scoreboard, counter-narrative, say the silent opinion, make people feel seen, story with a gap, challenge question.
- **Deny an assumption the reader holds loosely** (Murray Davis, "That's Interesting!").
- **Write the opinion underneath before the joke** (Judy Carter, Scott Dikkers of The Onion).
- **Punch line tools**: Joe Toplyn's Punch Line Makers, Steven Wright-style twists, Seinfeld's naming trick, comic opposites, self-deprecation.
- **Strongest word last**, cut setup fat, parallel lists, no explaining the punchline.
- **Chunk down vague words** into things you can picture: a number, an action, a moment.
- **Find fresh examples and new angles** with abstraction laddering (S.I. Hayakawa): go up to the pattern, come down to new real cases.
- **Vary length and rhythm across a set** so versions don't read like a template.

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
