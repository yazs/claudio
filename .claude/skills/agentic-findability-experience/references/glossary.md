# Glossary

Plain explanations of the technical terms used in this checklist. Use these plain terms when you report to the user.

- **Grounding:** When an AI system looks up web pages to base its answer on, and often cites them. Bing and Google use the term for the pages behind AI answers.
- **Query fan-out:** An AI search feature splits one question into several related searches and combines the results.
- **Supporting link:** A link shown in or next to an AI answer (such as AI Overviews or AI Mode) to the page it drew on.
- **Crawler, user-triggered fetcher and browser agent:** Crawlers visit pages on a schedule to build an index or collect training data. User-triggered fetchers load a page because someone asked a question. Browser agents operate a page (click, type, navigate) on someone's behalf.
- **robots.txt token:** The name a provider asks you to use in robots.txt to control a crawler or a use of your content, such as OAI-SearchBot or Google-Extended. Some tokens aren't separate crawlers.
- **Snippet controls:** Directives that limit what can be quoted from a page: nosnippet and max-snippet (in robots meta tags or X-Robots-Tag headers) and the data-nosnippet attribute on page elements.
- **Entity:** A thing search engines and AI systems recognise and keep facts about, such as your company, a product or a person.
- **Structured data (schema):** Code in the page, usually JSON-LD using schema.org, that describes its content (products, prices, reviews, organization) in a standard format. It must match what the page shows.
- **Canonical URL:** The URL you mark as the main version of a page when similar versions exist.
- **DOM:** The live structure of a page in the browser after scripts run. Agents read it, so content added by JavaScript may appear here but not in the raw HTML.
- **Accessibility tree:** The browser's simplified map of a page for assistive technology: each element's name, role (button, link, field) and state. Many agents read it to understand and operate pages.
- **Final step:** The point where an action becomes real: a purchase, booking, form submission or account change.
- **Source of truth / system of record:** The place that holds the correct, current value of a fact, such as your product database, order system or CRM. Pages, feeds and answers are compared against it.
- **Idempotency key:** A unique ID sent with a request so that, if it's retried after a timeout, the server performs the action only once. Agentic checkout protocols require it.
- **Permission scopes:** The specific permissions an app or agent is granted, such as 'read orders' but not 'issue refunds'.
- **Prompt injection:** Hidden or untrusted text that tries to give instructions to an AI agent, for example in a page, review or file.
- **MCP (Model Context Protocol):** An open protocol that lets AI apps connect to tools and data through servers you provide.
- **WebMCP:** A draft web standard that lets a web page offer tools directly to an AI agent running in the browser.
- **ACP and UCP:** Agentic Commerce Protocol (OpenAI and Stripe) and Universal Commerce Protocol (used by Google): specifications for letting AI agents complete checkout with merchants.
- **Product feed:** A file or data connection that sends product details (price, stock, variants) to a platform such as Google Merchant Center or ChatGPT.
- **Attributed conversion:** A conversion your analytics credits to a source, such as an AI referral. It shows association, not proof that the source caused it.
- **P0, P1 and Conditional:** P0: foundational checks to do first. P1: important checks once P0 is in place. Conditional: applies only if you use the feature (such as a feed, protocol or app).
