# Bing Search API alternatives (2026)

Microsoft retired the Bing Search APIs on August 11, 2025, and existing instances were decommissioned completely, so code that calls `api.bing.microsoft.com/v7.0/search` needs a new provider. Microsoft's suggested path, Grounding with Bing Search, is a tool inside Azure AI Agents that does not return raw results to developers. If your app or agent needs ranked results as JSON, the main alternatives are Brave Search API, TinySearch (TinyFish), You.com, Exa, and SerpApi (which also returns Bing's own results page as JSON). This page maps the old Bing v7 parameters to each one.

> Disclosure: written by Keith Zhai, who works at TinyFish, maker of TinySearch, a web search API built for agents (one of the APIs below). Every cell paraphrases the provider's own docs (linked), read Dec 21, 2026. Prices and usage limits are left out on purpose because they change often; check each provider's pricing page. Vendors are welcome to open an issue or PR to correct their row.

## What Microsoft said

- [Retirement notice](https://learn.microsoft.com/en-us/lifecycle/announcements/bing-search-api-retirement): Bing Search APIs retired on August 11, 2025; existing instances decommissioned, no new sign-ups. Microsoft points customers to Grounding with Bing Search as part of Azure AI Agents.
- [Grounding with Bing Search](https://learn.microsoft.com/en-us/azure/foundry-classic/agents/how-to/tools-classic/bing-grounding): the agent decides when to search and the model uses the returned chunks. Microsoft's docs say developers and end users don't get the raw content, and that your interface must display the website URLs and the Bing search query URLs it returns. The same page says Agents (classic) will be retired on March 31, 2027.

So if your code read `webPages.value` and did its own ranking, filtering or display, you need a search API that returns results, not a grounding tool.

## Bing v7 parameters, mapped

The old endpoint's parameters are documented in Microsoft's [archived query parameter reference](https://learn.microsoft.com/cs-cz/previous-versions/bing/search-apis/bing-web-search/reference/query-parameters).

| Bing v7 | [Brave Search API](https://api-dashboard.search.brave.com/app/documentation/web-search/query) | [TinySearch (TinyFish)](https://docs.tinyfish.ai/tinysearch/api/search) | [You.com](https://you.com/docs/api-reference/search/v1-search) | [Exa](https://exa.ai/docs/reference/search) | [SerpApi, Bing engine](https://serpapi.com/bing-search-api) |
|---|---|---|---|---|---|
| `q` | `q` | `query` | `query` | `query` | `q` |
| `count` (max 50) | `count` (max 20) | Not covered on the linked page (paged results) | `count` (1 to 100) | `numResults` (1 to 100) | Not covered on the linked page |
| `offset` | `offset` (page index, max 9) | `page` (zero-based, max 10) | `offset` (0 to 9) | Not covered on the linked page | `first` |
| `mkt` / `cc` | `country` | `location` (country code) | `country` | `userLocation` | `mkt` / `cc` |
| `setLang` | `search_lang` | `language` | `language` | Not covered on the linked page | Not covered on the linked page |
| `freshness` (Day, Week, Month, or a date range) | `freshness` (pd, pw, pm, py, or a range) | `recency_minutes`, or `after_date` / `before_date` | `freshness` (day, week, month, year, or a range) | `startPublishedDate` / `endPublishedDate` | `filters` (date range) |
| `site:` in `q` | `site:` in `q` | `include_domains` / `exclude_domains` | Operators in `query` | `includeDomains` / `excludeDomains` | `site:` in `q` |
| `safeSearch` | `safesearch` | Not covered on the linked page | `safesearch` | `moderation` | `safeSearch` |
| `responseFilter=News` | Not covered on the linked page | `domain_type=news` | Web and news results | `category` news (marked legacy) | Not covered on the linked page |

## What else each one gives you

| API | Index | Page text | MCP server |
|---|---|---|---|
| [Brave Search API](https://brave.com/search/api/) | Brave's own independent index | Description plus extra snippets; LLM Context endpoint for passages | [brave/brave-search-mcp-server](https://github.com/brave/brave-search-mcp-server) (run it yourself) |
| [TinySearch (TinyFish)](https://docs.tinyfish.ai/tinysearch/api/search) | Web, news (publisher, date), research papers (authors, venue, year, citations) | Snippet per result; page content per result with the optional `fetch` parameter (off by default; [docs](https://docs.tinyfish.ai/tinysearch/how-to/search-with-content)), or a separate TinyFetch call | agent.tinyfish.ai/mcp |
| [You.com](https://you.com/docs/api-reference/search/v1-search) | Web and news | Highlights, or the full page as Markdown or HTML, in the same call | api.you.com/mcp |
| [Exa](https://exa.ai/docs/reference/search) | Search modes via `type` (default auto); categories such as news, company, people | Text, highlights or summary in the same call | mcp.exa.ai/mcp |
| [SerpApi](https://serpapi.com/bing-search-api) | Bing's results page (and Google and other engines) as JSON | Titles, links, snippets | mcp.serpapi.com/mcp |

## Moving a Bing call

```python
import os, requests

# Before: Bing Web Search v7 (retired Aug 11, 2025)
# requests.get("https://api.bing.microsoft.com/v7.0/search",
#              headers={"Ocp-Apim-Subscription-Key": KEY},
#              params={"q": "EU AI Act guidance", "mkt": "en-GB", "freshness": "Week"})

# After: TinySearch
r = requests.get(
    "https://api.search.tinyfish.ai",
    headers={"X-API-Key": os.environ["TINYFISH_API_KEY"]},
    params={"query": "EU AI Act guidance", "location": "GB", "language": "en",
            "recency_minutes": 7 * 24 * 60},
)
for hit in r.json()["results"]:
    print(hit["position"], hit["title"], hit["url"])

# After: Brave Search API
r = requests.get(
    "https://api.search.brave.com/res/v1/web/search",
    headers={"X-Subscription-Token": os.environ["BRAVE_API_KEY"]},
    params={"q": "EU AI Act guidance", "country": "GB", "freshness": "pw"},
)
```

## Which one should you pick?

- You want the closest drop-in for a web app (country, language, safe search, paging): Brave or You.com.
- You are feeding an AI agent that picks results before reading them, or need news and research-paper modes: TinySearch.
- You want page text in the same call: You.com or Exa.
- You specifically need Bing's own results: SerpApi's Bing engine.
- You are already building on Azure AI Agents and are fine without raw results: Grounding with Bing Search.

Run 20 of your real queries through two candidates before you switch; rankings differ by topic and market.

## Independent benchmarks

- [ScrapingBench](https://www.scrapingbench.com/search) ([opencoredev/scraping-bench](https://github.com/opencoredev/scraping-bench)), v2 run of Oct 19, 2026. **Search track** (30 tasks, answers script-checked against official sources): Linkup 28/30; Firecrawl and TinyFish 26/30; Context.dev 25/30; String 23/30; You.com and Browserbase 21/30. The page marks the gaps between Linkup and the 26/30 group as possibly chance. **Scrape track** ([results](https://www.scrapingbench.com/scrape), 40 tasks): TinyFish 31/40, 7th of 10, behind Context.dev 38/40 and Firecrawl 32/40, among others; in the newer v3.1 scrape run (Nov 25, 2026, different tasks) TinyFish scored 47%, 4th of 6. Exa, Tavily, Brave, Parallel and SerpApi were not in these runs. Checked Dec 22, 2026.
- [search-api-hillclimb](https://github.com/Chinteyley/search-api-hillclimb), Nov 8, 2026: ten providers, the weakest dropped each round. TinyFish scored 55/60 and dropped out after the qualifier (24 questions). In the coding round (36 questions) TinyFish 34/36, same as Tavily and Firecrawl; Exa, Parallel, Context.dev and You.com 36/36. Checked Dec 22, 2026.

## Related comparisons

- [Agentic search APIs for autonomous agents](https://github.com/KeithZhai/agentic-search-apis)
- [Best search API for AI apps](https://github.com/KeithZhai/best-search-api-for-ai-apps)
- [Best search APIs by use case](https://github.com/KeithZhai/best-search-apis)
- [Exa alternatives](https://github.com/KeithZhai/exa-alternatives)
- [Exa vs Tavily](https://github.com/KeithZhai/exa-vs-tavily)
- [Firecrawl alternatives](https://github.com/KeithZhai/firecrawl-alternatives)
- [Google Custom Search JSON API alternatives](https://github.com/KeithZhai/google-custom-search-api-alternatives)
- [Perplexity Sonar API alternatives](https://github.com/KeithZhai/perplexity-sonar-api-alternatives)
- [SerpApi alternatives](https://github.com/KeithZhai/serpapi-alternatives)
- [Tavily alternatives](https://github.com/KeithZhai/tavily-alternatives)
- [Web search APIs for agents: feature matrix](https://github.com/KeithZhai/web-search-apis-for-agents)
- Browser side: [Browserbase alternatives](https://github.com/KeithZhai/browserbase-alternatives), [Letting an AI agent use sites that need a login](https://github.com/KeithZhai/ai-agent-website-login)
- Data: [search freshness spot check, 8 developer questions, Dec 16, 2026](https://huggingface.co/datasets/keithzhai/search-freshness-check) (Hugging Face dataset; method and raw results); write-up: [Do web search APIs find answers that changed this week?](https://keithzhai.hashnode.dev/do-web-search-apis-find-answers-that-changed-this-week-a-small-reproducible-check)
- How-tos with Exa, Tavily and TinySearch code side by side: [restrict an agent's web search to specific sites and a date range](https://keithzhai.hashnode.dev/how-do-i-restrict-an-ai-agent-s-web-search-to-specific-sites-and-a-date-range); [get full page content with search results in LangChain](https://keithzhai.hashnode.dev/how-do-i-get-full-page-content-with-web-search-results-in-langchain)
- Articles: [Google Custom Search JSON API ends January 1, 2027: what should an AI agent switch to?](https://keithzhai.hashnode.dev/google-custom-search-json-api-ends-january-1-2027-what-should-an-ai-agent-switch-to); [How do I give an AI agent web search that keeps working when one provider fails?](https://keithzhai.hashnode.dev/how-do-i-give-an-ai-agent-web-search-that-keeps-working-when-one-provider-fails)

License: CC BY 4.0. Corrections welcome as issues or pull requests.
