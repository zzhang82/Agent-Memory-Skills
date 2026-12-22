# Agent-Memory-Skills (no longer maintained)

The `amb` and `amb-connect` skills have moved into the main [Agent Memory Bridge](https://github.com/zzhang82/Agent-Memory-Bridge) repository, in [`plugins/amb/skills`](https://github.com/zzhang82/Agent-Memory-Bridge/tree/main/plugins/amb/skills). They now ship with each AMB release and are tested against it.

This repository is no longer maintained. Its last skills described AMB v0.39.0 and no longer match how AMB works: 17 tools instead of 13, asking before storing a stated decision, write-side capture and an end-of-work stop hook, which are all gone. The old files remain in this repository's Git history.

## Install the current skills

Claude Code: install the AMB plugin. It includes both skills.

```text
/plugin marketplace add zzhang82/Agent-Memory-Bridge
/plugin install amb@agent-memory-bridge
```

Other agents:

```bash
npx skills add zzhang82/Agent-Memory-Bridge --skill amb
npx skills add zzhang82/Agent-Memory-Bridge --skill amb-connect
```

## If you installed the old skills

- With the plugin: run `npx skills remove amb amb-connect` first, so the agent does not see both versions.
- With other agents: the two `npx skills add` commands above overwrite the old skills. `npx skills update` does not, because it still looks here.

Add `-g` if you installed them for all projects.
