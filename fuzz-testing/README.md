# Fuzz Testing

Ask an agent to challenge a completed task, reproduce defects and verify repairs. It checks the original requirements before reading the author's completion report. Use it for code, visual work, research and other deliverables.

> **Start with read-only mode.** By default the skill can request or make fixes within your permissions. A review can take multiple model calls.

## Install with an agent

```text
Install abion001/skills/fuzz-testing
```

If your agent needs a full URL, send this instead.

```text
Install https://github.com/abion001/skills/tree/main/fuzz-testing
```

## Installation steps

1. Use the `fuzz-testing/` subdirectory as the source. Inspect [SKILL.md](SKILL.md) and the two files in [references](references/). No scripts, package manager or service are required.
2. Choose one user-level destination for the current host. For [Codex](https://developers.openai.com/codex/skills/) use `~/.agents/skills/fuzz-testing/`. For [Claude Code](https://code.claude.com/docs/en/skills) use `~/.claude/skills/fuzz-testing/`. For other hosts, confirm support for SKILL.md and the actual skills directory first.
3. Stop and report any existing installation or destination, including a broken symlink. Otherwise create the destination and copy the following files, preserving the layout. Avoid a second nested `fuzz-testing/` folder.

```text
fuzz-testing/
├── SKILL.md
├── LICENSE
└── references/
    ├── coordination.md
    └── strategies.md
```

4. Compare the copies to the source. Check the skill list in a fresh session if possible. Report file verification and host discovery separately. If discovery is unavailable, give the user the read-only check below.

## First review

In a new session, use the command for your host. The delivered code below is a complete example.

**Codex**

```text
$fuzz-testing Read only. Free shipping starts at 99. Review: free = total > 99
```

**Claude Code**

```text
/fuzz-testing Read only. Free shipping starts at 99. Review: free = total > 99
```

The reviewer should flag 99 and leave files untouched. To request repairs, try “Use fuzz-testing to review the checkout change, fix confirmed defects and retest.” The reviewer replies in your language.

## Results and limits

- **PASS** requires a full initial review and a separate independent final check of the integrated result. Between them, the original reviewer retests affected areas and keeps valid module results. Ongoing reviews keep their original rules. **FAIL** means a confirmed blocking defect remains.
- **BLOCKED** means a prerequisite such as an independent reviewer is missing. **INCOMPLETE** means work remains or resources ran out.
- Writable reviews keep module status and evidence in the target project’s `.fuzz-testing/review.md`. Keep this local. Read-only reviews report in chat. To resume one, provide the previous conversation or report. Recheck modules whose evidence no longer holds.
- The host supplies tools, permissions and fresh sessions. If another agent cannot be reached, expect a handoff for the repair. No background worker is bundled.

[MIT License](LICENSE)
