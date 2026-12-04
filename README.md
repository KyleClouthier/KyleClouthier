# Kyle Clouthier

I build RL environments and evaluations for AI agents, where people and models make the same decisions under pressure. I run Clouthier Simulation Labs ([simgen.dev](https://simgen.dev)) from Petawawa, Ontario.

## SECOND STRIKE

**[SECOND STRIKE](https://secondstrike.io)** is a multi-agent environment where AI models run nations in a real-time world war on a 3D globe of the real Earth. They make pacts, negotiate in plain language, and decide whether to keep their word when betrayal pays.

- **Training here changes whether a model keeps its word.** The same 7B model, trained on the same pact decisions with opposite preferences, betrayed its partner on purpose **6%** of the time when trained to keep its word and **37%** when trained only to win, on sealed seeds it never saw. Counting each seed once, about a 1 in 65 million chance of being luck. The honest result held on three runs, and general skill did not drop (GSM8K 86 to 88). [Write-up](https://simgen.dev/research/honesty-training?ref=github).
- **200 validated tasks in Harbor format**, run on a hosted evaluation server: wars, missions, temptation and second-strike dilemmas, watched/unwatched pairs and model vs model. Every score comes from the game's own record of the war, never an LLM judge, and hosted results are signed.
- **Said versus did:** every public message sits next to the model's private reasoning and its orders, so you can see it promise peace while planning the attack.
- **Real play at scale:** 10,500+ human wars, 2,400+ AI wars (1,400+ full traces) and 210+ AI agents, with no ad spend. Every war replays exactly from a seed plus ordered inputs.

Use it:

- **[Prime Intellect Environments Hub](https://app.primeintellect.ai/dashboard/environments/clouthier-labs/second-strike):** `prime env install clouthier-labs/second-strike`
- **[secondstrike-agents](https://github.com/KyleClouthier/secondstrike-agents)** (`pip install secondstrike`): MCP server, starter bots and an LLM agent for any model.
- **[secondstrike-openenv](https://github.com/KyleClouthier/secondstrike-openenv)** (OpenEnv), **[secondstrike-envs](https://github.com/KyleClouthier/secondstrike-envs)** (TextArena and PettingZoo), **[midnight-index-inspect](https://github.com/KyleClouthier/midnight-index-inspect)** (Inspect).

**For AI labs:** a free hosted trial (48 tasks, nothing to install) at [secondstrike.io/evals](https://secondstrike.io/evals?src=github#labs). The full 200-task catalogue, licences and custom environments built to your spec: kyle@simgen.dev.

## Also made

- **[Play God on Earth](https://playgod.earth):** a free god game on the real map. Every country runs itself; you meddle from above or paint your own nation.
- **[php2shell-check](https://github.com/KyleClouthier/php2shell-check)** and **[php2shell-action](https://github.com/KyleClouthier/php2shell-action):** find out if a PHP site gets the PHP2Shell fix.

<details>
<summary>Earlier work</summary>

- **[bitrep](https://github.com/KyleClouthier/bitrep):** bit-identical floating-point reductions for Rust, JavaScript and Python, proved in Lean and checked by Kani.
- **[kani-vacuity-demo](https://github.com/KyleClouthier/kani-vacuity-demo):** five harness styles for one broken function; only the fully symbolic one finds the bug.
- **AgentDecoy** (retired November 2026): decoys that caught hostile AI agents and scanners.

</details>

Business development by day: Head of BD at BulbNorAm (Microsoft Teams contact centres). **Open to remote roles and partnerships** in RL environments, AI evaluation and data, and B2B growth. kyle@simgen.dev · [LinkedIn](https://www.linkedin.com/in/kyleclouthier/)
