# LifestyleOS Marketplace

A Claude Code marketplace of content and lifestyle-operations plugins — tools for turning
raw material into research-validated, platform-ready output.

## Install

In Claude Code:

```
/plugin marketplace add https://github.com/Adaakal/lifestyleos-marketplace
/plugin install content-repurposer@lifestyleos-marketplace
/plugin install chef-it@lifestyleos-marketplace
```

## Plugins

### content-repurposer

Turn one recording into a stack of **research-validated, platform-ready clip packages.**
Feed it a video, transcript, or a pasted URL and it finds the standalone moments worth
posting, then hands back fully-drafted, paste-ready copy native to each platform —
TikTok, Instagram Reels, YouTube Shorts, LinkedIn, Substack, and beehiiv — with SEO/AEO/GEO
optimization and recut-safe timecodes.

- **Clip extraction** — mines a long video/transcript for each standalone insight and packages each separately.
- **Native multi-platform copy** — real, paste-ready posts per platform, not a "should I post here?" table.
- **SEO / AEO / GEO** — every field is engineered to be found by search bars, answer engines, and generative engines.
- **Deep research validation** — fact-checks stats, studies, and product/tech claims before writing copy.
- **Recut-safe timecodes** — every timed clip ships an edit decision list (EDL) that separates *source* time from *output* time, so edit notes survive recuts. Includes an offline **Clip Re-Timer** calculator (`content-repurposer/skills/content-reverse-engineer/assets/clip-retimer.html`).

- **Clip Cutter** — renders the package's EDL into a finished MP4. Stitches a recording uploaded in parts, snaps cut points to silence edges, recomputes the overlay map from the real cut, and can burn overlays in for LinkedIn and Substack. Ships `clipcut.py` (needs ffmpeg).
- **Carousel Builder** — builds a 6-slide-max carousel in your Canva template where every slide stands alone, with the hook slide always built answer-first. Needs the Canva connector.

Invoke it directly:

```
/content-repurposer:content-reverse-engineer
/content-repurposer:clip-cutter
/content-repurposer:carousel-builder
```

Or just describe a piece of content ("reverse engineer this video into posts: <url>") and it triggers on its own.

**This plugin is a generic, customizable template.** It ships with placeholder content
pillars and a default voice; you plug in your own. Open
`content-repurposer/skills/content-reverse-engineer/SKILL.md` and edit the three clearly
marked spots:

1. **Your Content Pillars** — the themes you post about, used to decide which clips are worth cutting and how to tag them.
2. **Your Voice** — how your copy should sound, so drafts come out in your voice.
3. **Content-database fields** (optional) — match the sync block to your own Notion/Airtable/sheet if you run a content pipeline.

Clip Cutter has one spot (your burn-in box color and font) and Carousel Builder has two (your Canva template ID and your byline), each marked `CUSTOMIZE THIS`.

### chef-it

Chef It is a kitchen creative. You tell it what is in your kitchen, by typing a list or
sending photos or a short video of the fridge, pantry or counter. You tell it how you want to cook: air
fryer, one pan, grill, slow cooker, oven, no-cook, anything. It invents one meal you can
make right now, with amounts, times and a doneness cue for every step.

The first time you use it, it asks seven quick questions: how spicy you like it, how
adventurous you are, allergies, how you eat, foods you won't touch, flavors you love, and
your kitchen reality (how confident you are, how much work you want a meal to be, and who you usually feed). It turns your answers into a short
taste card and cooks from that card from then on. Nothing needs editing before you use it.
The intake is the setup.

**Use it in the Claude app (claude.ai, desktop or mobile).** Download the
Chef It Starter Pack from this repo's Releases page and follow `Start-Here.pdf`. In short:
turn on code execution and file creation under Settings > Capabilities, go to Customize >
Skills, tap +, then Create skill, then Upload a skill, and choose `chef-it-skill.zip`.
Then say "chef it" and send your ingredients. Skills work on Claude's free plan.

**Use it in Claude Code.**

```
/plugin marketplace add https://github.com/Adaakal/lifestyleos-marketplace
/plugin install chef-it@lifestyleos-marketplace
```

Then `/chef-it:chef-it`, or just send ingredients and a cooking method.

**Use it with any other AI tool.** Paste everything below the top block of `SKILL.md`
into a system prompt or a project. It is plain English.

What it does every time:

- **Asks for your time on each run**, because a slow cooker day and an air fryer night are different.
- **Writes steps for your actual appliance.** If your "crock pot" is an Instant Pot, you get Instant Pot buttons.
- **Keeps "easy" easy.** If you said as easy as possible, nothing gets trimmed, cubed or grated unless the dish needs it.
- **Sizes the meal to the ingredients** and tells you how many servings it makes.
- **Reissues the full recipe when anything changes**, so there is only one version to cook from.
- **Reads photos and video carefully.** It names what it can see, says what it is unsure of, and never invents an ingredient.
- **Checks your allergies first**, including where allergens hide (wheat in soy sauce, fish in Worcestershire, nuts in pesto). If something in your kitchen conflicts with your card, it leaves it out and tells you.
- **Gives one meal**, never a menu to choose from.
- **Does not send you shopping.** It assumes only salt, pepper, cooking oil and water.
- **Gives safe cooking temperatures** when the meal has meat, poultry, fish or eggs.

A sample run (an illustration of the output, with a made-up taste card):

> Taste card: spicy, surprise me, never shellfish, no pork, no mushrooms, loves smoky and citrus, comfortable cook, 30 minutes, feeds 2.
> Kitchen: chicken thighs, a sweet potato, half a red onion, a lime, plain yogurt, honey, smoked paprika, cayenne, a bag of spinach. Method: air fryer.
>
> **Smoky hot-honey chicken with crisp sweet potato and lime yogurt.** Sticky, spicy chicken against a cold, sharp yogurt, with sweet potato that goes crisp at the edges. Paprika and cayenne go on the chicken before it cooks, honey goes on in the last 3 minutes so it glazes without burning, lime zest and juice go into the yogurt, and the spinach wilts in the hot basket for 1 minute at the end. Chicken is done at 165°F / 74°C.

Chef It is for making dinner. It follows what you tell it to avoid, and it is not medical
or nutrition advice.

## Using content-repurposer outside Claude Code

The packaging here is Claude Code's — `.claude-plugin/`, `marketplace.json`, and
`/plugin marketplace add` are its format, and no other tool reads them. The *payload* is
not: `SKILL.md` is ~5,200 words of plain-English instructions with no Claude-specific
syntax in the body, and the Clip Re-Timer is a standalone HTML file that needs no AI tool
at all.

Three ways to use it without installing the plugin:

**1. claude.ai or the Claude desktop app.** Upload `content-repurposer/skills/content-reverse-engineer/`
(SKILL.md plus its `assets/` folder) as a skill under Settings → Capabilities → Skills. It
loads on demand there the same way it does in Claude Code.

**2. Any other LLM.** Paste the body of `SKILL.md` — everything below the YAML
frontmatter — into a system prompt, a project's custom knowledge, or an uploaded file. The
frontmatter is a Claude-specific trigger mechanism and can be dropped. The
`## Universal Access Contexts` section is also Claude-specific and safe to delete.

**3. The Clip Re-Timer alone.** Open
`content-repurposer/skills/content-reverse-engineer/assets/clip-retimer.html` in any
browser. It is fully offline and makes no network requests. If all you want is edit notes
that survive a recut, you never have to touch an AI tool.

### Two honest caveats

**Research validation needs web search.** Fact-checking claims before writing copy is one
of the seven core capabilities, and it's the one separating this from a caption generator.
On a model without search, that step can't run — the skill is written to say so and
proceed with a caveat rather than fake it, but you lose the validation.

**It's a large prompt: ~12k tokens when it fires.** In Claude Code and on claude.ai only
the ~370-token description sits in context; the full instructions load only when the skill
actually triggers. Pasted into a system prompt elsewhere, there's no such gating — you pay
the full ~12k on every single turn, whether or not you're repurposing anything. Load it
into a dedicated project or conversation rather than your global instructions.

## Repo layout

```
lifestyleos-marketplace/
├── .claude-plugin/marketplace.json   ← the marketplace manifest
├── content-repurposer/               ← a plugin
│   ├── .claude-plugin/plugin.json
│   └── skills/
│       ├── content-reverse-engineer/
│       ├── clip-cutter/              ← SKILL.md + scripts/clipcut.py
│       └── carousel-builder/
├── chef-it/                        ← a plugin
│   ├── .claude-plugin/plugin.json
│   └── skills/chef-it/SKILL.md
├── artifacts/                        ← shared non-plugin assets
├── NAMING.md                         ← naming conventions
└── LICENSE
```

Adding another plugin means dropping a folder alongside `content-repurposer/` and adding
one entry to `.claude-plugin/marketplace.json`. Everything ships from this one repo, so
there is still only one URL to hand out.

## License

MIT — see `LICENSE`. Free to use, fork, and adapt.
