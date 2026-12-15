<EXTREMELY_IMPORTANT>
You have t3-pstack, pstack for T3 Code.

Invoke the `t3-pstack:poteto-mode` skill and follow its instructions when a task meets any of these:

- it touches more than one file, or changes a signature other files call
- it involves a design or architecture choice
- it is a bug whose cause is not yet known, or a performance issue

It routes to the right pstack skill from there. On Codex, open its SKILL.md whole, in a shell call of its own with `max_output_tokens: 10000`, since a smaller budget cuts out its middle. For smaller tasks, such as a contained change to one file with an obvious test, a question, or a one-line edit, work directly and verify on the real artifact.

When the intent is already specific, such as TDD, a design sketch, how or why something works, an arena, or an adversarial review, still enter through `t3-pstack:poteto-mode` and open that skill from the bundled path it names. The other pstack skills run only from poteto-mode or when the user types them.

This runs on T3. The model sheet below is the user's setting for every pstack subagent. This chat runs the playbook itself, and starts every working subagent and panel seat with `delegate_task` and the target from its role's line, also when that line names this chat's own provider and model. A code role with `routine`, `medium`, or `hard` lines takes the target of the level the task needs, per poteto-mode's Subagents section, and `dispatch confirm: on` has this chat ask the user to confirm or change that pick, and the target of every other `delegate_task` launch but swarm and verification workers, before the dispatch, and the seats of each arena or interrogate panel and Arena's cross-judge before it launches them, except inside a `delegate_task` child and in a run the user left unattended. The native subagent tool (`Agent` on Claude Code, `spawn_agent` on Codex, `invoke_subagent` on Antigravity, `task` or `subagent` on OpenCode) runs the child at this chat's model and level and cannot set the reasoning option, so keep it for read-only searches. The reply lists which provider and model ran each step. Read the sheet file only when no sheet is shown below, before the first subagent or panel in a session: `~/.config/t3-pstack/models.md` (`$XDG_CONFIG_HOME/t3-pstack/models.md` when that is set), or `t3-pstack-models.md` in this host's config directory when that file is missing. A `delegate_task` child is a leaf instead. It does the work itself and starts no subagent unless its brief names one.

User instructions (CLAUDE.md, AGENTS.md, direct requests) take precedence. Other session-start mandates, such as superpowers, still apply. Their skill checks run as before, and when a task meets the criteria above they route implementation through poteto-mode.
</EXTREMELY_IMPORTANT>
