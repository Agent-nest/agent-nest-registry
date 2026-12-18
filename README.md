# Agent-nest registry

The catalog behind [Agent-nest](https://github.com/Agent-nest/agent-nest): real problems, plain-English solutions, the agents that implement them, and where those agents run.

```
problems/<problem>/problem.md
problems/<problem>/solutions/<solution>/solution.md
problems/<problem>/solutions/<solution>/agentic-solution.yaml
agents/<agent>/versions/<semver>/agent.md       plain-English description this version was built from
agents/<agent>/versions/<semver>/nest.yaml       Agent-nest layer (models, tests, runtime)
agents/<agent>/versions/<semver>/agentspec.yaml  Open Agent Spec core
agents/<agent>/versions/<semver>/implementations/<id>.yaml  links to implementations in their builders' repos
deployments/<deployment>.yaml
```

Each version folder pairs a plain-English description with the spec generated from it, and is immutable once tagged (`<agent>/v<semver>`).

## Contributing

Open an issue: a problem proposal, an agent request with the behaviour you'd like, a feature request, or a request to connect your implementation. Accepted requests are turned into pull requests by the maintainer. You can fork this repo at any time.

## Implementing an agent

Every agent version page on the site has a **Build it** prompt for each framework. Paste it into your coding assistant, build the agent in your own repository, tag a release, and open a "Connect an implementation" issue to list it here.

Content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
