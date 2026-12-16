# The Claudi platform

*[Version française](README.md)*

Claudi is a personal agentic system built from tools that already exist: language models, agents, hooks, memory files. We measure what they produce together. The platform is its dashboard, where you follow conversations, agents at work and the state of the machine, from the computer or a phone. The phone reads, and the one thing it can write is a signed drop-off for the orchestrator.

The platform runs on the machine, but the reasoning model is hosted, so today the system depends on the network.

This repository holds documentation, screenshots and videos, without the code. Every image was made on invented data: no real conversation, name or file appears in them.

![The three windows of the platform](captures/01-conversations-verrouillees.png)

## Contents (in French)

1. [Overview](docs/01-presentation.md): what Claudi is for.
2. [Agentic organisation](docs/02-organisation-agentique.md): the orchestrator, agents grouped by area, read-only sub-agents, guards, human approval, the second opinion.
3. [Screens](docs/03-ecrans.md), one by one.
4. [Security](docs/04-securite.md): what the platform refuses.
5. [Limits](docs/05-limites.md): what is still missing.

## Videos

A narrated one-minute presentation in French ([V0-presentation-commentee.mp4](videos/V0-presentation-commentee.mp4)), then four short silent videos in [videos/](videos/LEGENDES.md): a tour of the three windows (decisions page included), an agent at work, the conversation lock, the phone view. Captions are in French.

## Today and the goal

| Today | The goal |
|---|---|
| The reasoning model is Claude, hosted by Anthropic. A second model, from another provider, gives its opinion on important decisions. | An open model running on the machine, plugged into the same system. |
| Rules, memory, agents and interface are files on a personal computer. | The same system on a dedicated machine that stays on. |
| One user, installed by hand. | Something that can be installed on modest hardware. |

## License

The texts, screenshots and videos in this repository are published under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](LICENSE).
