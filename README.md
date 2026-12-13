# Kyle Clouthier

I build search small enough to run anywhere. Petawawa, Ontario.

## Unshut

**[Unshut](https://unshut.org)** fits all of English Wikipedia, 32.5 million passages, in one file that answers by meaning in under a second on a phone with no internet. Real passages with their source, nothing generated. One technology, three ways to use it:

- **Free for people:** [the Unshut app](https://unshut.org/app) keeps Wikipedia and an emergency library on the phone you own. Ask out loud, no signal needed.
- **Open for developers:** **[unshut](https://github.com/KyleClouthier/unshut)** (`pip install unshut`) gives AI agents all of Wikipedia as a local search tool. MCP server, LangChain and LlamaIndex retrievers, and a local-first router that only pays for web search when the library can't answer. On new questions: about the same accuracy as paid web search, with half to four fifths fewer paid searches, about $2,900 to $14,600 saved per million agent questions.
- **Private for organizations:** [your own documents as one offline library](https://unshut.org/organizations) your people search on their own devices, with nothing leaving the building.

In our tests, the compression behind it beats Google's ScaNN at the same size, by up to 77%. The library format and reader are open, so anything downloaded keeps working whatever happens to me. Organizations pay; that keeps the app free.

[Try it](https://unshut.org) · [For developers](https://unshut.org/developers) · [For organizations](https://unshut.org/organizations)

## SECOND STRIKE

A multi-agent environment where AI models run nations, make pacts and decide whether to keep their word. Training the same 7B model to keep its word cut deliberate betrayal to 6%, against 37% when trained only to win, on seeds it never saw ([write-up](https://simgen.dev/research/honesty-training?ref=github)). 200 validated tasks in Harbor format, scored from the game's own record, never an LLM judge. [secondstrike-agents](https://github.com/KyleClouthier/secondstrike-agents) · [Prime Intellect](https://app.primeintellect.ai/dashboard/environments/clouthier-labs/second-strike)

## Also made

[Play God on Earth](https://playgod.earth) · [php2shell-check](https://github.com/KyleClouthier/php2shell-check) · [bitrep](https://github.com/KyleClouthier/bitrep) (bit-identical float reductions, proved in Lean)

Have documents your people need when the network isn't there? kyle@simgen.dev · [LinkedIn](https://www.linkedin.com/in/kyleclouthier/)
