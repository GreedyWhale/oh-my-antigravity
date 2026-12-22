# Global Handoff & Automation Prompt Discipline

1. **Verify Before Drafting Cross-Session / Automation / Swarm Prompts**:
   - Whenever you draft an executable prompt or handoff instruction for a fresh conversation, subagent, `/swarm` worker, or automated workflow, you MUST first read the target skill's or tool's actual docs (`SKILL.md`, step files, CLI `--help`, or config schema) — never draft flags, workflow names, or boundaries from memory.
   - Every drafted handoff prompt MUST explicitly specify: (1) the exact non-interactive vs. interactive mode/skill name, (2) required review/verification depth and commands, (3) allowed write-path whitelist (including plan/artifact files) and forbidden paths, and (4) explicit escalation/halt rules on ambiguity.
