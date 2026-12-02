# Progress

Append only, newest last. One block per session, written before it ends, so the next session (or one started after a
summary) knows what happened without the conversation.

Each block: a `## <date> <one line>` heading, then what changed, what was verified with its evidence, what is open,
and the next step. Never rewrite an older block.
