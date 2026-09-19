## Recommended structure

- **One bot per project**, if you have several.
- **General development instructions** — the equivalent of a global `AGENTS.md`: a block, reused across bots.
- **General tools** — web search, an agent environment.
- **Project-specific instructions** — the equivalent of a per-project `AGENTS.md`: a block.
- **Repository access** — a block with the address and rules plus a secret, or a tool.
- **Documentation and detailed project instructions** are better kept in the repository wiki than dragged into the app. All the more so if several people work on the project: the agent will read it on its own, and there's a single version for everyone.

## Honest positioning

Coding agents are probably the only class of AI applications that are genuinely well made today and need no conceptual improvement. Intellectual Club was never meant to compete with Claude Code or Cursor. If your main job is programming on your local machine, IC is unlikely to offer you anything better.

That said, the work can be done and there are scenarios where IC turns out to be more convenient.

## When a server-side autonomous agent beats local tools

The typical workflow looks something like this:

- the code lives in a repository;
- the deliverable is a PR;
- there is CI that will spin up a test instance;
- issues may be tracked in the same place;
- the tasks aren't too small, so that process overhead doesn't take longer than the coding (or the process overhead is unavoidable anyway);
- you don't write code by hand at all.

Corporate development very often works exactly like this. It lacks the dynamics of AI-era greenfield projects, where you make twenty commits a day and need a lot of tooling at hand to keep up the pace. You just write the agent a task — maybe even in the form "do issue #X" — and you need nothing further from it until it's done. Then you review the PR.

You need nothing on your computer. You don't even need a computer: all of this can perfectly well be driven from a phone.

A nice bonus: in plain chat mode you can ask such an agent questions about the system, and it will answer drawing not only on the documentation but on the code. A bot configured with read-only repository access is extremely useful not just to programmers, but even more so to operations staff and internal users. (Internal ones specifically: giving access to such a bot = giving access to the code.)

## Why not the off-the-shelf cloud coding agents

There are surprisingly few specialized systems implementing exactly this scenario, and their quality — technical and conceptual — is nowhere near as obvious as that of local agents:

- some are vendor-locked to a single model provider — if you want a choice of models, they're out;
- some are proprietary and cloud-only, which limits your control and isn't always acceptable;
- some just don't offer a pleasant enough UX, but that's a matter of taste.

And (in the author's subjective assessment) none of them has any obvious technical superiority over what you can casually put together in IC. If you're already using IC for other things, running your cloud coding workflows here will most likely be easier than standing up and learning yet another tool.

## The agent environment

For the agent to work with code properly, it needs a full-fledged environment. To test and debug, it will have to run the whole stack locally and possibly do heavy builds. Too little memory or too weak a CPU won't cut it.

- **A virtual machine is usually more convenient than a Docker container.** Some things are impossible or awkward inside a container: docker-in-docker, driver debugging, traffic sniffing, managing VPN connections, and so on.
- **Renting a separate VPS** — separate from the one running the application itself — is usually the simplest and most convenient option.
- **Several parallel tasks in one environment is usually fine.** Agents are good at working without stepping on each other. Sharing one environment between different *users*, on the other hand, seems highly dubious both for reliability and for security; we wouldn't do it.
- **Don't bother pre-installing tools** — the agent will install whatever it needs.

For details, see the Agent Environment Guide.

## Repository access

For GitHub or GitLab, **a PAT is usually the obvious choice**: store it as a managed secret and bind it to a block with the repository address and the working rules.

From there, do as you like: MCP works, API and CLI work. We prefer the latter because it's simpler: the model already knows `git` and `gh`/`glab`, there's nothing extra to stand up or configure, and the function sets of MCP servers for code hosting tend to be excessive and not always well designed.

See the Integrations Guide.

## Agentic tools

**You will have to enable handoff.** Almost no task fits into ~200k of context, and plenty don't fit into 1M either. The good news: agentic handoff has proven itself solid and reliable; there's no need to worry about degradation from auto-compaction here. The condensed conversation history that the handoff tool preserves helps a great deal compared to the traditional approach of leaving nothing but a summary in the new context.

You should definitely enable nested handoff (`allow_handoff_in_subchats`) — and definitely not set the nested subchat limit (`nested_subchats_limit`) above 0–1.

**Subagents — enable them if you enjoy them.** Our experience is that for most *ordinary* tasks they are more useless than useful, and the default subagent strategy of most models is inefficient to the point of absurdity. If you do enable them, write very clear instructions on how the model should use them.

Where subagents are genuinely needed is **bulk operations**: "here's a list of 200 tasks, go do them," "review all 500 open PRs in our repo." In such workflows the main agent is best off doing nothing itself — only delegating and monitoring results. Its context then stays clean for the entire length of the list, and each unit of work gets a fresh context of its own.

## What to do with skills

The SKILL.md standard is not fully supported. It was designed first and foremost for local Claude-Code-like agents, and nobody there gave much thought to what web-based agents should do with it.

- A batch of md files can be imported as knowledge blocks. For simple skills with no bundled scripts, that's enough.
- Bundled scripts can be attached to blocks as attachments — but you'll have to do that by hand.
- A batch of skills can be combined into a knowledge library — the most direct analogue of dynamic skill loading. Usually you're better off not doing this: see the Context Management Guide.

If, however, you genuinely need a lot of skills, there's genuinely something valuable in them, and the agent has an environment — **just hand it the whole pile**: as a zip file or a GitHub link, with the instruction "use this." Package the instruction (and the attachment, if it's a zip) as a block, and you're done. There's no particular magic in skills: in some local agents the loading mechanism works almost literally like this. The couple of extra steps to unpack and read a directory listing are nothing to a modern model.

But if your work depends on monstrous skill sets like superpowers with all their choreography and nested processes IC is probably not for you.
