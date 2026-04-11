---
name: apify-reddit
description: |
  Scrape Reddit posts and comments using the Apify trudax/reddit-scraper actor. Use this for bulk Reddit collection with date filters, comment fetching, subreddit search, and cross-Reddit keyword search. Trigger on: "scrape reddit", "reddit posts", "reddit comments", "reddit search via apify", "collect reddit data", "pull subreddit". Requires $APIFY_TOKEN.
allowed-tools:
  - Bash(curl *)
  - Bash(jq *)
  - Bash(mkdir *)
  - Bash(cat *)
  - Bash(echo *)
---

# Apify Reddit Scraper

Actor: **`trudax/reddit-scraper`** — most popular Reddit actor on Apify. Supports subreddit browsing, cross-Reddit keyword search, date filters, and comment fetching. No Reddit API credentials needed.

## Prerequisites

```bash
# APIFY_TOKEN must be set
echo $APIFY_TOKEN   # should print your token
mkdir -p .apify
```

---

## Quick start

### Search a subreddit for a keyword
```bash
curl -s -X POST \
  "https://api.apify.com/v2/acts/trudax~reddit-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN&format=json" \
  -H "Content-Type: application/json" \
  -d '{
    "searchQuery": "claude code memory",
    "withinSubreddit": "ClaudeAI",
    "sort": "relevance",
    "maxItems": 50,
    "includeComments": true,
    "maxComments": 8,
    "dateFilter": "month"
  }' \
  -o .apify/reddit-claude-code-memory.json

echo "Items: $(jq length .apify/reddit-claude-code-memory.json)"
```

### Browse a subreddit (top posts, no keyword filter)
```bash
curl -s -X POST \
  "https://api.apify.com/v2/acts/trudax~reddit-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN&format=json" \
  -H "Content-Type: application/json" \
  -d '{
    "subredditUrls": ["https://www.reddit.com/r/whoop/"],
    "sort": "top",
    "maxItems": 100,
    "includeComments": true,
    "maxComments": 8,
    "dateFilter": "month"
  }' \
  -o .apify/reddit-whoop-top.json
```

### Cross-Reddit search (all subreddits)
```bash
curl -s -X POST \
  "https://api.apify.com/v2/acts/trudax~reddit-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN&format=json" \
  -H "Content-Type: application/json" \
  -d '{
    "searchQuery": "lindy AI agent",
    "sort": "relevance",
    "maxItems": 100,
    "includeComments": true,
    "maxComments": 8,
    "dateFilter": "month"
  }' \
  -o .apify/reddit-lindy-ai-global.json
```

### Multiple subreddits in one run
```bash
curl -s -X POST \
  "https://api.apify.com/v2/acts/trudax~reddit-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN&format=json" \
  -H "Content-Type: application/json" \
  -d '{
    "subredditUrls": [
      "https://www.reddit.com/r/whoop/",
      "https://www.reddit.com/r/ouraring/",
      "https://www.reddit.com/r/QuantifiedSelf/"
    ],
    "sort": "new",
    "maxItems": 200,
    "includeComments": true,
    "maxComments": 8,
    "dateFilter": "month"
  }' \
  -o .apify/reddit-health-wearables.json
```

---

## Input schema

| Field | Type | Description |
|-------|------|-------------|
| `searchQuery` | string | Keyword(s) to search — searched across title + body |
| `withinSubreddit` | string | Restrict search to one subreddit name (e.g. `"ClaudeAI"`) |
| `subredditUrls` | array | Full subreddit URLs or shorthand like `"r/ClaudeAI"` |
| `sort` | string | `"relevance"` \| `"hot"` \| `"new"` \| `"top"` \| `"rising"` \| `"comments"` |
| `dateFilter` | string | `"hour"` \| `"day"` \| `"week"` \| `"month"` \| `"year"` \| `"all"` |
| `maxItems` | number | Max posts to return |
| `includeComments` | boolean | Fetch comments per post (default: false) |
| `maxComments` | number | Max comments per post (default: 10) |

**Either `searchQuery` or `subredditUrls` is required.** Both can be combined.

---

## Output format

Each item in the JSON array represents one post:

```json
{
  "id": "1scfbbi",
  "url": "https://www.reddit.com/r/ClaudeAI/comments/1scfbbi/...",
  "title": "Claude Code keeps losing context",
  "text": "Every time I start a new session...",
  "score": 247,
  "numComments": 43,
  "subreddit": "ClaudeAI",
  "author": "u/username",
  "createdAt": "2026-03-15T14:22:00.000Z",
  "comments": [
    {
      "id": "jxyz123",
      "text": "Same issue here, context window fills fast...",
      "score": 89,
      "author": "u/commenter"
    }
  ]
}
```

---

## Large jobs (async mode)

For > 200 items or multiple subreddits, use async to avoid timeout:

```bash
# Start async run
RUN=$(curl -s -X POST \
  "https://api.apify.com/v2/acts/trudax~reddit-scraper/runs?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "subredditUrls": ["https://www.reddit.com/r/CharacterAI/"],
    "sort": "new",
    "maxItems": 500,
    "includeComments": true,
    "maxComments": 8,
    "dateFilter": "month"
  }')

RUN_ID=$(echo $RUN | jq -r '.data.id')
DATASET_ID=$(echo $RUN | jq -r '.data.defaultDatasetId')
echo "Run started: $RUN_ID"

# Poll until done
while true; do
  STATUS=$(curl -s "https://api.apify.com/v2/actor-runs/$RUN_ID?token=$APIFY_TOKEN" | jq -r '.data.status')
  echo "$(date +%H:%M:%S) — $STATUS"
  [[ "$STATUS" == "SUCCEEDED" || "$STATUS" == "FAILED" ]] && break
  sleep 15
done

# Fetch results
curl -s "https://api.apify.com/v2/datasets/$DATASET_ID/items?format=json&token=$APIFY_TOKEN" \
  -o .apify/reddit-characterai-bulk.json

echo "Total posts: $(jq length .apify/reddit-characterai-bulk.json)"
```

---

## Market research pattern (multi-product, multi-subreddit)

Run one job per product to keep outputs clean:

```bash
PRODUCTS=(
  '{"searchQuery":"claude code","withinSubreddit":"ClaudeAI","sort":"relevance","maxItems":80,"includeComments":true,"maxComments":8,"dateFilter":"month"}'
  '{"searchQuery":"whoop","subredditUrls":["https://www.reddit.com/r/whoop/"],"sort":"top","maxItems":100,"includeComments":true,"maxComments":8,"dateFilter":"month"}'
  '{"searchQuery":"harvey AI legal","sort":"relevance","maxItems":50,"includeComments":true,"maxComments":8,"dateFilter":"month"}'
)

NAMES=("claude-code" "whoop" "harvey")

for i in "${!PRODUCTS[@]}"; do
  NAME="${NAMES[$i]}"
  echo "Running: $NAME"
  curl -s -X POST \
    "https://api.apify.com/v2/acts/trudax~reddit-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN&format=json" \
    -H "Content-Type: application/json" \
    -d "${PRODUCTS[$i]}" \
    -o ".apify/reddit-${NAME}.json"
  echo "  → $(jq length .apify/reddit-${NAME}.json) posts"
  sleep 2  # respect rate limits between jobs
done
```

---

## Useful jq queries

```bash
# Count posts
jq length .apify/reddit-output.json

# Extract titles + URLs
jq -r '.[] | "\(.score)\t\(.url)\t\(.title)"' .apify/reddit-output.json | sort -rn | head -20

# Filter by score (only posts with > 50 upvotes)
jq '[.[] | select(.score > 50)]' .apify/reddit-output.json

# Get all comment text
jq -r '.[] | .comments[]?.text' .apify/reddit-output.json | head -30

# Posts newer than a date
jq '[.[] | select(.createdAt > "2026-03-01T00:00:00.000Z")]' .apify/reddit-output.json

# Unique subreddits seen
jq -r '.[].subreddit' .apify/reddit-output.json | sort -u
```

---

## Tips

- **`run-sync-get-dataset-items`** blocks until complete and returns data directly — use for < ~100 items.
- The actor uses `~` not `/` in the API URL: `trudax~reddit-scraper` (both forms work).
- `dateFilter: "month"` = last 30 days. Combined with `createdAt` filtering in jq gives finer control.
- Comments are critical for market research — use `includeComments: true` and `maxComments: 8`.
- Cross-Reddit search (`searchQuery` without `subredditUrls`) is slower and uses more credits than subreddit-scoped search.

## See also

- [apify](../apify/SKILL.md) — setup, auth, and generic actor API
- [apify-twitter](../apify-twitter/SKILL.md) — Twitter/X scraping
