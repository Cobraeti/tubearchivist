# Coding agents on tubearchivist

These guidelines apply to agents working on this fork.

## Allowed usage

Agents may perform read-only inspection and coding work in this repository, including:

- Investigating features and bugs
- Editing source and test files
- Creating commits on branches in this fork
- Pushing commits to `Cobraeti/tubearchivist`
- Reviewing and proposing changes
- Updating documentation

The repository owner has explicitly authorized agents to commit and push changes to this fork.

## Change discipline

When modifying existing code, keep changes limited to what the requested task requires.

- Preserve existing line breaks, blank lines, comments, docstrings, and wording unless changing them is required for the task.
- Do not reformat or rewrite surrounding code as part of a targeted change.
- Avoid unrelated cleanup, renaming, or behavior changes.
- If a requested change appears to require broader refactoring, explain the need and keep the diff focused on that requirement.

## Pull request restrictions

Agents must **never** submit, create, open, or update a pull request to the original project:

- `tubearchivist/tubearchivist`

Agents may prepare local changes or provide a PR description for the user, but PR submission to the upstream repository remains forbidden unless the repository owner later explicitly replaces this restriction.

## Repository scope

You may work only in:

- Owner: `Cobraeti`
- Repository: `tubearchivist`

Do not push to or open pull requests in any other repository.
