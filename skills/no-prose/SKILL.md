---
name: no-prose
description: "Audit unstructured agent-facing prose, replace enforceable rules with code, types, lints, and tests, and prune remaining text by blinded ablation. Use for /pstack:no-prose."
metadata:
  opencode/autoinvoke: false
---
Read [OpenCode runtime contract](../opencode-runtime.md) before executing this skill. It governs tools, models, settings, history, delegation, and authorization in all referenced files.


# No prose

Audit unstructured agent-facing text in scope, replace enforceable rules with executable code, types, lints, or tests, and keep only prose that proves its value under blinded ablation.

Scope defaults to the repository root, or to the directories and files the caller names. For an audit-only request, report proposed edits and checks without making changes or dispatching runs. Do not edit global settings, permissions, or installed plugin files. The workflow does not authorize commits, publication, or remote execution.

## 1. Inventory and classify

List the unstructured agent-facing files in scope: `AGENTS.md`, `CLAUDE.md` where used as a fallback, project skills in `.opencode/skills/`, `.agents/skills/`, or other enabled local skill sources, files referenced by project `opencode.json(c)` `instructions`, and architecture or spec docs. Follow references only within the authorized scope. For multi-file audits, record each file's byte size and total bytes before and after edits. Classify each claim as a restatement of existing enforcement, a mechanically enforceable rule, or a judgment call.

## 2. Enforce first and delete dead prose

Load `pstack-principle-encode-lessons-in-structure` before ablating any prose.

1. Delete claims that restate code, types, package scripts, or rules an existing linter or compiler check already enforces.
2. Convert remaining mechanically enforceable claims in scope into types, typed APIs, lints whose error messages name the replacement, or tests. Verify each new check fails on a real violation, then delete the replaced prose completely. Never leave duplicate prose beside the check.
3. Keep operational, runtime, risk, security, and policy guardrails unless an authorized replacement enforces them and passes verification. A speculative check or a low eval score is not a replacement.
4. Shrink always-on root files such as `AGENTS.md` and `CLAUDE.md` to concise survivors that checks cannot catch. Keep task-specific judgment calls in on-demand skills or path-scoped rules instead of moving them into always-on root files.

If no prose eligible for ablation survives Step 2, stop and reply concisely without adding an ablation section. Otherwise, run Step 3 only when the request authorizes the eval and the host can isolate the conditions. If not, give a brief next-step pointer and leave the surviving prose in place.

## 3. Run a blinded ablation eval on surviving prose

Follow the [Eval playbook](../poteto-mode/playbooks/eval.md) of the **poteto-mode** skill for blinding and grading hygiene whenever surviving prose remains to justify.

1. Pick 1 or 2 representative real tasks from the repository, each with an objective rubric and automated stress or probe tests.
2. Preregister the prune rule before running any arm. For example, prefer the smaller set if it passes all required probes and the larger set improves the blinded median score by less than 2 points on the agreed scale. Call differences inside measurement noise inconclusive.
3. Run 3 fresh isolated replicates per condition from the same clean source snapshot. Keep the task, configured agent, checks, and required guardrails fixed; vary only the eligible text. Use the exposed delegation schema and stay within session capacity and permissions. Use a bounded local run; do not depend on a remote service or persistent scheduler.
   - Condition A has the full current instructions and skills.
   - Condition B has domain-only instructions.
   - Condition C has minimal root instructions, with no skills or extra docs under test.
4. Verify what each fresh trial can see. A worktree alone does not hide sibling variants or shared Git history, and removing a file does not unload an injected instruction or plugin skill. Use only active or explicitly supplied in-scope transcripts or tool traces to check file opens, injected instructions, and cross-condition leaks. If separation or adherence cannot be verified, mark the eval unverified; do not prune based on it.
5. Grade blinded diffs and built artifacts. Strip branch names, commit SHAs, and agent notes before grading. Run automated probes first. If judgment is needed, use the Eval playbook's blinded judge on an exposed agent with a known different model family and vendor, counterbalancing pairwise order. If that judge is unavailable and the probes do not decide the outcome, retain the prose and report the missing gate.

## 4. Report, prune by the rule, and encode failures

1. Report the scorecard across Conditions A, B, and C with medians, replicate spreads, probe pass rates, and byte sizes before and after. Name any missing evidence or skipped checks.
2. List observed file opens, leaks or blinding defects, and where extra text helped or hurt. Distinguish files not opened from runs with missing traces; being unopened is not itself evidence that a file can be deleted.
3. Apply the preregistered prune rule only to eligible, authorized text after a conclusive eval. Preserve required guardrails and keep unresolved cases.
4. Convert recurring, mechanically enforceable failures seen across replicates into a test, type, or lint when in scope instead of adding new prose.
