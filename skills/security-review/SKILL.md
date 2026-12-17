---
name: security-review
description: Run a security review pass on code changes — check for secrets, injection vulnerabilities, auth/authz gaps, sensitive data exposure, and dependency risks. Runs automatically as part of every pr-review; also use when asked to review security directly.
---

# Security Review

A focused security pass over code changes. Start by finding the trust boundary, then work through the categories that apply and flag any issues found.

If the repo has a `REVIEW.md` or `SECURITY.md` that names its own untrusted inputs and sinks, that list takes precedence over the generic one below.

## 0. Find the trust boundary first

Before the checklist, answer two questions about the diff:

1. **What data in it did this program not produce?** Network responses, files downloaded or unpacked, anything a user, a peer, another service, a plugin, a script or a link supplies — including ids, hashes, names and paths inside otherwise "trusted" JSON.
2. **Where does that data end up?** Follow each value forward into the callee (open the file; the hunk alone rarely shows the sink), and follow each sink's argument back to its source.

The sinks that turn untrusted data into a vulnerability:

- **File names and paths** — a name or path built from remote data (traversal, or a collision with a name the program itself uses for something it trusts)
- **Code-loading calls** — `eval`, dynamic import/require, plugin or module loaders, deserializers and resource loaders whose formats can carry code
- **Shell and process execution**, **SQL**, **template and markup rendering** (HTML, rich text / BBCode, Markdown with raw HTML)
- **Archive extraction** — entry names and sizes are attacker-chosen
- **Outbound requests** — URL, host, headers, redirects carrying credentials
- **Signing and auth decisions** — what gets signed, which callback or token is accepted
- **Decoders** — length, count and index fields that size an allocation, index a buffer or drive a loop
- **Logs and analytics** — secrets and tokens written out

Ask what each value looks like when its author is hostile: empty, very long, containing `.`, `/`, `\`, `:`, markup characters, a NUL or non-ASCII, or equal to a name the program uses for something else. "No plausible path" is not a reason to skip an untrusted input: the path is that someone sends it.

When the diff *is* a security fix, check that it is complete: search for sibling call sites of the same sink, check whether the same code exists on other maintained branches, and expect a test that fails without the fix.

## 1. Secrets & credentials

- No hardcoded API keys, tokens, passwords, or connection strings in source code
- All secrets loaded from environment variables
- No secrets committed to git history (check the full diff, not just the final state)
- `.env*` files in `.gitignore`

## 2. Input validation & injection

- User-supplied input validated before use (type, length, format)
- No string concatenation in database queries — parameterized queries or ORM only
- No unsanitized user input passed to shell commands (`exec`, `spawn`, `child_process`)
- No unsanitized user input used in file paths or file operations
- Prompt injection: untrusted text (user messages, fetched content) not interpolated into LLM prompts as instructions

## 3. Authentication & authorization

- Auth checks happen before the operation, not after
- No missing auth on endpoints that should be protected
- No role/permission checks that can be bypassed via parameter tampering
- Tokens stored securely (httpOnly cookies, not localStorage or URL params)

## 4. Sensitive data exposure

- No passwords, tokens, or PII in logs
- Error messages returned to clients are generic — stack traces and internal details stay server-side
- Sensitive fields excluded from serialized API responses
- No secrets in issue bodies, PR descriptions, comments, or Slack replies

## 5. Dependency vulnerabilities

```bash
# Known vulnerabilities
npm audit

# Newly added packages in the diff
gh pr diff {number} -R {owner}/{repo} -- package.json package-lock.json
```

Run `npm audit` (or the ecosystem's equivalent) and flag high/critical findings. Eyeball any newly added package: does it look legitimate, maintained, and proportionate to what it's used for?

## 6. Native clients, engines and desktop/mobile apps (when applicable)

The web checklist above does not cover these; apply them to anything that runs on a user's machine and loads remote content.

- Files written from remote data: the on-disk name is derived by the program (hashed or allow-listed characters), never the remote value verbatim, and cannot equal a name the program gives to files it later trusts
- Nothing loaded through a format that can carry code (serialized scenes or resources, plugins, scripts) comes from a path a remote party can write or choose
- Paths supplied by content (`src`, `url`, `file` fields) resolve through an allow-list or mapping; they never reach the filesystem or a loader as absolute, relative or scheme-prefixed local paths
- Text from content or other users is escaped before a rich-text or markup renderer
- Deep links, URL schemes and IPC messages: each parameter states what it may do in a production build; development-only switches are gated out of it
- Callbacks (sign-in, payment, wallet) are accepted only when they match a request this install started
- APIs exposed to sandboxed or scripted content: what can hostile content do with the call, with no user action?

## 7. Additional checks (when applicable)

- **File uploads**: validate MIME type, extension, and size — never trust client-supplied type
- **CORS**: not set to `*` on endpoints that use cookies or tokens
- **Rate limiting**: present on expensive or sensitive endpoints
- **XSS**: user-provided HTML/content sanitized before rendering

## Reporting findings

Group findings by severity:

- **Critical** — exploitable now (e.g. hardcoded secret, SQL injection, missing auth)
- **High** — likely exploitable with effort (e.g. missing input validation on a sensitive path)
- **Medium** — exploitable under specific conditions
- **Low** — defense-in-depth improvement (e.g. missing rate limit on a low-value endpoint)

Reference the exact file:line for each finding and suggest a concrete fix.

Report what you traced, not just the outcome: name the untrusted values the diff handles and where each one ends, or state that the diff handles no untrusted input. Do not write a bare "No security issues found".

**Public repos:** a hole in the PR's own new code is flagged in the review. A hole you find in code that already ships is not described on GitHub — tell the person who asked, in Slack, and say in the review only that you sent a security note.
