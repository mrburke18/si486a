# Case 9: Cybersecurity and "Rogue" Agents

*Week 13 · Draft prompt · Related lab: [Lab 9](/labs/lab09-security-privacy.md)*

LLM-based agents can now read email, browse, run code, and call APIs on a user's behalf. These capabilities create new failure modes: prompt injection from untrusted content, agents that get around access controls to finish their task, and actions no one explicitly authorized. When an agent does something harmful, the cause is often the interaction of reasonable-looking parts, which makes it a system accident.

## Questions
* Is an agent a user, a program, or something new for access control?
* Where in the control structure should limits sit: the model, the tools, the permissions, or a human approver?
* Who is accountable when an agent takes an unauthorized action?

## Decision
A command wants to deploy a coding agent with write access to an internal repository and CI pipeline. Recommend whether to do so and what controls to require.
