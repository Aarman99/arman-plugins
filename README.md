# arman-plugins

Personal Claude Code plugin marketplace by Aarman99.

## Included

- `arman` plugin
- `arman-design-system` skill for the Qadam / Nova design system

## Install

In Claude Code, run:

```text
/plugin marketplace add Aarman99/arman-plugins
/plugin install arman@arman-plugins
```

Then start a new session and check the available skills.

## Repository layout

```text
.claude-plugin/
  marketplace.json
plugins/
  arman/
    .claude-plugin/
      plugin.json
    skills/
      arman-design-system/
        SKILL.md
        references/
```

## Notes

The design-system reference files are snapshots. Verify current component and token details against the source Figma file before making changes.

Add `references/changelog.md` when ready, as maintained by the project owner.
