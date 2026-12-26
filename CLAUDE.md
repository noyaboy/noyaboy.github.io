# Project notes for Claude

## Career planning
- Every career-planning session in this project, and every agent it starts, first reads
  `.claude/skills/career-plan/references/search-plan.md`, before any search, answer or edit.
  Start each agent prompt with that instruction.
- That file is private and versioned in another repository; the path is a local link. This
  repository is public and deployed as is: copy nothing from the search plan into it.
- One maintainer agent keeps the search plan. Send it every new result, ruling and finished
  search; only the maintainer or the main session edits it.
- Record nothing as decided unless the owner said so in their own words.
