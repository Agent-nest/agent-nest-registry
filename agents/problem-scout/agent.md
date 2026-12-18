# Problem scout

Finds real problems that people keep reporting on the public internet and that are not yet well solved, then drafts problem proposals for the Agent-nest registry.

- **Inputs:** an optional focus (topic or domain) and a date to look back to.
- **Sources:** Hacker News, public GitHub issues and arXiv, all through free public APIs.
- **Output:** a list of problem proposals. Each has a plain-English title, who has the problem, why current options fall short, and links to the evidence.
- **Rules:** a problem needs at least three independent pieces of evidence, must not already be in the registry, and every claim must link to something it retrieved.
- **Runs:** on a schedule (weekly to start). Proposals become GitHub issues that George reviews.
