### Eval

**You own the experiment design. Plan, blind, run, synthesize.** Scale the design to the change: skip full evals for mechanical fixes, and use only the controls that can change the recommendation. Follow the [OpenCode runtime contract](../../opencode-runtime.md). Stay within the authorized scope and a bounded session budget; this playbook does not authorize remote execution, persistent scheduling, publication, or merging.

**Non-negotiables for blinding:**

- Keep evaluation cues such as `eval`, `judge`, `rubric`, and `candidate` out of added directories, files, and prompts visible to the candidate. Leave ordinary project names and files intact.
- The candidate prompt looks like an organic user request. State the goal, not the meta.
- No chain-eliciting cues. Don't ask the candidate to list which skills, principles, or files they applied. Ask for design notes generally and grade chain-following from code shape, not self-report.
- Sanitize directory and slug names. Use project-shaped names a user might pick.
- Don't tell the candidate other candidates exist.
- The judge can know it's judging but sees outputs by sanitized label only, never by model name.
- Comparing two variants: one judge scores both sets in a single pass on one scale, blind to which set each output came from. For pairwise judging, swap A/B order across two passes (count order flips as ties) to cancel position bias, and check whether winners are simply longer (verbosity bias).

**Steps:**

1. **Frame and preregister.** Freeze the variants, tasks, grading checks, exclusion rule, and promote threshold before running. Pair the variant against an unmodified control arm on identical `(task, model)` cells. Add a negative-control task when the edit could over-trigger or bloat unrelated work. For multi-part edits, run an ablation (minimal subset or leave-one-out) so dead clauses do not ride along. Define deterministic behavioral checks first; write a 3-6 criterion rubric only for subjective dimensions a judge must score, and hold both back from candidates.
2. **Set up sanitized environments.** Give each fresh trial its own working directory with only its assigned variant and the context an organic task would have. Check which instructions and skills the host loads from configuration or a plugin, not just what files are on disk. Separate directories do not hide sibling variants or shared Git history by themselves. If the available host cannot separate the conditions, skip those trials and mark the comparison unverified rather than changing OpenCode settings or permissions.
3. **Author organic prompts.** Use what a user would type. No leakage of what's being measured. Pilot baseline once to rule out ceiling or floor effects before scaling up.
4. **Dispatch fresh candidates** with the exposed delegation tool, within capacity and permissions. Use available configured agents per [Arena](../../arena/SKILL.md) Phases A and B, but give candidates only the organic brief and their scope. Hold the prompt and native agent settings fixed across arms within each `(task, model)` cell. `inherit-parent` selects the default delegate without a model override; native agent settings determine its model. Run `k >= 2` independent trials per cell when variance could flip the verdict; report spread and call gaps inside noise inconclusive. Same-model attempts do not establish model diversity. If delegation is unavailable, run the checks you can locally and leave independent trials unverified.
5. **Grade deterministically first.** Skip the judge if the checks decide the outcome. Otherwise use one blinded judge per Arena's Phase C on an exposed agent whose model family and vendor are both known to differ from the parent's. If none qualifies, mark the subjective gate unverified. The judge sees only sanitized outputs and the subjective rubric, never model names or arm identities.
6. **Check adherence and contamination from evidence, not self-report.** Use only active or explicitly supplied in-scope conversation history and tool traces. Check whether treatment saw the variant, how it entered context, and whether control accessed sibling variants, Git history, or other runs. Grade from the observed context, file opens, and output shape. Missing traces leave adherence and contamination unverified. Report dropouts and non-adherence over all assigned runs before showing any per-protocol subset.
7. **Read every candidate output yourself** end to end. Compare with the judge if one ran and explain unresolved disagreements. When prose or judgment matters, include blinded baseline-vs-variant pairs so the operator can compare them directly. Do not treat an unverified gate as a pass.

**Reply:** variant under test, checks and rubric, per-candidate notes, judge's verdict (if run), blinded pairs (when prose or judgment matters), your synthesis, and a recommendation for whether to promote, trim, or reject the variant.
