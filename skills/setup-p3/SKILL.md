---
name: setup-p3
description: Configure which models p3-stack uses per role, drawn only from a pool of models you name. Resolves them against your available models and writes p3-models.md, which overrides the skill defaults. Use for /setup-p3, "configure p3 models", or changing p3-stack's model choices.
---

# Setup p3

Write `p3-models.md`, a file that sets p3-stack's model per role. Ask whether it goes in the current project root or in `~/.agents/p3-models.md` (global). Every reader looks in the project root first, else the global file, so a project file wins.

## Steps

### 1. Load current state

The roles are the labels shown in step 5. If `p3-models.md` already exists at the chosen location, read it and treat its `# pool:` line and its role values as the current choices. A line whose role is not in step 5, such as `hardest tasks`, `how explorer`, `how explainer`, `why investigators`, `why synthesizer`, `architect runners`, `reflect tooling`, or `reflect judgment, divergent, synthesizer`, is from a retired role. Drop it. Drop a `# budget:` line too. Step 3 flags a recorded pool entry above xhigh.

### 2. Ask for the pool

Ask plainly in the thread which models p3-stack may use, each with a reasoning level. For example: "Opus 5.5 XHigh, Opus 5.5 High, GPT Sol 6.1 XHigh, DeepSeek V4.1 Flash High". Plain names or exact ids are both fine. The same model at two reasoning levels is two pool entries. On a re-run, offer the recorded pool as the current answer. Every model this skill writes comes from this list. Never add, swap, or upgrade a model the user did not name.

### 3. Resolve the pool

Call `orchestrator_capabilities`. It lists the provider instances and models you can pass to `delegate_task` in this session, custom models included, with each model's reasoning options. That is the only source. If it returns nothing, stop and tell the user. Resolve each entry to one provider instance, one model id, and one reasoning value.

- **Version.** Match the version the user named exactly. "V4.1 Flash" never resolves to `V4 Flash`. A name that matches nothing, or matches several versions, gets asked about with the candidates listed.
- **Instance.** One model can appear under several instances, such as GPT Sol under both `codex` and `opencode` (prefixed `openai/`). Prefer the maker's native instance over an aggregator, and say which you picked. Two instances of one provider, such as `claudeAgent` and a second Claude instance, are separate accounts and a real choice. Ask once and apply the answer to every entry from that provider.
- **Reasoning.** The option id differs per provider (`effort`, `reasoningEffort`, `variant`), and so does the spelling of its values (`xhigh`, `Xhigh`). Match the level case-insensitively and write the value as the catalog spells it. If the model lacks the named level, flag it and list the levels it has. No role runs above xhigh, so flag a level above it (such as `max`) and offer the highest level at or below xhigh. Never move it to a neighbor silently. A model with no reasoning options takes no effort token.
- **Speed tier.** Fast or priority modes (`serviceTier`, `fastMode`) burn quota several times faster. Pin each entry to the standard tier explicitly (`serviceTier=default`, `fastMode=false`) so a child never inherits the parent's fast setting. When the user names fast mode, pin the fast value instead.
- **Confirm.** Show the resolved pool in the entry format from step 5. Ask only about flagged entries.

### 4. Map roles and confirm

Fill every role from the pool alone. On a re-run, keep each role whose value is still in the pool. Otherwise recommend:

- `feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb`, `judgment and prose`: the strongest entry other than Fable, at xhigh when the pool has it.
- `swarm workers`: the same model one step lower, or the fast strong coder. Trivial mechanical edits and verification also run here, unless a playbook asks for a verifier from a different family than the worker's, as Orchestrate does.
- `arena runners`, `interrogate reviewers`: one entry per model family in the pool, up to three. A family is one maker's model line, so Opus and Sonnet are one, and Fable is its own. For `arena cross-judge pool`, list entries from at least two vendors (the model's maker, so Fable counts as Claude), favoring vendors the user does not usually run parent threads on. If the pool holds one vendor, list it anyway and tell the user arena skips its cross-judge whenever the parent thread runs on that vendor.

Fable fills only panel roles. Outside a panel it runs only when the user names it for the task, or after two runs of the same brief on the role's model fail their check. Difficulty alone never qualifies.

Show every role with its value, and list each line step 1 dropped. Ask whether to accept as-is or change specific roles, offering the pool entries plus `inherit-parent` (the role runs on the parent thread's model, so omit the model in `delegate_task`). For panel roles (arena runners, interrogate reviewers) the value is a list, and one `delegate_task` runs per entry, `inherit-parent` entries included, so the list length sets the count. `arena cross-judge pool` is also a list, but Arena runs one judge. It tries only values from a vendor other than the parent's, in list order, so order it by preference. An `inherit-parent` value never judges. `swarm workers` is the default model for every worker unless a race or comparison assigns another model per arm.

### 5. Validate and write the file

Every real entry written must be in the `orchestrator_capabilities` result, under the provider instance it resolved to, with a reasoning value that model exposes, at xhigh or below. `inherit-parent` always passes. If a chosen entry is not available, stop and ask again. Then write `p3-models.md` with a `# pool:` line listing the resolved pool entries, comma separated, and one line per role, using the same labels p3-mode uses. Write each entry as `<providerInstanceId>/<model> (<effort>, <option>=<value>)`, for example `<providerInstanceId>/<model> (high, serviceTier=default)`, leaving off the effort when the model has no reasoning options and adding each pinned option after it. Overwrite the whole file so re-runs stay idempotent. Shape:

```
# p3 model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` as a value: the role runs on the parent thread's model (omit the delegate_task model). Entries in a panel list still count toward its fan-out.
# Pass everything in an entry's parentheses to delegate_task as target.options: the effort under the model's reasoning option id, each `<option>=<value>` as written. Never drop one.
# No role runs above xhigh. For the hardest work, raise a role's effort one step at most, up to xhigh. Panel seats keep their listed level.
# Fable runs outside a panel only when the user names it for the task, or after two runs of the same brief on the role's model fail their check.
# A second opinion runs on another vendor's model than the one that did the work.
# pool: <entry>, <entry>, <entry>
feature, refactoring: <entry>
bug-fix: <entry>
perf-issue: <entry>
hillclimb: <entry>
judgment and prose: <entry>
arena runners: <entry>, <entry>, <entry>
arena cross-judge pool: <entry>, <entry>
swarm workers: <entry>
interrogate reviewers: <entry>, <entry>, <entry>
```

### 6. Confirm

Tell the user the file was written, where, and that it applies to new sessions. Re-running this skill updates it.

### 7. Offer a verification skill (optional)

Check whether the project has a way to drive the real app for proof (a `verify-*` skill, or an existing harness). If not, offer once: "want a project-local verification skill, so agents can drive the app the way a user does and prove changes work? I can generate one with /create-verification-skill." On yes, invoke `/create-verification-skill`. On no, move on without pushing.

### 8. Offer a formal verification skill (optional)

Check whether the project already has a formal verification skill (a project skill that runs a model checker, a proof, or another verifier against the code). If not, offer once: "want a formal verification skill, so agents can prove a key property of your code holds in every case in scope, not only the cases tests reach? I can generate one with /create-formal-verification-skill." On yes, invoke `/create-formal-verification-skill`. On no, move on without pushing.
