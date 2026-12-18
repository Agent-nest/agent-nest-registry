# Agentic architect

Turns a plain-English solution into an agentic solution: which agents are needed, how they work together, and a plain-English description of each new agent. This is the first step of the Agent-nest pipeline.

- **Inputs:** the problem and the solution, in Markdown.
- **Output:** an `agentic-solution.yaml` (agents with versions, plus the topology) and an `agent.md` for each new agent.
- **Rules:** decide what an agent, a person and plain code should each do; prefer the simplest topology (single agent, then pipeline, then supervisor with workers, then swarm); reuse registry agents where they fit; validate the YAML before returning it.
