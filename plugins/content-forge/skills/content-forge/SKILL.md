---
name: "content-forge"
description: "Generates scored content ideas for one client from a built-in library of 60 viral X post formats, then drafts the picked ones (borrowing the format, not copying it) and writes visual briefs. Use for content ideas, posts, drafts or a content calendar for a client."
---

# Content Forge

Turns proven viral post formats into content for one client. It suggests ideas built on formats from the library at the bottom of this file, scores them, drafts the ones the user picks, and briefs any visuals. One client per run.

The library holds 60 format families pulled from 200 viral X posts. Every format can be used for any client. Nothing in the library is tied to a specific client.

**Works in Claude chat and Claude Code.** In Claude chat, the client's "project" is the Claude Project the chat is in (its instructions and files), and anything the user pastes or attaches. In Claude Code, it's the folder you're working in (for example `brief.md`, `voice.md`, past posts), plus anything the user pastes. Everything else below is the same in both.

## Step 0: Confirm the run

- **Client.** Inside a client's project (a Claude Project in chat, or a client folder in Claude Code), that's the client. Don't ask. Outside a project, ask if the user hasn't named one. Never mix two clients' material in one run.
- **Platform.** X or LinkedIn. If not given, use what the project says. If it doesn't say, ask.
- **Number of ideas.** Default 10.
- **Format.** If the user names a format (by name or number), use only that one.

## Inputs

| Input | Where it comes from |
|---|---|
| **Format library** | Built in, at the bottom of this file |
| **Client brief:** who they sell to, pain points, offers, proof, positioning, competitors, brand colours | The project's instructions and files, or the client folder in Claude Code |
| **Voice:** rules, banned words, past posts | The project's instructions and files, or the client folder in Claude Code |

Read the project material before Step 1, then say in one line where the brief and voice came from.

Don't try to judge what material the client has or doesn't have, and don't drop a format because you think the client can't do it. Use whatever the project gives you. Anything a draft needs that isn't there becomes `[NEEDS: …]`, and the user fills it in.

- **No brief anywhere in the project:** ask for one before Step 1. Ideas without it are generic.
- **No voice material:** Step 1 can run. Before drafting, say the drafts won't match the client's voice and offer to build a voice profile first from the client's past posts (or with a voice skill, if one is installed).
- **Outside a project:** if you can't find the client's material, ask where it lives (Google Drive, Notion, a folder on their computer). Don't guess, and never use another client's material.

## Hard rules

- **Never invent numbers, names, quotes or results.** Write `[NEEDS: what's missing]` where they go. A draft with `[NEEDS]` tokens is not ready to post until the user fills them.
- **Borrow the format, never the words.** No sentence from the original post survives word for word. Don't reuse the original's coined names, visual designs or signature lines. Every fact in the draft is the client's own or comes from a source with a link.
- **Counts are flexible.** Pages, sections, bullets, slides and tiers in a card are what the originals used. Use as many as the client's material calls for.
- **Keep what makes the format work.** Each card's "Must keep" items stay in every draft. If an idea only works by dropping one, cut the idea instead of flattening it into a generic post.
- **Banned words:** anything the voice material bans, and the names of the client's competitors (from the brief). Also avoid by default, unless the voice material allows a word: delve, leverage, comprehensive, vital, testament, underscore, revolutionize, multifaceted, furthermore, additionally, moreover.
- **Match the client's sentence length.** If the voice says short, keep sentences under 18 words.

## How to borrow a format without copying it

Every format has two layers. The **structure** is the order of the beats and the job each one does for the reader. The **material** is the topic, facts, lines and visuals. Keep the structure and replace all of the material. These sources explain why that works:

- **Familiar shape, new content (MAYA).** Raymond Loewy's "Most Advanced Yet Acceptable" principle, made popular by Derek Thompson in *Hit Makers*: to sell something surprising, make it a little familiar, and to sell something familiar, make it a little surprising. Thompson's example is Star Wars, a strange new world told in the familiar hero's-journey shape. In a post, the format is the familiar part the reader already trusts, and the client's material is the surprise.
- **Copy, transform, combine.** Kirby Ferguson (*Everything is a Remix*) says creative work is copying, transforming and combining what came before. He adds that what you copy has to be transformed and put in a new context. In practice: change the material, and when a format is everywhere, change one beat or combine it with a second format. For example, Grok noted the "9 GTM Laws" infographic is the mental-models card layout squeezed into one image.
- **New combinations of old elements.** James Webb Young (*A Technique for Producing Ideas*, 1939): an idea is a new combination of old elements, and the skill is seeing relationships between them. A format plus one client's real story is that kind of new combination.
- **Take formats from other niches.** Paddy Galloway (YouTube strategist for MrBeast and Ryan Trahan) studies outliers both in a channel's niche and outside it, and built a small client's first viral video on a format from another niche. A format from outside the client's niche reads as fresh. The same format taken from a direct competitor reads as copied. Prefer formats whose originals sit outside the client's niche.
- **Reverse-engineer, then refill.** Nicolas Cole and Dickie Bush (Ship 30 for 30) teach turning anything that works into a template, then filling it with your own topic. In one of their examples, Cole takes his own proven "it took us 3 years... and 6 months" opener and refills it for a fintech startup with new facts.
- **Good theft vs plagiarism.** Austin Kleon (*Steal Like an Artist*): stealing means studying, crediting, remixing and transforming, never passing off someone else's work as your own.

**The check before showing any draft:** put it next to the original post (the card's "Originals" links). If the original author would recognise their sentences, rewrite. If they'd only recognise the shape, it passes.

## Step 1: Build the idea slate

Pick formats from the library that suit the client's topics and platform, then write one idea per row:

| # | Format | Hook (the literal first line) | Borrowed from | What changes | Niche fit /10 | Structure fit /10 | Needs |

- **Borrowed from:** the format name and one original link.
- **What changes:** one line on what's kept (the structure) and what the client brings (the material). Say if a beat was changed or two formats were combined.
- **Niche fit:** does it hit a real pain point from the brief for a real audience segment? 9-10 = a specific pain for a named segment. 5-6 = relevant to the niche in general. Under 5 = generic: cut it.
- **Structure fit:** does it keep every "Must keep" item from the card? 9-10 = all of them. Under 5 = it has drifted generic: cut it.
- **Needs:** copy the card's "Needs" (a video, a screenshot, one designed image). Don't judge whether the client has it.

Rank by niche fit × structure fit. Break ties with the format's example count (more examples in the library first). Mix formats: don't fill the slate with one family.

Show the table. **Stop and wait for the user to pick.** Don't draft yet.

## Step 2: Research and draft the picked ideas

For each picked idea:

1. **Gather the material.** Take the client's facts from the project. If the format borrows an outside authority (a famous person, company, law, dataset), research their real public material and link every claim. If you can't find a source, write `[NEEDS: source]`, never a paraphrase that sounds sourced.
2. **Fill the slots.** Answer each slot question on the card from that material. Missing required slots become `[NEEDS: …]`.
3. **Write the post** in the client's voice, following the card's template and "Must keep" items.
4. **Run the checks**, then show the post with them:
   - `structure_check`: each "Must keep" item and where it sits in the draft.
   - `no_copy_check`: confirm no sentence, coined name or visual is lifted from the original.
   - `banned_word_check`: none used.
   - `proof_check`: every factual claim and its source (client material / link / `[NEEDS]`).
   - `first_line_test`: would it stop a scroll from someone who doesn't know the client? Yes or no, and why.

Fix anything a check catches before showing the post. The checks report a clean post. They aren't a to-do list for the user.

## Step 3: Visual brief (only if the format needs one)

- **Build it as HTML/SVG** for tier lists, icebergs, charts, cheat sheets, doc-page images and carousel cards. Make it self-contained at 1080×1350 (portrait or carousel) or 1080×1080, in the client's brand colours from the project. If there are none, ask; don't invent a palette. Headlines at least 48px at 1080 wide. Deliver it as something the user can open and export: an artifact in Claude chat, an `.html` file in Claude Code.
- **Write a design brief** for anything that needs photos, video or illustration: dimensions, exact copy per slide or scene, layout, the original post as a reference, and what to source vs create.
- **Formats built on the client's own history** (years_progress, portfolio_dump, proof screenshots): never make fake assets. List exactly what to collect.

## Updating the library

When the user brings a new Grok run or new bookmarks, add the new example posts to the matching cards. A post that fits no family gets a new card in the same shape. Then propose the updated skill so the user can save it. A saved skill doesn't update on its own.

## Format library

Each card: **Rule** (what it does), the template, **Slots** (the questions to answer from the client's material), **Flexible** (what can change), **Must keep**, **Dies if**, **Needs**, notes from Grok's analysis, and the original posts. Cards 42-60 have only one example post each, so they're candidates rather than proven patterns.

### 1. longform_full_guide_article (23 examples)
**Rule:** One long X Article that tries to be the complete guide to a topic, opened with a credential number so saving it feels like getting the whole course.
```
[X Article] How I {did impressive thing with a number} / How to {outcome} (Full Guide)
{credential line: the number that earns the right to teach this}
{why the usual way fails, in the reader's words}
{numbered sections, each: what it is → how we do it → the mistake people make}
{scripts, prompts or screenshots people can copy}
{CTA: DM / book a call / link to an earlier post}
```
**Slots:** `credential`: What real number proves the client has done this? (revenue, spend, clients, followers); `outcome`: What does the reader want badly enough to save a long article for it?; `sections`: What are the steps the client actually runs, and the mistake at each?; `copyables`: Which scripts, prompts or templates can go in word for word?
**Flexible:** length (the originals ran from about 4,000 to 29,000 words), number of sections, title style ("Full Guide", "Complete Playbook", "FULL COURSE").
**Must keep:** a real credential up top, real process depth, and specific copyable pieces.
**Dies if:** the credential isn't there or isn't real; the scripts are paraphrased instead of quoted; a superlative title ("Most Valuable Article Ever") comes from an account without the history to back it; it's a sponsored guide whose steps don't work without the sponsor.
**Needs:** a real proof number and the actual process.
**Note:** the ones that rode a new-model launch (Opus 5.5 motion video) got huge reach but went stale within weeks.
**Originals:** https://x.com/PaulKlayVC/status/2101356736560951576 · https://x.com/leomeethewoo/status/2103529310208606701

### 2. launch_video_drop (10 examples)
**Rule:** Launch a real product with a short demo video and a caption that shows what it does, removes the risk of trying it (free, open source, one-line install), and gives one hard number.
```
{I made / Introducing / We rebuilt} {Product}: {one-sentence superpower}
{link}
{risk remover: free / open source / no account / one-line install}
{optional: why I built it: {known competitor} {flaw}...}
{capability bullets}
{one hard number: price, speed, size vs a known competitor}
[demo video; repo or link in the first reply]
```
**Slots:** `superpower`: What does it do, in one sentence a stranger gets?; `risk remover`: Free? Trial? No signup? One command to install?; `hard number`: What's the one checkable number? (cost per task, file size, speed); `demo`: What happens on screen in the first 2-3 seconds?
**Flexible:** opening line ("I made", "Introducing", "We rebuilt"), number of bullets, whether competitors are named, video length.
**Must keep:** a real shipped product, a demo that shows the payoff in the first seconds, one checkable number.
**Dies if:** there's no product; the demo is dull in the first second; the "free / no signup" promise isn't true; "Introducing" has no number, so it reads as an ad; "v2" when nobody knew v1.
**Needs:** a demo video and a working product.
**Note:** reply in the thread. @robbietilton's 257 replies came from answering feature requests and shipping fixes the same day.
**Originals:** https://x.com/bnj/status/2021330958671380625 · https://x.com/robbietilton/status/2125248682710954080

### 3. tier_list (10 examples)
**Rule:** Rank a set of things the audience already has opinions about into named tiers, so the list works as a cheat sheet and every reader disagrees with at least one row.
```
{category} tier list  (optional: "this one will be controversial")
[image: tiers top to bottom (S/A/B/C/D, or custom labels like GOD → Trash), items in each]
```
**Slots:** `category`: What set does the client's audience use and argue about? (tools, formats, channels, tactics); `placements`: Which uncomfortable truth goes at the top, and which popular advice goes at the bottom?; `tier labels`: Plain S-to-D, or labels that carry a point of view?; `authority (optional)`: What real number backs the ranking? (impressions, client data, a public dataset)
**Flexible:** number of tiers and items, tier labels, text-only vs logos/photos, with or without data.
**Must keep:** items the audience actually uses, and at least one placement people will argue with.
**Dies if:** the top tier holds the safe, approved answers (no argument, no replies); every placement is obvious; percentages are shown without a real dataset behind them.
**Needs:** one designed image.
**Note:** the biggest ones (Netflix shows, world cuisines, US presidents) got millions of views from pop culture, national identity or politics. Grok flags these as off-brand for founder and coach accounts.
**Originals:** https://x.com/saimagnate/status/2007027508999594168 · https://x.com/quotesdaily100/status/2120528147422827005

### 4. valuation_case_doc_images (aka name_on_how_to_doc) (8 examples)
**Rule:** Borrow a famous person's or company's name and turn their public advice into a checklist of specific, checkable rules, shown as doc-page screenshots.
```
{Famous person / company (+ a number: "$30M/year app", "$60B company")} on how to {outcome}
[doc page image(s): "{Name} on how to {outcome}" with the name or outcome highlighted
 (brand-colour block or round headshot), bold imperative section heads, bullets under each]
{optional: quote of the client's own article on the same topic, or a disclosure joke}
```
**Slots:** `name`: Who does this client's audience treat as *the* answer to this problem?; `number (optional)`: Is there a public valuation, revenue or growth figure attached to them?; `outcome`: What result does the audience want most?; `section heads`: What are the authority's best-known lines on it? (from interviews, posts, books, with links); `bullets`: Which named examples or numbers back each head? (each one linked)
**Flexible:** number of pages, heads and bullets (most originals used 2 pages with about 5 heads each). Headshot or brand block. With or without an article quote.
**Must keep:** the famous name in the hook, and every bullet specific and traceable to that source.
**Dies if:** the name isn't the audience's go-to authority for that problem; the bullets are generic or the quotes made up; the number isn't public; the page is designed like an ad (the plain-notes look is the trust signal); the quoted article has nothing to do with the authority.
**Needs:** doc-page images and sourced material.
**Note:** Grok saw that the subject's relevance sets the save rate. Gary Vee's decade-old slogans got 568K views but a 0.48% save rate. Nikita Bier (who runs product at X) got 2.5% on the same account. Subjects whose advice is scattered and not yet summarised save better.
**Originals:** https://x.com/ansonlin/status/2123117574904820101 · https://x.com/itsalexvacca/status/2125696384003371454

### 5. portfolio_dump (7 examples)
**Rule:** Let the work be the post: a set of finished, portfolio-grade pieces with a short caption, which people save as reference.
```
{short caption: "Recent brand exploration" / "Some more clean designs" / "Why should {boring thing} be boring?" / "I designed all of these in {time} using {tools}"}
[images or a video montage of finished work]
{optional: the free template or skill used to make it}
```
**Slots:** `work`: Which finished pieces are portfolio-grade? (no stock mockups, one consistent style); `angle (optional)`: Is there a boring object made beautiful, a visual trend to name, or a famous brand to remix?; `giveaway (optional)`: Is there a template, skill or file to hand over?
**Flexible:** one image up to 20, or a video montage. Caption from a few words to a line naming tools.
**Must keep:** every piece looks agency-grade, in one consistent visual system.
**Dies if:** one piece looks templated; the niche isn't visual. The caption does almost nothing, so the work carries it all.
**Needs:** finished work.
**Originals:** https://x.com/elayadesigns/status/2114049200749175174 · https://x.com/TheXEffect_/status/2121274464688300512

### 6. proof_then_exact_system (7 examples)
**Rule:** Open with a hard proof number or credential, then hand over the exact system behind it, step by step, with verbatim prompts or scripts.
```
{proof line: "Our company books 100+ calls per month." / "{before} → {after} in {time}" / "I serve as {role} for {credential}."}
Here's the exact system {we use / in the order we did it}:
Step 1: {action, with a minimum number} — {why it matters}
Step 2: {action}. The prompt we use: "{verbatim prompt}"
Step 3...  (optional: GOOD / BAD examples, "don't do X" warnings)
{close: "Hope this helps" / "DM me if you want this set up"}
[optional: proof screenshot or cheat-sheet image]
```
**Slots:** `proof`: What exact, checkable number does the client have? (with permission, if it's a client result); `steps`: What do they actually do, in order, with the real tool names?; `copyables`: Which prompts, scripts or rules can be quoted word for word?; `story (optional)`: Is there a true backstory behind it? ("an entrepreneur I worked with got sick")
**Flexible:** number of steps (the originals used 5 to 7), text-only vs screenshot vs infographic, X Article vs single post.
**Must keep:** a real number first, real tool names at every step, copyable pieces.
**Dies if:** the steps are generic ("qualify", "follow up"); the prompts are generic so the credential reads as a flex; a client result is posted without permission or proof.
**Needs:** a real proof number, the real process, screenshots if possible.
**Note:** on the same 102K account, the story-hook version got 41.5K views and the credential-opener version got 4.3K.
**Originals:** https://x.com/JulianGoldieSEO/status/2115287849092477332 · https://x.com/Jayyanginspires/status/2111439381831532564

### 7. resource_dump_thank_me_later (7 examples)
**Rule:** A dense list of links, tools, perks or templates under a "save this" hook, so the bookmark works as a to-do for later.
```
{hook: "if you struggle with {task}, steal this {list}" / "{N} {items} in one place" / "{audience} benefits — thank me later" / "{N} hours of {topic} in {N} pages"}
[one dense cheat-sheet image, a screen recording of the library, or screenshots]
{optional: link in reply}
```
**Slots:** `pain or group`: Which struggle, or which group (students, founders), does it call out?; `items`: What's the real, complete list? (it has to exist and open without a login); `count`: How many items? (the number is part of the hook); `authority (optional)`: Which recognisable sources is it pulled from?
**Flexible:** count, image vs video vs screenshots, hook style (struggle callout, all-caps excitement, "thank me later").
**Must keep:** the full list is in the post or one click away, with no login.
**Dies if:** the promised list isn't actually there; the items are obvious (weak items invite corrections in the replies); an authority claim ("Netflix engineers posted these") isn't true for every item.
**Needs:** the real list, usually one image.
**Originals:** https://x.com/coolcoder56/status/2122351074065653987 · https://x.com/N01ennn/status/2108182955671580771

### 8. authority_story (6 examples)
**Rule:** A story thread about a famous person or company, built on a surprising fact, a fall-and-recovery or a mystery, that pays off with their lessons or tactic.
```
{hook: "This is {famous person}." + credential bullets / "In {year}, {famous name} was {low point}." / "{Company} fired this {age}-year-old..."}
{quote or the key fact}
{their philosophy / the one decision / the mystery, unfolding} 🧵
[photo or thumbnail]
--- one principle or story beat per reply --- {how I used it} --- {close}
```
**Slots:** `figure`: Which famous person or company does the client's audience already know?; `angle`: What's the low point, surprising fact or mystery? (documented); `lessons`: What principles or tactics come out of it, from real sources?; `tie-back`: How does it connect to what the client does?
**Flexible:** hook style (credential bullets, low point, prediction, mystery), number of beats, with or without a personal tie-back.
**Must keep:** a famous figure and a documented, checkable story.
**Dies if:** the protagonist is unknown; a quote or prediction is misattributed (it gets ratioed).
**Needs:** a photo and sourced facts.
**Originals:** https://x.com/JensHonack/status/1960692318648066219 · https://x.com/LearningToan/status/1960341560543084820

### 9. caption_meme_clip (5 examples)
**Rule:** A short reaction clip with a caption that names one specific pain the audience shares. Often used to send a second wave of traffic to a long post.
```
{"How it feels realizing {you've been doing X the hard way} when {someone just dropped Y}:" /
 "POV: You realize {fantasy outcome with a believable number}" /
 "{audience} getting ready to {tiny task} after {long avoidance}:"}
[short, instantly recognisable reaction clip]
{optional: quote of the client's own article or launch}
```
**Slots:** `audience`: Who exactly is this about? (salespeople, founders, LinkedIn coaches); `pain or fantasy`: What one specific shared pain or dream outcome? (with a believable number); `clip`: Which reaction clip reads in the first second?; `quoted piece (optional)`: Which long post already did well and deserves a second wave?
**Flexible:** caption style (realization, POV, getting-ready), with or without a quoted post.
**Must keep:** one specific shared pain, and a clip that's recognisable instantly.
**Dies if:** the caption is vague ("entrepreneurs being entrepreneurs"); it points to a long post that doesn't deliver.
**Needs:** one clip.
**Note:** clips from films and TV are copyrighted footage.
**Originals:** https://x.com/coldemailchris/status/2124804165658681651 · https://x.com/TheSalesRoo/status/2117957537979080959

### 10. mega_numbered_playbook (5 examples)
**Rule:** A big proof line, then "here's exactly how", then a long numbered list where each point carries its own personal number as a receipt.
```
{proof hook: "I've been {doing X} for {N}+ years." / "{Company} just crossed ${N} MRR" / "My {N} learnings after {$0 → $X} in {time}:"}
{the before → after on the same offer}
Here's EXACTLY how to {outcome}:
1. {imperative principle} — {belief to drop}. {my before → after}. {why it worked}.
2. ... (each with one personal number)
{common mistake to avoid}
{optional: income disclaimer}
```
**Slots:** `proof`: What big, real before → after does the client have? (screenshot if possible); `points`: What did they actually do, and what's the number attached to each step?; `mistake`: What does everyone else do wrong?
**Flexible:** number of points (the originals ran from 8 to 49), single post vs thread vs live-updating thread, with or without a screenshot.
**Must keep:** a real, large result up top, and a personal number in every point.
**Dies if:** the result isn't real or isn't big for the niche; the points are platitudes without numbers; steps don't name real tools.
**Needs:** a proof number, ideally a screenshot.
**Note:** in @TheJeremyHaynes's thread the opener got 26.9K views, step 1 got 2.5K and steps 6-8 about 0.9K. Put the best points first.
**Originals:** https://x.com/denk_tweets/status/2013618810016690461 · https://x.com/desmondhth/status/1960002003498844270

### 11. prompt_to_result_demo (5 examples)
**Rule:** Show the short prompt, then the polished output. The gap between how little was asked and how much came back is the hook.
```
{"I asked {tool} to create {thing}." / "made this {asset} in {<20 mins} & {4 prompts}" / the exact prompt in quotes}
{optional: {tool} {did the hard part} in {code}}
[the real output video]
```
**Slots:** `prompt`: What was the exact ask? (short, or absurdly ambitious); `output`: What did it produce, and does it look hand-made?; `effort number`: How many prompts, minutes or steps?; `comparison (optional)`: Is there a fair benchmark against a known tool?
**Flexible:** prompt shown in full or summarised, effort number, with or without a benchmark.
**Must keep:** a real output that looks professional, and the effort number.
**Dies if:** the output looks mediocre; a benchmark is rigged (the replies catch it).
**Needs:** a real output video.
**Note:** all five rode a new model's launch week. "It's over for {profession}" versions get reach from rage.
**Originals:** https://x.com/irapss_ae/status/2095640221048074528 · https://x.com/skirano/status/2095648379455861054

### 12. annotated_result_breakdown (4 examples)
**Rule:** Take one asset with a strong result, mark up its parts with numbered callouts, and turn the result into a checklist the reader can copy.
```
Why this {asset} got {number} {metric} in {time}.
{optional: "Every box is something I planned before I {made it}. Steal it for your next {one}."}
[image: the asset with callout boxes, each a short rule pointing at an element]
```
**Slots:** `asset`: Which piece (the client's own, ideally) got an outsized result for its niche?; `result`: What's the real number, and is it big but still feels reachable?; `callouts`: What are the specific rules behind each element? (not "good thumbnail")
**Flexible:** number of callouts, image vs a motion breakdown video, the client's own asset vs a known creator's.
**Must keep:** a real result, and callouts that state rules, not descriptions.
**Dies if:** the callouts state the obvious; the example is out of reach (a MrBeast 10M video is aspirational, not copyable); the number isn't outsized for that creator.
**Needs:** one annotated image.
**Note:** using the client's own result and planned rules is what gives the boxes weight.
**Originals:** https://x.com/abdinmotion/status/2101753294641078579 · https://x.com/NickBYT_/status/2122257365479071776

### 13. build_walkthrough_video (4 examples)
**Rule:** A screen recording (often with face cam) that walks through how a specific result was built, under a caption with the number, "for free" and the tool name.
```
{"how I {got big number} {asset} for free with {tool}" / "How to {skill} [FULL COURSE]" / "While everyone is {doing X}, we're {doing harder Y}"}
[screen recording with face cam]
```
**Slots:** `result`: What specific number did the build produce?; `tool`: Which named tool did it?; `build`: Can the client record the real walkthrough?
**Flexible:** length (the originals ran from about 4 to 37 minutes), with or without face cam, "full course" vs a single build.
**Must keep:** a sharp number in the caption and a real walkthrough.
**Dies if:** the caption has no result; "FULL COURSE" comes from an account too small for people to trust it without a preview.
**Needs:** a screen recording.
**Originals:** https://x.com/akothari/status/2110993731772141586 · https://x.com/adswithcami/status/1904971135675965541

### 14. dm_screenshot_exemplar (4 examples)
**Rule:** Post a screenshot of a real DM or cold email (great or terrible) as the example, and let readers study or argue with it.
```
{"this is how you grab attention with ur cold dm 👇" / "Imagine you DM'd like this" / "is this the best cold email ever???"}
[screenshot(s) of a real message]
{optional: what made it work / what would fix it}
```
**Slots:** `message`: Which real message (sent or received) is good or bad enough to study?; `teardown (optional)`: What made it work, and what would fix it?
**Flexible:** one screenshot or several, with or without a teardown, sent vs received.
**Must keep:** a real message, clearly better or worse than normal.
**Dies if:** the DM is ordinary. Tagging a prospect to "rate my cold email" reads as pressure from an agency owner.
**Needs:** a real screenshot.
**Note:** blur names unless the person is fine being shown.
**Originals:** https://x.com/Suprva02/status/2101706522267091084 · https://x.com/leodev/status/2124211907129430364

### 15. novel_chart (4 examples)
**Rule:** A chart of something nobody has charted before, either real data on a set the audience follows, or a funny two-axis chart where readers place themselves and tag friends.
```
{short caption, or none}
[chart: "{Fastest X to Y}" ranked bars with logos / "The {trait A}-to-{trait B} ratio: why {A} alone doesn't make you {result}" two-axis grid with labelled zones]
{optional: method footnote}
```
**Slots:** `set or axes`: Which companies, roles or people does the audience follow? Or which two traits make a funny grid?; `data`: Is there real, dated, public data? (for ranked charts); `zone labels`: Which archetypes would people tag their friends as? (for funny grids)
**Flexible:** data chart vs comic grid, caption or none, number of rows or zones.
**Must keep:** a new angle nobody has charted. For data charts, every row correct and the method shown.
**Dies if:** data is stitched from mismatched sources (the replies pick it apart); the zone labels aren't funny; it doesn't read at thumbnail size.
**Needs:** one designed chart.
**Originals:** https://x.com/lzminsky/status/2121327276805525905 · https://x.com/MitcheIl/status/2122365326822363265

### 16. opportunity_blueprint (4 examples)
**Rule:** Hand the reader a business idea that's already planned: how it works, the stack, pricing, distribution and the money math, ending with "someone build this".
```
the idea: {product} for {audience}
how it works: 1. ... 
the stack: {tool} for {job}
pricing: free / ${x}/month / done-for-you ${y}
distribution: 1. ...
the math: {N} users × ${x} = ~${total}/month
someone build this
[optional: quote of a post that shows demand]
```
**Slots:** `idea`: What opportunity does the client see in their market?; `steps and stack`: What are the specific tools and steps? (URLs, filters, exact numbers); `math`: Do the prices and user counts hold up?
**Flexible:** which sections are included, hook style ("I'M BEGGING YOU", "the idea:"), text vs video.
**Must keep:** steps specific enough to act on today, and believable math.
**Dies if:** the steps are vague ("find clients"); the math isn't plausible (the replies tear it apart).
**Needs:** nothing beyond text.
**Originals:** https://x.com/gregisenberg/status/2117355427138543629 · https://x.com/DinScales26/status/2119077318769385871

### 17. proof_screenshot_tactic (4 examples)
**Rule:** A screenshot of a real win (a Slack alert, a Stripe payment, analytics) next to the one-line tactic that produced it.
```
{the win or tactic in one line: "This slack alert has made us ${N} this year." / "you can sell ${N} packages if you just frame it as {reframe}." / "just {did X} and saved ${N}"}
{optional: the 1-3 step how}
[screenshot of the real win, redacted if needed]
```
**Slots:** `win`: What's the real, recent, specific result? (screenshot); `tactic`: What's the one small change that caused it?
**Flexible:** one line vs a short how-to, type of screenshot, how much is redacted.
**Must keep:** a real screenshot, and a tactic small enough to copy.
**Dies if:** the screenshot isn't real or recent; the number can't be tied to the tactic.
**Needs:** a screenshot.
**Originals:** https://x.com/frankdegods/status/2007199488776253597 · https://x.com/MitcheIl/status/2107858352130707853

### 18. steal_this_prompt (4 examples)
**Rule:** Give away the full, tested prompt in the post, with no gate, plus the output it makes, under a "steal this / thank me later" hook.
```
{"send your {asset} to {tool} with this prompt" / "Steal this prompt. I run every {X} through it." / "{tool} writes better {X} than I do."}
{"you'll get {output} like this"} thank me later ↓
{the full prompt, often in tagged sections: inputs / direction / structure / gotchas}
[output video or before/after image]
```
**Slots:** `prompt`: What tested prompt does the client actually use?; `output`: What does it produce on a real example?; `credibility`: Why should people trust this person's prompt? (craft years, real numbers)
**Flexible:** prompt length, output video vs before/after, hook style.
**Must keep:** the full prompt in the post, and a real output it reproduces.
**Dies if:** people try it and get mush; it relies on data that changes (like the X ranking weights) without being updated.
**Needs:** the prompt and one output.
**Originals:** https://x.com/twoclipping/status/2110329502676951367 · https://x.com/GrammarHippy/status/2033989923267555669

### 19. years_progress (4 examples)
**Rule:** "{N} years of {thing} in 1 post": one image per year, each packed with icons people remember, so every tile triggers "I remember that".
```
{N} years of {visual domain} in 1 {tweet / post}
[one image per year: bold {year} + a collage of 3-5 iconic things from that year]
```
**Slots:** `domain`: What in the client's world changed how it *looks* year to year? (design, thumbnails, landing pages, ads); `tiles`: What 3-5 recognisable things represent each year?
**Flexible:** number of years (the originals mostly used 20, one per image), collage vs a single screenshot per year.
**Must keep:** a domain with big visual jumps between years, and icons the audience recognises.
**Dies if:** the years look alike at thumbnail size (Twitter UI and search screenshots both flopped); each tile has one niche-only artifact instead of several known icons.
**Needs:** many images, sourced per year.
**Originals:** https://x.com/heydamir/status/2121912270678884831 · https://x.com/yarslav/status/2122021261031460875

### 20. algo_decoded (3 examples)
**Rule:** Explain how a platform's algorithm or system actually works, pegged to news (open-sourced code, a change) or to a source nobody has explained well, in one image or a short list of rules.
```
{"{Platform} just open-sourced the code for {system}. Everything you need to know in 1 tweet and 1 image:" /
 "how to grow on {platform} in {year}: {N} rules from the new algo" / "How {Platform} Actually Works"}
1. {stage} — {what it does} ...
[pipeline diagram]
```
**Slots:** `peg`: What's new? (a code release, a real change, a paper or source most people haven't read); `explanation`: What does the system actually do, stage by stage, from the source?; `proof (optional)`: What growth number gives the client the right to explain it?
**Flexible:** single post + diagram vs X Article, number of rules or stages.
**Must keep:** a real source, and at least one thing the audience hasn't read 50 times.
**Dies if:** there's nothing new in it; the rules are recycled; the source is out of date.
**Needs:** a diagram or sources.
**Originals:** https://x.com/PhedEU/status/2017713066914259249 · https://x.com/gregisenberg/status/1965378113874841826

### 21. article_screenshot_amplify (3 examples)
**Rule:** Give a long article a second wave: one short line, a visual summary of it (screenshots, doc pages or one infographic), and the article quoted underneath. The article can be the client's own or someone else's.
```
{"This post literally breaks down how to {go from A to B} (the same playbook behind {famous result}):" /
 "You can literally {do X} with {tool} (full breakdown):" / "if you're doing {function}, read this:"}
[screenshots of the article's key sections, OR doc pages condensing it, OR one designed infographic]
[quote of the article]
```
**Slots:** `article`: Which strong long piece is being amplified? (the client's own, or one worth curating); `summary items`: What tool name, number or named client does each item carry?; `famous result (optional)`: What known result does it borrow credibility from?
**Flexible:** screenshots vs doc pages vs infographic, number of images or cards.
**Must keep:** a real article that gets quoted, and a specific summary.
**Dies if:** the items are vague; there's no strong article behind it. For the law-grid infographic, the laws have to be real and the graphic carries everything.
**Needs:** an article and images.
**Note:** Grok says more than 2-3 tool names in the "Do this" lines reads as sponsored.
**Originals:** https://x.com/itsalexvacca/status/2125175110210609592 · https://x.com/itsalexvacca/status/2125963537977901099

### 22. category_kill_launch (3 examples)
**Rule:** Launch a product by declaring war on a category the audience already resents, and put the price gap side by side.
```
{"We just killed {incumbent category}." / "R.I.P. {tool}." / "We raised ${N} to kill {famous tool}."}
Meet {product}: you can now {core action} for {FREE / low price}
Them: {incumbent price}
Us: {price}
1) {feature with a price anchor}  2) {feature tied to the pain}  3) {speed claim}
[video: often a joke clip of the incumbent being slow]
```
**Slots:** `enemy`: Which incumbent or category does the audience already dislike or feel gated by?; `price gap`: What's the visible price difference? (Grok: 10x or more); `proof (optional)`: Is there a real raise or a working free replacement?
**Flexible:** hook style (killed, R.I.P., raised to kill), with or without a joke video.
**Must keep:** a known incumbent, a real price gap, and a product that works.
**Dies if:** nobody resents the incumbent; there's no incumbent price to compare; a small account posts it without people ready to reply on launch day.
**Needs:** a video and a working product.
**Originals:** https://x.com/tanmaigo/status/2074909177449947198 · https://x.com/emmanuel_2m/status/2115446592236823031

### 23. comment_keyword_giveaway (3 examples)
**Rule:** Show a big, valuable-looking free asset on video and give it to anyone who comments a keyword (and often reposts and follows).
```
{AUDIENCE}, {we spent {time} building the ultimate {asset} for {platform}} / {famous person just spent ${N} on {thing}...} / {tool} is way too good at {task}
This is the actual {strategy} we used to {result}, and we're giving it away for FREE.
Comment {KEYWORD} (+ repost, must follow for the DM) to get the full {file}.
[video of the asset]
```
**Slots:** `asset`: What real, substantial file will people get?; `hook`: Is there a famous spend, a new tool or a big effort story to open with?; `delivery`: Who sends the DMs, and how fast?
**Flexible:** what's required (comment only, or repost and follow too), hook style.
**Must keep:** a real asset that looks substantial on video, and DMs that actually arrive.
**Dies if:** the DM doesn't come or is a pitch (one complaint in the replies poisons it).
**Needs:** a video of the asset, and someone to send the DMs.
**Note:** Grok notes X can read keyword gates as engagement bait.
**Originals:** https://x.com/theo_louro/status/2112181982654591462 · https://x.com/Richard_YTS/status/1982861111868158127

### 24. craft_process_reveal (3 examples)
**Rule:** Show how a real piece of client work is structured or made, step by step, with the real pages, sketches or canvas, so peers save it as a method.
```
{"here's how I structure my {deliverable} for clients:" / "ppl keep asking how I make {thing}" / "Here's how I {make X} in {3} simple steps:"}
- {section or step}
- ...
[image grid of the real deliverable pages, or process panels (keywords → sketches → final), or screenshots per step]
```
**Slots:** `deliverable`: Which finished output do people already ask about?; `steps or sections`: What's the real structure or process?; `proof`: Which real pages or sketches show it?
**Flexible:** number of steps, single image vs a screenshot per step, list vs story.
**Must keep:** real artifacts that match the list exactly.
**Dies if:** the output isn't good enough that people wonder "how?"; the pages are mockups; the steps are basic.
**Needs:** real work images.
**Originals:** https://x.com/putrikarunian/status/2120567228831564078 · https://x.com/drapzdesigns/status/2108210695812878727

### 25. format_spotting_grid (3 examples)
**Rule:** Name a format, then prove it's a pattern by showing several real examples of it from different creators, with their numbers visible.
```
{"if you want to {outcome} on {platform}, you should try this format - {coined name}:" / "{N} {asset} formats you can steal today" / "If you run a {X}, copy this {asset} format"}
{optional: the ingredients, what to skip, the recipe}
[image(s): format name + a panel of real examples with visible view counts]
{optional: why it works}
```
**Slots:** `asset`: What visual thing does this audience make? (thumbnails, ads, landing pages, posts); `format name`: What do I call the pattern? (coined fresh, not generic like "infographics"); `examples`: Which real screenshots from different creators show it working, with strong numbers?
**Flexible:** one format or a list, examples per slide (the originals used 4), with or without a recipe.
**Must keep:** real screenshots with visible numbers that clearly share the format, from different creators.
**Dies if:** the examples don't look alike or their numbers are weak; a label doesn't match its examples; the niche isn't visual.
**Needs:** screenshots.
**Originals:** https://x.com/designbykashyap/status/2125271065823936795 · https://x.com/taiyoo/status/2124836317154668673

### 26. framework_cheat_sheet_image (3 examples)
**Rule:** One image holding a fill-in framework or template (bracketed slots, a timed sequence, a wireframe) that people can use in seconds or paste into AI.
```
{"Steal these {formats}." / "how to structure {thing} (copy this / give it to AI)" / "I've audited {N}+ {things} in the last {N} days."}
{optional: where it came from: "a vault of {150+} we use every week"}
[cheat-sheet image: categories + bracket templates / a staged sequence with day numbers / a wireframe with slot labels]
```
**Slots:** `framework`: What does the client actually use, with real stages, days or slots?; `credibility`: What volume backs it? (audits done, posts written, campaigns run)
**Flexible:** notes screenshot vs a designed sheet vs a wireframe, one image or two.
**Must keep:** templates that are actually fill-able and specific (day numbers, named principles).
**Dies if:** it's generic advice dressed up as a framework.
**Needs:** one image.
**Note:** plain notes-app screenshots underperformed designed sheets.
**Originals:** https://x.com/namyakhann/status/1973363028197515640 · https://x.com/boringmarketer/status/2015813211245719760

### 27. mental_models_carousel (3 examples)
**Rule:** A carousel of identical cards, each with one named principle from a famous person or a known model, then *how to apply it in the reader's niche*.
```
{"{N} lessons from {N} {billionaires}:" / "Mental models that make you sharper than 95% of people in the room:"}
[N identical cards: LESSON {nn} / {name} / {company} / {credential, sourced} / [portrait or diagram]
 THE LESSON: {their known principle} / EXPLANATION: {line or their quote}
 HOW: 01-03 {steps applied to the client's niche} / WHY: {niche consequence}]
```
**Slots:** `set`: Which famous people, or which canonical models with named originators?; `credential`: What sourced, current figure goes on each card? (net worth with source and date); `HOW steps`: How does each principle apply to the client's audience, specifically? (this is the original part)
**Flexible:** number of cards (the originals used about 10), portraits vs diagrams, which sections each card has.
**Must keep:** an identical card template across the set, real named originators, and niche-specific HOW steps.
**Dies if:** the HOW steps stay generic; the models are invented; the template changes from card to card; a figure isn't sourced.
**Needs:** a designed card template.
**Originals:** https://x.com/Nick_Avaria/status/2124856743536771530 · https://x.com/oprydai/status/2122362571630194882

### 28. rebuild_from_zero (3 examples)
**Rule:** "If I had to rebuild {business} from $0 to ${X}/month using only {constraint}, here's my exact roadmap", backed by a proof screenshot and laid out in stages.
```
If I had to rebuild a {business type} from $0 to ${X}/month using only {constraint},
this would be my exact roadmap: (bookmark 🧵)
[proof screenshot: payments / revenue]
STAGE 1: {name} — {explanation} ... STAGE {N}
RECAP CHECKLIST
{CTA}
```
**Slots:** `business and target`: What does the client build, and to what monthly number?; `constraint`: Organic only? No ads? No audience?; `proof`: What real payments or revenue screenshot can go up top?; `stages`: What's the real order of moves?
**Flexible:** number of stages, thread vs single post, with or without a keyword gate.
**Must keep:** real proof, and stages in a real order.
**Dies if:** there's no proof; the plan lives in a long video with nothing readable in the post. Grok saw a 16-minute video get 3,380 views.
**Needs:** a proof screenshot.
**Originals:** https://x.com/alexoakdev/status/1958944180027404367 · https://x.com/wizofecom/status/1978103856706863478

### 29. twenty_strip_mosaic (3 examples)
**Rule:** Use X's 20-photo grid so tall strips tile into one bigger picture (a bookshelf, a row of buttons through the eras). People open the post to see it.
```
{"X now lets you post up to 20 photos at once, which is a perfect excuse to share {N} {items} worth your time" / "{N} {item} reccos, some lesser known" / one word: "{Buttons}"}
[up to 20 tall strips in one consistent style that tile into a shelf or row]
```
**Slots:** `items`: Which 20 things does the audience know or want to discover? ("lesser known" beat the standard canon); `style`: What one visual style makes them tile? (book spines, eras of one object)
**Flexible:** number of strips, one-word vs explained caption.
**Must keep:** one consistent style across every strip, so the grid reads as one picture.
**Dies if:** the strips are mismatched; the picks are the obvious canon with nothing to discover.
**Needs:** up to 20 designed strips.
**Note:** the "X now lets you..." opener depended on the feature being new.
**Originals:** https://x.com/figma/status/2122460954499936447 · https://x.com/Kulfei/status/2121530644765499625

### 30. valuation_case_text_breakdown (3 examples)
**Rule:** "{Famous company}, a ${valuation} company, {did a surprising thing with an exact number}. Here's the method behind it", with arrow bullets, the results, a takeaway and a reply keyword.
```
{Company}, a ${valuation} company, {result with an exact number} in {time}.
here's the {method} behind it:
1. {what they did}  -> {specific}  -> {specific with a number}
...
the reported results:  -> {metric from X to Y}
my takeaway: {one line}
{2-3 questions or steps for the reader}
want {outcome}? reply "{KEYWORD}"
[screenshot proof, e.g. an AI answer naming the brand, marked up in red]
```
**Slots:** `company`: Which recognisable company has a public, documented case?; `move`: What one counterintuitive move caused the result? (one cause, not five); `numbers`: What exact, sourced before → after figures are there?; `keyword`: What does the client send people who reply?
**Flexible:** number of steps, with or without the keyword gate.
**Must keep:** a known company, one clear move, sourced numbers.
**Dies if:** the move is ordinary hygiene; the case is an unnamed client; replies to the keyword aren't followed up.
**Needs:** one proof screenshot and sourced numbers.
**Note:** the counterintuitive Akamai case got 184K views. The routine Webflow case on the same account got 6.5K.
**Originals:** https://x.com/wespreadjam/status/2123186981429809652

### 31. worst_artifact_dunk (3 examples)
**Rule:** Screenshot something absurd you received (a cold email, a guru promo) with a one-line reaction, and let readers pile on in the replies.
```
{one-line disbelief: "are you kidding me?" / "new worst outreach email ever just dropped"}
[screenshot of the real absurd thing]
```
**Slots:** `artifact`: What did the client actually receive that's absurd enough to speak for itself?
**Flexible:** reaction line, number of screenshots.
**Must keep:** a real artifact that is absurd, not just bad.
**Dies if:** the artifact is ordinary-bad.
**Needs:** one screenshot.
**Note:** it can't be planned (it depends on receiving something). Blur the sender if it's a private person.
**Originals:** https://x.com/notdvb/status/2112536525183557635

### 32. best_n_casebook (2 examples)
**Rule:** Volume credential plus attributed results, then the best N formats or campaigns, each as a template with its real example and numbers.
```
We've {written / sent} {N}+ {things} across {N} {accounts}.
These {N} {formats} have driven {${N} in attributed sales / {N} meetings}:
Format 1: The {Name}
[{bracket template}]
Example: "{real example}" + {its numbers}
... ×N
{closing reframe}
```
**Slots:** `volume`: What real volume does the client have?; `attribution`: What results can actually be attributed?; `entries`: Which real examples, with send, lead or meeting numbers?
**Flexible:** number of entries, thread vs X Article, with or without a weak-vs-strong pair.
**Must keep:** real examples with real numbers per entry.
**Dies if:** there are no receipts; it reads as a listicle.
**Needs:** real examples and numbers.
**Originals:** https://x.com/coldemailchris/status/2122803977267871784 · https://x.com/itsmarcosruiz/status/2052734306041069985

### 33. cliffhanger_story_thread (2 examples)
**Rule:** Open on a shocking event, list everything the person did right, then cut on the hidden cause, so the reader has to open the thread.
```
{SHOCK EVENT} at {age / moment}.
Never {did wrong thing 1}. Never {wrong thing 2}. {Did right thing}.
But ONE {hidden habit / decision} was quietly {destroying X}:
--- payoff in the replies
```
**Slots:** `event`: What real, high-stakes event? (the client's own, or documented); `"did everything right" list`: What would the reader assume prevents it?; `hidden cause`: What's the surprising cause the reader doesn't already know?
**Flexible:** length of the list, where the payoff lands.
**Must keep:** real stakes, and a payoff the reader didn't see coming.
**Dies if:** the payoff is something everyone knows; the story reads as made up (Grok: 956K views but 630 likes on the one that looked fabricated).
**Needs:** a true story.
**Originals:** https://x.com/TheFastedState/status/2123623602939723866

### 34. company_content_teardown (2 examples)
**Rule:** Map one known company's content engine as an infographic (brand account vs founders vs team, with real follower and view numbers), under a contrarian line.
```
{contrarian line: "ur team is ur marketing dept, they just dont know it yet" / "would @{company} be a ${N}B company if only the founders posted?"}
[infographic: {COMPANY} — 1 brand account, {N} founders, {N} teammates / hub-and-spoke of each person: handle, followers, posts, top post / data date + method]
```
**Slots:** `company`: Which known company has a team that actually posts?; `data`: What are the real numbers per person, and when were they read?; `claim`: What's the one-line point?
**Flexible:** question vs statement hook, hand-drawn vs clean design.
**Must keep:** a known company, real per-person numbers, a method note.
**Dies if:** the company isn't known or its people don't post (they're the distribution, since they repost it).
**Needs:** a designed infographic.
**Originals:** https://x.com/ruthybuilds/status/2121951677385429048 · https://x.com/leo1yu/status/2122419338674340138

### 35. iceberg (2 examples)
**Rule:** An iceberg image: obvious items at the surface, more surprising ones deeper, one "secret" at the bottom. Readers rank themselves by how deep they get.
```
iceberg of {topic}.
[iceberg image, tiers from obvious to esoteric, one item at the bottom; each item = small image + 1-3 word label]
```
**Slots:** `topic`: What does the audience think they understand?; `tiers`: What's obvious, what's deeper, and what one item flips the surface?
**Flexible:** number of tiers and items.
**Must keep:** a bottom item that flips the surface (e.g. "delusional optimism" below "IQ").
**Dies if:** the deep items aren't surprising; the items are abstract traits rather than things people can adopt.
**Needs:** one designed image.
**Originals:** https://x.com/G2Schiz0/status/2121338650671649068 · https://x.com/G2Schiz0/status/2121995668772315477

### 36. inspiration_source_pairs (2 examples)
**Rule:** Show an original next to the thing it inspired (with performance numbers), revealing that top creators borrow and that borrowing works.
```
{"The art of Copying 👨‍🎨" / "{famous creator} gets inspired by {source} for his {assets}"}
[pairs: original (+ its number) → arrow → the copy (+ its number)]
```
**Slots:** `pairs`: Which real originals and borrowed versions look obviously alike at thumbnail size?; `numbers`: What performance numbers go on each side?; `creator (optional)`: Is it a creator the whole niche studies?
**Flexible:** one pair or several, with or without a famous creator.
**Must keep:** pairs that are visibly near-identical, with real numbers.
**Dies if:** there are no numbers (it then reads as a plagiarism callout); the creator isn't someone the niche studies.
**Needs:** screenshots.
**Originals:** https://x.com/IndoliyaDesigns/status/2115662661383762031 · https://x.com/pierrestories/status/2100247342968430681

### 37. podcast_clip_name_drop (2 examples)
**Rule:** Use a clip or quote from a famous person, then add "that's half right though" with the client's own niche-specific correction, pointing to their longer piece.
```
{famous person} on why no one does {tactic}...
he says {counterintuitive reason}, like "{quote}"
with {my channel / niche} that's half right though
{constraint with a number}
so you don't {naive fix}, you {my method}
the whole setup is in the article below
[clip] [quote of the client's own article]
```
**Slots:** `person and clip`: Which respected figure said something on this, on video? (real clip, real quote); `correction`: What does the client know that makes it only half right in their niche?; `article`: Where's the long version?
**Flexible:** clip vs quote only, with or without an article.
**Must keep:** a respected, recognisable figure, and a real correction.
**Dies if:** the face isn't known; there's no real caveat to add.
**Needs:** a clip, and an article ideally.
**Originals:** https://x.com/DinScales26/status/2123825646359171435

### 38. poor_vs_rich_comparison (2 examples)
**Rule:** Two lists side by side: what the "poor" or "dumb" version spends or does vs the "rich" or "smart" one. The totals are close, and the difference is what it goes on.
```
{My poor friend's {subscriptions}: / The dumbest way to {make money with X}:}
{item} → {price}  ×N
🔴 TOTAL: {sum}
{My rich friend's {subscriptions}: / the smartest way:} (often in reply 1)
{item} → {price}  ×N
🟢 TOTAL: {similar sum}
{one-line lesson: it's not how much, it's on what}
```
**Slots:** `category`: What does almost every reader in the niche spend money or time on?; `poor list`: Which items does the reader actually have? (they should recognise themselves); `rich list`: What compounds instead, at a similar total?
**Flexible:** money vs time vs tactics, one post vs a payoff in reply 1.
**Must keep:** a "poor" list the reader actually recognises, and totals close enough that the twist lands.
**Dies if:** the poor list isn't the reader's real list; the payoff sits deep in a thread (Grok: about 9 in 10 never saw reply 1).
**Needs:** nothing beyond text.
**Originals:** https://x.com/parasitoahorro/status/2122662846764929202 · https://x.com/TubeLabNiches/status/2122344897881735335

### 39. product_led_walkthrough (2 examples)
**Rule:** "Here's how to {get a big outcome} using {product}" in a few very short steps plus a screen recording, so the tutorial is the product demo.
```
here's how to {big outcome} using {channel / product}:
> go to {product}
> select {tool}
> ask it to {prompt}
> it'll {result}
> {final human action}
[screen recording of the steps]
```
**Slots:** `outcome`: What universal goal does the product deliver? ("first 100 customers"); `steps`: What are the real, short steps?
**Flexible:** number of steps, video vs screenshots.
**Must keep:** steps that are really that short, and a product that works exactly as shown.
**Dies if:** the steps are padded, or the product doesn't do it on the first try. Readers can tell it's an ad.
**Needs:** a screen recording.
**Originals:** https://x.com/DeRonin_/status/2100917158922387537 · https://x.com/askOkara/status/1978445463201161649

### 40. trend_jack (2 examples)
**Rule:** Take something already being argued about this week (someone else's ranking, a trend everyone is trying) and add one sharp take or a money angle.
```
{"a {category} tier list went viral on {platform} this week" + the list + one-line hot take /
 "Everyone is {doing trend} this week." + the grown-up, money version}
[the original image, or a demo]
```
**Slots:** `trend`: What is the audience arguing about this week?; `take`: What's the client's one-line disagreement, or the business angle?; `proof (optional)`: What past result backs the take?
**Flexible:** quoting a ranking vs reframing a trend, with or without a demo.
**Must keep:** a live argument, and a take that picks a side.
**Dies if:** the source hasn't actually caused an argument; the trend is over.
**Needs:** whatever the trend is.
**Note:** both originals were small (2.2K and 558 views). Grok calls it low effort, low ceiling.
**Originals:** https://x.com/notomarsol/status/2103534745770672245 · https://x.com/BertrandDiouly/status/2104594390488359058

### 41. underrated_channel_case (2 examples)
**Rule:** "{Hyped channel} is overrated" from someone who won there, with a chart showing a less-hyped channel did more.
```
{hyped channel} is overrated 🤷‍♂️
last year I got {1st place / big result} there
but one good {underrated channel} post still drove more {traffic}
[traffic chart with both spikes circled and labelled]
```
**Slots:** `hyped channel`: Where has the client actually won?; `underrated channel`: What beat it, and what does the data show?
**Flexible:** chart style, with or without the win line.
**Must keep:** a real win on the hyped channel, and a real chart.
**Dies if:** the client never won the hyped channel; there's no chart.
**Needs:** one chart.
**Originals:** https://x.com/hustle_fred/status/1969357576623042754

### 42. be_person_bullets (1 example)
**Rule:** "Be {famous person}:" followed by a run of short ">" lines, each a surprising fact about their life.
**Template:** `Be {famous person}:` / `> {identity}` / `> {age, status}` / `> {wealth}` / `> {odd habit}` / `> {shocking fact}`... / `{summary line}` + quote of their own post.
**Slots:** person (famous, in the feed right now) · facts (3+ widely shared odd ones, all checkable).
**Must keep:** real, surprising facts.
**Dies if:** the person has a normal life (it turns into a LinkedIn bio); a fact is wrong.
**Originals:** https://x.com/devops_nk/status/2122193909044642265

### 43. before_after_stage (1 example)
**Rule:** "Me at {age 1}:" with a list that matches the reader's present, then "Me at {age 2}:" with big results.
**Template:** `Me at {age}:` / `- {mistake}` / `- {low-status detail}` / `- {modest income, still felt behind}` / `Me at {age}:` / `- {business result}` / `- {skill proof}` / `- Still {one unconventional constant}` + photo.
**Slots:** before (true, relatable) · after (real, checkable numbers).
**Must keep:** real "after" numbers.
**Dies if:** the numbers look unbelievable for the account size without proof (Grok: 1,149 views at 283 followers read as fake).
**Originals:** https://x.com/__jacobmercier/status/2122647699497619878

### 44. before_its_too_late_thesis (1 example)
**Rule:** "You need to {do X} in {year}. Before it's too late." A short supply-and-demand argument that inaction is already costing the reader, with a chart of the closing window.
**Template:** hook → "My thesis is simple." → {input cost collapsed} → {scarce thing hasn't grown} → {what happens next} → {the one asset left standing} → "why before it's too late" → {act now} + chart.
**Slots:** the asset · the cost that collapsed · the scarce thing · a date for the window.
**Must keep:** a dated window, and logic the audience hasn't fully accepted yet.
**Dies if:** the audience already agrees (preaching).
**Note:** the one original got 1.3K views at 28K followers, a weak result.
**Originals:** https://x.com/leonabboud/status/2102526212455149986

### 45. chart_punchline_meme (1 example)
**Rule:** Quote a common complaint, then answer with "ahem:" and a real chart whose top item explains it as a joke.
**Template:** `"{common complaint about X}??"` / `ahem:` + real chart with the top bar circled.
**Slots:** complaint (widely shared) · chart (real data whose top item is the funny answer).
**Must keep:** real data.
**Dies if:** the chart doesn't explain the complaint in one glance.
**Originals:** https://x.com/ForrestPKnight/status/1976287953711481258

### 46. crowd_tool_ask (1 example)
**Rule:** Ask the audience one specific question that a lot of people share, so the replies become a bank of answers people bookmark.
**Template:** `Is there a {tool type} I can plug {AI} into that can reliably {job}?` / `{wish 1}, {wish 2}, {wish 3}?`
**Slots:** a real, specific question the client has.
**Dies if:** the account is too small to get answers.
**Originals:** https://x.com/danielfazio/status/2096061326325842176

### 47. fomo_regret_timeline (1 example)
**Rule:** A stack of "{year} - you missed {winner}." lines, ending with an open question about what's next.
**Template:** `{year}- you missed {asset}.` ×N / `What could be the next big {opportunity} in {year}?`
**Slots:** hindsight winners the whole audience knows · the question.
**Dies if:** the winners aren't household names.
**Note:** Grok thinks the reach (7.49M views, 0.1% likes) came from tagging @grok, not from the list.
**Originals:** https://x.com/Jacq_031/status/2121790106222899582

### 48. free_audit_callout (1 example)
**Rule:** Offer free audits to a few people who drop their {asset} in the replies, with a disqualifier that makes being picked feel exclusive. The replies double as a lead list.
**Template:** `I'll be doing {audits}. Drop your {asset} below and I'll pick a few to {record}.` / `If you're a {disqualifier}, do not apply.` + an example of a past audit.
**Slots:** asset (profile, landing page, channel) · disqualifier · a past audit to show.
**Must keep:** proof that the client's judgement is worth having.
**Dies if:** there's no proof.
**Originals:** https://x.com/Vexian/status/1978870067602301294

### 49. guru_rules_update (1 example)
**Rule:** Take a famous guru's known rules on a channel, say "he hasn't done this himself in years", and update each rule with what works now.
**Template:** `How To {outcome} in {year} Using {Guru}'s {N} Rules` / `people say {channel} doesn't work... in his words: "{quote}"` / the rules / `the catch: he hasn't been in the game for years` / `rule 1: {what changed} — {what works now}`... / `PS: {CTAs}`.
**Slots:** guru (rules the audience can recite) · current results that justify each change.
**Must keep:** real quotes, and real current results.
**Dies if:** the guru's rules aren't widely known.
**Originals:** https://x.com/AaronxShepherd/status/2115794321496510614

### 50. labeled_example_remix (1 example)
**Rule:** Take one top-performing example, label what every line is doing, then refill the same structure for a different niche right in the post. You're showing the borrowing method.
**Template:** `{Platform} {element} hack: start a swipe file of top {elements}.` / `I go back to them for 3 things (NOT swiping): 1/ 2/ 3/` / `this {element} I transcribed:` "{line} [{technique}]" ×N / `used in {other niche}:` "{same skeleton refilled}" / `don't swipe word for word...` + a swipe-file screenshot.
**Slots:** example (real, transcribed) · technique labels · the remix niche.
**Must keep:** a remix that holds up line for line.
**Dies if:** the refill is sloppy.
**Originals:** https://x.com/KyleAM15/status/2120505573841973335

### 51. lead_source_reveal (1 example)
**Rule:** "I've made ${N} from {channel}. Here's where this year's leads actually came from", including one surprising path, ending on the owned asset that catches them all.
**Template:** `I've made ${N}+ from {channel} over {N} years.` / `Where this year's leads came from:` / `- {source}` ×3 (one surprising, e.g. an AI tool recommended an article) / `None close on their own... your {site} is the last stop.`
**Slots:** revenue number · real lead sources · the owned asset.
**Must keep:** a big enough number, and real attribution.
**Dies if:** the number is small.
**Originals:** https://x.com/namyakhann/status/2109343304769011864

### 52. like_threshold_pledge (1 example)
**Rule:** "{N} likes and I'll build {thing like this}, reusable and customisable. (please don't make me do it)"
**Template:** `{N} likes and I'll build something similar to this {effect}, but {better}.` / `(please don't make me do it)` + a screenshot of the reference.
**Slots:** the thing to build · threshold.
**Must keep:** actually delivering it.
**Originals:** https://x.com/davidhaz/status/1964246176456126501

### 53. mortifying_confession_story (1 example)
**Rule:** One paragraph about a specific, believable workplace mishap, one escalation, and a callback object at the end.
**Template:** `{N} years ago, I accidentally {did X} to {public place}. I thought {innocent intent}, but {small slip}. The worst part: {timing}. My {boss} thought {wrong reading}. Instead of {normal reaction}, he {escalated}... I still have {object}.`
**Slots:** a real mishap · the escalation · the callback object.
**Must keep:** a true, specific story.
**Dies if:** it's generic ("I sent the wrong email").
**Originals:** https://x.com/6ixxtar/status/2103171926898167961

### 54. public_flop_postmortem (1 example)
**Rule:** A widely seen public flop with hard numbers, then "here's how they could have made ${N} instead", positioning the client as the expert.
**Template:** `{Named people} just had the biggest {product} FLOP.` / `{reach} / {backlash} / {damage}` / `Here's how they could have made ${N}:` / results → why it failed → `1) {DON'T... Instead...}` + an image of reach vs sales.
**Slots:** flop (public, verifiable numbers) · the fix.
**Must keep:** real, verifiable numbers.
**Dies if:** the target is unknown, or the numbers are guessed.
**Originals:** https://x.com/JMatthewMcGarry/status/1960000079915348181

### 55. self_graded_proof (1 example)
**Rule:** Show a real win with a known person (the screenshot of their yes), then grade it against your own frameworks, including what it was missing.
**Template:** `Proof you can {outcome} with anyone:` / `Back in {year} I {did X} to @{known person}.` / `His response: "{yes}"` / `I graded it on the {2} frameworks I use:` / `{Framework}: 1. 2.` / `What it's missing: •` + the screenshot.
**Slots:** a win with a recognisable person · the client's real frameworks.
**Must keep:** the real screenshot and the honest "what's missing".
**Originals:** https://x.com/atishayhyperke/status/2121619215174049852

### 56. snowclone_product_screenshot (1 example)
**Rule:** "{Universally liked thing} is great but have you ever {seen the product's output}?" with one striking product screenshot.
**Template:** `{Liked thing} is great but have you ever {seen X}?` + screenshot of the product's most visual output.
**Slots:** the opener · a striking screenshot (with a name the audience wants to reach, if relevant).
**Dies if:** the screenshot is a table or settings page.
**Note:** the original's crude opener is a brand risk in B2B feeds, so a client version needs a clean "liked thing".
**Originals:** https://x.com/Clara_Gold/status/2120589346495680765

### 57. spicy_analogy_one_liner (1 example)
**Rule:** "{Group A} are like {Group B}, they only {behaviour} when {condition}."
**Dies if:** it's bland. The original works because it's a gendered jab, which is rage bait.
**Note:** Rage bait with portability 3 in Grok's library. Only use it if the client is fine with an edgy post, and never with a jab at a group of people.
**Originals:** https://x.com/n0w00j/status/1964784328698966355

### 58. sponsor_roi_receipt (1 example)
**Rule:** "I spent ${X} advertising on {@person}'s {platform}. Here are the full results", then the funnel and the ROI, tagging an owner who will likely repost it.
**Template:** `I spent ${X} advertising on @{person}'s {platform}.` / `→ visitors → trials → conversion → customers` / `${spent} spent. ${made} generated. {N}x return.` + a screenshot of the ad.
**Slots:** real spend and funnel numbers · a platform owner with a big account.
**Must keep:** real numbers.
**Dies if:** the value is inflated (assumed LTV gets challenged).
**Originals:** https://x.com/romanbuildsaas/status/2100555604574060777

### 59. terse_numbered_guide (1 example)
**Rule:** "Super short guide to {niche task}:" followed by about 10 bare steps.
**Template:** `Super short guide to {task}:` / `1 {step}` ... `10 {step}`
**Slots:** a task with a real checklist and steps people don't know.
**Dies if:** the topic is general (10 bare lines read as filler).
**Originals:** https://x.com/evgeniymikholap/status/1920776605204434988

### 60. ugly_site_money_reveal (1 example)
**Rule:** "I don't know how this UGLY {site} is making ${N} per year:" with a screenshot. Readers reply to explain or mock.
**Template:** `I don't know how this UGLY {asset} is making ${N} per year:` + screenshot.
**Slots:** a real site that looks off · a real revenue figure.
**Dies if:** the revenue isn't real or the site looks fine.
**Originals:** https://x.com/hridoyreh/status/1971102142120460758