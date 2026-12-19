---
name: writing-for-humans
description: "Writing a doc a person reads, such as a design or research doc, decision card, README, runbook, or short answer. Use when the user names writing-for-humans or gives a word budget."
---

# Writing for humans

A person reads this doc to understand, decide, or act. The doc is a _brief_: the point first, the reasoning after, and every line one the author can defend. Sentences come from the `simple-english` skill. Agent-only text (`## Agent context`, a handoff) is not part of this skill: add it only when the user asks, with `writing-for-agents`. An agent can write the first draft. The user reviews and owns the decision part.

## Steps

1. **Write the header lines.** Put these lines at the top, before the title or right under it:
   - `For: <reader>, to <task>.`
   - `Not covered: <what the doc leaves out>.`
   - `Budget: N` only if the user gave a number. The default budget is 750 words.
   - `Kind: design` or `Kind: research` for those docs.

   Done when the reader, the task, and the scope each name something real.
2. **Open with the point.** State what you propose or found, and why, in a few sentences. Then give the detail that supports it. Done when a reader who stops after the first paragraph knows the point.
3. **Source every factual claim.** Give a short source in the text: a file, a PR, a page, or a command. Label a recommendation as yours. A design or research doc ends with a `## Sources` section for people. Done when every claim has a source or a "recommendation" label.
4. **Draw only the hard idea.** Read [Figures](references.md#figures). Done when each figure passes its rules, or the doc has none.
5. **Write the sentences with `simple-english`.** Done when its self-check passes.
6. **Fit the budget.** Tables and code blocks count. `## Sources` and any heading that ends in `(not counted)` do not; each runs until the next heading of the same or a higher level. Done when `python3 skills/writing-for-humans/scripts/check.py <doc>` exits 0.
7. **Get a fresh review.** Hand the doc and [Review](references.md#review) to a fresh-context reviewer (a subagent). Answer its questions, fix each finding, rerun step 6, and ask for a new review. Done when the reviewer passes it.
