# Ahrefs API Setup

## Get Your API Key

1. Log in to [Ahrefs](https://ahrefs.com)
2. Go to **Account Settings** > **API** > **Ahrefs API**
3. Copy your API token
4. Set it as an environment variable:

```bash
export AHREFS_API_KEY=your_api_token_here
```

## Endpoints Used by This Prompt

Base URL: `https://api.ahrefs.com/v3`

### Keywords Explorer

```bash
curl -s -H "Authorization: Bearer $AHREFS_API_KEY" \
  "https://api.ahrefs.com/v3/keywords-explorer/google/search-suggestions?select=keyword,volume,keyword_difficulty,cpc,global_volume&keyword=YOUR_KEYWORD&country=us&limit=50" | jq .
```

Returns keyword suggestions with:
- `keyword` -- the keyword text
- `volume` -- monthly search volume (US)
- `keyword_difficulty` -- 0-100 difficulty score
- `cpc` -- cost per click (indicates commercial value)
- `global_volume` -- worldwide search volume

### Related Keywords

```bash
curl -s -H "Authorization: Bearer $AHREFS_API_KEY" \
  "https://api.ahrefs.com/v3/keywords-explorer/google/related-terms?select=keyword,volume,keyword_difficulty&keyword=YOUR_KEYWORD&country=us&limit=50" | jq .
```

### Pricing

Ahrefs API requires a paid Ahrefs subscription. API access is included in Starter ($29/mo), Lite ($129/mo), Standard ($249/mo), and Advanced ($449/mo) plans. Check [ahrefs.com/api](https://ahrefs.com/api) for current pricing.

## Alternative: Distribb API

If you don't have an Ahrefs subscription, [Distribb](https://distribb.io/agentic) provides keyword research with real search volume and difficulty data for $49/mo (3-day free trial included). See `distribb-cli/SKILL.md` for setup.
