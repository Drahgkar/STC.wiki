# STC — Standard Telemetry Catalog

STC maps log sources to the coverage they actually provide against the
MITRE ATT&CK framework. Pick a source, and see exactly which
techniques it lets you detect, across Enterprise, Mobile, and ICS.

## Why this exists

> I developed this project to document various log sources I have
> encountered and to assess the coverage they provide in relation to
> the MITRE ATT&CK frameworks. Its goal is to serve as a tool that
> simplifies adherence to best practices for continuous monitoring.
> While much of the knowledge necessary for this process is available
> online, it is often scattered or requires a subscription or log in.
> Additionally, utilizing ATT&CK overlays can sometimes be confusing
> or time consuming, especially when unfamiliar with a specific log
> source. This project is intended to complement your overlays and
> addresses those challenges by mapping different log sources to the
> techniques and tactics that can be identified through the data they
> generate.

## What STC is

- A coverage catalog: 152 log sources across 40 platforms, each mapped
  to specific MITRE ATT&CK techniques with a documented reasoning
  trail.
- An interactive tree (`stc_map.html`) for browsing that catalog in a
  browser, no server or install required.
- A set of scripts for validating the catalog, reporting coverage
  gaps, and keeping it in sync with new MITRE ATT&CK releases.

## What STC isn't

- Not a SIEM, and not a detection engine. It doesn't collect, ingest,
  or alert on anything.
- Not a claim about what your environment currently collects. Every
  entry ships with `status: "unknown"` — the catalog documents what a
  source is technically capable of providing, not any one
  organization's actual deployment.
- Not a substitute for vendor documentation. It's built from that
  documentation, consolidated and cross-referenced against ATT&CK so
  you don't have to do that assembly work yourself.

## Where to go next

- **[[Adoption Walkthrough]]** — take one real source from `unknown`
  to a status and SIEM mapping that reflects your own environment.
- **[[Glossary]]** — the vocabulary the catalog and its schema use
  (platform, service, log source, tactic, technique, and so on).
- **[[FAQ]]** — answers to the questions that come up most.
- **[[Positioning]]** — how this differs from reading vendor docs
  directly or building your own tracking spreadsheet.
- **[[Roadmap]]** — open questions the catalog hasn't resolved yet.
- **[[Contributing]]** — how to propose a new mapping or correction.

For the technical reference — the full data schema, the coverage
methodology, the MITRE domain breakdown, and every script's usage —
see the [`docs/`](https://github.com/Drahgkar/STC/tree/main/docs) folder
in the repository itself. The wiki doesn't duplicate that material.
