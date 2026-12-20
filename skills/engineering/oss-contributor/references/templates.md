# Templates

Fill in the placeholders, delete what does not apply, and keep it short. Maintainers skim.

## Claim comment (issue)

    Hi! I'd like to work on this.

    Plan: <one or two sentences on the approach>.
    I'll open a PR against `<branch>` once it's ready.

If the issue is vague, ask one question first:

    Before I start: should <behavior A> or <behavior B> be the expected result?

## PR body

    ## What

    <One paragraph: what changes and where.>

    ## Why

    Fixes #<issue>. <One sentence on the user-visible problem.>

    ## How tested

    - `<project test command>`: <pass/fail, and any pre-existing failures>
    - Manual check: <steps and observed result>
    - Screenshots: <for UI changes>

    ## Notes

    <Trade-offs, follow-ups, or unrelated issues noticed along the way.>

When the project has its own PR template, fill in every section of that instead.

## Reply to review

    Thanks for the review! Pushed <commit sha>:

    - <comment 1>: <what changed>
    - <comment 2>: <what changed>

    I left <comment 3> as-is because <reason>; happy to change it if you prefer.

## Polite nudge (wait at least 1-2 weeks)

    Hi! Just checking in on this PR - is there anything else you'd like changed?

## DCO sign-off

`git commit -s` appends:

    Signed-off-by: Full Name <email@example.com>

Use the human's real name and the email tied to their GitHub account. If the project uses a CLA instead, the human signs it through the bot's link - never on their behalf.

## AI disclosure (only where the project asks or allows it)

    AI assistance: drafted with an AI coding agent; I reviewed, tested, and understand every change.

Follow the project's own required wording or checkbox when one exists.
