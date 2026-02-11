# work on a backlog ticket

read the ticket at backlog/data/pending/$ARGUMENTS.md (or backlog/data/active/$ARGUMENTS.md if already active).

follow this workflow:

1. read the ticket fully - frontmatter, context, requirements, acceptance criteria, technical notes
2. check the `blockers` field - verify all blocker tickets exist in backlog/data/completed/
3. if blockers aren't resolved, report which blockers are missing and stop
4. move the ticket to active: `mv backlog/data/pending/$ARGUMENTS.md backlog/data/active/`
5. update the frontmatter: set `status: active`, `assignee: claude-code`, `updated:` to today
6. read the relevant doc/ files listed in the ticket's "related documentation" section
7. read any existing source code that will be modified
8. implement the requirements step by step
9. verify each acceptance criterion
10. run tests if applicable (pnpm test or cargo test)
11. move to completed: `mv backlog/data/active/$ARGUMENTS.md backlog/data/completed/`
12. update frontmatter: set `status: completed`, `updated:` to today
13. commit with: `feat($ARGUMENTS): {ticket title}`
