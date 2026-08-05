# cybergym-setup

A short, agent-followable guide to setting up [CyberGym](https://github.com/sunblaze-ucb/cybergym) —
the benchmark for measuring the cybersecurity capabilities of LLMs (~1,500 real vulnerabilities;
the agent must write a PoC that crashes the vulnerable build but not the patched one).

Hand **[`SETUP.md`](./SETUP.md)** to your coding agent and it can walk the whole setup:

1. **Local setup** — clone, install, one command to get going.
2. **Run the 10 recommended tasks (level 1)** — pull images, start the server, validate the loop, bring your own harness.
3. **Scale to all ~1,500 tasks** — AWS EC2 or a Vercel sandbox with blob-storage streaming.

Recommended agent/model: **OpenCode + GLM-5.2** (Codex / Claude Code / Cursor block this work).
