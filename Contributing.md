# Contributing

STC takes contributions from the community: new source mappings,
corrections to existing ones, and coverage of MITRE domains this
catalog hasn't reached yet. Before opening a pull request, read
[`CONTRIBUTING.md`](https://github.com/Drahgkar/STC/blob/main/CONTRIBUTING.md)
in the repository for the actual process.

## The evidence standard applies to contributions too

A mapping only belongs in `data_sources.json` if there's a specific,
checkable reason to believe the source provides evidence for it —
vendor documentation, a named event ID or log field, or independent
confirmation from more than one credible source. Similarity to a
mapping that already exists isn't enough on its own; a mapping
confirmed for one vendor's product doesn't transfer to a different
vendor's similar product without separate verification. If you're
proposing a mapping you're not fully certain of, it's more useful as
an addition to `research_needed.json`, with what would need to be
verified to close it, than as an unverified entry in the main catalog.
See [`docs/coverage-methodology.md`](https://github.com/Drahgkar/STC/blob/main/docs/coverage-methodology.md)
for the full standard.

## Before you submit

Run these against your change, in order:

```bash
python3 validate_sources.py
python3 coverage_gap_report.py
python3 generate_stc_map.py -i data_sources.json -r mitre_reference.json -o stc_map.html --matrix all
```

`validate_sources.py` confirms every technique and tactic ID you've
added actually exists in `mitre_reference.json` and sits at the right
nesting depth — fix whatever it reports before continuing.
`coverage_gap_report.py` shows what your change did to overall
coverage, and flags it if anything you've added is also still listed
in `out_of_scope_techniques.json`, a sign that entry is now stale.
`generate_stc_map.py` regenerates `stc_map.html` so the mind map
actually reflects your change, not just the underlying data file.

## What your pull request needs

- What you added, changed, or removed, and why.
- The evidence behind each new or changed mapping — a link to
  documentation, a specific event ID, whatever backs the claim.
- A comment stating you've read and agree to the CLA. See the next
  section.

## Found a problem but don't have time to fix it?

Open an issue instead. Include the source, the technique ID, and why
you believe the mapping is wrong. That's useful on its own, even
without a pull request attached.

## The Contributor License Agreement

Submitting a pull request, patch, issue attachment, or any other
content intended for inclusion in the project counts as agreeing to
the terms in [`CLA.md`](https://github.com/Drahgkar/STC/blob/main/CLA.md).
This is what lets the project stay dual-licensed. You keep the
copyright to your own contribution — the agreement grants the
maintainers the rights needed to distribute it under AGPLv3, a
commercial license, or both. To actually agree, add a comment to your
first pull request stating that you've read and agree to it.
Corporate contributors should reach out before their first
contribution to arrange a corporate-level agreement instead. Read the
full document before you contribute; it's not long, and it's not
legal advice, so if you have questions about how it applies to you,
that's a question for a lawyer, not for this wiki.

## A note on the commercial license

The CLA describes a dual-license model: AGPLv3 today, with a
commercial license as a second option. That commercial license
doesn't exist as a concrete document yet. Agreeing to the CLA doesn't
mean a commercial license is available to request right now — only
that the project is structured to offer one eventually.
