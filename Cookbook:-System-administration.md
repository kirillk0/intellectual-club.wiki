## Recommended structure

- **A separate bot for every administered resource.** For safety — and for convenience: you click into the right bot and just say what you want, without explaining every time where the agent should and shouldn't go.
- **General instructions** ("you are a helpful assistant, etc") — a block, reused across the bots.
- **General tools** — web search, an agent environment.
- **Access to the resources to work with** — tools (ssh, outlet) or blocks (address + rules + secret).
- **Instructions for the specific resource or project** — blocks; if there are many, a knowledge library.

## The risk model

The key principle: **the agent should have the access it needs to do the job, and none of the access it doesn't.** This matters most when you hand the agent access to production systems or to your own computer.

We all understand and accept up front that in rare but real cases, the agent may break and delete everything. (If this happened too often, we wouldn't trust agents with this kind of work at all.)

Sitting there approving every action is not the answer; it doesn't work. First, it's exhausting. Second, you quickly lose vigilance and start approving everything on autopilot.

The reasonable compromise is to **limit the blast radius**: give the agent, within a given chat, access only to the systems it genuinely needs for the task. At the very least you'll know where to run to put out the fire if something goes wrong. And you have backups anyway, right?

For contrast: if you keep all your credentials in one pile — say, as agent skills available to the agent wholesale — then in the worst case the scale of the damage can be enormous.

**Prompt injection through untrusted content is still a real attack vector.** But still an unlikely one: if these attacks happened every day, we'd treat the risk differently. You usually can't cut the agent off from the internet — it wouldn't be able to do anything useful. But you can minimize the potential damage: an agent leaking one access token is far less bad than an agent leaking everything you own.

**The application gives you full traceability.** You see the model's thinking (when the provider returns it) and every tool call with its arguments and results. You don't need to read all of it, of course, but it's worth glancing at: the signs of misbehaviour may be pretty obvious.

## Ways to organize access

- **The native SSH tool** — usually the most convenient way to reach a system that is already exposed to the internet.
- **The desktop shell outlet** — usually the most convenient way to reach the user's own computer (regardless of where the application server itself is running).
- **Through the agent environment.** If the agent has a container or a VM, it can reach any application through its API or even through a headless browser. Such access is conveniently packaged as a knowledge block: the address, an API guide, and a bound secret. If the API is common knowledge (GitHub, the popular clouds), don't write verbose slop-skills about it: the model walready knows how to use it.
- **MCP.** Many services now expose an administration interface over MCP. If an agent environment is available, MCP is usually more complicated and no better than letting the agent hit the API directly: the quality of MCP bridges is often decidedly mediocre. But if no agent environment is available, MCP may be the only option. And if the agent only needs simple operations against a single system, MCP may be easier than running an agent environment just for that.

Only the access needed for the task should be in the chat's context. Beyond "one bot per resource," tools and blocks can be attached directly to a chat — or you can combine both approaches.

## The agent environment and production are different things

Giving the agent a VM or a container (or a whole Mac mini) where it can do whatever it wants is usually a good idea. The agent immediately gains code execution, API access, the ability to work with the user's documents, and much more. If it wrecks the place — just recreate the environment; it's a non-issue.

If the agent has access to a production system where it could technically do all of that too, it still makes sense to give it a separate agent environment. And perhaps spell it out in the instructions: here you can do whatever you like and make any mess you want; elsewhere — do not.

Using your own computer as the agent environment is a borderline case. It's very convenient and simple: start the desktop outlet and you're done. If you're brave, you can do this: serious damage is still fairly unlikely — but no longer *extremely* unlikely. It's better to find a way to give the agent its own container, and connect your computer through the outlet only for tasks that genuinely need to happen on it.

For details, see the Agent Environment Guide.
