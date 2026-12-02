# Reports and decision requests

Two shapes, so the owner can read the first line and stop, or open the rest. Write in the owner's language.

## Report (end of a task or session)

```
<one line: the outcome>

Changed for users: <what someone using the product notices, in plain words>
Checked:
| Check | Result | Evidence |
|---|---|---|
| <command or page> | <pass / fail / not run> | <ev- id, URL, screenshot path> |
Not checked by me: <specific things, in first person>
Waiting for you: <decision requests, or "nothing">
Next: <one line>
```

Rules:

- Claim only what the diff and the evidence show. A report that says more than the diff is the worst kind.
- A check that failed, came back empty or ran on an older version is written as that, never as a pass.
- "Not checked by me" is never empty unless everything that matters was checked; say which.
- Long output, file lists and screenshots go below the summary or into a file; link them.

## Decision request (commit, push, release, install, data leaving the site, a fix nobody asked for)

```
DECISION: <question>            <reversible / one-way: why>
Recommend: <option>
If yes: <what happens, who sees it, whether it can be undone>
Evidence: <check results with ev- ids, screenshots>
Not checked by me: <specific>
Options: <2 to 4, each with its consequence>
```

One decision per request. Put the evidence in the request, so approving is a real check. Reversible work (edits,
local runs, drafts) goes ahead and shows up in the report; only one-way steps wait for the owner.
