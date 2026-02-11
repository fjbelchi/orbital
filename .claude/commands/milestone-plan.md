# plan milestone execution

create an execution plan for milestone $ARGUMENTS:

1. read all tickets for the specified milestone from backlog/data/pending/
2. build a dependency graph from the `blockers` field
3. identify parallel execution groups (tickets that can run simultaneously)
4. order groups by dependency chain
5. for each group, list tickets with: ID, title, priority, estimation, blockers
6. identify the critical path (longest chain of dependent tickets)
7. suggest team allocation if multiple agents will work in parallel

present the plan as numbered execution phases with parallel groups.
