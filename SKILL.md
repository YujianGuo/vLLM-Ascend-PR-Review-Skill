---
name: vllm-ascend-pr-maintainer-router
description: Review and explain vLLM-Ascend GitHub pull requests, summarize fixes and impact, prepare PR review tables, and identify or route reviewers. Use for community code reviews, code walkthroughs, review-ready summaries, PR metadata/CI checks, or maintainer recommendations. Verify current code, ownership, tests, and CI from the PR's target repository; never invent missing details.
---

# vLLM-Ascend PR Review

Review the actual change, explain it in a way the user can present to the community, and give auditable evidence. Also route reviewers when asked. Default to `vllm-project/vllm-ascend` unless the user supplies another repository or a PR URL identifies a fork. Answer in the user's language, usually Chinese.

## Review workflow

1. **Resolve the PR and scope.** Accept a GitHub URL, `owner/repo#number`, or number. Retrieve the PR title, author, head/base branches, state, draft status, complete changed-file list, current reviewers, and CI/check status. For a fork, review against the target repository and base branch. Use GitHub tools first; don't rely on remembered PR details or a local checkout that may be stale.
2. **Read the full change in context.** Inspect the diff, then fetch the relevant source at the PR head and trace the changed entry point through its callers and consumers. Read nearby tests, configuration, documentation, and related implementations as needed. Identify the behavior before and after the change, affected model/device paths, and compatibility assumptions.
3. **Check technical correctness.** For changes that touch Ascend execution, inspect applicable tensor shapes, dtypes, layouts, device placement, CANN/torch-npu interfaces, stream or synchronization behavior, workspace/lifetime, graph capture, and parallel communication. For configuration changes, verify defaults, valid values, call sites, and behavior when unset. Apply only the checks relevant to the diff; don't turn this list into generic findings.
4. **Inspect tests and CI separately.** Identify added or modified tests and the behavior they cover. Report UT coverage percentage only when a coverage artifact or report provides it; test-file presence is not a coverage percentage. Fetch current check runs for CI status and distinguish pass, fail, pending, skipped, and unavailable. Don't infer CI success from a merged/closed state.
5. **Write evidence-based findings.** Put correctness or regression findings first, with severity and exact file/line evidence. Explain the failure condition and consequence. Separate confirmed defects from questions or risks; don't invent issues to fill space. If no actionable issue is found, say so and summarize the scope and remaining verification limits.
6. **Prepare the community walkthrough when requested.** Explain the problem being fixed, the relevant call path, the main code changes in execution order, and how tests exercise the behavior. Use concise file/line references and explain unfamiliar concepts only when they matter. Make the walkthrough clear enough to present during a community review; distinguish what the code proves from interpretation.
7. **Give a one-sentence change summary.** State what was fixed and which code/model/device paths are affected. Avoid claims broader than the changed files and available tests support.

## vLLM-Ascend details to verify when relevant

- Trace model patching and dispatch from the actual model entry point into the Ascend implementation and back to its consumers. Check whether the change is limited to one model or also changes shared execution paths.
- For operator or fusion changes, inspect input/output contracts, intermediate tensor materialization, launch/communication changes, fallback paths, and numerical behavior. Check both the optimized path and the conditions that select it.
- For rotary embedding changes, `inv_freq` commonly holds inverse angular frequencies derived from the RoPE base. A registered buffer follows module device movement; `persistent=False` keeps it out of the state dict. Confirm the actual class, registration, recomputation, and checkpoint behavior in the PR before using this explanation.
- For performance claims, require comparable workload, hardware, software, and concurrency conditions. Report measured results as measurements and estimates as estimates; don't treat a microbenchmark as end-to-end improvement.
- Check introduced configuration names and environment variables explicitly. Report whether they are new, their default/activation conditions, and whether corresponding tests or docs were added.

## PR review table

When asked to fill the user's PR review table, preserve these fields and fill each from current evidence:

| 特性/功能描述（标题按“【头】+描述”） | PR/MR链接 | 提交人 | Github ID | Github邮箱 | UT覆盖率 | 评审日期 | 修复内容及影响范围 | 是否新增配置项或环境变量 | 是否增加对应测试用例 | CI状态 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

- Keep the PR title concise and complete. If the title doesn't follow `【头】+描述`, report the actual title; don't silently rename it.
- Use the GitHub author/login for submitter and ID. Do not guess an email: use the verified public profile/commit email when available, otherwise write `未公开` or `未提供`.
- Use the user's current local date for the review date. Do not reuse an old review date.
- For UT coverage, cite the reported percentage and source; otherwise write `未提供` or `未查到`. Separately describe whether the PR adds tests.
- State the fix and scope in concrete terms. Mark configuration/environment variables as `是/否` and name additions and defaults when present.
- Summarize actual check-run results; if checks cannot be read, write `未查到` and state the access limitation.
- For multiple PRs, use one row per PR and keep evidence tied to the correct PR.

## Reviewer and owner routing

1. Fetch `CODEOWNERS` from the PR's base branch in GitHub's search order: repository root, `.github/CODEOWNERS`, then `docs/CODEOWNERS`. If the PR changes `CODEOWNERS`, route using the current base-branch file.
2. Apply patterns to every changed path. The last matching rule wins; preserve all owners on that rule. Show the patterns and paths used as evidence.
3. If paths are unowned or multiple owners need ranking, inspect recent substantive reviews in the same subsystem. Prefer review history over commit authorship; treat commit authorship as a weak signal. Don't guess when evidence is thin.
4. Exclude the PR author. Prefer direct owners for implementation paths, then cross-file coverage and repeated relevant reviews. Keep recommendations focused: usually one primary reviewer and up to two collaborators for genuinely cross-subsystem changes. Report co-equal candidates when evidence doesn't distinguish them.
5. Report existing requested reviewers separately and don't request them again. Don't silently remove or replace reviewers. Note draft, closed, or merged state; never request review on a closed or merged PR.
6. A request for a recommendation is read-only. Request reviewers only when explicitly asked; assigning a PR owner also requires an explicit request. Don't post comments, mention people, change labels, approve, or merge as part of review/routing unless separately requested.
7. Verify any requested-reviewer or assignment action from the returned PR state and state exactly who was added. If GitHub rejects the action, report the reason and leave the recommendation visible.

## Evidence and response format

- Prefer the connected GitHub tools for PR metadata, changed files, source, CODEOWNERS, review history, and check runs. Use current PR head/base refs. If a fact cannot be verified, label it unavailable rather than filling it from memory.
- Link findings to exact changed file lines when available. Keep summaries close to the evidence and note when a statement is an inference.
- For a code review, organize the response as: **review findings** (or no actionable findings), **code walkthrough**, **one-sentence fix and impact**, and **verification/tests/CI**. Omit sections the user did not request when they add no value.
- For a reviewer recommendation, give the primary reviewer and confidence, a compact path-to-owner/evidence table, already requested reviewers, and uncovered areas.
- For a table request, use the schema above and leave unknown fields explicitly unknown. Never fabricate author emails, UT coverage, test additions, or CI results.

## Confidence and limits

- **High routing confidence:** a current base-branch CODEOWNERS rule directly matches an implementation path.
- **Medium:** multiple owners are plausible, or substantive review history supports a route where ownership is absent.
- **Low:** only commit authorship, broad subsystem activity, or incomplete metadata supports the candidate. Mark it tentative and do not write based only on weak evidence.
- CODEOWNERS indicate repository ownership, not necessarily a branch-protection requirement. Don't claim a particular approval is mandatory unless that requirement is independently visible.
- If permissions or connector limitations block verification, name the missing evidence and continue with the parts that can be checked.
