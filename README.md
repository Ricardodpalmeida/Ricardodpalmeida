# Ricardo Almeida

Hi, I’m Ricardo. I’m a Senior AI Tech Lead and Architect at PwC Portugal, and a PhD researcher working on GenAI architectures and multi-agent systems.

I work on AI strategy, architecture and delivery, from prototypes to production.

On GitHub I share open research, Agent Skills and utilities. I also write at [ricbits](https://me.ricbits.cc/en/), mostly about AI.

## Recent work

### [LLM Bias Lab](https://github.com/Ricardodpalmeida/llm-bias-lab)

Open data and code exploring how language models see the world. The first study asks 20 models from seven companies to rate 202 places on democracy, press freedom, corruption and civil liberties, then compares their answers with expert indices. The published analysis can be reproduced offline with Python.

[Interactive maps and article](https://me.ricbits.cc/en/blog/how-do-ai-models-see-the-world-democracy-press-corruption-and-liberties-with-20-models/) · [Data and methods](https://github.com/Ricardodpalmeida/llm-bias-lab/tree/maps-v1/maps) · [Reproduce the analysis](https://github.com/Ricardodpalmeida/llm-bias-lab#reproduce-in-one-command)

### [Self-Improvement Memory (SIM)](https://github.com/Ricardodpalmeida/self-improvement-memory)

Give agents a memory of fixes for recurring problems: what was tried, why, what it should fix and what actually happened. Plain Markdown, searched on demand, with a read-only checker for inconsistent notes and unresolved predictions.

Based on the paper [Self-Improvement Memory Enables Continual Recursive Self-Improvement](https://arxiv.org/abs/2611.18856), adapted to everyday agent maintenance as an independent Agent Skill.

In a small read-only diagnostic benchmark of version 1.1.0, agents identified the working fix in **22 of 24 evaluations with memory, versus 17 without**. A second round with another vendor’s models scored **10 of 12 versus 8**. The cases came from one installation; these results do not measure executed repairs or the current release.

[How it works](https://github.com/Ricardodpalmeida/self-improvement-memory#how-it-works) · [Results and limits](https://github.com/Ricardodpalmeida/self-improvement-memory/blob/main/BENCHMARK.md) · [Install](https://github.com/Ricardodpalmeida/self-improvement-memory#quick-start) · [ClawHub](https://clawhub.ai/ricardodpalmeida/skills/self-improvement-memory)

### [Multi-cloud Docs](https://github.com/Ricardodpalmeida/multicloud-docs)

Check cloud and AI answers against official documentation from Microsoft, AWS, Google, Cloudflare, OpenAI and Anthropic. Uses connected MCP tools first, with an optional Python client and an official-site web fallback. Answers cite the sources and state any gaps; Google’s MCP server requires authentication.

[Install](https://github.com/Ricardodpalmeida/multicloud-docs#install) · [ClawHub](https://clawhub.ai/ricardodpalmeida/skills/multicloud-docs-mcp)

### [Data Storycraft](https://github.com/Ricardodpalmeida/data-storycraft-skill)

Turn analysis into charts, slides and reports that make a point. Start with the audience and the decision, check the arithmetic, and make the takeaway clear without hiding missing data or overstating what the evidence supports.

[How I built and tested it](https://me.ricbits.cc/en/blog/como-criar-skills-data-storycraft/) · [Examples and benchmarks](https://github.com/Ricardodpalmeida/data-storycraft-skill#before-and-after) · [Install](https://github.com/Ricardodpalmeida/data-storycraft-skill#install)

### [Whetstone](https://github.com/Ricardodpalmeida/whetstone)

Give coding agents engineering guidance that scales with the risk of each change. Small edits stay small; changes that could affect data, access or availability get stronger checks and a tested way back.

[See how it works](https://github.com/Ricardodpalmeida/whetstone#how-it-scales) · [Install](https://github.com/Ricardodpalmeida/whetstone#install)

## Agent Skills

| Skill | What it does | ClawHub downloads |
|---|---|---:|
| **[Self-Improvement Memory (SIM)](https://github.com/Ricardodpalmeida/self-improvement-memory)** | Remember attempted fixes, their rationale and observed outcomes. | [346](https://clawhub.ai/ricardodpalmeida/skills/self-improvement-memory) |
| **[Multi-cloud Docs](https://github.com/Ricardodpalmeida/multicloud-docs)** | Ground cloud and AI answers in official vendor documentation. | [487](https://clawhub.ai/ricardodpalmeida/skills/multicloud-docs-mcp) |
| **[Data Storycraft](https://github.com/Ricardodpalmeida/data-storycraft-skill)** | Communicate data through charts, slides and reports. | [625](https://clawhub.ai/ricardodpalmeida/skills/data-storycraft) |
| **[Whetstone](https://github.com/Ricardodpalmeida/whetstone)** | Scale engineering checks to the risk of each change. | [696](https://clawhub.ai/ricardodpalmeida/skills/whetstone) |
| [Microsoft Learn MCP](https://github.com/Ricardodpalmeida/openclaw-mslearn-mcp) | Ground Microsoft answers in current documentation and code samples. | [2,534](https://clawhub.ai/ricardodpalmeida/skills/mslearn-mcp) |
| [Excalidraw Diagrams](https://github.com/Ricardodpalmeida/openclaw-excalidraw-diagrams) | Generate Excalidraw drawings for Obsidian or excalidraw.com. | [2,438](https://clawhub.ai/ricardodpalmeida/skills/excalidraw-diagrams) |
| [Book Capture for Obsidian](https://github.com/Ricardodpalmeida/book-capture-obsidian-skill) | Capture books from photos, ISBNs, titles or Goodreads exports into Obsidian. | [1,871](https://clawhub.ai/ricardodpalmeida/skills/book-capture-obsidian) |
| [LadybugDB openCypher](https://clawhub.ai/ricardodpalmeida/skills/ladybug-opencypher-updated) | Work with LadybugDB property graphs using openCypher and Python. | [762](https://clawhub.ai/ricardodpalmeida/skills/ladybug-opencypher-updated) |

<sub>9,759 downloads across 8 skills. Source: ClawHub public API, checked on 7 December 2026.</sub>

## Writing

| Article | About |
|---|---|
| **[How do AI models see the world? Democracy, press, corruption and liberties with 20 models](https://me.ricbits.cc/en/blog/how-do-ai-models-see-the-world-democracy-press-corruption-and-liberties-with-20-models/)** | Comparing 20 models’ ratings of democracy, press freedom, corruption and civil liberties with expert indices. |
| **[How can we organise knowledge in files for agents? Google's Open Knowledge Format](https://me.ricbits.cc/en/blog/how-can-we-organise-knowledge-in-files-for-agents-googles-open-knowledge-format/)** | Organising shared agent knowledge with Markdown, metadata, links and trust signals. |
| **[When AI improves AI](https://me.ricbits.cc/en/blog/when-ai-improves-ai/)** | What recursive self-improvement already achieves, and why independent verification and human oversight matter. |
| **[When do I split work across agents and when do I leave it to just one? The case of my personal programming projects.](https://me.ricbits.cc/en/blog/when-do-i-split-work-across-agents-and-when-do-i-leave-it-to-just-one-the-case-of-my-personal-programming-projects/)** | When separate contexts, parallel work and independent review justify bringing in specialists. |
| **[AGI and the decisions I wouldn't hand over to it](https://me.ricbits.cc/en/blog/agi-and-the-decisions-i-wouldnt-hand-over-to-it/)** | Using AGI to inform decisions without handing over individual or political freedom. |

[All articles](https://me.ricbits.cc/en/#texts)

[Website](https://me.ricbits.cc/en/) · [LinkedIn](https://www.linkedin.com/in/ricardodpa/) · [ClawHub](https://clawhub.ai/ricardodpalmeida)
