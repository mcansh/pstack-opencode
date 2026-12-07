### Eval

**You own the experiment design. Plan, blind, run, synthesize.** Scale the design to the change: skip full evals for mechanical fixes, and use only the controls that can change the promotion decision. Follow the [OpenCode runtime contract](../../opencode-runtime.md). Running an eval does not authorize promotion, publication, permission changes, or remote execution.

**Non-negotiables for blinding:**

- Avoid labels like `eval`, `test`, `judge`, `experiment`, `rubric`, `score`, `compare`, `benchmark`, `candidate`, and `arena` in experiment-created paths and prompts. Keep natural project names and files intact.
- The candidate prompt looks like an organic user request. State the goal, not the meta.
- No chain-eliciting cues. Don't ask the candidate to list which skills, principles, or files they applied. Ask for design notes generally and grade chain-following from code shape, not self-report.
- Sanitize directory and slug names. Use project-shaped names a user might pick.
- Don't tell the candidate other candidates exist.
- The judge can know it's judging but sees outputs by sanitized label only, never by model name.
- Comparing two variants: the same judge uses one scale, blind to which set each output came from. For pairwise judging, swap A/B order across two blinded passes (count order flips as ties) to check for position bias, and check whether winners are simply longer (verbosity bias).

**Steps:**

1. **Frame and preregister.** Freeze the variants, tasks, grading checks, exclusion rule, and promotion threshold before running. Pair the variant against an unmodified control arm on identical `(task, model)` cells. Add a negative-control task when the edit could over-trigger or bloat unrelated work. For multi-part edits, run an ablation (minimal subset or leave-one-out) so dead clauses do not ride along. Define deterministic behavioral checks first; write a 3-6 criterion rubric only for subjective dimensions a judge must score, and hold both back from candidates.
2. **Set up sanitized environments.** Give each run a separate working directory with only its assigned variant and ordinary project context. Keep other settings fixed across arms. Inspect the exposed tool for how it selects the working location and instructions; neither a directory in the brief nor a worktree is an access boundary. If the host cannot separate the variants, mark the controlled comparison unverified.
3. **Author organic prompts.** Use what a user would type. No leakage of what's being measured. Pilot baseline once to rule out ceiling or floor effects before scaling up.
4. **Run fresh trials** with the exposed delegation tool, within host depth, capacity, and permissions. Use the [Arena runner selection](../../arena/SKILL.md) and the Subagents section. Keep the prompt and effective native agent settings matched within each `(task, model)` cell. `inherit-parent` selects the default delegate without a model override; it does not prove the effective model. Report model matching as unverified if the effective settings cannot be established. Do not fabricate model IDs or invoke unsupported arguments. Run `k >= 2` independent trials per cell when variance could flip the verdict; report spread or `pass^k` and call gaps inside noise inconclusive. Same-model trials do not establish diversity. If delegation is unavailable, do any feasible checks sequentially and mark independence unverified.
5. **Grade deterministically first.** When subjective checks remain, use the Arena Phase C selection for a blinded judge whose configured model family and vendor are both known to differ from the parent's. Give it only sanitized outputs and the subjective rubric. If no qualifying judge is exposed, skip it, report the gates as unverified, and keep any local judgment separate.
6. **Verify that each run used its assigned variant and check for contamination.** Use only the active conversation and explicitly supplied in-scope history or tool traces. Check how the variant reached the run (file read or injected instructions) and look for reads of withheld text, sibling variants, git history, or other runs. Use observed actions and output shape, not self-report. Missing trace coverage leaves the affected checks unverified. Report results for all assigned runs, including dropouts and non-adherence, before any per-protocol slice.
7. **Read every available output** end to end. Compare to the judge's verdict if one ran and investigate disagreements. When output quality is human-read prose or judgment, include blinded baseline-vs-variant pairs so the operator can judge directly.

**Reply:** variant under test, checks and rubric, per-candidate notes, judge's verdict (if run), blinded pairs (when prose or judgment matters), your synthesis, and a recommendation for whether to promote, trim, or reject the variant.
