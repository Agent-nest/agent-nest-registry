# Problem scout

Finds real problems that people keep reporting on the public internet and that are not yet well solved, then drafts problem proposals for the Agent-nest registry.

- **Inputs:** an optional focus (topic or domain) and a date to look back to.
- **Sources:**
    - Hacker News (Algolia API, free, no key): tech and startup pain points, Ask HN threads.
    - GitHub issues (REST search API, free): developer and tooling problems, with reactions as a demand signal.
    - Stack Exchange (free API, 170+ sites): technical and everyday problems; unanswered, highly voted questions signal unsolved ones. Content is CC BY-SA, so proposals credit the source.
    - Web search through an MCP server (Exa by default, swappable): forums, blogs, niche communities and review sites, including public Reddit threads it has indexed.
- **Not used directly:** the Reddit API (needs approval, restricts AI use, commercial use needs a contract) and the X API (expensive). arXiv and Bluesky can be added later.
- **Output:** a list of problem proposals. Each has a plain-English title, who has the problem, why current options fall short, and links to the evidence.
- **Rules:** a problem needs at least three independent pieces of evidence, must not already be in the registry, and every claim must link to something it retrieved.
- **Runs:** weekly to start, which fits inside Exa's free monthly credit. Proposals become GitHub issues that George reviews.
