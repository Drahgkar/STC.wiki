# Glossary

Terms used throughout the catalog, the schema, and the rest of this
wiki. For the full field-by-field schema reference, see
[`docs/schema.md`](https://github.com/Drahgkar/STC/blob/main/docs/schema.md)
in the repository.

## Platform

A product, vendor, or environment. Examples: `windows`, `aws`,
`paloalto_panos`. Platform names are lowercase with underscores
instead of spaces — a raw identifier, not a display label. The mind
map tool converts it to a readable form (`paloalto_panos` becomes
"Palo Alto PAN-OS") when rendering.

## Service

A component or subsystem within a platform. Under `windows`, services
include `endpoint_os`, `dns_server`, and `active_directory`. A
platform can have as few as one service or more than a dozen.

## Log source

A specific, distinct log or event stream — the actual thing you'd
turn on or query. Under `windows/endpoint_os`, log sources include
`sysmon`, `security`, and `powershell`. Every technique mapping
attaches at this level.

## Tactic and technique

Both refer to MITRE ATT&CK's own vocabulary. A tactic is the
adversary's goal (Persistence, Lateral Movement). A technique is a
specific way of achieving it. Every ID in the catalog is namespaced by
domain — `enterprise-attack:T1055`, `mobile-attack:T1417`,
`ics-attack:T0883` — and a sub-technique carries a suffix, like
`enterprise-attack:T1055.001`.

## `siem_labels`

The field or label you'd use to query a given log source in a
specific SIEM. Five fixed keys: `google_secops`, `splunk_sourcetype`,
`elastic_ecs_dataset`, `sentinel_table`, `wazuh_rule_group`. A `null`
value means the mapping hasn't been verified yet, not that it doesn't
apply — every entry in the catalog ships with all five values `null`.

## `status`

Whether a source is actually deployed and collecting, in a specific
environment. One of `"collected"`, `"planned"`, `"not_collected"`, or
`"unknown"`. Every entry ships as `"unknown"`, since the catalog
documents what a source is technically capable of, not any one
organization's actual deployment.

## `broad_spectrum`

Marks a source that uses dynamic, vendor-driven technique tagging
rather than a fixed list the catalog enumerates directly.
`broad_spectrum_reason` explains why, in terms specific to that
source — the flag doesn't have one fixed meaning, so the individual
reason is what matters.

## In-scope / out-of-scope

A technique is in-scope if some log source could plausibly provide
evidence for it. A technique is marked out of scope, in
`out_of_scope_techniques.json`, when the catalog has concluded no log
source can — because the behavior is inherently unobservable, requires
content analysis a log entry can't capture, happens upstream of any
monitored environment, or is a process-state outcome rather than a
discrete event. Coverage percentages are calculated against the
in-scope count, not the domain's full technique count.

## `research_needed`

An open question the catalog hasn't resolved yet — a possible mapping
without enough evidence to add it, or a technique whose correct
placement is still unclear. Each entry records what would need to be
verified to close it, and a resolved entry keeps its resolution on
record rather than being deleted.

## Evidence standard

The rule that decides whether a technique gets mapped to a source at
all: a specific, checkable reason to believe that source provides
evidence for it — vendor documentation, a named event ID or log
field, or independent confirmation from more than one credible source.
Similarity between products doesn't count. A mapping confirmed for one
vendor's product doesn't transfer to a different vendor's similar
product without separate verification.
