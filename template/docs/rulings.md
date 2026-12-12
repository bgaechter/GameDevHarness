# Design rulings

The game-designer writes decisions. The orchestrator serializes publication on main. Start at R-001 and increment without gaps. Search standing rulings first. Cite the applicable GDD sections even for a gap. Use one header line followed by two labeled lines. Keep a blank line between entries.

```text
R-NNN · YYYY-MM-DD · GDD §N · Q: <precise question>
Ruling: <the smallest decision that closes the gap>
Why: <the design pillar and consequence that justify it>
```

For a GDD self-contradiction insert `· GDD-EDIT-NEEDED` before `· Q:` and describe the precise human edit. Only the human edits the GDD. Once it lands, append `· RESOLVED in GDD v1.1` immediately after the marker, using the actual version. A request on a superseded ruling is moot. If it survives, mark it on the successor. The checker uses mutually exclusive resolved and moot annotations.

For corrections, preserve the original question, decision and reason. Append a new ruling stating only the changed clauses and explicitly incorporating surviving clauses by reference. Annotate both headers with the immediate link. Use this order, omitting unused segments.

```text
R-002 · 2026-01-02 · GDD §2 · GDD-EDIT-NEEDED · supersedes R-001 · SUPERSEDED by R-003 · Q: ...
```

Retag affected tuning keys to live authority. Run `python3.13 scripts/harness.py index` then `python3.13 scripts/harness.py check`. Publish the entry, related annotations and index together. Coordinate any required registry edits. A historical citation does not authorize a live input.

## Decisions
