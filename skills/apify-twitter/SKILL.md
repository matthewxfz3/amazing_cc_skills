---
name: apify-twitter
description: |
  Scrape Twitter/X tweets using the Apify apidojo/tweet-scraper actor. Use this whenever you need to collect tweets, search Twitter/X for mentions, analyze what people say about a product on Twitter, or collect social media data from X.com. Trigger on: "scrape twitter", "tweet scraper", "twitter mentions", "x.com data", "collect tweets", "search twitter". Requires $APIFY_TOKEN. Note: firecrawl cannot access twitter.com — always use this skill for Twitter data.
allowed-tools:
  - Bash(curl *)
  - Bash(jq *)
  - Bash(mkdir *)
  - Bash(cat *)
  - Bash(echo *)
---

# Apify Twitter/X Scraper

Actor: **`apidojo/tweet-scraper`** — reliable Twitter/X scraper. Searches tweets by keyword, hashtag, user, or URL. No Twitter API credentials needed. Cost: ~$0.40 per 1,000 tweets.

> **Why Apify for Twitter?** firecrawl explicitly blocks twitter.com and x.com. This is the standard replacement for any Twitter data collection.

## Prerequisites

```bash
echo $APIFY_TOKEN   # must be set
mkdir -p .apify
```

---

## Quick start

### Search by keyword
```bash
curl -s -X POST \
  "https://api.apify.com/v2/acts/apidojo~tweet-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN&format=json" \
  -H "Content-Type: application/json" \
  -d '{
    "searchTerms": ["lindy AI"],
    "maxItems": 100,
    "sort": "Latest",
    "tweetLanguage": "en"
  }' \
  -o .apify/twitter-lindy-ai.json

echo "Tweets: $(jq length .apify/twitter-lindy-ai.json)"
```

### Search multiple products in one run
```bash
curl -s -X POST \
  "https://api.apify.com/v2/acts/apidojo~tweet-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN&format=json" \
  -H "Content-Type: application/json" \
  -d '{
    "searchTerms": ["claude code", "claude coworker"],
    "maxItems": 200,
    "sort": "Latest",
    "tweetLanguage": "en"
  }' \
  -o .apify/twitter-claude-products.json
```

### Search with problem/friction signal
```bash
curl -s -X POST \
  "https://api.apify.com/v2/acts/apidojo~tweet-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN&format=json" \
  -H "Content-Type: application/json" \
  -d '{
    "searchTerms": ["WHOOP broken", "WHOOP problem", "WHOOP wish"],
    "maxItems": 100,
    "sort": "Latest",
    "tweetLanguage": "en"
  }' \
  -o .apify/twitter-whoop-friction.json
```

### Scrape a specific user's tweets
```bash
curl -s -X POST \
  "https://api.apify.com/v2/acts/apidojo~tweet-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN&format=json" \
  -H "Content-Type: application/json" \
  -d '{
    "startUrls": ["https://twitter.com/lindyai"],
    "maxItems": 50
  }' \
  -o .apify/twitter-user-lindyai.json
```

---

## Input schema

| Field | Type | Description |
|-------|------|-------------|
| `searchTerms` | array | List of search queries — each is a separate Twitter search |
| `startUrls` | array | Twitter profile URLs, tweet URLs, or hashtag URLs to scrape |
| `maxItems` | number | Max tweets to return total across all queries |
| `sort` | string | `"Latest"` (chronological) or `"Top"` (engagement-ranked) |
| `tweetLanguage` | string | Filter by language: `"en"` (English), `"es"` (Spanish), etc. |
| `onlyVerifiedUsers` | boolean | Only return tweets from verified accounts |
| `onlyImage` | boolean | Only tweets with images |
| `onlyVideo` | boolean | Only tweets with videos |

**Either `searchTerms` or `startUrls` is required.**

---

## Output format

Each item in the JSON array is one tweet:

```json
{
  "id": "1773456789012345678",
  "url": "https://twitter.com/username/status/1773456789012345678",
  "text": "Just tried lindy AI for my inbox automation...",
  "author": {
    "userName": "username",
    "name": "Display Name",
    "followers": 2847,
    "verified": false
  },
  "createdAt": "2026-03-28T14:32:11.000Z",
  "likes": 42,
  "retweets": 8,
  "replies": 15,
  "views": 1203,
  "lang": "en",
  "isRetweet": false,
  "isReply": false
}
```

---

## Large jobs (async mode)

Use async when collecting > 200 tweets or running many search terms:

```bash
# Start async run
RUN=$(curl -s -X POST \
  "https://api.apify.com/v2/acts/apidojo~tweet-scraper/runs?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "searchTerms": ["harvey AI legal", "harvey AI law", "harvey AI review"],
    "maxItems": 500,
    "sort": "Latest",
    "tweetLanguage": "en"
  }')

RUN_ID=$(echo $RUN | jq -r '.data.id')
DATASET_ID=$(echo $RUN | jq -r '.data.defaultDatasetId')
echo "Run started: $RUN_ID"

while true; do
  STATUS=$(curl -s "https://api.apify.com/v2/actor-runs/$RUN_ID?token=$APIFY_TOKEN" | jq -r '.data.status')
  echo "$(date +%H:%M:%S) — $STATUS"
  [[ "$STATUS" == "SUCCEEDED" || "$STATUS" == "FAILED" ]] && break
  sleep 15
done

curl -s "https://api.apify.com/v2/datasets/$DATASET_ID/items?format=json&token=$APIFY_TOKEN" \
  -o .apify/twitter-harvey-bulk.json

echo "Total tweets: $(jq length .apify/twitter-harvey-bulk.json)"
```

---

## Market research pattern — multi-product Twitter sweep

Run positive + negative queries per product to avoid vocal minority bias:

```bash
declare -A QUERIES
QUERIES["claude-code"]='{"searchTerms":["claude code","claude code problem","claude code broken","I love claude code"],"maxItems":150,"sort":"Latest","tweetLanguage":"en"}'
QUERIES["whoop"]='{"searchTerms":["WHOOP app","WHOOP problem","WHOOP broken","love WHOOP"],"maxItems":150,"sort":"Latest","tweetLanguage":"en"}'
QUERIES["harvey"]='{"searchTerms":["harvey AI legal","harvey AI law","harvey ai review"],"maxItems":100,"sort":"Latest","tweetLanguage":"en"}'
QUERIES["lindy"]='{"searchTerms":["lindy AI","lindy agent","lindy automation"],"maxItems":100,"sort":"Latest","tweetLanguage":"en"}'
QUERIES["tome"]='{"searchTerms":["tome.app","tome ai presentation","tome presentation tool"],"maxItems":100,"sort":"Latest","tweetLanguage":"en"}'
QUERIES["consensus"]='{"searchTerms":["consensus.app research","consensus AI paper","consensus AI science"],"maxItems":100,"sort":"Latest","tweetLanguage":"en"}'

for NAME in "${!QUERIES[@]}"; do
  echo "Running: $NAME"
  curl -s -X POST \
    "https://api.apify.com/v2/acts/apidojo~tweet-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN&format=json" \
    -H "Content-Type: application/json" \
    -d "${QUERIES[$NAME]}" \
    -o ".apify/twitter-${NAME}.json"
  echo "  → $(jq length .apify/twitter-${NAME}.json) tweets"
  sleep 3
done
```

---

## Useful jq queries

```bash
# Count tweets
jq length .apify/twitter-output.json

# Most engaged tweets (sorted by likes)
jq -r '.[] | "\(.likes)\t\(.url)\t\(.text[:100])"' .apify/twitter-output.json | sort -rn | head -20

# Filter by minimum engagement
jq '[.[] | select(.likes > 10 or .retweets > 5)]' .apify/twitter-output.json

# Get tweet text only
jq -r '.[].text' .apify/twitter-output.json | head -30

# Filter to non-retweets only
jq '[.[] | select(.isRetweet == false)]' .apify/twitter-output.json

# Tweets after a date
jq '[.[] | select(.createdAt > "2026-02-09T00:00:00.000Z")]' .apify/twitter-output.json

# Author breakdown
jq -r '.[].author.userName' .apify/twitter-output.json | sort | uniq -c | sort -rn | head -10
```

---

## Avoiding false positives for ambiguous product names

Products with common-word names (`tome`, `consensus`, `grok`, `manus`) need specific search terms to avoid noise:

```json
// BAD — will match unrelated tweets
{ "searchTerms": ["tome", "grok"] }

// GOOD — product-specific
{ "searchTerms": ["tome.app", "tome presentation AI", "tome slide deck"] }
{ "searchTerms": ["grok xAI", "grok x.ai", "grok Elon"] }
{ "searchTerms": ["consensus.app", "consensus AI research", "consensus paper search"] }
{ "searchTerms": ["manus AI agent", "manus.im", "manus autonomous"] }
```

---

## Tips

- **`sort: "Latest"`** is better for market research — gets recent feedback, not viral posts.
- **Multiple search terms in one run** run in parallel — more efficient than separate API calls.
- For **product-specific accounts**, use `startUrls` with the Twitter profile URL.
- The actor respects Twitter's rate limits internally — very large runs (500+ tweets) may take 5–15 minutes.
- **No date filter in input** — filter by `createdAt` in jq post-download.

## See also

- [apify](../apify/SKILL.md) — setup, auth, and generic actor API
- [apify-reddit](../apify-reddit/SKILL.md) — Reddit posts + comments scraping
- [firecrawl-search](../firecrawl-search/SKILL.md) — web search (for non-Twitter sources)
