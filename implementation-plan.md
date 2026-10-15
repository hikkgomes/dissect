# Review-run reliability implementation plan

## Objective and scope

Fix the three current defects reproduced from recent EF Booking Widget reviews:
TypeScript diff snapshots skipped by anti-slop, premature runner termination in
the sandbox, and incomplete complexity coverage caused by unchanged context
files. Correct the timeout guidance used during those runs.

Plan-3 items 1–8 are already implemented. Keep their comment-analysis behaviour
and the installed JSX parser repair. This work does not change review scoring,
test-execution approval rules, or application code in the reviewed repositories.

## 1. Preserve each snapshot's language

- In `scripts/build_review_context.py`, resolve the language for each source
  path rather than choosing the first language handled by its backend.
- Retain the existing C/C++ header disambiguation.
- Extend an existing test to run the integrated diff analyser on TypeScript-only
  and mixed JavaScript/TypeScript scopes. Assert actual coverage and candidates.
- Acceptance: `.ts` and `.tsx` snapshots reach Oxlint; supported files are not
  silently reported as `Not applicable`. Existing language backends still pass.

## 2. Keep live sandboxed callers alive

- Replace the shell's ambiguous `kill -0` result with a Python process check
  that distinguishes permission denied from process absent.
- Terminate the context supervisor only when the caller no longer exists.
- Keep shell signal cleanup and the context supervisor's hard timeout.
- Verify normal sandbox execution, caller-death cleanup, and timeout exits.
- Acceptance: a live caller that cannot be signalled does not cause exit 143;
  a vanished caller still stops context construction.

## 3. Match complexity analysis to the diff

- Pass changed current source paths to complexity in diff mode. Keep surrounding
  files in the semantic context for the reviewer and test-integrity analysis.
- Keep full-mode complexity scope unchanged. Exclude deleted files from current
  complexity analysis, while retaining their base evidence in other passes.
- Extend the existing workflow tests with a changed function and an unchanged
  caller. Assert the caller remains available for semantic review, complexity
  completes for the change, and genuine malformed source remains incomplete.
- Acceptance: unchanged callers do not inflate skipped-file counts or produce
  `changed_ranges_unavailable`. Real parse and mapping gaps remain honest.

## 4. Use and report the configured timeout

- Add workflow guidance to retain the configured timeout unless the caller
  explicitly requests a shorter limit. The default remains 300 seconds.
- Report timeout, missing runtime, missing evidence, and unapproved execution
  separately. Do not call an unexecuted test matrix a failed test run.
- Acceptance: the EF replay uses the normal timeout and records exact coverage;
  optional evidence gaps do not become a claim that the tests failed.

## Verification and delivery

1. Add regressions to existing test files and show that they catch the defects.
2. Implement the fixes and run the affected tests, shell syntax validation,
   adapter synchronisation check, and the complete offline regression suite.
3. Replay EF #205 at `a7861f14` against `e2572935` in a temporary checkout using
   the normal runner and timeout. Validate the resulting context schema.
4. Update the installed diff/full skill files without downloading dependencies;
   preserve their existing entrypoints and provisioned runtimes. Replay the
   installed diff entrypoint and verify installed/source file equality.
5. Record outcomes here and remove temporary replay files. Deliver the plan,
   working fixes, checks, and any remaining evidence limitations.

Commit and push are outside this implementation request. New test files,
test-only helper files and fixture files are not required.

## Results

Completed on 14 October 2026.

- Snapshot language resolution now preserves TypeScript and JavaScript separately,
  including mixed scopes. C/C++ header selection remains unchanged.
- The Python context supervisor now monitors the caller. Permission denied keeps
  a live caller running; a missing caller terminates the worker process group.
  The redundant shell watchdog was removed.
- Diff complexity now measures changed current source files. Unchanged callers
  remain in semantic context. Full-mode complexity keeps its original scope.
- Timeout and missing-evidence guidance is in the canonical workflow and its
  regenerated adapters.
- The TypeScript and unchanged-caller regressions failed before the fixes and
  passed afterwards. Caller permission, caller exit and timeout checks pass.
- All 222 offline tests passed on Python 3.14. Shell syntax, adapter consistency,
  rule-effectiveness evidence, diff whitespace and context-schema checks passed.
- Both source and installed diff runners completed the EF #205 replay under the
  normal sandbox and configured timeout, with exit 0. Oxlint checked all 70 source
  snapshots with zero skips. Comment analysis also checked all 70 snapshots.
- Complexity now has 35 applicable changed files rather than 579 expanded files:
  19 checked and 16 retained as incomplete due to genuine ambiguous base-function
  mappings. There are no parse errors. The test matrix and mutation evidence
  remain unexecuted without approval; oracle evidence remains unrecorded.
- Both installed skill packages have the updated source, tests, workflow and
  generated adapters. Their entrypoints and existing dependency runtimes were
  preserved. Temporary replay files were removed.

No commits or pushes were made. No new test files, helper files or fixture files
were added. The remaining mapping and approval gaps are evidence limitations,
not failures addressed by these three fixes.

## Follow-up verification repair

The first regressions had three gaps: TypeScript coverage did not assert candidate
output, the complexity scope case did not produce a growth candidate, and the
caller-exit case did not inspect surviving worker processes.

- The TypeScript integration test now reuses the existing positive fixture and
  checks the rule, both TypeScript file locations, line 4 and source layer.
  Benign JavaScript remains a negative control in the mixed-language case.
- The complexity context test now has two independent branches: complexity grows
  from 1 to 3. It checks those values, the delta and the candidate in the final
  context ledger, while preserving an unchanged caller for semantic review.
- The caller starts alive and exits after the worker has spawned a child. The
  test checks that both actual process IDs disappear. Teardown removes probe
  processes even when a deliberately broken implementation fails the test.
- Removing candidate output or skipping worker termination now fails the relevant
  test at its behavioural assertion. All three faults escaped the first tests.
- The stronger cleanup case exposed unclosed supervisor pipes. The supervisor now
  closes its pipe handles on every exit, and caller-exit verification passes with
  resource warnings treated as errors.
- Final fault-injection checks rejected all three deliberately broken cases at
  the expected behavioural assertion. The corrected implementation passed all
  222 offline tests. Both installed packages match the final repository files.
