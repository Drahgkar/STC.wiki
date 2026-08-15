# Adoption walkthrough

The catalog ships generic on purpose. Every entry starts with
`status: "unknown"` and all five `siem_labels` set to `null`, because
STC documents what a source is technically capable of, not what any
one organization actually collects. Adopting the catalog means editing
`data_sources.json` so it reflects your own environment instead.

This walks through doing that for one real entry:
`windows/endpoint_os/sysmon`, the Windows Sysmon operational log.

## Step 1: find the entry

Every log source lives at
`log_warehouse.<platform>.<service>.<log source>` in
`data_sources.json`. Sysmon sits at
`log_warehouse.windows.endpoint_os.sysmon`. As shipped, it looks like
this (technique list shortened for readability — the real entry
covers 283 techniques):

```json
{
  "mitre_tactics": ["enterprise-attack:TA0001", "..."],
  "mitre_techniques": ["enterprise-attack:T1001", "..."],
  "siem_labels": {
    "google_secops": null,
    "splunk_sourcetype": null,
    "elastic_ecs_dataset": null,
    "sentinel_table": null,
    "wazuh_rule_group": null
  },
  "status": "unknown"
}
```

## Step 2: confirm the source is actually deployed

`status` records deployment, not capability — the catalog already
asserts what Sysmon is capable of; your job is only to say whether
it's running. If Sysmon is installed and logging in your environment,
change `status` to `"collected"`. If you've scoped it but haven't
rolled it out yet, use `"planned"` instead. Leave it `"unknown"` if
you genuinely don't know, rather than guessing.

## Step 3: fill in the SIEM label you actually use

Each of the five `siem_labels` keys is the field or label you'd query
in that SIEM. Fill in only the ones you use, and only once you've
confirmed the value against that SIEM's real documentation or your
own working query — an incorrect label is worse than an honest `null`,
because it looks authoritative and isn't.

For Google SecOps, Sysmon's operational log resolves to
`win:sysmon:operational`. A partially filled-in entry, with only that
one value confirmed, looks like this:

```json
{
  "siem_labels": {
    "google_secops": "win:sysmon:operational",
    "splunk_sourcetype": null,
    "elastic_ecs_dataset": null,
    "sentinel_table": null,
    "wazuh_rule_group": null
  },
  "status": "collected"
}
```

Leave the other four `null` until you've verified them the same way.
Don't fill in a plausible-looking value for a SIEM you haven't
actually checked.

## Step 4: validate before committing

Run `validate_sources.py` before committing the change:

```bash
python3 validate_sources.py
```

This confirms the technique and tactic IDs on the entry still resolve
correctly. It doesn't check `status` or `siem_labels` values — those
are yours to get right, since only you know your own environment.

## Step 5: repeat across your real coverage

There's no shortcut for this beyond repetition: go source by source
through what your environment actually runs, updating `status` and
`siem_labels` as you confirm each one. The result is a
`data_sources.json` that reflects your real deployment, layered on top
of the catalog's own coverage research, which you don't have to redo.
