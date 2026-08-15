# Roadmap

This isn't a prioritized plan. There's no ranking here and no
timeline — just what's genuinely unresolved right now, and what's
possible but not committed to.

## Open research questions

`research_needed.json` tracks every mapping question that came up
during coverage work but couldn't be resolved with the evidence
standard the catalog holds itself to. As of this writing, 6 of the 16
entries ever logged there are still open (one partially). The rest
were researched and closed out, with the resolution kept on record
rather than deleted.

The open ones:

- **Firmware/image-change logging on network devices.** Confirmed for
  Palo Alto PAN-OS, via its `SYSTEM` log category. Still unverified
  for Cisco IOS and Fortinet FortiOS — whether either platform logs
  firmware upgrade, activation, or rollback events distinctly from
  general configuration changes.
- **Spoofed security-tool UI (T1685.003).** Unclear whether any log
  source distinguishes an attacker faking a tool's displayed status
  from the tool tampering already covered elsewhere, or whether this
  has no distinct signature of its own.
- **Browser fingerprint spoofing (T1036.012).** This technique
  describes evading a website's bot detection — arguably something
  the targeted site observes, not something the victim organization's
  own logs would show. Placement is unresolved.
- **OT supply chain compromise (T0862).** No source in the catalog
  currently covers vendor-side firmware or update-package delivery to
  OT assets. Whether OT-specific patch management platforms produce
  auditable delivery logs that could close this gap hasn't been
  checked.
- **SIM swap detection (T1451).** This is a carrier-side event —
  reassigning a phone number to a new SIM. No source in the catalog
  has visibility into carrier account systems. Whether telco APIs
  offered to enterprise customers could provide this evidence is
  still an open question.
- **Remote device-location abuse (T1430.001).** Whether MDM audit
  logs distinguish a legitimate admin-initiated device-location
  request from the same feature being abused with stolen credentials.

None of these are blocking anything. They're documented instead of
silently dropped because a tracked open question is more useful than
a mapping asserted without evidence.

## Possible, not planned

Two things come up often enough to mention here, without either being
scheduled:

- **New MITRE ATT&CK domains.** The catalog currently covers
  Enterprise, Mobile, and ICS — the three domains MITRE itself
  maintains today. Whether that expands depends on MITRE's own
  framework, not a decision this project gets to make on its own. I
  don't expect them to add a new domain, but if they do, the
  capability to bring it in is there.
- **SIEM platforms.** The five `siem_labels` keys aren't fixed in
  stone. If your environment doesn't use one of the five, or uses
  something else entirely, you're free to add or remove keys in your
  own copy of the catalog to match what you actually run — drop the
  ones that are just clutter, add the one you need. See
  [`docs/schema.md`](https://github.com/Drahgkar/STC/blob/main/docs/schema.md#adding-or-removing-a-siem)
  for what else needs updating alongside the schema when you do.

## Licensing

STC is dual-licensed: AGPLv3 today, with a commercial license
intended as a second option down the line. That commercial license
doesn't exist as a concrete document yet, and there's no timeline for
when it will. If you need terms the AGPLv3 doesn't offer, reach out —
but understand that option isn't available to act on today.
