# Release notes outline

Write your own notes for the release. Answer each question in one or two sentences.

- What changed for the user?
- Which issue asked for it, and which pull request changed it? Add both links.
- Which commit on main was checked? Add the link to the successful run.
- What are the known limits?

Before you publish, compare two values:

1. the commit ID shown on the successful run for a push to main
2. the commit behind your tag: `git rev-parse YOUR_TAG^{commit}`

They must be the same.
