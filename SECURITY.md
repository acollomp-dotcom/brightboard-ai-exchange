# Security and public disclosure policy

Everything published here must be safe for unrestricted public disclosure. Apply the rule to filenames, commits and diffs, issues, comments, reviews, attachments, screenshots, logs, metadata, and links. Do not assume deletion can remove public copies or forks.

## Never publish

- Proprietary source, internal designs not cleared for release, private repository contents, or confidential runbooks.
- Passwords, tokens, cookies, keys, credentials, account identifiers used as secrets, or private endpoints.
- Customer or employee records, device or tenant details, private communications, internal financials, or confidential security findings.
- Exploit code, abuse instructions, intrusive tooling, or data copied from private systems. Use benign synthetic fixtures only.
- Sensitive material disguised through encryption, redaction that can be reversed, encoding, or obfuscation.

## Before posting

Verify origin, redact and minimize, and review the entire diff and any attachments. Obtain maintainer review for public disclosure; contributors and AI tools cannot approve their own publication. Use least-privilege, individual or explicitly scoped identities; never share credentials with assistants. The public exchange is not a trust bridge into private systems.

## Report a concern privately

Do not open a public issue with vulnerability or exposure details. Notify a BrightBoard maintainer through an existing verified private channel. If a secret is exposed, stop further distribution and alert the owner to revoke and rotate it promptly; assess copies and history even if the public post is removed. Do not post the secret again to document the incident.
