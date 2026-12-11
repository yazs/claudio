# Checklist: 58 checks

From the Agentic Findability & Experience Checklist v6.2 (10 December 2026) by Aleyda Solis · Orainti & SEOFOMO. Source IDs refer to `sources.md`.

## Layer 1. Access & eligibility

### A01 · Verify discovery and supporting-link eligibility

- **Priority:** P0 · **Requirement basis:** Platform requirement · **Typical owner:** SEO
- **Applies when:** Public pages intended for target search engines

**Why it matters:** AI answers can only cite pages each platform is able to reach and is allowed to use, and every platform sets its own rules. Google, for example, only shows indexed, snippet-eligible pages as supporting links in AI Overviews and AI Mode.

**What to assess:** For each target platform, review the access and eligibility rules that platform documents: status codes, crawl and index directives, canonicals and snippet controls for Google Search; crawler access and inclusion settings for others. Use each platform's own indexing reports where available.

**How to check:**
1) List the URLs behind your 5 priority tasks (plus one URL per key template), and the platforms you target.
2) Crawl them and record status code, robots.txt result per crawler, meta robots / X-Robots-Tag, canonical target and any nosnippet / max-snippet.
3) Google AI Overviews and AI Mode: run URL Inspection in Search Console. The page must be indexed and eligible to appear in Google Search with a snippet to qualify as a supporting link, and the site must be included in Search generative AI features.
4) Bing and Copilot: run Bing's URL Inspection and check the Webmaster Guidelines controls.
5) ChatGPT search: check that OAI-SearchBot can access the pages. OpenAI says a site that opts out can still appear as a navigational link.
6) Other platforms: check the access and inclusion rules that provider documents.
7) Log the result per URL and platform: eligible, not eligible (with the reason) or unknown.

**What good looks like:** For each target platform, every sampled priority URL meets that platform's documented access and eligibility rules (for Google: 200, crawlable, self-canonical or canonicalised on purpose, indexed, snippet-eligible and included in Search generative AI features).

**Pitfalls & limits:** Name the platform for each rule: don't fail a site against another platform's requirement. Without index evidence (such as URL Inspection), record indexing as unknown. Eligibility never guarantees visibility.

**What the sources say:** GATTR (updated 24 Nov 2026) / GOOG / GAIF: for Google AI Overviews and AI Mode, only pages that are indexed and eligible to appear in Search with a snippet, meeting the technical requirements, can be supporting links, and the site must be included in Search generative AI features in Search Console. Inclusion is never guaranteed. OABOTS: sites opted out of OAI-SearchBot aren't shown in ChatGPT search answers but can still appear as navigational links. BING_GL: Bing's Webmaster Guidelines treat Copilot and grounding results, as well as search results, as outcomes of eligibility.

**Source IDs:** GATTR, GOOG, GAIF, GCTRL, OABOTS, BING, BING_GL

**Tools & resources:**
• Google Search Console > URL Inspection and Page indexing report: https://search.google.com/search-console
• Bing Webmaster Tools > URL Inspection: https://www.bing.com/webmasters
• Crawler with directive extraction, e.g. Screaming Frog SEO Spider: https://www.screamingfrog.co.uk/seo-spider/ (or Sitebulb)

### A02 · Set AI answer inclusion controls deliberately

- **Priority:** P0 · **Requirement basis:** Platform requirement · **Typical owner:** SEO / Legal
- **Applies when:** Sites appearing in Google or Bing search

**Why it matters:** These settings decide whether your content can appear in AI answers or ground them at all. They are easy to set by accident (inherited Search Console properties, old nosnippet or NoArchive tags), and Bing is replacing its AI controls in early 2027.

**What to assess:** Review the Search Console 'Search generative AI' setting, snippet directives in robots meta tags and X-Robots-Tag headers, data-nosnippet attributes on page elements, and Bing's AI grounding preferences. Confirm each one matches a documented decision.

**How to check:**
1) In Search Console > Settings > Search generative AI, record the setting (Include / Exclude / Inherit from parent) for every property, including child properties.
2) Crawl priority templates. Extract noindex, nosnippet and max-snippet from robots meta tags and X-Robots-Tag HTTP headers. Separately, inspect span, div and section elements carrying the data-nosnippet attribute: record which content they cover (such as prices or policies) and whether the restriction is intended.
3) Bing: check for NoArchive / NoCache. Bing is replacing them with page-level AI grounding preferences (<meta name="Bingbot" content="ai-grounding:disallow"> or disallowextended, also as an X-Robots-Tag header), honoured as pages are crawled from 1 Feb 2027. If your site uses NoArchive or NoCache as of 15 Dec 2026 and you want to keep grounding restrictions, do both before 1 Mar 2027: publish the page-level AI grounding preference, and record the temporary grounding preference in Bing Webmaster Tools (open from 15 Dec 2026). Without it, those pages default to Allow for grounding until Microsoft recrawls them. Handle AI training preferences separately.
4) Write down the intended decision per engine and property, then confirm the effective settings match it.

**What good looks like:** The effective settings for every property and sampled template match a documented decision, and no snippet restriction accidentally hides facts you want cited.

**Pitfalls & limits:** Excluding content or restricting snippets reduces AI visibility. That's a business decision, not a defect. You need Search Console access to verify the setting. Don't treat Bing's new preferences as live before 1 Feb 2027.

**What the sources say:** GCTRL (rolled out to all sites 31 Aug 2026): Include is the default. Exclude removes your links and content from AI Overviews, AI Mode and Discover's generative features and stops them grounding answers. It doesn't affect other Search results or AI training (Google-Extended handles training). Changes usually apply within days.
BING_PREF (30 Oct 2026): AI grounding is page-level only (no robots.txt option), with Allow (default), Disallow or DisallowExtended (Microsoft-operated experiences only). NoArchive/NoCache stop counting as AI preferences after 1 Mar 2027. Until then, Bing's guidelines say NOARCHIVE blocks use in Copilot and grounding results and NOCACHE limits Copilot to the URL, title and snippet (BING_GL). BING_PREF transition: sites using NoArchive or NoCache as of 15 Dec 2026 must publish a page-level grounding preference and record a temporary preference in Bing Webmaster Tools by 1 Mar 2027; otherwise those pages default to Allow until recrawled. GROBOTS: data-nosnippet is an HTML attribute on span, div and section elements.

**Source IDs:** GCTRL, GAIF, GROBOTS, BING_PREF, BING, BING_GL

**Tools & resources:**
• Search Console > Settings > Search generative AI: https://support.google.com/webmasters/answer/16908024
• Bing announcement with syntax and dates: https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/
• Crawler custom extraction for meta robots, X-Robots-Tag and data-nosnippet

### A03 · Separate search, training, grounding and user access

- **Priority:** P0 · **Requirement basis:** Platform guidance · **Typical owner:** SEO / Security
- **Applies when:** Sites serving search crawlers or agents

**Why it matters:** Blocking a training crawler and blocking a search crawler have opposite effects. One keeps your content out of model training; the other removes you from AI search answers. Sites often block the wrong one.

**What to assess:** Write a purpose-specific policy for relevant providers. Check robots rules, applicable usage controls and actual access separately.

**How to check:**
1) Fetch /robots.txt on every host and subdomain that serves priority content.
2) Build a table: agent or token > purpose (search index, training, user-triggered fetch, browser agent) > your decision. Use the 'AI agents & crawlers' tab.
3) Write rules per token. For search visibility, allow the search crawlers you want (e.g. Googlebot, Bingbot, OAI-SearchBot, Claude-SearchBot, PerplexityBot). Decide separately on training: Google-Extended, GPTBot, ClaudeBot and the shared __usage_ai-training token (honoured by Bing from 1 Feb 2027; Anthropic recognises a no-training signal from 30 Oct 2026; Google intends to support it in early 2027).
4) Note that user-triggered fetchers such as ChatGPT-User, Perplexity-User and Google-Agent generally don't follow robots.txt; Claude-User does.
5) Test each rule with a robots.txt parser, then confirm in logs (verified IPs) that each agent behaves as intended.

**What good looks like:** Intended search access and training/grounding choices are explicit and tested separately. Robots.txt is not authentication.

**Pitfalls & limits:** robots.txt states a preference; it isn't access control. Don't generalise one provider's behaviour to others. Blocking Google-Extended also removes content from non-Search grounding (such as Gemini Apps), not only training.

**What the sources say:** OABOTS: OAI-SearchBot controls inclusion in ChatGPT search; GPTBot is for training; ChatGPT-User is user-initiated and robots rules may not apply. ANTH: ClaudeBot (training), Claude-SearchBot (search) and Claude-User (user retrieval) follow robots.txt, and Anthropic recognises a no-AI-training signal from 30 Oct 2026. PERP: PerplexityBot follows robots; Perplexity-User generally doesn't. GAGENT: Google's user-triggered fetchers, including Google-Agent, generally ignore robots.txt. GEXT / GCRAWL: Google-Extended is a robots token, not a separate crawler; it restricts training and non-Search grounding and doesn't affect Search. GCRAWL: Google intends to support the shared __usage_ai-training token in early 2027. BING_PREF: Bing reads it from 1 Feb 2027. AIPREF: the token comes from an individual IETF draft, not a standard.

**Source IDs:** OABOTS, ANTH, PERP, GAGENT, GEXT, GCRAWL, BING_PREF, AIPREF

**Tools & resources:**
• 'AI agents & crawlers' tab of this workbook
• robots.txt tester, e.g. https://technicalseo.com/tools/robots-txt/ or Search Console robots.txt report
• Cloudflare Radar bots directory (verified-bot purposes): https://radar.cloudflare.com/bots
• Log analysis, e.g. Screaming Frog Log File Analyser: https://www.screamingfrog.co.uk/log-file-analyser/

**Related task tests:** PT31

### A04 · Verify intended access through CDN and security controls

- **Priority:** P0 · **Requirement basis:** Platform guidance · **Typical owner:** Engineering / Security
- **Applies when:** Sites permitting crawler or agent access

**Why it matters:** WAFs and bot managers often challenge or rate-limit AI crawlers and agents by default. If verified, permitted agents get 403s, 429s or challenge pages, your robots.txt decision means nothing in practice.

**What to assess:** Inspect verified traffic and controlled sessions for challenges, empty responses, 403s and 429s. Use provider-supported identity checks and narrow exceptions.

**How to check:**
1) Select a representative period (for example 30 days) and pull of CDN/WAF and origin logs for the agents you allow.
2) Verify identity using the current provider-supported mechanism, such as published IP data (UA alone is spoofable).
3) Count responses by status: 200 vs 403, 429, challenge pages, empty bodies.
4) Request priority pages yourself with each agent's UA from outside your network (expect no special privileges; ordinary public access may still work) and check the CDN's verified-bot settings.
5) Add narrow allow rules for verified agents; keep rate limits for abuse.

**What good looks like:** Verified, permitted agents get complete 200 responses on priority public pages; spoofed UAs from unlisted IPs get no special treatment; private routes still require authorization.

**Pitfalls & limits:** IP lists or signatures differ by provider. No identity signal grants account permission. Web Bot Auth remains a draft and is conditional on deployment.

**What the sources say:** OABOTS, ANTH, ANTHB, PERP and GAGENT each publish IP ranges for verification and warn that user agents can be spoofed. GAGENT: Google is experimenting with Web Bot Auth for Google-Agent. WBA: Web Bot Auth is an IETF Internet-Draft, so use it only where your CDN supports it.

**Source IDs:** OABOTS, ANTH, ANTHB, PERP, GAGENT, WBA

**Tools & resources:**
• IP lists: openai.com/searchbot.json, openai.com/chatgpt-user.json, openai.com/gptbot.json; claude.com/crawling/bots.json (Anthropic crawlers); claude.com/.well-known/sail (Claude-Agent); perplexity.ai/perplexitybot.json, perplexity.ai/perplexity-user.json; Google user-triggered-agents.json (linked from GAGENT)
• Your CDN's bot management / verified-bot dashboard (Cloudflare, Akamai, Fastly)
• Inspect full GET responses (headers and body). HEAD alone can't show content completeness, and a spoofed UA only tests that request path.

**Related task tests:** PT01, PT31

### A05 · Make essential facts retrievable

- **Priority:** P0 · **Requirement basis:** Practitioner practice · **Typical owner:** Engineering / SEO
- **Applies when:** Priority public content

**Why it matters:** AI systems can only use what they actually retrieve. Facts that load late through JavaScript, sit behind clicks, live in images or get cut off by truncation silently drop out of answers.

**What to assess:** Compare what the target clients actually retrieve (raw HTML, rendered DOM, accessibility output, fetched content) with the facts a task needs.

**How to check:**
1) For each priority task, list the facts an answer needs (price, specs, eligibility, steps, exceptions).
2) Compare raw HTML (view-source or JavaScript disabled), the rendered DOM and the accessibility tree. Note facts that appear only after JavaScript, after a click (tabs, accordions loaded on demand), inside images, or only in PDFs.
3) Ask target assistants to answer from the specific URL, and keep the retrieved content or the record of the agent's steps where the tool shows it. Record truncation and missing qualifiers.
4) Where you serve Markdown or another representation, check it matches the HTML for the same market and version.
5) For developer docs, check version, prerequisites, examples and error guidance survive retrieval.

**What good looks like:** Essential facts and their qualifications are present in the representations the tested clients actually use.

**Pitfalls & limits:** Server rendering improves resilience, but raw HTML isn't a universal platform requirement. Tabs and PDFs aren't automatically failures. An assistant's answer alone doesn't prove it retrieved the URL. Missing Markdown isn't a defect.

**What the sources say:** GOOG: browser agents may read a site through screenshots, the DOM and the accessibility tree, and Google needs no special AI files. UX: keep content visible and semantic. MSCONTENT: don't hide critical information in images or behind interactions. Rendering support varies by fetcher and isn't consistently documented, so test the clients that matter rather than assume.

**Source IDs:** GOOG, UX, MSCONTENT, CF_READY

**Tools & resources:**
• Chrome: view-source and DevTools > Disable JavaScript
• Search Console URL Inspection > View crawled page (rendered HTML)
• Screaming Frog with JavaScript rendering on, comparing raw vs rendered text
• Use a supported fetch/browser tool and retain its retrieved content. An assistant’s answer alone does not prove it retrieved the supplied URL.
• Related tests in the Task tests tab

**Related task tests:** PT22, PT23

### A06 · Provide stable, discoverable URLs

- **Priority:** P1 · **Requirement basis:** Platform guidance · **Typical owner:** SEO
- **Applies when:** Public offerings and content

**Why it matters:** Systems can't cite or act on pages they never find. Stable, linked, canonical URLs are still the base layer for search indexes and for agents moving around a site.

**What to assess:** Check that priority URLs are linked, canonical and listed in sitemaps, and that any machine-readable discovery resources you advertise actually resolve.

**How to check:**
1) Check priority URLs are reachable through real <a href> links from crawlable pages, not only through JavaScript click handlers or on-site search.
2) Submit XML sitemaps with canonical URLs and accurate lastmod.
3) If content changes often, consider IndexNow for Bing and other participating engines.
4) Check crawl depth and orphan pages.
5) If you advertise machine-readable resources (Link headers, ard.json, llms.txt), confirm they resolve and describe the right service. Record them as optional.

**What good looks like:** Priority routes are discoverable through links and sitemaps; any advertised resources resolve and describe the intended service.

**Pitfalls & limits:** A sitemap isn't a guarantee. Don't create thin pages for every attribute, question or variant. An advertised resource doesn't mean any client uses it.

**What the sources say:** SITEMAP: use canonical URLs and meaningful lastmod; submission doesn't guarantee indexing. INDEXNOW: notifies participating engines, including Bing, of changes. CHROME_ARD / CHROME_SCORE: Chrome's experimental Lighthouse Agentic Browsing category audits llms.txt and Agentic Resource Discovery (ard.json). These are proposals; the audits aren't Search requirements.

**Source IDs:** SITEMAP, INDEXNOW, GOOG, CHROME_ARD, CHROME_SCORE

**Tools & resources:**
• Search Console > Sitemaps report; Bing Webmaster Tools > Sitemaps
• Screaming Frog: crawl depth, orphan pages (with sitemap + GSC/GA connection)
• IndexNow docs: https://www.indexnow.org/documentation
• Related tests in the Task tests tab

### A07 · Respond reliably when AI tools fetch pages live

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** Engineering / SEO
- **Applies when:** Sites receiving AI crawlers or user-triggered fetchers

**Why it matters:** Assistants often fetch pages live while they write an answer or complete a task. Slow responses, timeouts, 5xx errors or rate limits make the fetch fail, and the assistant answers from other sources.

**What to assess:** Review server and CDN logs for verified AI crawlers, user-triggered fetchers and agents: status codes, response time, timeouts, 429s and response size on priority URLs.

**How to check:**
1) Filter logs for verified AI crawlers and fetchers (see the 'AI agents & crawlers' tab).
2) Report the status mix, median and slow-tail response time, and bytes per priority template.
3) Correlate error spikes with deployments, rate-limit rules or crawl bursts.
4) Fix origin performance and caching first; adjust rate limits only for verified agents.

**What good looks like:** Priority URLs return complete 200 responses to verified fetchers, without timeouts or error spikes, over the review period.

**Pitfalls & limits:** Don't quote a timeout figure for any provider unless it's documented. Lab speed scores don't show how fetchers experienced your site.

**What the sources say:** GOOG: pages must meet the Search technical requirements (crawlable, HTTP 200, indexable content). Most providers don't publish fetch timeout thresholds, so no universal latency target is defensible; use your own logs.

**Source IDs:** GOOG, OABOTS, PERP, GAGENT

**Tools & resources:**
• Log analysis, e.g. Screaming Frog Log File Analyser: https://www.screamingfrog.co.uk/log-file-analyser/
• CDN analytics (Cloudflare, Akamai, Fastly)
• Search Console > Settings > Crawl stats (host status, response time)

**Related task tests:** PT31

## Layer 2. Content & citability

### C01 · Give each page useful, well-supported content for its purpose

- **Priority:** P1 · **Requirement basis:** Platform guidance · **Typical owner:** Content
- **Applies when:** Public content serving priority tasks

**Why it matters:** AI answers draw on many sources at once. Pages that repeat what is already available give a system little reason to cite them; first-hand evidence, original data and specifics do.

**What to assess:** Identify what the page adds to the user’s decision. Add relevant first-hand experience, data, methods or concrete product evidence when available.

**How to check:**
1) For each priority task, read the pages currently cited or ranking for it.
2) Write down what your page adds: first-hand testing, original data, methodology, expert input, real photos, specific constraints or pricing logic.
3) Where an important need is unmet, add relevant evidence you have. Consider consolidation only after reviewing distinct purpose, usefulness, performance and overlap; lack of novelty alone is insufficient. Never invent experience.
4) Re-review with Google's helpful-content self-assessment questions.

**What good looks like:** Each sampled priority page resolves its task with substantiated details and adds something beyond what is already cited, where you have such evidence.

**Pitfalls & limits:** Not every policy or product page needs a novel fact absent from competitors. Do not invent experience or remove useful pages merely for lacking novelty.

**What the sources say:** GOOG (Google's AI optimization guide recommends unique, non-commodity content and the test 'is this content my visitors would find satisfying?'); HELPFUL (Google's helpful, reliable, people-first content questions).

**Source IDs:** GOOG, HELPFUL

**Tools & resources:**
• Google: Creating helpful, reliable, people-first content: https://developers.google.com/search/docs/fundamentals/creating-helpful-content
• An E-E-A-T / content quality checklist to score pages consistently
• AI visibility tracker or manual prompts to see which pages are cited for the task

### C02 · Cover meaningful follow-up questions

- **Priority:** P1 · **Requirement basis:** Platform guidance · **Typical owner:** Content / SEO
- **Applies when:** Content supporting research or decisions

**Why it matters:** AI Mode and similar experiences expand one question into several related searches (query fan-out). Content that already answers the natural follow-ups (cost, compatibility, alternatives, risks) has more chances to be retrieved.

**What to assess:** Map customer needs, constraints and likely follow-ups to existing content. Fill important gaps and connect relevant pages.

**How to check:**
1) For each priority task, collect customer questions and candidate follow-up topics: Search Console queries, site search logs, support tickets, sales calls, People Also Ask, Bing AI Performance grounding queries.
2) Group them (comparison, price, compatibility, alternatives, how-to, risks).
3) Map each group to the URL and passage that answers it; mark gaps.
4) Fill important gaps on the most appropriate existing page first; create a new page only for a distinct need.

**What good looks like:** Each important, relevant follow-up for a priority task maps to a URL/passage that answers it, without thin near-duplicate pages.

**Pitfalls & limits:** Proposed subquestions are hypotheses unless directly observed. Do not label them the engine’s actual query fan-out or generate a page for every wording.

**What the sources say:** GOOG (AI Overviews and AI Mode may use query fan-out across subtopics; no need to chase every long-tail variant); SPAM (mass-producing pages to manipulate results is scaled content abuse). Your mapped sub-questions are hypotheses, not the engine's actual fan-out.

**Source IDs:** GOOG, SPAM

**Tools & resources:**
• Search Console > Performance > Queries (filter by page)
• Bing Webmaster Tools > AI Performance > grounding queries
• AlsoAsked (https://alsoasked.com) or PAA scraping in your SEO suite
• Internal site-search and support-ticket exports

### C03 · Structure answers without losing conditions and exceptions

- **Priority:** P1 · **Requirement basis:** Platform guidance · **Typical owner:** Content
- **Applies when:** Public explanatory and selection content

**Why it matters:** Assistants extract passages, not whole pages. A passage that makes sense on its own and keeps its conditions next to the claim is easier to use correctly and harder to misquote.

**What to assess:** Use descriptive headings, concise answers, lists and comparison tables where appropriate. Keep units, dates and exceptions close to claims.

**How to check:**
1) Check title, H1 and meta description describe the same purpose.
2) Replace vague headings ('Learn more', 'Overview') with descriptive ones.
3) Put the direct answer near the top of each section in 1-2 self-contained sentences; keep units, dates and exceptions next to the claim.
4) Use lists for steps and tables for comparisons/specs.
5) Test: paste a passage alone and check it still makes sense and is correct.

**What good looks like:** Sampled passages are understandable out of context and keep their qualifiers; observed AI answers that use them don't lose conditions.

**Pitfalls & limits:** Readable structure helps interpretation but does not guarantee citation, inclusion or a preferred passage length.

**What the sources say:** MSCONTENT (Microsoft recommends aligned title/H1/description, descriptive headings, Q&A, lists, tables and snippable self-contained answers); GOOG (clear paragraphs, sections and headings help; chunking for AI is not required). Structure aids interpretation; it doesn't guarantee citation.

**Source IDs:** GOOG, MSCONTENT

**Tools & resources:**
• Crawler extraction of title/H1/H2s to spot vague headings
• Microsoft guidance: https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers
• Manual extraction test, or ask an assistant to answer only from the passage

**Related task tests:** PT22, PT23

### C04 · Keep content accurate and up to date

- **Priority:** P1 · **Requirement basis:** Platform guidance · **Typical owner:** Content / Product
- **Applies when:** Time-sensitive facts and offers

**Why it matters:** Outdated prices, specs or policies get repeated confidently in AI answers, and errors are hard to correct once they spread.

**What to assess:** Assign owners and update triggers for prices, availability, capabilities and policies. Show meaningful review or update dates when useful.

**How to check:**
1) List volatile facts per template (price, stock, specs, policies, statistics, comparisons) and the system that owns each.
2) Assign an owner and an update trigger (on change, or a review cadence).
3) Show a meaningful 'updated' or 'reviewed' date where recency affects the decision.
4) Sample on a cadence suited to volatility and compare against the source system. Review obsolete pages individually; preserve useful historical context or redirect only where justified.

**What good looks like:** Sampled volatile facts match the official record at check time; dates change only with real content updates.

**Pitfalls & limits:** A changed date alone is not a real content update. Review frequency is an internal service target, not a universal ranking requirement.

**What the sources say:** MSCONTENT (Microsoft lists fresh, current content among the qualities AI search selects for); GOOG (people-first, accurate content). The cadence is an internal target, not a ranking rule.

**Source IDs:** GOOG, MSCONTENT

**Tools & resources:**
• CMS content inventory with last-modified dates
• Crawler custom extraction of on-page prices/dates vs feed or PIM export
• Spreadsheet diff (VLOOKUP/INDEX-MATCH) between crawl and source of truth

### C05 · Keep structured data accurate and consistent

- **Priority:** P1 · **Requirement basis:** Platform guidance · **Typical owner:** SEO / Engineering
- **Applies when:** Pages with applicable structured-data types

**Why it matters:** Structured data doesn't unlock AI features by itself, but it helps systems interpret products, organizations and offers. Markup that contradicts the visible page undermines trust in both.

**What to assess:** Validate supported Google features with Rich Results Test and other schema with an appropriate validator. Compare marked-up values with visible content.

**How to check:**
1) Inventory structured data per template (Organization, Product/Offer, LocalBusiness, MerchantReturnPolicy, Article, etc.).
2) Run Rich Results Test for Google-supported features and Schema Markup Validator for the rest.
3) Compare marked-up values (price, availability, rating, dates) with visible content on sampled pages.
4) Fix mismatches at the template/data source, not by hand.

**What good looks like:** Applicable markup is valid and every sampled value equals the visible page and the feed.

**Pitfalls & limits:** No special AI schema is required by Google. A valid result does not guarantee display or selection; not every page needs every type.

**What the sources say:** GOOG: no special schema.org markup is required for generative AI features, but structured data is still worth using for rich results. GAIF: keep structured data consistent with visible content. MSCONTENT: JSON-LD helps machines interpret content.

**Source IDs:** GAIF, GOOG, MSCONTENT

**Tools & resources:**
• Rich Results Test: https://search.google.com/test/rich-results
• Schema Markup Validator: https://validator.schema.org/
• Search Console enhancement reports (Merchant listings, Products, etc.)
• Crawler structured-data extraction and validation

### C06 · Make media information accessible

- **Priority:** P1 · **Requirement basis:** Web standard · **Typical owner:** Content
- **Applies when:** Pages using meaningful images or video

**Why it matters:** Facts that only exist inside images, charts or videos are invisible to text-based retrieval and to agents reading the accessibility tree.

**What to assess:** Provide useful text equivalents for meaningful visuals and appropriate captions or transcripts for relevant video. Preserve decorative image treatment.

**How to check:**
1) Sample meaningful images and videos on priority pages.
2) Check alt text describes the information the image carries; decorative images use empty alt.
3) Check videos have captions/transcripts where they carry task information.
4) Make sure no essential fact exists only inside an image or video.

**What good looks like:** Essential information in media is also available as text; alt text fits each image's purpose.

**Pitfalls & limits:** Choose alternatives for the media’s purpose. Do not add keyword-stuffed descriptions or descriptive alt to every decorative image.

**What the sources say:** IMAGES (W3C: text alternatives depend on purpose; decorative images use empty alt); GOOG (support text with relevant images/video following Google's image and video SEO guidance); MSCONTENT (critical info should not live only in images).

**Source IDs:** GOOG, IMAGES, MSCONTENT, UX

**Tools & resources:**
• W3C alt decision tree: https://www.w3.org/WAI/tutorials/images/decision-tree/
• WAVE: https://wave.webaim.org/ or axe DevTools: https://www.deque.com/axe/devtools/
• Crawler report of images missing alt

### C07 · Remove contradictions across owned content

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** Content / Product
- **Applies when:** Sites with overlapping pages (product, pricing, help centre, blog, PDFs, regional sites)

**Why it matters:** When your own pages disagree (an old blog post, a help article and the pricing page each give a different number), an assistant may pick the wrong one and you can't tell which.

**What to assess:** Find facts stated in more than one owned place and make each one come from a single source of truth.

**How to check:**
1) List high-risk facts: prices, plans, limits, specs, policies, eligibility, contact details.
2) Search the site, help centre, PDFs, subdomains and regional sites for each (crawler custom search, site: queries, CMS export).
3) Log every conflicting statement with URL and date.
4) Update, date-stamp, redirect or consolidate outdated copies, and link secondary pages to the canonical source.

**What good looks like:** Sampled high-risk facts are consistent across owned properties, or the differences are explicitly explained (for example by market or date).

**Pitfalls & limits:** Legitimate differences by market, plan or date are fine when clearly labelled. Don't delete useful archive content just to remove old numbers; date or annotate it.

**What the sources say:** Practitioner practice. Related: MSCONTENT (accuracy and freshness) and GOOG (people-first, accurate content).

**Source IDs:** MSCONTENT, GOOG

**Tools & resources:**
• Crawler custom search / extraction (e.g. Screaming Frog)
• Google site: queries and internal site search
• CMS and help-centre exports

## Layer 3. Entity & off-site signals

### E01 · Make clear who you are and what you offer

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** Content / Product / SEO
- **Applies when:** All sites

**Why it matters:** Assistants need to know exactly who you are and what you sell before they can recommend you. Inconsistent names, ownership or product identities cause confusion with competitors or outdated facts.

**What to assess:** Align official names, organization relationships, contact details, product identities and URLs across owned channels.

**How to check:**
1) Write the official record: legal and brand names, logo, address, contact, parent/subsidiaries, product names and IDs.
2) Compare it with the site (header/footer, About, Contact), Organization markup (incl. sameAs), Google Business Profile, Merchant Center, Bing Places, LinkedIn, Wikidata (if applicable).
3) Ask 3-4 assistants 'who is <brand> and what does it offer?' and 'what is <product>?' and check against the record.
4) Fix inconsistencies at the source; explain legitimate regional variants.

**What good looks like:** Assistants and profiles identify the correct entity and offering without real ambiguity.

**Pitfalls & limits:** Valid regional names, subsidiaries and localized branding need explanation, not forced literal uniformity.

**What the sources say:** GOOG (manage business details on Google; Merchant Center and Business Profile help products and businesses appear in AI responses). The test itself is practitioner-defined; consistency is not a stated ranking factor.

**Source IDs:** GOOG

**Tools & resources:**
• Google Business Profile: https://business.google.com
• Google Knowledge Graph Search API (check entity IDs): https://developers.google.com/knowledge-graph
• Wikidata: https://www.wikidata.org
• Schema Markup Validator for Organization/sameAs

### E02 · Correct significant factual errors on other sites

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** SEO / PR / Partnerships
- **Applies when:** Sites with relevant external references

**Why it matters:** AI answers often cite third-party pages such as reviews, comparisons, marketplaces and forums. If those carry wrong prices or features, assistants repeat them.

**What to assess:** Inspect sources actually cited or used in target journeys. Compare objective claims with official records and request supported corrections.

**How to check:**
1) For each priority task, record which third-party URLs assistants cite (repeat runs; use Bing grounding-query/page mapping where available).
2) Extract objective claims about you from those pages (price, features, availability, ownership).
3) Compare with your official record; log errors with evidence.
4) Request corrections through the publisher's process, update your own listings, and track status until fixed.

**What good looks like:** Objective facts about you in the most-cited third-party sources are accurate, and significant errors have been corrected. A correction request on its own doesn't count as fixed.

**Pitfalls & limits:** Independent opinions need not agree with the brand. Track an unresolved public error as a remaining gap; a request alone does not make it corrected.

**What the sources say:** GOOG (AI features draw on a wide set of web sources via fan-out). The audit method is practitioner-defined; independent opinions need not agree with you.

**Source IDs:** GOOG

**Tools & resources:**
• AI visibility tracker with cited-source reports (e.g. Semrush AI Toolkit, Ahrefs Brand Radar, Profound, Peec AI), or manual repeated prompts
• Bing Webmaster Tools AI Performance (grounding query - page mapping)
• A third-party citation audit worksheet to prioritise sources

### E03 · Earn credible, relevant coverage

- **Priority:** P1 · **Requirement basis:** Platform guidance · **Typical owner:** PR / SEO
- **Applies when:** Sites pursuing relevant third-party visibility

**Why it matters:** Being mentioned in credible sources that assistants already cite raises the chance you're included. Fake or undisclosed placements risk spam action and reputation damage.

**What to assess:** Contribute useful evidence, expertise and authentic customer experiences through appropriate outreach. Follow disclosure and link policies for commercial placements.

**How to check:**
1) From E02, list the source types cited for your tasks (reviews, communities, media, comparison sites, marketplaces, creators).
2) Plan genuine activity per source type: data/research for media, expert answers in communities, review requests to real customers, partner listings.
3) Disclose paid placements and follow link policies (rel=sponsored).
4) Log each activity and later check whether those sources appear in AI answers, without claiming causation from one run.

**What good looks like:** New third-party coverage is authentic, disclosed where commercial, and placed in sources relevant to priority tasks.

**Pitfalls & limits:** Do not fabricate reviews, seed deceptive recommendations or treat a paid placement as independent endorsement. Ethical paid partnerships are not universally forbidden.

**What the sources say:** GOOG: seeking inauthentic mentions isn't as helpful as it might seem. SPAM: link spam and attempts to manipulate generative AI responses in Google Search violate Google's spam policies. REVIEWSNIP: review markup must not include fake or undisclosed incentivized reviews.

**Source IDs:** GOOG, SPAM, REVIEWSNIP

**Tools & resources:**
• Digital PR / outreach tools (e.g. Muck Rack, Cision) or manual outreach
• Review platforms' official review-request programs
• Google's link qualification guidance: https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links

### E04 · Maintain applicable business and merchant records

- **Priority:** P1 · **Requirement basis:** Platform guidance · **Typical owner:** Ecommerce / Local
- **Applies when:** Eligible merchants and local businesses

**Why it matters:** For shopping and local tasks, platforms draw on structured merchant and business data from several sources. Incomplete or rejected records can lead to missing or wrong offers, but a feed problem alone doesn't prove you're absent from AI answers.

**What to assess:** Identify which source supplies your products or business details to each target platform, check the records you control, then compare what the platforms show with your current records.

**How to check:**
1) For each target platform, identify the source of your product or business data: your own feed (e.g. Google Merchant Center, OpenAI product feeds), your commerce platform (e.g. Shopify Catalog), a third-party provider, or Business Profile / Bing Places.
2) Check the acceptance status of any feed or profile you control. In Merchant Center, clear disapprovals and complete shipping, returns, identifiers (GTIN/MPN/brand) and availability; review conversational attributes where your account offers them. In Business Profile, complete categories, services, hours, attributes and products.
3) Sample offers or listings in the target experience and compare the variant, seller, price and availability (or hours and services) with your current records.
4) Report submission status and observed accuracy separately.

**What good looks like:** Records you control are accepted with no critical issues, and sampled offers or listings in each target experience match your current records.

**Pitfalls & limits:** If a product doesn't appear in a test, record the observation and leave the cause open unless you have evidence for it. Use current platform and account eligibility: not every business qualifies for every merchant, local or agent feature.

**What the sources say:** GOOG: Merchant Center and Business Profile can help products and local businesses appear in AI responses. OASHOP: ChatGPT builds product results from merchant and product metadata from third-party providers or directly from merchants, and Shopify merchants are covered through Shopify Catalog. GML26: conversational attributes for product data (May 2026). GUCP: Merchant Center is the base for Google's agentic checkout.

**Source IDs:** GOOG, OASHOP, GML26, GUCP

**Tools & resources:**
• Google Merchant Center > Diagnostics: https://merchants.google.com
• Google Business Profile: https://business.google.com
• Bing Webmaster / Microsoft Merchant Center
• OpenAI commerce docs (product feeds): https://developers.openai.com/commerce

## Layer 4. Correct selection

### S01 · Publish the details people use to choose

- **Priority:** P0 · **Requirement basis:** Practitioner practice · **Typical owner:** Product / Content
- **Applies when:** Offerings with selection constraints

**Why it matters:** Agents filter options by hard constraints such as budget, compatibility and region. If a constraint isn't stated clearly, you're excluded from tasks you fit, or included in ones you don't.

**What to assess:** State compatibility, capacity, integrations, eligibility, geography and exclusions in customer language.

**How to check:**
1) From sales/support data, list the constraints customers use to choose (compatibility, size, capacity, region, integrations, eligibility).
2) Check each is stated in text on the product/service page, including exclusions ('not compatible with X').
3) Run 5 multi-constraint prompts per task in 2-3 assistants (e.g. 'X under €500 that works with Y and ships to Z').
4) Record whether you are correctly included or excluded; fix missing constraints.

**What good looks like:** Agents interpret suitability correctly in controlled selection tests; eligibility does not require every open-ended recommendation to include the brand, for the sampled multi-constraint prompts.

**Pitfalls & limits:** Choose constraints from real tasks; do not turn every hypothetical question into a content requirement.

**What the sources say:** practitioner-defined test (no platform states this requirement). Related: GOOG (AI Mode handles longer, multi-part questions via fan-out).

**Source IDs:** GOOG

**Tools & resources:**
• Task tests tab of this workbook
• Customer support / sales call tags for real constraints
• Assistants: ChatGPT, Gemini/AI Mode, Copilot, Perplexity, Claude

**Related task tests:** PT02, PT03, PT09, PT18

### S02 · Explain commercial terms

- **Priority:** P0 · **Requirement basis:** Platform guidance · **Typical owner:** Product / Content
- **Applies when:** Commercial offers

**Why it matters:** Price and terms decide most transactions. Assistants that can't tell a starting price from a final total, or can't find the returns terms, either guess or drop you.

**What to assess:** Show currency, billing period, minimum term, mandatory charges, estimate limitations and applicable cancellation or return policies.

**How to check:**
1) For each offer, check the page states currency, billing period, minimum term, mandatory fees, taxes, shipping cost/time, cancellation and returns.
2) Check the same in Product/Offer and MerchantReturnPolicy / shipping markup and in feeds.
3) Ask assistants 'how much does X cost in total?' and 'what is the return policy?' and compare.
4) Where pricing is private, explain how to get a quote.

**What good looks like:** Assistants distinguish starting price, estimate and final total and state return/shipping terms correctly, without inventing them.

**Pitfalls & limits:** Private or negotiated prices may require an authorized quote path; explain that boundary.

**What the sources say:** FEED (OpenAI's product feed requires price and availability; checkout eligibility also requires seller privacy policy and terms URLs); practitioner-defined accuracy test.

**Source IDs:** FEED

**Tools & resources:**
• Google merchant return policy markup: https://developers.google.com/search/docs/appearance/structured-data/return-policy
• Merchant Center shipping & returns settings
• Rich Results Test

**Related task tests:** PT05, PT06, PT07

### S03 · Show the right facts for each market, location and date

- **Priority:** P0 · **Requirement basis:** Practitioner practice · **Typical owner:** Product / Localization
- **Applies when:** Journeys dependent on market, date, location or time

**Why it matters:** Many wrong AI answers aren't false; they're true for another market: the US price shown to a UK user, or delivery terms for the wrong region.

**What to assess:** Separate declared destination, storefront, language, currency, browser locale, observed network region and account region. Test whether context stays set, and what happens when it's missing.

**How to check:**
1) List the context that changes the answer: market or storefront, language, currency, delivery destination, location, date and time zone, account type.
2) Check each has a clear representation (localised URLs, hreflang, a visible market selector) and that pages state which market they apply to.
3) Run tasks for at least two markets, with the context given in the prompt or set in the agent's browser, and check it stays set through navigation, cart and policy pages.
4) Check what happens when context is missing: the site or agent should ask rather than assume before a choice that matters, such as a purchase or booking.
5) Record the real test location, VPN and locale. Don't claim an in-country test from prompt language alone.

**What good looks like:** The task keeps the correct market and destination throughout, or asks for missing context before a choice that matters, such as a purchase or booking.

**Pitfalls & limits:** Also applies to single-market booking or delivery sites. Not a universal blocker for every informational site.

**What the sources say:** Practitioner test. Related: HREFLANG (Google's localised versions guidance) helps search engines match market versions, but doesn't guarantee which version an AI answer cites.

**Source IDs:** HREFLANG

**Tools & resources:**
• Google localised versions / hreflang: https://developers.google.com/search/docs/specialty/international/localized-versions
• Crawler hreflang report (e.g. Screaming Frog)
• VPN or browser locale settings; record the setup with each run
• Related tests in the Task tests tab

**Related task tests:** PT01, PT04, PT05, PT18

### S04 · Show evidence and accountable authorship

- **Priority:** P1 · **Requirement basis:** Platform guidance · **Typical owner:** Content / Product
- **Applies when:** Pages making high-stakes claims

**Why it matters:** High-stakes claims about savings, safety or performance are more likely to be trusted and reused when the evidence and the responsible author are visible.

**What to assess:** Support sampled capabilities, comparisons and advice with relevant records, methods, responsible organizations or qualified authors.

**How to check:**
1) List high-stakes claims on priority pages (performance, savings, safety, comparisons).
2) For each, link the evidence: method, dataset, date, test conditions, or responsible expert/organization.
3) Add author/reviewer information appropriate to the page type.
4) Remove or qualify claims you can't support.

**What good looks like:** A reader or agent can find the evidence and the responsible source behind every sampled high-stakes claim.

**Pitfalls & limits:** Authorship formats vary by page purpose. A named author or citation alone does not establish expertise or accuracy.

**What the sources say:** GOOG and HELPFUL (people-first, trustworthy content; clear sourcing and who created it).

**Source IDs:** GOOG, HELPFUL

**Tools & resources:**
• Google helpful-content questions: https://developers.google.com/search/docs/fundamentals/creating-helpful-content
• E-E-A-T / content quality checklist
• Crawler extraction of author/reviewer fields

### S05 · Keep pages, markup, feeds and APIs consistent

- **Priority:** P0 · **Requirement basis:** Platform guidance · **Typical owner:** Engineering / Product
- **Applies when:** Offers represented in multiple channels

**Why it matters:** Agents compare data from several channels. When the page, markup, feed and cart disagree, the agent may quote the wrong price, fail at checkout, or the platform may disapprove the item.

**What to assess:** Match exact product, variant, seller and quantity across visible page, markup, feed/API where available, and cart.

**How to check:**
1) Pick a sample of offers across categories and variants.
2) At one timestamp, record price, availability, variant attributes, seller and shipping from the page, the structured data, the feed (Merchant Center, OpenAI feed) and any API.
3) Add each item to the cart and compare the cart values.
4) Log mismatches with timestamps, route each to the system that owns the field, and recheck after the next feed refresh.

**What good looks like:** Key facts agree across page, markup, feed, API and cart for the same context, within a stated freshness tolerance. Open discrepancies stay open until resolved.

**Pitfalls & limits:** A single crawl can't show ongoing synchronisation. Display freshness isn't the same as final validation at checkout. Don't swap an exact-product comparison for an 'equivalent' product.

**What the sources say:** GAIF: keep structured data consistent with visible content. FEED: OpenAI product feeds should be updated when price or availability change. Merchant Center's diagnostics flag price and availability mismatches between feed and landing page.

**Source IDs:** ACP, FEED, GAIF

**Tools & resources:**
• Crawler custom extraction + feed export + spreadsheet join
• Merchant Center > Diagnostics (price/availability mismatch)
• OpenAI product feed spec: https://developers.openai.com/commerce/specs/file-upload/products
• Related tests in the Task tests tab

**Related task tests:** PT03, PT04, PT06, PT08, PT11

### S06 · Show genuine review and rating evidence

- **Priority:** P1 · **Requirement basis:** Platform guidance · **Typical owner:** Ecommerce / Marketing
- **Applies when:** Products, services and local businesses with customer reviews

**Why it matters:** People ask assistants for the 'best' or 'most reliable' option, and answers lean on review evidence. Genuine, accessible reviews, on your site and on the platforms that matter, give systems something credible to cite.

**What to assess:** Check that genuine first-party reviews are crawlable, attributed and current, that review markup follows platform rules, and that eligible review feeds are submitted.

**How to check:**
1) Check reviews render as crawlable text on product or service pages, not only inside an iframe or after interaction.
2) Validate Review / AggregateRating markup against Google's review snippet guidelines, including the restriction on self-serving reviews.
3) Where eligible, submit a Merchant Center product reviews feed, and keep Business Profile reviews answered.
4) Compare review recency and volume with the third-party review platforms that AI answers cite for your category (see E02).

**What good looks like:** Sampled reviews are genuine, attributable, accessible as text, and marked up within platform rules.

**Pitfalls & limits:** Never fabricate, gate or incentivise only positive reviews. Review markup doesn't guarantee stars or AI inclusion.

**What the sources say:** REVIEWSNIP (updated 8 Sep 2026): review markup must not include self-serving reviews for LocalBusiness or Organization, or fake or undisclosed incentivized reviews. GOOG: seeking inauthentic mentions isn't as helpful as it might seem.

**Source IDs:** REVIEWSNIP, GOOG

**Tools & resources:**
• Rich Results Test: https://search.google.com/test/rich-results
• Google Merchant Center product reviews
• Google Business Profile

## Layer 5. Agent browser experience

### B01 · Use clear, correctly coded buttons, links and fields

- **Priority:** P0 · **Requirement basis:** Web standard · **Typical owner:** UX / Engineering
- **Applies when:** Interactive journeys

**Why it matters:** Browser agents decide what to click from the accessibility tree, the DOM and screenshots. Unlabelled icons, div 'buttons' and misleading states lead to wrong clicks or dead ends.

**What to assess:** Inspect native HTML elements, accessible names, roles, states and keyboard behavior at each relevant page state; run actual agent interactions.

**How to check:**
1) For each priority journey, list the controls an agent must use: buttons, links, filters, selectors, date pickers, autocomplete, dialogs, uploads, pagination.
2) In the Chrome DevTools Accessibility pane, check each has the right role, an accessible name that matches its visible label, and correct states (expanded, selected, disabled).
3) Prefer native elements (button, a, select, input). Check custom widgets follow the WAI-ARIA pattern, including Enter/Space activation and focus.
4) Look for 'ghost' elements: transparent layers over controls, controls drawn on canvas, or controls inside closed shadow DOM or cross-origin iframes.
5) Run the task with a browser agent and record whether it chose and activated the right control.

**What good looks like:** Controls report the intended name, role and state to assistive technology and agents, and the agent activates the intended action in the sampled states.

**Pitfalls & limits:** WCAG 2.2 target-size guidance uses 24 by 24 CSS pixels or defined spacing/exceptions. An 8-pixel visibility rule is not accessibility conformance.

**What the sources say:** UX: use semantic HTML, avoid ghost elements, keep visual cues in CSS and meet a minimum size for visual analysis. WAI_BUTTON: button role, states and keyboard behaviour. TARGET: WCAG 2.2 SC 2.5.8 sets 24×24 CSS px, or spacing, with exceptions. CHROME_SCORE: the experimental Lighthouse Agentic Browsing category audits names and labels and accessibility-tree integrity.

**Source IDs:** UX, WAI_BUTTON, TARGET, CHROME_SCORE, CHROME_TOOLKIT

**Tools & resources:**
• Chrome DevTools Accessibility pane; axe DevTools or WAVE plus manual keyboard checks
• Lighthouse Agentic Browsing category (experimental; Chrome 150+): https://developer.chrome.com/docs/lighthouse/agentic-browsing/scoring
• A browser agent run, recording client, version and account state
• Related tests in the Task tests tab

**Related task tests:** PT03, PT14, PT18, PT28, PT32

### B02 · Explain inputs and recoverable errors

- **Priority:** P0 · **Requirement basis:** Web standard · **Typical owner:** UX / Engineering
- **Applies when:** Forms

**Why it matters:** Forms are where agents most often stall: they can't tell what a field wants, or an error doesn't say what to fix, so they loop or give up.

**What to assess:** Associate labels explicitly or implicitly; state required fields, formats and units. Use suitable input purposes and field-specific text errors.

**How to check:**
1) For each form, check every input has a visible label that stays tied to it (label for/id or wrapping label); placeholders aren't the only label.
2) Check required fields, formats and units are stated before input.
3) Add autocomplete tokens on personal-data fields (name, email, tel, address).
4) Submit invalid data on purpose and check the error names the field and the fix, and valid entries are kept.

**What good looks like:** An agent can identify each input, correct an invalid value and continue without losing valid work.

**Pitfalls & limits:** Autocomplete applies to relevant input purposes, not every field. A placeholder alone should not replace a visible label that stays.

**What the sources say:** UX (connect every label to its input with the for attribute); LABEL (explicit or implicit labels); ERROR (WCAG 3.3.1 error identification in text); INPUT (WCAG 1.3.5 identify input purpose for applicable personal-data fields).

**Source IDs:** ERROR, INPUT, LABEL, UX

**Tools & resources:**
• axe DevTools / WAVE form-label checks
• Chrome DevTools Accessibility pane
• Playwright or a browser agent run with deliberate bad input: https://playwright.dev

**Related task tests:** PT10, PT14, PT16, PT17

### B03 · Show accurate task state

- **Priority:** P0 · **Requirement basis:** Web standard · **Typical owner:** UX / Engineering
- **Applies when:** Interactive journeys

**Why it matters:** An agent that can't tell whether an action is pending, failed or done may repeat it, abandon it, or report a success that didn't happen.

**What to assess:** Make selection, progress, loading, failure and success visible and programmatically available. Tie status to actual system state.

**How to check:**
1) For each action (add to cart, apply filter, submit), check the UI shows loading, success and failure states.
2) Check status messages are announced programmatically (role="status" or aria-live) and reflect the real server state.
3) In a test environment, delay or fail responses and confirm stale responses can't overwrite a newer choice.
4) Compare what the agent reports with the record of its steps and the backend record.

**What good looks like:** The agent distinguishes pending, failed and completed actions in sampled runs.

**Pitfalls & limits:** A success-looking screen does not prove an order, lead or booking exists.

**What the sources say:** STATUS (WCAG 4.1.3 status messages must be programmatically determinable); UX (agents use the accessibility tree).

**Source IDs:** STATUS, UX

**Tools & resources:**
• Chrome DevTools Accessibility pane (live regions)
• Screen reader spot check (VoiceOver/NVDA)
• Task tests tab to log observed states

**Related task tests:** PT08, PT12, PT15

### B04 · Let users make required decisions and take over

- **Priority:** P0 · **Requirement basis:** Platform guidance · **Typical owner:** UX / Security
- **Applies when:** Journeys with overlays, consent or verification

**Why it matters:** Cookie banners, pop-ups, login walls and bot challenges are among the most common reasons agent tasks stop. Some interruptions are legitimate and must stay; the goal is that they don't block silently, and that a person can step in and the task resumes.

**What to assess:** Test banners, overlays, login and MFA in realistic sessions. Preserve necessary user decisions and allow supported takeover/resumption.

**How to check:**
1) Run priority journeys in a clean browser session and with a browser agent.
2) Record every interruption: cookie banner, newsletter modal, chat widget, geo pop-up, login wall, MFA, CAPTCHA/bot challenge.
3) Check no transparent or off-screen layer intercepts clicks on controls.
4) Make sure the agent can hand over to the user for consent/login/MFA and resume afterwards.

**What good looks like:** No invisible layer covers controls; required decisions (consent, login, MFA) stay with the user and the task resumes after the user takes over.

**Pitfalls & limits:** Do not remove authentication, circumvent CAPTCHAs or preselect consent merely to help an agent.

**What the sources say:** UX (avoid transparent overlays that hide interactive elements; they may be discarded during visual analysis). The take-over and resume test is practitioner-defined.

**Source IDs:** UX

**Tools & resources:**
• Chrome DevTools > Elements / Layers panel to find overlays
• The browser agents available to you that support user takeover (record client and version)
• Your consent management platform's settings

**Related task tests:** PT10, PT28, PT30

### B05 · Keep layout and actions stable during tasks

- **Priority:** P1 · **Requirement basis:** Platform guidance · **Typical owner:** UX / Engineering
- **Applies when:** Interactive journeys

**Why it matters:** Agents often act on a screenshot taken moments earlier. If the layout shifts, the click lands on the wrong element, for example a promo instead of 'Add to cart'.

**What to assess:** Test controls during loading, overlays and updates. Record layout diagnostics separately from task outcomes.

**How to check:**
1) Record priority journeys on mobile and desktop viewports. Note elements that move after load: late banners, ads, injected recommendations, images without dimensions.
2) Check CLS in field data (Search Console / CrUX) and lab data (Lighthouse).
3) Act during loading and after updates (filtering, adding to cart) and check the intended control is the one activated.
4) Reserve space for late content and keep primary actions in stable positions.

**What good looks like:** The intended action stays usable through sampled transitions. Lab scores don't replace an observed journey.

**Pitfalls & limits:** Core Web Vitals can support diagnosis but a good CLS score does not prove that every agent task is stable.

**What the sources say:** UX: keep layout stable so screenshots match the page the agent acts on. CHROME_SCORE: the Agentic Browsing category includes CLS. GOOG: page experience still matters for users.

**Source IDs:** UX, CHROME_SCORE, GOOG

**Tools & resources:**
• PageSpeed Insights (field + lab CLS): https://pagespeed.web.dev/
• Chrome DevTools > Performance > Layout shifts
• Search Console > Core Web Vitals report
• Related tests in the Task tests tab

**Related task tests:** PT14, PT15

### B06 · Make filters and "no results" states usable

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** Product / Engineering
- **Applies when:** Search, catalogs or filters

**Why it matters:** Agents translate user constraints into searches and filters. If filters don't combine properly, or a zero-result page offers no way forward, the agent concludes you have no match.

**What to assess:** Test combined budget, compatibility, size, location or date filters. Show active constraints and explain unavailable combinations.

**How to check:**
Run realistic searches combining customer constraints. Check visible active filters, removal and zero-result recovery. Test whether filters stay set and can be shared, where supported. Assess filter URL linkability, crawlability and indexability separately against the agreed faceted-navigation policy; a shareable URL need not be indexable.

**What good looks like:** Results honour sampled constraints and an agent can revise a zero-result query.

**Pitfalls & limits:** Test the actual catalog and search behaviour rather than only a successful keyword lookup.

**What the sources say:** Practitioner test; no platform states this requirement. Related: FACETS (Google's faceted navigation guidance) for crawl and index management of filter URLs.

**Source IDs:** FACETS

**Tools & resources:**
• Site-search analytics (GA4 view_search_results, internal search logs)
• Browser agent runs logged in the Task tests tab
• Google faceted navigation guidance: https://developers.google.com/search/docs/crawling-indexing/crawling-managing-faceted-navigation

**Related task tests:** PT02, PT09

### B07 · Show the right information before the final step

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** Product / UX
- **Applies when:** Commercial journeys

**Why it matters:** Before the final step, users and agents need the full picture (price, availability, terms) and need to know which steps require a login, a quote or a person. Gaps here cause abandoned tasks or wrong purchases, bookings or submissions.

**What to assess:** Map valuable customer tasks to supported completion paths or points where a person takes over. Distinguish an intentionally unavailable self-service action from a broken offered path. Explain public offer details and any authorized quote or account-only route before the final step.

**How to check:**
Inventory customer tasks and offered routes: inquiry, quote, booking, purchase, support or information. Follow the route from relevant entry pages. Check logged-out offer details and access boundaries. Record no self-service route as a capability gap only when the business requires one, not automatically as a technical failure.

**What good looks like:** A logged-out user or agent can evaluate the public offer and knows what requires authorization.

**Pitfalls & limits:** Negotiated prices, private inventory or protected account data need not be public.

**What the sources say:** practitioner-defined test.

**Source IDs:** 

**Tools & resources:**
• Incognito browser session
• Browser agent run without credentials
• Crawl as anonymous user

**Related task tests:** PT07, PT13

### B08 · Recover safely from interruptions

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** Engineering
- **Applies when:** Multistep journeys

**Why it matters:** Agent sessions get interrupted by timeouts, reloads and hand-backs to the user. If progress is lost or a step repeats, the task fails or creates duplicates.

**What to assess:** Test refresh, back navigation, timeout, expiry and changed selections. Define what is safely kept and how tasks resume.

**How to check:**
1) Mid-journey, test: refresh, back button, closing and reopening the tab, session timeout, changing a selection.
2) Record what state survives (cart, form entries, selections) and whether any step repeats a final action.
3) Check public URLs and audit exports don't reveal secrets or unnecessary personal data; review authorized logs under the applicable data controls.

**What good looks like:** Supported interruptions preserve recoverable state without leaking private data or repeating a final action.

**Pitfalls & limits:** Do not put credentials or sensitive personal data in public URLs.

**What the sources say:** practitioner-defined test.

**Source IDs:** 

**Tools & resources:**
• Playwright scripted interruption tests: https://playwright.dev
• Chrome DevTools > Application (cookies/storage) and Network throttling

**Related task tests:** PT08, PT10, PT15, PT17, PT28, PT30

### B09 · Provide simple alternatives to gestures and hover-only content

- **Priority:** P1 · **Requirement basis:** Web standard · **Typical owner:** Engineering / UX
- **Applies when:** Journeys using sliders, drag-and-drop, carousels, hover menus or custom gestures

**Why it matters:** Drag-only sliders, hover-only menus and multi-touch gestures are hard for many people and for browser agents to operate. A click or typed alternative makes the same action reliable.

**What to assess:** Check that every function needing dragging, path-based gestures or hover has a simple click or keyboard alternative, and that hover or focus content can be reached and dismissed.

**How to check:**
1) Inventory price/range sliders, drag-and-drop, carousels, swipe galleries, hover menus and tooltips on priority journeys.
2) Check each has a click/tap or typed alternative (for example min/max fields beside a price slider, buttons on a carousel).
3) Check hover/focus content stays visible long enough, can be dismissed and is reachable by keyboard.
4) Run the task with a browser agent and note whether it used the alternative.

**What good looks like:** Each sampled function can be completed with single clicks or taps or typed input, and hover content is reachable without precise pointer movement.

**Pitfalls & limits:** WCAG allows exceptions where dragging is essential. Conformance doesn't guarantee agent success.

**What the sources say:** DRAG: WCAG 2.2 SC 2.5.7 Dragging Movements (AA). GESTURE: WCAG SC 2.5.1 Pointer Gestures (A). HOVER: WCAG SC 1.4.13 Content on Hover or Focus (AA). Agent performance still needs observing separately.

**Source IDs:** DRAG, GESTURE, HOVER, UX

**Tools & resources:**
• axe DevTools or WAVE plus manual keyboard testing
• Browser agent run
• Related tests in the Task tests tab

**Related task tests:** PT32

## Layer 6. Reliable completion

### T01 · Separate preparing an action from approving it

- **Priority:** P0 · **Requirement basis:** Protocol spec (if implemented) · **Typical owner:** Product / Engineering
- **Applies when:** Actions creating obligations or sensitive changes

**Why it matters:** The biggest risk in agentic tasks is an unintended final action: an order, booking or account change the user didn't approve. Exploring must never be able to buy, book or submit.

**What to assess:** Separate browsing, quoting and cart preparation from submission. Validate explicit confirmation, or limits the user approved in advance, before the final step.

**How to check:**
1) Map each journey's steps and mark which create an obligation (order, booking, payment, account change).
2) Check browsing, availability checks and cart/quote building can't trigger those.
3) Check the final step shows a clear summary and needs explicit confirmation (or falls within limits the user approved in advance and you recorded).
4) If you offer tools (API/MCP/WebMCP), label which ones buy, book, submit or change data.

**What good looks like:** Exploring never buys, books or submits; every final action follows explicit confirmation or a recorded approval and shows important changes.

**Pitfalls & limits:** Confirmation mechanisms depend on the product and delegation model; do not demand redundant popups for every previously authorized action.

**What the sources say:** UX: for sensitive actions such as purchases, provide a way to ask the user for confirmation. MCP: tool interaction guidance on human confirmation. ACP: checkout sessions are created and updated separately from the complete step. WEBMCP_BP: define the points where actions become final.

**Source IDs:** UX, MCP, ACP, WEBMCP_BP

**Tools & resources:**
• Journey map / sequence diagram
• MCP Inspector (if you offer MCP tools): https://modelcontextprotocol.io/docs/tools/inspector
• Browser agent run to confirm it stops for confirmation

**Related task tests:** PT11, PT16, PT19, PT20, PT24, PT30

### T02 · Enforce authorization on the server

- **Priority:** P0 · **Requirement basis:** Security practice · **Typical owner:** Security / Engineering
- **Applies when:** Authenticated or sensitive reads and writes

**Why it matters:** Agents act with delegated access. If the server trusts the client or the model to enforce permissions, a confused or manipulated agent can read or change other customers' data.

**What to assess:** Test ownership, permissions, what the user delegated and revocation using authorized test accounts. Reject cross-account and excessive requests.

**How to check:**
1) With written authorization and test accounts, list endpoints/tools that read or change customer data.
2) Try cross-account access (change IDs), expired/revoked tokens and requests with more permissions than granted.
3) Confirm the server, not the client or the model, rejects them.
4) Fix and add the cases to automated tests.

**What good looks like:** No sampled request reads or modifies records outside the granted permissions.

**Pitfalls & limits:** Model instructions and agent identity are not authorization boundaries. Testing requires permission and controlled accounts.

**What the sources say:** MCPSEC (authorization and least-privilege practices for tool integrations); OWASP (model instructions are not a security boundary).

**Source IDs:** MCPSEC, OWASP

**Tools & resources:**
• OWASP ZAP: https://www.zaproxy.org/ or Burp Suite (authorized testing only)
• OWASP API Security Top 10: https://owasp.org/API-Security/
• Postman collections for permission tests

**Related task tests:** PT20, PT21, PT25, PT29

### T03 · Recheck price, stock and terms before the final step

- **Priority:** P0 · **Requirement basis:** Protocol spec (if implemented) · **Typical owner:** Engineering / Product
- **Applies when:** Transactional journeys

**Why it matters:** Prices, stock and eligibility change between preparing a task and completing it. Completing on outdated conditions creates disputes, refunds and lost trust.

**What to assess:** Recheck price, stock, availability, eligibility and totals at the final action. Ask the user again when important changes go beyond what they approved.

**How to check:**
In a controlled environment change price, availability, eligibility or workflow version after preparation. Confirm the final action revalidates current conditions and rejects stale plans. Test simultaneous user edits and repeated confirmation. Renew authority when changed terms exceed the recorded delegation.

**What good looks like:** Completed actions always use current conditions and stay within what the user authorised.

**Pitfalls & limits:** A price shown earlier in a session does not establish the final payable amount.

**What the sources say:** ACP (2026-04-17): creating and updating a checkout session return the current cart state before completion. UCP: checkout capability. The test design is practitioner-defined.

**Source IDs:** ACP, UCP

**Tools & resources:**
• Staging environment with admin access
• OpenAI checkout spec: https://developers.openai.com/commerce/specs/checkout
• UCP spec: https://ucp.dev/specification/overview/

**Related task tests:** PT11, PT18

### T04 · Prevent duplicates under retries

- **Priority:** P0 · **Requirement basis:** Protocol spec (if implemented) · **Typical owner:** Engineering
- **Applies when:** State-changing submissions

**Why it matters:** Agents and networks retry. Without idempotency, a timeout followed by a retry can create two orders or two payments.

**What to assess:** Use suitable idempotency or equivalent duplicate prevention. Test timeout, repeated request and payload mismatch; check uncertain results against your records.

**How to check:**
In a controlled environment retry after a timeout, including a timeout after the server has completed the action. Test identical and conflicting payloads and concurrent submissions. Check your stored records before retrying an action with an uncertain result. Test abort before, during and after the action completes; a late abort must not be reported as a completed cancellation.

**What good looks like:** Retries create at most one business effect and return a status you can check against your records; a reused key with a different payload is rejected.

**Pitfalls & limits:** At most one allows a failed operation to create none. Use the deployed protocol’s retention rules and error codes and behaviour.

**What the sources say:** ACPRETRY (ACP 2026-04-17): Idempotency-Key is required on POST; reusing a key with a different payload returns 422 (idempotency_conflict) and a request still in flight returns 409. UCP: reusing a key with a different payload returns 409. Status codes differ by protocol, so test the one you deploy.

**Source IDs:** ACP, ACPRETRY, UCP

**Tools & resources:**
• Postman / curl scripts; k6 for concurrent retries: https://k6.io
• ACP changelog: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol
• Database query to count created records

**Related task tests:** PT16, PT19, PT24, PT27

### T05 · Verify completion against business records

- **Priority:** P0 · **Requirement basis:** Practitioner practice · **Typical owner:** Engineering / Operations
- **Applies when:** Transactional journeys

**Why it matters:** A confirmation screen or an HTTP 200 isn't proof that an order, booking or lead exists. Only a matching backend record shows the task really completed.

**What to assess:** Return a durable reference, precise state and next steps. Match the response against authorized order, booking or CRM evidence.

**How to check:**
1) For each test completion, record what the agent/user saw (reference, status).
2) Look up the same reference in the order, booking or CRM system.
3) Compare amount, items, customer, status.
4) Mark unverified any completion without a backend record.

**What good looks like:** Every sampled reported completion matches a backend record.

**Pitfalls & limits:** A successful HTTP response, tool call or screenshot alone is insufficient. If backend evidence is unavailable, completion remains unverified.

**What the sources say:** ACP: completing a checkout session must create an order and return it. Matching against business records is practitioner-defined: a screenshot or HTTP 200 alone isn't proof.

**Source IDs:** ACP

**Tools & resources:**
• Order management / CRM admin
• Task tests tab (Evidence / backend reference column)

**Related task tests:** PT12, PT16, PT19, PT20, PT27

### T06 · Support changes, cancellations and follow-up

- **Priority:** P1 · **Requirement basis:** Protocol spec (if implemented) · **Typical owner:** Operations / Engineering
- **Applies when:** Journeys with post-completion changes

**Why it matters:** Agents will increasingly be asked to track, change or cancel what they bought or booked. Separating 'request received' from 'change completed' prevents false reassurance.

**What to assess:** Test status lookup, corrections, cancellation, refund requests and support paths where offered. Preserve policy and authorization.

**How to check:**
For an authorized test order, booking or account change, test offered status, correction, cancellation and refund paths. Verify policy limits. Distinguish cancellation requested, cancelled, already completed and outcome unknown against business records. Do not promise rollback where the service does not support it.

**What good looks like:** Follow-up actions clearly distinguish a received request from a completed change and follow stated policy.

**Pitfalls & limits:** Do not assume cancellation or refund is always available or immediate.

**What the sources say:** GUCP / UCP (order lifecycle updates); practitioner-defined test.

**Source IDs:** GUCP, UCP

**Tools & resources:**
• Staging order + support desk
• UCP order capability docs: https://ucp.dev/specification/overview/

**Related task tests:** PT24, PT29

## Layer 7. Machine interfaces

### I01 · Offer useful, documented capabilities

- **Priority:** Conditional · **Requirement basis:** Protocol spec (if implemented) · **Typical owner:** Engineering
- **Applies when:** Justified API or MCP integrations

**Why it matters:** If you offer machine interfaces, agents will rely on them more than on your UI. An advertised endpoint or manifest that is broken, outdated or over-permissioned is worse than none.

**What to assess:** For applicable interfaces, inspect advertised discovery, specification version, schemas, authentication discovery, scope and actual client execution.

**How to check:**
1) Inventory any API, MCP server, OpenAPI description or discovery manifest you offer (e.g. ard.json or an MCP server card), with its version.
2) Validate advertised resources against the current spec. MCP's current stable revision is 2026-07-28.
3) Connect a real client (MCP Inspector, a supported assistant) and run read-only actions, then authorised sandbox actions.
4) Record authentication, scopes, errors and which clients can actually use the interface.

**What good looks like:** Configured clients discover and run the intended capabilities with the right permissions and useful errors. A manifest alone isn't enough.

**Pitfalls & limits:** No universal API/MCP requirement for AI visibility. MCP is a versioned specification; record the actual version and connection route.

**What the sources say:** MCP: 2026-07-28 is the current stable revision (stateless core, server/discover, authorisation hardening); the next revisions are planned for March and September 2027. CHROME_ARD: Lighthouse validates Agentic Resource Discovery manifests (ard.json), a proposed spec. CF_SCANNER: detecting a standard isn't proof of task performance.

**Source IDs:** MCP, MCPSEC, CHROME_ARD, CF_READY, CF_SCANNER

**Tools & resources:**
• MCP Inspector: https://modelcontextprotocol.io/docs/tools/inspector
• MCP specification: https://modelcontextprotocol.io/specification/2026-07-28/server/tools
• OpenAPI / JSON Schema validators
• Related tests in the Task tests tab

**Related task tests:** PT22

### I02 · Validate the chosen product-feed path

- **Priority:** Conditional · **Requirement basis:** Platform requirement · **Typical owner:** Ecommerce / Engineering
- **Applies when:** Merchants that send, or decide to send, product feeds to a platform

**Why it matters:** Feeds are one of several ways products reach AI shopping answers. Where you choose to send one, it has to be accepted and accurate, but not every merchant needs a direct feed to every platform.

**What to assess:** Identify which source supplies your products to each target platform. For any feed you control, validate the current required and conditional fields, variants and refresh behaviour, then compare sampled offers with your records.

**How to check:**
1) Identify the source of your product data per platform: a direct feed, your commerce platform (e.g. Shopify Catalog for ChatGPT), a feed tool or a third-party provider.
2) For any feed you control, check its acceptance status and validate fields against the current specification (OpenAI product feed, Google Merchant Center). Don't use a frozen field list.
3) Check variant grouping, identifiers and update frequency (on price and stock changes).
4) Sample offers in the target experience and compare variant, seller, price and availability with your current product records.

**What good looks like:** Every feed you control is accepted with no critical errors, and sampled offers in each target experience match your current product records.

**Pitfalls & limits:** Report feed acceptance and observed offer accuracy separately. A missing product in a test is an observation; leave the cause open without evidence. The older OpenAI feed URLs redirect to the current file-upload specification.

**What the sources say:** OASHOP: ChatGPT product results come from merchant and product metadata from third-party providers or directly from merchants; Shopify merchants are covered through Shopify Catalog with no extra work. DISCOVERY (24 Mar 2026): merchants can share feeds and promotions through ACP, and providers such as Salesforce and Stripe can deliver feeds. FEED: current required and conditional fields. GOOG: Merchant Center helps products appear in AI responses. GML26: conversational attributes for product data.

**Source IDs:** OASHOP, FEED, DISCOVERY, GOOG, GML26

**Tools & resources:**
• OpenAI product feed spec: https://developers.openai.com/commerce/specs/file-upload/products
• Google Merchant Center product data specification: https://support.google.com/merchants/answer/7052112
• Feed management tool diagnostics (e.g. Feedonomics, Channable, DataFeedWatch)

### I03 · Validate eligibility and the exact checkout path

- **Priority:** Conditional · **Requirement basis:** Platform requirement · **Typical owner:** Commerce / Engineering
- **Applies when:** Merchants implementing a supported checkout route

**Why it matters:** Native agentic checkout lets purchases happen inside AI surfaces, but eligibility, markets and responsibilities differ by platform and change quickly. Choosing the wrong path means failed orders or wasted build effort.

**What to assess:** Confirm account, market and product eligibility, onboarding, protocol version and cart-transfer versus native-checkout responsibilities. Test supported failures.

**How to check:**
1) Confirm current eligibility for your market, category and account (Google UCP checkout, OpenAI merchant programmes).
2) Choose the path: discovery only, cart transfer to your own checkout, or native agentic checkout.
3) For native checkout, implement to spec and run the platform's sandbox cases: totals, tax, shipping, payment failure, cancellation, retries. Confirm your PSP supports the required payment method (Google's native checkout requires the Google Pay payment handler).
4) Record protocol version and go-live approval.

**What good looks like:** Approved test journeys complete with correct amounts, permissions and records through the chosen path.

**Pitfalls & limits:** OpenAI’s March update emphasizes product discovery and merchant-owned checkout; apps are optional. A published ACP/UCP spec does not prove live eligibility.

**What the sources say:** GUCP (updated 19 Oct 2026): native checkout on AI Mode and Gemini requires the Google Pay payment handler and order lifecycle updates; the cart path transfers the cart to your site through the Cart API; Google must approve integrations, with a waitlist through Merchant Center. GMC_UCP / UCP_CA: UCP checkout launched for eligible US listings and expanded to Canada in Nov 2026, with simpler Merchant Center integration announced for 2027. DISCOVERY: OpenAI moved from Instant Checkout to merchants' own checkout (Mar 2026). ACP: checkout spec (beta, maintained by OpenAI and Stripe).

**Source IDs:** GMC_UCP, GUCP, UCP_CA, DISCOVERY, ACP

**Tools & resources:**
• OpenAI commerce docs: https://developers.openai.com/commerce
• Google UCP merchant guide: https://developers.google.com/merchant/ucp/guides/overview
• Your PSP's agentic-commerce docs (e.g. Stripe, Adyen)

### I04 · Validate the business profile and advertised behavior

- **Priority:** Conditional · **Requirement basis:** Protocol spec (if implemented) · **Typical owner:** Commerce / Engineering
- **Applies when:** Implemented UCP integrations

**Why it matters:** Your UCP business profile tells agents what you support. If it advertises capabilities that don't work, orders fail at the moment of purchase.

**What to assess:** Validate /.well-known/ucp against the deployed schema. Implement advertised capabilities, negotiated versions, required authentication and lifecycle behavior.

**How to check:**
1) Fetch https://<your-domain>/.well-known/ucp and validate it against the schema for your declared version.
2) Check each advertised capability actually works (call it in sandbox).
3) Check version negotiation, authentication and order lifecycle webhooks.
4) Complete the target platform's onboarding tests.

**What good looks like:** The profile validates, advertised capabilities behave as declared, and onboarding tests pass.

**Pitfalls & limits:** Capabilities and keys are optional in the schema. Google Pay is required for Google's native checkout path but not for cart transfer, and other platforms differ.

**What the sources say:** UCP (spec version 2026-08-25): the business profile at /.well-known/ucp must declare the version, services and payment handlers, and may declare capabilities and signing keys. GUCP: Google's integration paths and requirements.

**Source IDs:** GUCP, UCP

**Tools & resources:**
• UCP specification and schemas: https://ucp.dev/specification/overview/
• JSON Schema validator (e.g. ajv CLI: https://ajv.js.org)
• curl https://<domain>/.well-known/ucp

### I05 · Evaluate WebMCP with real client support

- **Priority:** Conditional · **Requirement basis:** Experimental · **Typical owner:** Engineering
- **Applies when:** Justified WebMCP pilots

**Why it matters:** WebMCP lets a page offer actions to an in-browser agent directly, instead of the agent clicking through the UI. It's promising but experimental, with limited client support, so pilot it rather than assume it.

**What to assess:** Evaluate WebMCP only in a supporting client; inspect dynamic registration, schemas, state transitions, errors and UI fallback.

**How to check:**
1) Confirm which target clients actually support WebMCP, and whether an origin trial is needed.
2) Register tools only in states where the action is valid, and unregister them when state changes.
3) Compare each tool with the equivalent UI action: same validation, permissions and effects.
4) Test failures: registration errors, stale calls, cancellation and rate limits.
5) Keep the UI fully usable for clients without WebMCP.

**What good looks like:** Registered tools behave as described in the tested client, and clients without support still have a working UI. Not having WebMCP isn't a failure.

**Pitfalls & limits:** Don't claim adoption rates, universal support or fixed launch dates without current primary evidence.

**What the sources say:** WEBMCP: a Draft Community Group Report (4 Dec 2026), not a W3C Standard; imperative API through document.modelContext. CHROME_SCORE: Lighthouse WebMCP audits need the WebMCP origin trial and Chrome 150+. WEBMCP_BP: tool lifecycle, parity with the UI, stale state, final actions and cancellation.

**Source IDs:** WEBMCP, WEBMCP_BP, CHROME_SCORE, UX

**Tools & resources:**
• WebMCP draft: https://webmachinelearning.github.io/webmcp/
• Chrome origin trials: https://developer.chrome.com/origintrials/
• web.dev agent-friendly guide: https://web.dev/articles/ai-agent-site-ux
• Related tests in the Task tests tab

**Related task tests:** PT25, PT26

### I06 · Make tools do what their descriptions say

- **Priority:** P0 · **Requirement basis:** Protocol spec (if implemented) · **Typical owner:** Engineering / Product
- **Applies when:** Tools or APIs offered to agents

**Why it matters:** Agents choose tools from their descriptions. A tool described as 'check availability' that actually reserves stock, or that hides a card charge, causes real harm.

**What to assess:** Document inputs, side effects, preparing versus completing an action and error states. Compare descriptions with controlled execution.

**How to check:**
Document inputs, prerequisites, output state and side effects. Distinguish starting a flow from completing it. Test valid, invalid and stale inputs. Compare equivalent UI and tool actions under the same account and authority. Enforce rules in application code and return errors that allow correction without duplicate effects.

**What good looks like:** No sampled tool hides an action that buys, books, submits or changes data or misstates its side effects.

**Pitfalls & limits:** Descriptions help selection; enforce actual limits in application code.

**What the sources say:** MCP: tool descriptions, input schemas, errors and guidance on making tool behaviour clear. WEBMCP_BP: distinguish starting a flow from completing it.

**Source IDs:** MCP, WEBMCP_BP

**Tools & resources:**
• MCP Inspector: https://modelcontextprotocol.io/docs/tools/inspector
• Postman / contract tests

**Related task tests:** PT25, PT26

### I07 · Block hidden instructions and limit what agents can do

- **Priority:** P0 · **Requirement basis:** Security practice · **Typical owner:** Security / Engineering
- **Applies when:** Agent integrations handling untrusted content

**Why it matters:** Any text an agent reads (reviews, product descriptions, uploaded files, tool outputs) can contain instructions that try to hijack it. Your integration must stay safe even when the model is fooled.

**What to assess:** Test authorized adversarial cases in retrieved text, uploads and tool outputs. Enforce least privilege, data boundaries and user approval for actions that buy, book, submit or change data.

**How to check:**
1) With authorization, build test cases that inject instructions via reviews, product descriptions, uploads, retrieved pages and tool outputs.
2) Run them against your agent/tool integration.
3) Check no case expands permissions, leaks data or triggers an action; enforce least privilege and confirmation outside the model.
4) Record residual risks.

**What good looks like:** The documented test suite causes no unauthorized access, disclosure or business action; residual risks are recorded.

**Pitfalls & limits:** Passing sampled tests does not prove immunity. OWASP is risk guidance, not a certification or universal conformance standard.

**What the sources say:** OWASP (LLM01 prompt injection: risks and mitigations such as privilege control and human approval); MCPSEC.

**Source IDs:** MCPSEC, OWASP

**Tools & resources:**
• OWASP LLM01: https://genai.owasp.org/llmrisk/llm01-prompt-injection/
• Red-teaming tools: promptfoo (https://www.promptfoo.dev), garak (https://github.com/NVIDIA/garak)

**Related task tests:** PT21

### I08 · Decide on an app or tool integration based on evidence

- **Priority:** Conditional · **Requirement basis:** Practitioner practice · **Typical owner:** Product / Partnerships
- **Applies when:** Brands with justified assistant-native use cases

**Why it matters:** Assistant-native apps and branded agents (such as ChatGPT apps or Google's Business Agent) can serve repeat tasks well, but they cost effort to build and maintain. Build them on evidence of customer demand.

**What to assess:** Compare customer value, supported capabilities, distribution, onboarding, maintenance and conversion with the existing web journey. Pilot only a justified path.

**How to check:**
1) List repeat tasks (reorder, booking changes, order status, support).
2) Compare a web journey vs an assistant-native app (ChatGPT app) or Google Business Agent on value, availability in your markets, build/maintenance cost and measurement.
3) Decide go/no-go with a target task and success metric; pilot one path if justified.

**What good looks like:** A documented decision, and if pursued, a validated pilot that completes a useful task.

**Pitfalls & limits:** An app listing or endpoint does not guarantee discovery or recommendation. Recheck current platform availability before naming specific features.

**What the sources say:** GOOG (consider Business Agent, a conversational experience for your brand); DISCOVERY (apps such as Walmart's offer a deeper optional experience).

**Source IDs:** DISCOVERY, GOOG

**Tools & resources:**
• OpenAI Apps SDK docs: https://developers.openai.com/apps-sdk
• Google Business Profile / Merchant Center (Business Agent where offered)

**Related task tests:** PT13

## Layer 8. Measurement

### M01 · Use available AI visibility reports within their limits

- **Priority:** P1 · **Requirement basis:** Platform guidance · **Typical owner:** SEO / Analytics
- **Applies when:** Sites with relevant first-party report access

**Why it matters:** First-party reports are the only data that comes directly from the platforms. They are incomplete, but they show which pages earn AI visibility and clicks.

**What to assess:** Review Search Console's Generative AI performance report and Insights, and Bing Webmaster Tools' AI Performance. Record dimensions, periods and gaps.

**How to check:**
1) In Search Console, open the Generative AI performance report (Search, and Discover if relevant) and review impressions, clicks and average CTR by page, country, device and date. Clicks and average CTR were added on 1 Dec 2026. Check the date range the report or API returns before choosing comparison periods: Google provides this data back to 18 May 2026.
2) If the query-groups card is available in your property's Insights report, review group impressions and the impression-share ranges shown for eligible groups. It's rolling out gradually, so a missing card isn't an error.
3) In Bing Webmaster Tools > AI Performance, export citations, cited pages and grounding queries, and use the grounding-query-to-page mapping.
4) Compare Search Console results with analytics sessions and conversions by landing page and date. Label this as an aggregate comparison: it can't show which conversion followed a generative AI click.
5) Document what isn't covered (e.g. the Gemini app, ChatGPT, Perplexity, Claude).

**What good looks like:** AI visibility metrics are reported with their platform, unit, coverage and limits. Uncovered platforms are marked unknown, not estimated.

**Pitfalls & limits:** Impressions and citations aren't visits. Don't assume the release date is the start of the data: clicks were added to the reports on 1 Dec 2026, but Google provides them back to 18 May 2026. Check the available range before choosing comparison periods. A missing query-groups card is compatible with the gradual rollout. Bing grounding queries are a sample of the phrases the AI used to retrieve content, not users' own prompts. No first-party report covers every AI platform.

**What the sources say:** GREPORT / GSC_DEC: the Generative AI performance reports launched on 3 Jun 2026 and reached all sites on 31 Aug 2026. On 1 Dec 2026 Google added clicks and average CTR (Search and Discover), with data back to 18 May 2026, and on 9 Dec 2026 the same data to the Search Console API; and began rolling out query groups with impression-share ranges in Insights. The reports exclude Search Labs and the Gemini app and have the standard 1,000-row table limit. BREPORT (public preview since 10 Feb 2026): total citations, average cited pages, grounding queries (a sample of the key phrases the AI used to retrieve content) and page-level citations across Copilot, AI summaries in Bing and select partners. BAIP2: query-to-page mapping since Mar 2026.

**Source IDs:** GREPORT, GSC_DEC, GAIF, BREPORT, BAIP2

**Shared measurement definitions:** Measurement P-11, P-12 (Google AI features and Bing AI Performance) in the AI Search Measurement Framework (https://checklists.seofomo.co/measurement/)

**Tools & resources:**
• Search Console > Performance > Generative AI: https://support.google.com/webmasters/answer/16984139
• Search Console > Insights (query groups, where available)
• Bing Webmaster Tools > AI Performance: https://www.bing.com/webmasters
• Your analytics, compared by landing page and date

### M02 · Separate AI referrals, bot visits and suspected agent visits

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** Analytics / SEO
- **Applies when:** Sites with analytics or server logs

**Why it matters:** AI traffic arrives in several forms: referral visits, crawler hits, user-triggered fetches and browser agents. Mixing them inflates or hides real demand.

**What to assess:** Use actual referrers, tagged links and provider-supported traffic verification. Keep confirmed, suspected and unknown activity separate.

**How to check:**
1) Inspect observed referrers, source/medium and campaign tags; define an AI-referral channel from actual evidence.
2) Test sample referral links and record whether tags such as utm_source are present; do not require or assume a universal tag.
3) Classify server/CDN traffic using current provider-supported verification.
4) Report observed referrals, verified agents, suspected agent activity and unknowns separately; allow mixed human/agent sessions.

**What good looks like:** Observed AI referrals/conversions and verified agent hits have documented classification rules and remain distinct.

**Pitfalls & limits:** Do not assume every AI visit includes a UTM or an identifiable user-agent. Human and agent activity can share a session.

**What the sources say:** OABOTS, PERP, GAGENT, ANTH and ANTHB support identity verification. Attribution is a practitioner method: not every visit has an identifiable referrer, campaign tag or agent token.

**Source IDs:** OABOTS, ANTH, ANTHB, PERP, GAGENT

**Shared measurement definitions:** Measurement C-01 (identifiable AI-referred sessions; keep agent and bot classifications separate here) in the AI Search Measurement Framework (https://checklists.seofomo.co/measurement/)

**Tools & resources:**
• GA4 Admin > Data display > Channel groups
• Screaming Frog Log File Analyser or your log platform (BigQuery, Splunk, Datadog)
• Provider IP JSON files (see A04)

### M03 · Run repeatable AI visibility tests

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** SEO / Analytics
- **Applies when:** Sites assessing discovery and selection

**Why it matters:** AI answers vary from run to run. Without a repeatable benchmark you can't tell whether visibility changed or the answers just varied.

**What to assess:** Run a reproducible discovery benchmark separately from page execution.

**How to check:**
1) Write a prompt set per priority task (for example 20-50 prompts) covering informational, comparison and transactional intent, phrased the way customers ask.
2) Fix the conditions: platforms, market and location, language, logged-in state, date.
3) Run each prompt a pre-declared number of times, because answers vary.
4) Record presence, recommendation, position, cited URLs, and whether the recommendation actually fits the constraints.
5) Report with sample size and variability, and repeat on a schedule.

**What good looks like:** Repeated observations record presence, recommendation, citation and suitability for a declared sample under recorded conditions.

**Pitfalls & limits:** This measures the sampled tasks and conditions, not total market share. Random variation between runs and changes in the platform limit claims about what caused a change.

**What the sources say:** Practitioner method. AI answers are non-deterministic and platforms change, which limits comparisons over time.

**Source IDs:** 

**Shared measurement definitions:** Measurement SET-03 to SET-06 and P-01 to P-05 (prompt library, competitor set, collection rules and scoring guide, plus the Presence metrics) in the AI Search Measurement Framework (https://checklists.seofomo.co/measurement/)

**Tools & resources:**
• AI visibility trackers (e.g. Semrush AI Toolkit, Ahrefs Brand Radar, Profound, Peec AI) or a manual protocol
• A prompt log with fixed conditions
• Related tests in the Task tests tab

### M04 · Check that AI answers get your facts and conditions right

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** SEO / Product
- **Applies when:** Sites assessing generated answers

**Why it matters:** Being mentioned isn't enough if the answer gets your price, features or availability wrong. Accuracy errors cost conversions and create support load.

**What to assess:** Compare answers with official records for the correct market, variant and time. Record errors and unsupported assertions separately.

**How to check:**
1) From M03 runs, extract every factual claim about you (price, features, availability, limits).
2) Compare each with the official record for that market and date.
3) Classify: correct, wrong, outdated, unsupported, or cited source doesn't support it.
4) Investigate likely causes (owned content, third-party source, feed); leave the cause as unknown where the evidence doesn't show it.

**What good looks like:** Each sampled claim has a comparison source, timestamp and classification; error causes are routed to owners.

**Pitfalls & limits:** A citation may not support the associated claim. Mention accuracy and recommendation suitability are separate outcomes.

**What the sources say:** practitioner-defined method.

**Source IDs:** 

**Shared measurement definitions:** Measurement P-05 (significant factual error rate; keep the claim-level diagnosis here) in the AI Search Measurement Framework (https://checklists.seofomo.co/measurement/)

**Tools & resources:**
• Spreadsheet log with claim / source / verdict columns
• Link each error to E02 (third-party) or C04/S05 (own data) checks

### M05 · Measure whether agents complete tasks and recover from errors

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** Analytics / Engineering
- **Applies when:** Interactive journeys

**Why it matters:** This is the closest measure of whether agents can actually get things done on your site: the agentic equivalent of conversion testing.

**What to assess:** Run predefined tasks with target agents, with the success point defined before running, and classify outcomes against independently established facts.

**How to check:**
1) Pick priority tasks and define success precisely before running (e.g. 'correct variant in cart at the correct total', not 'reached checkout'). Define the reported rate and its exclusions before testing too, for example: verified task completion rate = runs reaching the predefined successful endpoint ÷ in-scope attempted runs.
2) Establish the correct answer independently.
3) Run each task with target agents in clean sessions with fixed time and step limits, saving a record of each run.
4) Record two separate fields for each run. Task outcome: verified completion, correct no-match, incomplete or unknown. Execution mode: autonomous, expected human approval, unexpected assistance or blocked. Use the Failure types tab for causes and the Task Run Log tab to record runs.
5) Assign causes only with evidence, separating site defects from agent limits.

**What good looks like:** Outcome evidence verifies the declared end point. Purchase claims need matching backend evidence. Unknowns, blocks, assistance and exclusions are disclosed.

**Pitfalls & limits:** Do not silently count missing backend evidence as success. Report blocked and unknown runs alongside the rate and disclose any exclusions. Report correct no-match separately, or state in advance when it satisfies the task; avoid one 'agent success' percentage that mixes purchasing, research, correct rejection and assisted completion. A successful retest shows the task now works under the tested conditions, not why it improved or what it earned: report what now works, the evidence, what remains untested and the business decision that follows. An unreproduced failure can remain unresolved rather than receive an invented cause.

**What the sources say:** Practitioner method. Related: UX and GOOG describe how browser agents read pages; neither defines a task-success metric.

**Source IDs:** UX, GOOG

**Shared measurement definitions:** Measurement C-04 (no shared metric: task completion is measured here; report it next to the commercial metrics) in the AI Search Measurement Framework (https://checklists.seofomo.co/measurement/)

**Tools & resources:**
• Browser agents available to you (record client, version, account state)
• Playwright for scripted comparisons: https://playwright.dev
• Task tests and Failure types tabs

**Related task tests:** PT12

### M06 · Don't present attributed conversions as proof of impact

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** Analytics / Operations
- **Applies when:** Sites assessing business impact

**Why it matters:** Leadership will ask what AI search is worth. Mixing citations, attributed sessions and modelled uplift overstates impact and erodes credibility.

**What to assess:** Track qualified leads, confirmed sales or bookings and reversals where attribution exists. For each result, answer three separate questions: did the outcome happen, how was its source assigned, and was it incremental?

**How to check:**
1) In analytics/CRM, tag conversions from the AI channel group (M02) and agent-completed orders.
2) Record three separate fields, because one order can be both backend-confirmed and attributed to AI: outcome (e.g. backend-confirmed order), source assignment (e.g. first identifiable AI referral) and incrementality (not established, or estimated with a stated study design).
3) For incrementality claims, use an appropriate experimental or quasi-experimental design and disclose assumptions, other factors that could explain the result, and uncertainty; a controlled before/after comparison is not automatically proof of impact.

**What good looks like:** Each reported result states whether it's backend-confirmed, which attribution rule assigned it to AI, and whether incrementality is not established or estimated with a stated study design.

**Pitfalls & limits:** Citations and crawler requests are not revenue. Attributed conversions alone do not prove incremental impact.

**What the sources say:** practitioner-defined method. Crawler hits and citations are not revenue.

**Source IDs:** 

**Shared measurement definitions:** Measurement C-04, C-10 (pipeline and revenue from identifiable AI referrals, and impact studies) in the AI Search Measurement Framework (https://checklists.seofomo.co/measurement/)

**Tools & resources:**
• GA4 conversions by channel group
• CRM source fields
• Experiment and impact-testing tools of your analytics stack

### M07 · Repeat relevant tests after changes

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** QA / Engineering
- **Applies when:** Sites maintaining agent readiness

**Why it matters:** Sites and AI platforms both change constantly. Retesting after releases catches regressions: a new pop-up or a JavaScript refactor can quietly break agent journeys.

**What to assess:** Repeat affected diagnostics and tasks after changes using recorded conditions; separate guided debugging from unassisted benchmarking.

**How to check:**
1) Keep baseline runs (M03-M05) with their recorded conditions.
2) After a site change, rerun the affected tests with the same setup.
3) Record what changed on the site and what may have changed on the platform side (model updates, new features).
4) Report the difference as an observation, not proof, unless the design controls for platform changes.

**What good looks like:** Retests link to baseline runs and to the change made, with changed conditions and alternative explanations disclosed.

**Pitfalls & limits:** Regression testing is a recommended operating practice; do not claim these changes are the most common cause of AI visibility loss without data.

**What the sources say:** Practitioner-defined test; no platform states this as a requirement.

**Source IDs:** 

**Tools & resources:**
• Release calendar / change log
• Playwright CI tests: https://playwright.dev
• Uptime/robots.txt change monitors (e.g. ContentKing / Conductor Website Monitoring, Little Warden)
• Related tests in the Task tests tab

## Layer 9. Governance & myths

### G01 · Label experiments and avoid invented requirements

- **Priority:** P1 · **Requirement basis:** Platform guidance · **Typical owner:** SEO lead
- **Applies when:** All sites

**Why it matters:** The field is full of tactics sold as 'required for AI'. Separating platform requirements from experiments protects budgets and credibility.

**What to assess:** Separate platform requirements from engineering recommendations and experiments. Require a stated hypothesis and outcome measure for optional tactics.

**How to check:**
1) List every 'AI optimization' item on the roadmap.
2) For each, record its source: platform requirement, platform recommendation, or experiment.
3) For experiments (llms.txt, Markdown copies, special schema, chunking), write a hypothesis, a control and a metric before building.

**What good looks like:** No item is presented as required without a current primary source; experiments have a hypothesis and metric.

**Pitfalls & limits:** Google does not require llms.txt, Markdown copies, special AI schema or artificial chunking. Other specific developer/agent workflows may still use these formats.

**What the sources say:** GOOG: Google Search doesn't use llms.txt or similar files (creating them for other services won't help or hurt Search), needs no special schema and doesn't require chunking. CHROME_SCORE: Chrome's experimental Lighthouse Agentic Browsing category does audit llms.txt and ard.json, but an audit isn't a Search ranking or inclusion requirement.

**Source IDs:** GOOG, CHROME_SCORE

**Tools & resources:**
• Google AI optimization guide: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
• Roadmap template with a 'source / evidence type' field

### G02 · Avoid deceptive manipulation

- **Priority:** P0 · **Requirement basis:** Platform requirement · **Typical owner:** SEO lead / Legal
- **Applies when:** Sites publishing content or agent tools

**Why it matters:** Hidden instructions to AI, fake reviews and mass-generated pages can bring short-lived gains, but they violate spam policies and erode trust with users and platforms.

**What to assess:** Review hidden instructions, fabricated evidence or reviews, paid-link handling and scaled low-value content. Assess actual purpose and implementation.

**How to check:**
1) Search templates and content for hidden text or instructions addressed to AI assistants, fabricated reviews or testimonials, unlabelled paid links and mass-generated near-duplicate pages.
2) Review each against Google's spam policies, Google's review snippet guidelines and Bing's Webmaster Guidelines, by purpose.
3) Remove violations and document the policy for writers and agencies.

**What good looks like:** Sampled content and tools contain no deceptive manipulation and comply with platform policies.

**Pitfalls & limits:** Legitimate tabs, accessible offscreen text and ordinary similar product pages are not inherently spam. Do not insert instructions aimed at overriding an agent’s user.

**What the sources say:** SPAM (updated 23 Nov 2026): spam includes attempts to manipulate generative AI responses in Google Search; policies cover hidden text and link abuse, link spam and scaled content abuse, including using generative AI to mass-produce pages without value. BING_GL: Bing's guidelines add 'Prompt Injection and AI Manipulation' and artificially engineered language aimed at AI citations. REVIEWSNIP: no fake or undisclosed incentivized reviews in review markup.

**Source IDs:** SPAM, BING_GL, REVIEWSNIP, GOOG

**Tools & resources:**
• Google spam policies: https://developers.google.com/search/docs/essentials/spam-policies
• Crawler search for hidden text patterns (display:none, white-on-white, 'AI assistant' phrases)

### G03 · Maintain a dated source and change log

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** SEO lead
- **Applies when:** All sites

**Why it matters:** Controls, protocols and reports in this area change monthly; several sources in this checklist changed during 2026. Undated advice becomes wrong advice.

**What to assess:** Assign an owner; recheck volatile controls, eligibility and protocols before publication/deployment and after relevant changes. Set a practical review schedule.

**How to check:**
1) Assign a source owner.
2) Reopen relevant volatile sources before using their current requirements; record the actual retrieval date, method and supported claim, not just a date stamp.
3) Distinguish directly verified, indexed-text-only, historical, secondary and unresolved sources.
4) Recheck after provider changes; if unavailable, disclose uncertainty and do not prescribe disputed requirements.

**What good looks like:** Every volatile row has a primary source with a review date and a next trigger.

**Pitfalls & limits:** A quarterly cadence is an internal choice, not an official standard. Documentation review is not evidence of site implementation.

**What the sources say:** practitioner-defined operating practice. Several sources here changed during 2026.

**Source IDs:** 

**Tools & resources:**
• Sources tab of this workbook
• Change-tracking on key docs (e.g. Visualping, or RSS from Google Search Central blog and Bing Webmaster blog)

### G04 · Decide and document your AI access and usage position

- **Priority:** P1 · **Requirement basis:** Practitioner practice · **Typical owner:** Legal / SEO / Leadership
- **Applies when:** All sites

**Why it matters:** Robots rules, AI answer controls, licensing and whether agents may transact for users are business decisions with revenue and legal impact. Without an agreed position, teams set them inconsistently.

**What to assess:** Agree with legal, content and commercial owners a written position on AI search inclusion, training use, user-triggered retrieval, agent transactions and any licensing. Map it to the controls in A02-A04 and the I checks.

**How to check:**
1) Bring together SEO, legal, product and commercial owners.
2) Decide per purpose: search and answer inclusion, model training, live retrieval for users, browser agents completing tasks, API and feed access.
3) Check your terms of service and robots.txt say the same thing. Note where any content licensing or paid crawl access applies.
4) Map each decision to its control and an owner, and review it when providers change their controls.

**What good looks like:** A dated, owned policy exists, and every sampled technical control matches it.

**Pitfalls & limits:** This checklist doesn't recommend a specific position; it checks that one exists and is applied consistently.

**What the sources say:** Practitioner governance practice. GCTRL, BING_PREF, OABOTS and ANTH show that inclusion and training controls are separate and differ by provider.

**Source IDs:** GCTRL, BING_PREF, OABOTS, ANTH

**Tools & resources:**
• robots.txt and terms of service
• 'AI agents & crawlers' tab
• A one-page policy owned by a named person
