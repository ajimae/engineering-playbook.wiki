Branch names should be in a well formatted, consistent and descriptive format, this helps engineers easily identify what a branch does, merely by looking at just the name.

There are many naming conventions used by various engineering teams, however, we are going to employ the following git branch name conventions

`story_type-issue_summary-#jira-issue-id` or `story_type/issue_summary-#jira-issue-id`

`story-type` - the story type can be either `feat`, `chore`, `bug` etc.
`issue-summary` - this is a 2 or 3 word summary describing the branch.
`jira-issue-id` - this is the jira issue ID for the current issue.

e.g `feat-user-signin-functionality-#Y20C-11` or `feat/user-signin-functionality-#Y20C-11`