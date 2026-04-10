# SEO Keyword Research with Claude Code

Find 50+ buying-intent keywords, score them, cluster them into content themes, and get a 30-day content calendar — all from one prompt.

Works with **Claude Code** (terminal), **claude.ai** (web), or any LLM that can run code or search the web.

**Full video walkthrough:** [Watch on YouTube](https://youtube.com/@distribbapp)

---

## Quick Start

### Option 1: Claude Code (recommended)

```bash
git clone https://github.com/distribb/seo-keyword-research.git
cd seo-keyword-research

# Pick ONE data source (or skip for free Google data):
export DISTRIBB_API_KEY=your_key    # Real volume + difficulty ($49/mo, 3-day free trial)
# OR
export AHREFS_API_KEY=your_key      # Real volume + difficulty (requires Ahrefs subscription)

# Run it
claude
```

Then tell Claude: "Read PROMPT.md and run the keyword research for my business."

### Option 2: claude.ai (web chat)

1. Open [claude.ai](https://claude.ai)
2. Copy the contents of `PROMPT.md`
3. Paste it into the chat
4. Fill in your business info and send

Claude will use its built-in web search to find keywords. You won't get exact volume numbers, but you'll get keyword discovery, intent classification, and the full content calendar.

### Option 3: Any other LLM

The prompt in `PROMPT.md` is model-agnostic. Paste it into ChatGPT, Gemini, or any LLM that can search the web. The code-execution parts (pytrends, API calls) require Claude Code or a similar code-running environment.

---

## Three Data Tiers

| Tier | Data Source | What You Get | Cost |
|------|-----------|--------------|------|
| Free | Google Autocomplete + pytrends + web search | Keyword discovery, relative trends, intent classification | $0 |
| Distribb API | DataForSEO via Distribb | Real search volume, keyword difficulty, 50+ keyword ideas per seed | $49/mo (3-day free trial) |
| Ahrefs API | Ahrefs Keywords Explorer | Real search volume, keyword difficulty, CPC, global volume | $29-449/mo (Ahrefs subscription) |

The prompt automatically detects which API key you have set and picks the best data source. If no key is set, it falls back to free methods.

---

## What You Get

The prompt outputs a single HTML dashboard file with:

- **Keyword table** with intent tags, scores, volume, and difficulty (sortable + filterable)
- **Content clusters** grouping related keywords into article topics
- **30-day content calendar** prioritized by buying intent
- **Quick wins** highlighting the 5 best low-competition, high-intent keywords
- **CSV export** button to download the data

---

## Repo Structure

```
seo-keyword-research/
  PROMPT.md                          # The full prompt (copy-paste ready)
  README.md                          # This file
  .claude/agents/keyword-researcher.md  # Claude Code agent config
  distribb-cli/SKILL.md              # Distribb API documentation
  ahrefs/SETUP.md                    # Ahrefs API setup guide
  examples/                          # Sample output
```

---

## Get a Distribb API Key

1. Sign up at [distribb.io/agentic](https://distribb.io/agentic)
2. Start your 3-day free trial ($49/mo after)
3. Go to Settings and copy your API key
4. `export DISTRIBB_API_KEY=your_key`

Distribb gives you keyword data plus a full SEO platform: automated article writing, backlink exchange with real businesses, CMS publishing, and social media repurposing.

## Get an Ahrefs API Key

See `ahrefs/SETUP.md` for detailed setup instructions.

---

## License

MIT License. Use it however you want.

---

Built by [Distribb](https://distribb.io) -- AI-powered SEO on autopilot.
