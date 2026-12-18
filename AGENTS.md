# Agent instructions

Jekyll blog (Chirpy theme). Merging to `main` builds and publishes it.
These defaults apply unless the owner says otherwise.

## Simplicity
- Content lives in `_posts`. Prefer the theme's options to copying or overriding theme files.
- No new gems or plugins without a reason.

## Writing
- Unfinished posts get `published: false`. A future date is not enough: the next build after it publishes the post.
- Don't rewrite the author's words unless asked. Give images alt text.

## Checking
- CI builds the site and checks internal links. Locally: `bash tools/test.sh`.

## Git
- Branch and open a PR. Semantic commits (`feat:`, `fix:`, `chore:`), with PR titles to match.
- Link the source (ticket, issue, document) in commits and PRs.
- No secrets or personal data, including commit emails.
- Pin actions to a full commit SHA with the version in a comment.
