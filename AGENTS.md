# Working on howmor.bid

These instructions apply throughout this repository. Andrew owns the creative and editorial decisions. Codex handles implementation within the scope Andrew approves.

## Before editing

- Read the current files and check the branch, working tree, and deployment setup. Preserve unrelated work.
- Treat brainstorming, past conversations, mockups, and draft copy as ideas. Only implement the changes Andrew requests.
- Preserve everything outside that scope, including page titles, metadata, alt text, URLs, artwork, layout, and behavior. If an additional change is necessary, explain why and ask first.
- For example, replacing the homepage image leaves the browser title alone. If the new image needs alt text, propose the exact wording for approval. Never infer a public name from initials or earlier discussions.

## Development

- Work locally or on a development branch. Check what triggers deployment before pushing. Keep unapproved previews private.
- Prefer straightforward HTML, CSS, and JavaScript. Keep code readable and artwork easy to replace. Explain significant technical choices.
- Test affected behavior on desktop and mobile, including keyboard and touch interactions where relevant. Report what you could not test.

## Review and release

1. Before publishing, show a preview or diff and list every file to be added, changed, or removed. Include visible changes, behavior, and the exact before-and-after wording for titles, metadata, alt text, and other copy. Identify anything else that will change.
2. Ask for explicit approval of that revision and its destination. Approval to draft, edit, or upload to a development branch does not authorize publication. If the proposed changes differ from what Andrew approved, pause and show the difference.
3. Before committing, compare the final diff with the approved changes. Keep each release reversible. Record the previous commit and use a descriptive commit message. Never force-push or discard unrelated edits.
4. After publication, verify the live result, including any changed metadata or accessibility text. Report the commit, what you verified, and anything still pending. Distinguish a successful commit from a successful deployment.

Changes to DNS, custom domains, email, hosting settings, repository permissions, or these instructions require separate explicit approval. If access is blocked, explain the blocker and keep the approved scope intact.
