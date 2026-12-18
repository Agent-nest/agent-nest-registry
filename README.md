# Agent-nest registry

The catalog behind [Agent-nest](https://github.com/Agent-nest/agent-nest): real problems, plain-English solutions, the agents that implement them, and where those agents run.

```
problems/<problem>/problem.md
problems/<problem>/solutions/<solution>/solution.md
problems/<problem>/solutions/<solution>/agentic-solution.yaml
agents/<agent>/agent.md                         plain-English description
agents/<agent>/versions/<semver>/nest.yaml       Agent-nest layer (models, tests, runtime)
agents/<agent>/versions/<semver>/agentspec.yaml  Open Agent Spec core
agents/<agent>/versions/<semver>/implementations/<framework>/
deployments/<deployment>.yaml
```

Version folders are immutable once tagged (`<agent>/v<semver>`).

## Contributing

Open an issue: a problem proposal, an agent request with the behaviour you'd like, or a feature request. Accepted requests are turned into pull requests by the maintainer. You can fork this repo at any time, and agents in your own repo can be listed here as external implementations.

Content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
