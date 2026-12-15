# Conflicting built-in skills

## Symptom

The Agents window exposes built-in skills such as `create-pr`, `commit` and
`merge` alongside a repository's workflow skills, causing duplicate loading
and conflicting procedures.

## Workaround

In the Agents window's user-level configuration, set:

```json
{
  "chat.useAgentSkills": false
}
```

In the reported setup, this was configured in the `settings` object of the
user-owned `agent-sessions.code-workspace` file. Merge the setting into the
existing object; do not replace the rest of the configuration. This control
is available at user level, not as a repository setting.

Start a fresh session with trigger words such as "commit, create a PR and
merge" in a read-only dry run. Inspect the advertised and loaded skills.
The switch is broad, not a per-skill exclusion: also check whether the
repository skills you intend to retain are still available.

## What did not work

In the same Agents window setup, adding `disabledSkills` with those three
names to `.github/copilot/settings.json` did not suppress them. Do not rely
on CLI settings being honored identically by the Agents window.

Do not edit generated files under VS Code's `agentPlugins` directory:
updates or customization synchronization can replace them.

Evidence: user-tested workaround and configuration screenshot, December 15,
2026. Treat this as observed behavior, not a guarantee across harnesses or
versions.
