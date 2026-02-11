# find next available tickets

determine which tickets can be worked on right now:

1. identify the current active milestone (the earliest milestone with pending tickets)
2. list all pending tickets in that milestone
3. for each ticket, check if all `blockers` are in backlog/data/completed/
4. filter to only unblocked tickets (all blockers resolved)
5. sort by priority (critical > high > medium > low)
6. present the top 5 available tickets with their ID, title, priority, and what they deliver

if there are tickets that can be parallelized (no shared blockers), group them as "parallel batch".
