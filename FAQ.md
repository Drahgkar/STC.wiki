# FAQ

## Why doesn't coverage reach 100%?

Because not every technique in ATT&CK is something a log can actually
show you. Some describe behavior that's inherently unobservable — an
attacker's own passive network sniffing, for instance, leaves nothing
on the victim's systems by definition. Others require content
analysis a log entry can't capture, happen entirely upstream of any
monitored environment, or describe a process-state outcome an analyst
infers by correlating other evidence, rather than something with its
own log signature.

Techniques like that go into `out_of_scope_techniques.json`, each
with a written reason specific to that technique. Coverage percentages
are calculated against the in-scope count — total techniques minus
those out-of-scope ones — not against the domain's full technique
count, so a domain with a lot of genuinely unobservable techniques
isn't penalized for something no log source could ever fix. See
[`docs/coverage-methodology.md`](https://github.com/Drahgkar/STC/blob/main/docs/coverage-methodology.md)
for the full reasoning.

## Why does every entry ship with `siem_labels` set to `null`?

Because a guess that looks like a real field name is worse than an
honest `null`. Each of the five `siem_labels` keys should only hold a
value once it's been checked against that SIEM's real documentation or
a working query. Filling them in with plausible-sounding defaults
would make the catalog look more verified than it is. See
[[Adoption Walkthrough]] for how to fill these in for your own
environment.

## Why does the mind map use an expandable tree instead of a graph?

An earlier version used a force-directed radial graph, and it broke
down at scale. With 152 sources and over 700 covered techniques,
expanding more than a couple of branches at once produced overlapping
nodes and crossing lines that no amount of tuning fully resolved. An
expandable tree doesn't have that ceiling — it grows down the page
instead of fighting for a fixed amount of space, and given which nodes
are expanded, there's exactly one correct layout, computed directly,
with no physics simulation involved.

## Can I get a commercial license?

Not yet. STC is dual-licensed by design — AGPLv3 now, with a
commercial license intended as a second option down the line — but
that commercial license doesn't exist as a concrete document yet, and
there's no timeline for when it will. If you need terms the AGPLv3
doesn't offer, reach out, but know that option isn't something you can
act on today.

## Do I have to use all five SIEM fields?

No. The five keys in `siem_labels` (`google_secops`,
`splunk_sourcetype`, `elastic_ecs_dataset`, `sentinel_table`,
`wazuh_rule_group`) aren't fixed in your own copy of the catalog. If
you only use one or two of those SIEMs, the rest are just `null`
clutter you're free to drop. If you use something else entirely, you
can add a key for it. See
[`docs/schema.md`](https://github.com/Drahgkar/STC/blob/main/docs/schema.md#adding-or-removing-a-siem)
for what else needs updating when you do — the mind map's hover
display doesn't pick up a new key automatically.

## Does this replace my existing ATT&CK overlay work?

No. STC is meant to sit underneath that work, not replace it. It maps
log sources to the techniques and tactics observable in the data they
generate, which is usually the scattered, hard-to-verify part. What
you build on top of that — your detections, your overlays, your
prioritization — is still yours to do. See [[Positioning]] for more on
what this project is and isn't trying to be.

## How do I keep the catalog current when MITRE updates ATT&CK?

Rebuild `mitre_reference.json` with `ingest_mitre_stix.py` against the
new STIX bundles (`fetch_reference.sh` downloads them), then run
`validate_sources.py` to catch any technique ID in
`data_sources.json` that the new version retired or restructured. See
[`docs/tools-reference.md`](https://github.com/Drahgkar/STC/blob/main/docs/tools-reference.md)
for the full command reference.
