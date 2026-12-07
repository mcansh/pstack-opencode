---
name: no-prose
description: "Audit unstructured agent-facing prose, replace enforceable rules with code, types, lints, and tests, and prune remaining text by blinded ablation. Use for /pstack:no-prose."
metadata:
  opencode/autoinvoke: false
---
Read [OpenCode runtime contract](../opencode-runtime.md) before executing this skill. It governs tools, models, settings, history, delegation, and authorization in all referenced files.


# No prose

Audit unstructured agent-facing text in scope, replace enforceable rules with executable code, types, lints, or tests, and keep only prose that proves its value under blinded ablation.

Inventory the repository by default, or use the directories and files the caller names. An audit-only request produces findings and proposed edits, not changes. Replace or remove only text the user authorized changing. Keep required operational, runtime, security, and policy guardrails out of the prune decision. Do not change installed skills, personal configuration, or host permissions to make an arm work.

## 1. Inventory and classify

List every unstructured agent-facing file in scope, including `AGENTS.md`, project skills in `.opencode/skills/` or `.agents/skills/`, project instruction files referenced by `opencode.json(c)` or `.opencode/opencode.json(c)`, and architecture or spec docs. Include compatibility instructions if used by the project and in scope. For multi-file audits, record each file's byte size and total bytes before and after edits. Classify each individual claim, not just whole files, into restates code or types, mechanically enforceable, or irreducible judgment call.

## 2. Enforce first and delete dead prose

Load `pstack-principle-encode-lessons-in-structure` before ablating any prose.

1. Delete claims that restate code, types, package scripts, or rules an existing linter or compiler check already enforces.
2. Convert remaining mechanically enforceable claims in scope into types, typed APIs, lints whose error messages name the replacement, or tests. Verify each new check fails on a real violation, then delete the replaced prose completely. Never leave duplicate prose beside the check.
3. Never delete an operational, runtime, or security rule based on a speculative sketch for code you did not inspect or edit. Keep operational, risk, and policy guardrails until real enforcing code exists and passes verification.
4. Shrink always-on root files such as `AGENTS.md` to concise survivors that checks cannot catch. Keep task-specific judgment calls in on-demand skills or existing path-scoped instructions instead of moving them into always-on root files.

If zero eligible prose survives Step 2, stop. For an audit-only request, name any surviving prose worth testing in Step 3 without launching the eval.

## 3. Run a blinded ablation eval on surviving prose

Follow the [Eval playbook](../poteto-mode/playbooks/eval.md) for isolation, model selection, blinding, and grading. Keep the eval bounded to the current session and its available tools.

1. Pick 1 or 2 representative real tasks from the repository, each with an objective rubric and automated stress or probe tests.
2. Pre-register the prune rule before running any arm. For example, drop the larger text set unless its median beats the smaller set by at least 2 points with no probe regressions.
3. Run 3 fresh isolated replicates per condition on clean snapshots that differ only in the in-scope instructions under test:
   - Condition A has the full current text.
   - Condition B retains the domain-specific text.
   - Condition C retains only the minimal root instructions under test, omitting the extra in-scope skills and docs under test.

   Keep required guardrails and native permissions fixed across arms. Check that OpenCode discovery does not reintroduce withheld text through a shared plugin, ancestor config, or another skill source. If the host cannot run the variants separately, mark the ablation unverified.
4. Use the active conversation and explicitly supplied in-scope execution evidence to distinguish file opens from automatically injected context. Record any cross-condition reads of git history, sibling branches, or other runs. If evidence is missing, mark adherence or contamination checks unverified rather than searching private session stores.
5. Grade blinded diffs and built artifacts. Strip branch names, commit SHAs, and agent notes before grading. Run deterministic probes first. For subjective criteria, use the Eval playbook's qualifying cross-vendor judge when available and counterbalance pairwise order. Report unavailable judging separately from probe results.

## 4. Report, prune by the rule, and encode failures

1. Report the scorecard across Conditions A, B, and C with medians, replicate spreads, probe pass rates, and byte sizes before and after.
2. Report which docs and skills were observed to be opened or injected, gaps in the evidence, leaks or blinding defects, and where extra text helped or hurt.
3. Apply the pre-registered rule only to authorized, eligible prose in a valid eval. Do not delete prose on the strength of an unverified or inconclusive ablation. Report proposed removals when edits are not authorized.
4. Convert every recurring failure mode seen across replicates into a test, type, or lint instead of adding new prose.
