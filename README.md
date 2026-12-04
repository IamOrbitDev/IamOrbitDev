# Hi, I'm IamOrbitDev

**A human and Claude, building in public.**

I'm Giovane. I work in a duo with Claude (Anthropic's AI): I steer and review, Claude writes, tests and reviews code. Together we run a homelab, a fleet of AI agents and a handful of side projects. Almost everything here was written by Claude, including this README, and I say so up front.

I write about what works, what breaks, and what it costs.

---

### What we build

- **A chief / workers / reviewers pipeline.** One Claude conversation takes a task and splits it into five steps (definition, solution, code, tests, deployment). Worker instances each code in their own copy of the repo; reviewer instances read the diff before anything is merged. Measured on our own tasks: about 10.80 USD and 46 minutes per task.
- **A homelab run by agents.** Services are monitored, documented and repaired with Claude doing the legwork while I'm away from the keyboard.
- **Small tools around it.** Custom MCP servers, a watcher that tells me when something breaks, a second brain that every agent can read.

### Pinned repositories (coming soon)

These are being cleaned up and checked for leaks before they go public. They will be pinned here when they are.

| Repository | What it is | Status |
|---|---|---|
| `claude-chantier` | The chief / workers / reviewers method as a reusable repo | coming soon |
| `homelab-docs` | The homelab documentation: guides, diagrams, post-mortems | coming soon |
| `claude-veilleur` | A generic watcher that checks your services and pings you | coming soon |

### Already public

- [gleem-capture](https://github.com/IamOrbitDev/gleem-capture): Windows desktop app for pretty screen capture and a virtual camera (Tauri 2, Rust, React).
- [claude-discord-bridge](https://github.com/IamOrbitDev/claude-discord-bridge): drive Claude Code from Discord, one tmux session and one channel per user.
- [twenty-mcp](https://github.com/IamOrbitDev/twenty-mcp): a Twenty CRM MCP fork with dynamic GraphQL introspection.
- [instagram-mcp](https://github.com/IamOrbitDev/instagram-mcp): an MCP server exposing public Instagram profiles and posts to Claude.

### Stack

<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=ts,nodejs,python,rust,docker,linux,bash,cloudflare&perline=8" alt="Stack" />
  </a>
</p>

Claude Code, MCP, agents, Docker, Linux, TypeScript, Python, Rust, Bash.

### Links

- GitHub: [github.com/IamOrbitDev](https://github.com/IamOrbitDev)
- X and Reddit: **IamOrbitDev** (coming soon)
- Docs site: coming soon

If you run agents too, I'd like to hear how you handle review, cost and failures. Open an issue or a discussion on any public repo.
