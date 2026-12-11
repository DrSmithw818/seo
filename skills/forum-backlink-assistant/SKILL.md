---
name: forum-backlink-assistant
description: Research relevant forums, prepare helpful disclosure-aware replies for human review, and audit existing backlinks without automated posting.
---
# Forum backlink assistant

## Inputs
Website or target URL, topic, target country, relevant communities or existing backlink URLs, and any affiliation to disclose.

## Workflow
1. Inspect the target page and identify a genuine audience need. For health topics, prefer independent authoritative educational sources; do not promote prescription products or give individualized medical advice.
2. Discover relevant communities using public search and inspect their current rules. Record actual source URLs and whether links or self-promotion are permitted. Mark unclear rules as unknown, not approved.
3. For a specific real discussion, prepare an original, useful answer for human review. Disclose any affiliation; include a link only when relevant and explicitly permitted. Never invent a personal experience, testimonial, or forum identity.
4. Leave publishing to the user or an explicitly authorized integration on a community they control. Never bypass CAPTCHA, moderation, bans, login or posting restrictions. Do not mass-post or create artificial ranking signals.
5. Audit already-published links using the supplied audit.py script. A link is verified only if it is actually found; blocked or inaccessible pages are unknown. Do not infer Google indexing, authority or ranking from link presence.
6. Report forum URL, discussion URL, rules URL, relevance, approval status, draft, published URL (if supplied), link status and rel attributes. Label unknowns. Do not invent metrics or live URLs.

## Output
A short research table and individually reviewed draft(s), plus a CSV audit if existing URLs are supplied. Prefer quality and genuine participation over backlink count.

## Example prompt
Use the forum-backlink-assistant skill to research relevant communities for my website, check their rules, prepare one helpful reply for a real discussion, and verify my existing backlink URLs. Do not publish automatically.
