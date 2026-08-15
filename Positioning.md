# Positioning

I built STC to document the log sources I've encountered over time and
work out, concretely, what coverage each one actually provides against
the MITRE ATT&CK framework. The goal is a tool that makes it easier to
follow good continuous monitoring practice, not another framework to
learn on top of the one you already use.

## The problem I was solving

Most of what you need to answer "what does this log source actually
detect?" already exists somewhere online. The trouble is where. It's
scattered across vendor documentation, blog posts, and community
write-ups, and a meaningful share of it sits behind a subscription or
a login. Even when you find it, mapping a log source to ATT&CK
techniques by hand is slow and easy to get wrong, especially for a
source you don't already know well.

STC exists to do that assembly work once, with a documented reasoning
trail, so you don't have to redo it every time you evaluate a new
source.

## What this complements, not replaces

STC is meant to sit alongside the ATT&CK overlays you already use, not
replace them. It maps log sources to the techniques and tactics
observable in the data they generate — the piece that's usually
missing or scattered — so your existing overlay work has a clearer
foundation under it.

It's also not a claim about your environment. Every entry ships with
`status: "unknown"`, because the catalog documents what a source is
technically capable of, not what any specific organization actually
collects. See [[Adoption Walkthrough]] for how that gets reconciled
with a real deployment.

## What I'm not claiming

I'm not claiming this replaces vendor documentation — it's built from
that documentation, not instead of it. Every mapping in the catalog
follows a specific evidence standard: a named event ID, official
documentation, or independent confirmation from more than one credible
source. Where that evidence doesn't exist, the technique goes into
[[Roadmap|open questions]] instead of getting mapped on a guess.

I did a modest search for similar projects before starting this one
and didn't find anything that covers the same ground. That's not the
same as a thorough market survey, so if something comparable exists
and I missed it, I'd genuinely like to know.
