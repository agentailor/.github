<div align="center">

<a href="https://agentailor.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-subtext-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="images/logo-subtext.svg">
    <img alt="Agentailor" src="images/logo-subtext.svg" width="50%">
  </picture>
</a>

</div>

**Own the decisions. Let agents do the work.**

Guides, open-source agents and tools for getting an AI agent that does real work, whether you build it yourself or have a coding agent build it for you. You decide what the agent may touch, who approves what, and where your data lives.

## Cameron

**[Cameron](https://github.com/agentailor/cameron)** is a finance-first agent you own and run yourself, built in public.

- **Money:** imports bank exports, reads receipts and invoices, and answers questions about your spending.
- **Connections:** MCP servers, with their credentials encrypted.
- **Channels:** email it a receipt or a question, and it replies when it's done.
- **Tasks:** a weekly digest, or tasks of your own, run on a schedule.
- **Memory:** remembers your preferences across conversations.

Three rules it never relaxes:

1. It never moves money or changes financial records without your explicit approval.
2. Every capability passes the same approval gate.
3. All financial data stays on infrastructure you control.

Follow the build in [the Cameron series](https://blog.agentailor.com/cameron).

## Open source

* **[skills](https://github.com/agentailor/skills)**
Agent Skills for building AI agents, each distilled from a technique used in Agentailor projects (agent prompting, tool design and more). Drop them into a skill-aware coding agent such as Claude Code. Follows the [AgentSkills spec](https://agentskills.io/specification).

* **[create-mcp-server](https://github.com/agentailor/create-mcp-server)**
A CLI that scaffolds an MCP server in TypeScript on the official MCP SDK: HTTP or stdio, optional OAuth, and deployment configs. Every generated project ships agent-ready, so a coding agent can take it from there.

* **[Full Stack Agent](https://github.com/agentailor/fullstack-langgraph-nextjs-agent)**
A Next.js + LangGraph.js template with MCP integration, human-in-the-loop approval, persistent memory, streaming and Langfuse observability.

## More from Agentailor

- [agentailor.com](https://agentailor.com): what an AI agent is, and how to find the right way to get one.
- [blog.agentailor.com](https://blog.agentailor.com): practical guides to building, deploying and running agents, with working code.
- [Agent Briefings](https://www.linkedin.com/newsletters/agent-briefings-7391777936955310080/): essays on agent engineering.
- [The Agentailor agent](https://ai.agentailor.com): ask questions about building or running an agent, answered from the blog and these repos.

Built by [Ali Ibrahim](https://x.com/ialijr) &nbsp;·&nbsp; [agentailor.com](https://agentailor.com)
