# AI agents & crawlers, and common claims

## AI agents & crawlers (checked 8 December 2026; not exhaustive)

User agents can be spoofed: verify by published IPs or signatures.

| Provider | Agent / token | Type | What it does | Follows robots.txt? | How to verify | Control | Sources |
|---|---|---|---|---|---|---|---|
| Google | Googlebot | Search index | Crawls and indexes for Google Search, including AI Overviews and AI Mode eligibility. | Yes | Reverse DNS or Google's published IP ranges | Allow for Search; AI answer inclusion via Search Console setting and snippet controls (A02) | GCRAWL, GAIF |
| Google | Google-Extended (robots token) | Training / grounding control | Restricts use of crawled content for Gemini model training and non-Search grounding (e.g. Gemini Apps, Vertex AI). Not a separate HTTP user agent. | Yes (it is a robots token) | n/a: crawling is done by Google's regular crawlers | Disallow Google-Extended to opt out; doesn't affect Search inclusion or ranking | GEXT, GCRAWL |
| Google | Google-Agent | Browser agent (user-triggered) | Agents on Google infrastructure that browse and take actions when a user asks. | Generally no (user-triggered) | user-triggered-agents.json; Web Bot Auth experiment (agent.bot.goog) | CDN / WAF rules; can't rely on robots.txt | GAGENT |
| OpenAI | OAI-SearchBot | Search index | Surfaces sites in ChatGPT search results. | Yes (changes take ~24h) | openai.com/searchbot.json | Allow to appear in ChatGPT search | OABOTS |
| OpenAI | GPTBot | Training | Crawls content that may be used to train OpenAI foundation models. | Yes | openai.com/gptbot.json | Disallow to opt out of training; doesn't affect ChatGPT search | OABOTS |
| OpenAI | ChatGPT-User | User-triggered fetch | Visits pages when a user asks ChatGPT or a Custom GPT; handles GPT Actions. | May not apply | openai.com/chatgpt-user.json | CDN / WAF rules | OABOTS |
| OpenAI | OAI-AdsBot | Ads landing-page check | Checks landing pages submitted as ChatGPT ads. | Not stated | openai.com/adsbot.json | Only relevant if you advertise in ChatGPT | OABOTS |
| Anthropic | ClaudeBot | Training | Collects content that could contribute to model training. | Yes (incl. Crawl-delay) | claude.com/crawling/bots.json | Disallow to opt out of training; Anthropic also recognises a no-AI-training signal (from 30 Oct 2026) | ANTH |
| Anthropic | Claude-SearchBot | Search index | Indexes content to improve search results in Claude. | Yes | claude.com/crawling/bots.json | Allow to appear in Claude search | ANTH |
| Anthropic | Claude-User | User-triggered fetch | Fetches pages when a Claude user asks a question that needs them. | Yes | claude.com/crawling/bots.json | robots.txt or CDN rules | ANTH |
| Anthropic | Claude-Agent | Browser agent (hosted) | Anthropic-hosted browsers completing tasks for users; token added to a normal browser UA. | Not stated | claude.com/.well-known/sail | CDN / WAF rules | ANTHB |
| Perplexity | PerplexityBot | Search index | Surfaces and links sites in Perplexity results; not used for foundation-model training. | Yes (changes up to 24h) | perplexity.ai/perplexitybot.json | Allow to appear in Perplexity | PERP |
| Perplexity | Perplexity-User | User-triggered fetch | Fetches pages when a user asks Perplexity a question. | Generally no | perplexity.ai/perplexity-user.json | CDN / WAF rules | PERP |
| Microsoft | Bingbot | Search index + AI grounding | Crawls for Bing search and grounding of Copilot and other AI answers. | Yes | Bing Webmaster Tools "Verify Bingbot" | From 1 Feb 2027: ai-training and ai-grounding page preferences (A02, A03) | BING, BING_PREF |
| Shared | __usage_ai-training (robots token) | Training preference | Shared robots.txt token stating a training preference for participating providers. Not a crawler. | n/a | n/a | Honoured by Bing from 1 Feb 2027; Anthropic recognises a no-training signal; Google intends to support it in early 2027 | BING_PREF, ANTH, GCRAWL, AIPREF |

## Common claims vs. what the sources say

| Claim | What the sources say | Sources |
|---|---|---|
| "You need llms.txt to appear in AI search." | Google Search doesn't use llms.txt or similar files; creating them for other services won't help or hurt Search. Chrome's experimental Lighthouse Agentic Browsing category audits it, but an audit isn't an inclusion requirement. Treat it as an experiment (G01). | GOOG, CHROME_SCORE |
| "Google AI features have special technical requirements." | No additional requirements: indexed, snippet-eligible, meets Search technical requirements, and the site is included through the Search Console generative AI setting (default Include). | GAIF, GOOG, GCTRL |
| "You need special AI schema markup." | No special schema.org markup is required for Google's generative AI features. Structured data still helps rich results and interpretation (C05). | GOOG |
| "Content must be chunked into short passages for AI." | Google says chunking isn't required and there's no ideal page length. Self-contained passages with clear headings still help extraction (C03). | GOOG, MSCONTENT |
| "Blocking GPTBot removes you from ChatGPT search." | No. OAI-SearchBot controls ChatGPT search inclusion; GPTBot is for training. The same split exists at Anthropic (Claude-SearchBot vs ClaudeBot). | OABOTS, ANTH |
| "robots.txt controls all AI access." | User-triggered fetchers such as ChatGPT-User, Perplexity-User and Google-Agent generally don't follow robots.txt. robots.txt is a preference, not access control (A03, A04). | OABOTS, PERP, GAGENT |
| "Search Console can't show AI clicks." | Outdated. Since 1 Dec 2026, the Generative AI performance report shows clicks and average CTR, alongside impressions, for AI Overviews and AI Mode, with data back to 18 May 2026. | GREPORT, GSC_DEC |
| "NoArchive / NoCache control Bing's AI use." | Being replaced. Bing honours new ai-training and ai-grounding preferences from 1 Feb 2027, and stops reading NoArchive/NoCache as AI preferences after 1 Mar 2027. | BING_PREF |
| "A Lighthouse Agentic Browsing score shows agent readiness." | It's an experimental pass ratio of deterministic audits, not a weighted 0-100 score, and doesn't observe task success (M05). | CHROME_SCORE |
| "You need an MCP server or WebMCP to be visible in AI." | No platform requires them for AI search visibility. They are conditional integrations; WebMCP is a Community Group draft with limited client support (I01, I05). | GOOG, WEBMCP, MCP |
| "Every AI referral is tagged with a UTM." | Don't assume it. Not every AI visit has an identifiable referrer, campaign tag or user agent; keep observed, verified and suspected traffic separate (M02). | OABOTS, PERP |
| "Valid structured data guarantees inclusion." | No. Valid markup can still go undisplayed and unselected; inclusion in AI features is never guaranteed. | GOOG, GAIF |
