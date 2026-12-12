# Harness review

**Verdict.** Ready for a team to start a game and define its engineering contract. The installer starts with an empty design, tuning registry and board. It makes no choices about genre, platform, engine, implementation language or distribution service.

## Evidence

- The distribution suite passed on Python 3.13.18. Run `python3.13 -m unittest discover -s tests -v` at the repository root to reproduce it.
- An independent walkthrough installed into a path containing spaces. The preview made no files, a second installation refused collisions, and a disposable engineering card progressed through the recorded stages to a milestone gate and completion.
- Both skill entry points passed frontmatter validation. All four role pairs were parsed as TOML and Markdown with YAML frontmatter and checked for matching names, descriptions and instructions.
- The tests cover stale design indexes, invalid or superseded tuning references, open edit requests, overlapping systems, independent failure counters, review invalidation after a fix, reverts, splits and milestone corrections.

## Findings addressed

| Risk found during review | Change |
|---|---|
| A stopped feature could disappear from the board when its heading and row were both removed. | The checker also inspects feature and gate record filenames. A surviving record without its plan entry fails validation. |
| Splitting a gate correction could invalidate the original failed gate report. | The checker follows archived split records and requires each successor to remain a correction within the same milestone. |
| A changed build could reuse a verdict from an earlier revision. | Stage transitions bind review and playtest results to the recorded code revision. A fresh fix returns to review. |
| A post-release regression could prompt an invalid rollback of a completed milestone. | The workflow limits ordinary rollback to unconsumed integrations and preserves passed gates when scheduling later corrections. |
| Some games or platforms cannot replay every observation from a seed. | Teams can pin inputs without a random stream. External or device behavior uses documented invariants and live evidence. |

## Verification limits

The checker works on files in one checkout. It cannot prove the named commit exists, detect a record deleted along with all references to it or verify that two people independently ran the game. The role boundaries are operating instructions. Configure permissions and branch protections in the team's own tools. Live discovery in both host applications and project-specific runtime behavior need verification in the team's environment.

## Suggested improvements in priority order

1. **Add an optional Git audit.** Verify that each tested revision exists, that reviewed production paths reached the merge unchanged and that recorded integrations are ancestors of main. Compare the decision log against the base revision to catch rewritten history. Keep the existing offline checks usable before the first commit.
2. **Run checks in continuous integration.** On a clean checkout, install the starter, validate both host formats, run the distribution tests on the team's supported operating systems and exercise a failing case. In game projects, require the structural check and the actual engine suite as distinct jobs.
3. **Version the template and support upgrades.** Record the installed template revision, show a three-way preview against project customizations and let maintainers choose changes. Preserve team-specific instructions and never replace a game's design or test records during an upgrade.
4. **Measure playtest coverage.** Add a portable report format linking each acceptance criterion to its scenario, input set, revision, platform and outcome. Mark device and human checks explicitly so teams can identify missing coverage before release.
