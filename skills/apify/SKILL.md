---
name: apify
description: |
  Web scraping and automation via the Apify actor platform. Use this skill for setup, auth, and running arbitrary Apify actors via the API. Use apify-reddit for Reddit scraping and apify-twitter for Twitter/X scraping. Trigger on: "apify", "use apify", "run actor", "apify token", "set up apify", "apify API".
allowed-tools:
  - Bash(curl *)
  - Bash(mkdir *)
  - Bash(jq *)
  - Bash(cat *)
---

# Apify

Cloud scraping platform with 3,000+ pre-built actors. Key advantage over firecrawl: **scrapes Twitter/X and Reddit with comments**, handles JS-heavy sites, supports bulk/parallel runs.

## When to use instead of firecrawl

| Task | Use |
|------|-----|
| Twitter/X scraping | **Apify** (firecrawl blocks twitter.com) |
| Reddit with comments | **Apify** (better than curl JSON API — handles pagination, date filters, nested comments) |
| JS-rendered pages (login walls, SPAs) | firecrawl interact or Apify |
| Simple URL scraping | firecrawl scrape (cheaper) |
| Google Search results | Apify `apify/google-search-scraper` |

## Setup (one-time)

**1. Get your API token:**
- Go to https://console.apify.com/account/integrations
- Copy your Personal API Token

**2. Add to your shell profile:**
```bash
echo 'export APIFY_TOKEN="apify_api_xxxxxxxxxxxx"' >> ~/.zshrc
source ~/.zshrc
```

**3. Verify:**
```bash
curl -s "https://api.apify.com/v2/users/me?token=$APIFY_TOKEN" | jq '.data.username'
```

**4. Create output directory (once per project):**
```bash
mkdir -p .apify
```

---

## Run modes

### Sync run — small jobs (< ~100 items, < 30s)
Returns results directly. Simplest pattern.

```bash
curl -s -X POST \
  "https://api.apify.com/v2/acts/{ACTOR_ID}/run-sync-get-dataset-items?token=$APIFY_TOKEN&format=json" \
  -H "Content-Type: application/json" \
  -d '{...input JSON...}' \
  -o .apify/output.json
```

### Async run — large jobs (many items, long runtime)
Returns run metadata immediately; poll for completion.

```bash
# Start the run
RUN=$(curl -s -X POST \
  "https://api.apify.com/v2/acts/{ACTOR_ID}/runs?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{...input JSON...}')

RUN_ID=$(echo $RUN | jq -r '.data.id')
DATASET_ID=$(echo $RUN | jq -r '.data.defaultDatasetId')

echo "Run ID: $RUN_ID — polling for completion..."

# Poll status (runs take 30s–10min depending on size)
while true; do
  STATUS=$(curl -s "https://api.apify.com/v2/actor-runs/$RUN_ID?token=$APIFY_TOKEN" | jq -r '.data.status')
  echo "Status: $STATUS"
  [[ "$STATUS" == "SUCCEEDED" || "$STATUS" == "FAILED" || "$STATUS" == "ABORTED" ]] && break
  sleep 10
done

# Fetch results
curl -s "https://api.apify.com/v2/datasets/$DATASET_ID/items?format=json&token=$APIFY_TOKEN" \
  -o .apify/output.json

echo "Items: $(jq length .apify/output.json)"
```

---

## Optional: Apify CLI (for building/running custom actors locally)

```bash
# Install
npm install -g apify-cli   # requires Node.js 22+
# or
brew install apify-cli

# Authenticate
apify login -t $APIFY_TOKEN

# Run an actor remotely via CLI (equivalent to curl API)
apify actors call trudax/reddit-scraper \
  -i '{"searchQuery":"lindy AI","maxItems":50}' \
  --output-dataset .apify/results.json

# Check run status
apify actors runs ls
```

---

## Actor naming

Actors are referenced as `username/actor-name`:
- `trudax/reddit-scraper` — Reddit posts + comments
- `apidojo/tweet-scraper` — Twitter/X tweets
- `apify/google-search-scraper` — Google SERP results
- `apify/web-scraper` — Generic JS-rendered pages

Find more at https://apify.com/store

---

## Retrieve results from a past run

```bash
# List recent runs
curl -s "https://api.apify.com/v2/acts/{ACTOR_ID}/runs?token=$APIFY_TOKEN&limit=5" | jq '.data.items[] | {id, status, startedAt}'

# Get dataset from a specific run
curl -s "https://api.apify.com/v2/datasets/{DATASET_ID}/items?format=json&token=$APIFY_TOKEN" \
  -o .apify/output.json
```

---

## Rate limits & credits

- API: 250,000 requests/minute global; 60 req/sec per endpoint
- Retry on HTTP 429 with exponential backoff (start 500ms, double each retry)
- Credits consumed per actor run — check at https://console.apify.com/billing

---

## Output convention

Always write to `.apify/` to keep outputs out of context window:

```
.apify/
  reddit-{query}.json
  twitter-{query}.json
  search-{query}.json
```

Use `jq length .apify/file.json` to check item count before reading.

---

## See also

- [apify-reddit](../apify-reddit/SKILL.md) — Reddit posts + comments scraping
- [apify-twitter](../apify-twitter/SKILL.md) — Twitter/X tweet scraping
- [firecrawl-search](../firecrawl-search/SKILL.md) — web search (non-Twitter/Reddit)
- [firecrawl-scrape](../firecrawl-scrape/SKILL.md) — single URL content extraction
