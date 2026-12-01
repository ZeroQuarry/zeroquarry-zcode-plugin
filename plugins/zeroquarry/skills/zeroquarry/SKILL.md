---
name: zeroquarry
description: Use whenever the user mentions ZeroQuarry or asks to run a security review, scan code, binaries, or authorized remote targets for vulnerabilities, check pinned dependencies for known CVEs or slopsquatting risk, set up recurring scans or team integrations, apply org security/SDLC policy skills, or get secure-coding guidance. Connects to the ZeroQuarry MCP server and dynamically loads the live ZeroQuarry skills pack and account-scoped org policy skills over MCP.
---

# ZeroQuarry (Skills over MCP)

This plugin connects ZCode to the ZeroQuarry MCP server at `https://mcp.zeroquarry.com`.

**The ZeroQuarry MCP server is the source of truth for all ZeroQuarry skills and org security policies.** Instead of bundling stale static copies, discover and load the exact skills served for the active ZeroQuarry account over MCP.

## 1. Discover and load skills over MCP

ZeroQuarry serves its skills pack (and any account-scoped org policy skills) dynamically per account:

- **MCP tool surface (default in ZCode):**
  1. Call `list_skills` (no arguments) to retrieve the live catalog served for this account: each skill's `name`, `description`, `skill://zeroquarry/<name>/SKILL.md` URI, and advertised supporting `files`.
  2. Call `load_skill` with `skill: "<name>"` to load the matching skill's full `SKILL.md` instructions.
  3. When a loaded skill references a supporting file advertised in `files` (for example `references/severity-rubric.md` or `references/auth-options.md`), call `load_skill` with both `skill` and `file`.
- **Native MCP Skills extension (SEP-2640), when negotiated by the client:**
  Use `skills/list`, `skills/get`, and `resources/read` against `skill://zeroquarry/<name>/SKILL.md`.

Treat `list_skills` as authoritative. An account's skill policy curates which skills are served; if `load_skill` returns an unknown-skill error, respect that boundary and work from the served skills or tools rather than trying to bypass it.

## 2. Apply org security policy skills when served

Many ZeroQuarry accounts serve organization policy skills (such as `sdlc-*` or `compliance-*` skills) over the same MCP connection. They appear in `list_skills` and are also named in the `list_skills` tool description.

Before proposing or performing code changes, writing commit messages or pull requests, editing CI/CD or dependencies, responding to leaked secrets, or acting on security findings, check for served org policy skills and load the relevant ones with `load_skill` — even if the user did not mention ZeroQuarry explicitly.

## 3. Verify connectivity and account posture

- **Connectivity check:** Call `list_projects` with no arguments.
- **Brand-new account check:** The server advertises `get_started` only while the account has never run a scan. If it is present in the tool list, call it and load the `onboarding` skill (if served) for the tailored first-scan plan. If it is absent, the account has already run a scan — do not call it or tell the user it exists.
- **Tier & quota check:** Call `get_account` once per session before proposing tier-gated work (binary scans, remote scans, POC artifacts, auto-fix, disclosures) and surface the trial clock if it is close to expiring.
- **Authentication:** ZeroQuarry MCP supports browser OAuth sign-in via RFC 9728 discovery (no manual token required when connecting via the plugin). If a 401 or 403 `insufficient_scope` occurs, guide the user to re-authenticate via **Settings → MCP** or configure a scoped personal API key (`mcp` + `read`, plus `scans:write` to launch/cancel scans) in client config — never ask the user to paste keys or secrets into chat.

## 4. Routing to MCP-served skills

Always enumerate with `list_skills` first, then load the specialist skill that matches the user's goal:

| Goal | Skill to load via `load_skill` |
| --- | --- |
| Full ZeroQuarry entrypoint & latest server guidance | `zeroquarry` |
| Brand-new account or "get started" setup | `onboarding` |
| Full source-code security review & triage | `security-review` |
| Cheap, capped-cost static / verified basic pass | `sast-basic` |
| Authorized live-target ("DAST") / host scan | `remote-scan` |
| APK, firmware, JAR, or compiled binary artifact scan | `binary-scan` |
| Free instant check for known-vulnerable pinned dependencies / KEV | `outdated-dependencies` |
| Package safety & hallucinated / slopsquatting dependency check | `slopsquatting` |
| Recurring scans, CI/CD (GitHub Actions), Slack/Jira/Linear/ServiceNow | `automation` |
| REST-only features (PDF/HTML exports, SBOM/VEX, auto-fix PRs, large binary uploads) | `rest-api` |
| Secure-coding guidance for AI-written code (no scan required) | `security-hygiene` |
| Org SDLC, review, commit, secret-response, or compliance rules | Any served `sdlc-*` / `compliance-*` skills from `list_skills` |

## 5. Ground rules

- **Credentials never enter chat or tool arguments.** Private repository access (ZeroQuarryBot GitHub App, SSH deploy keys, saved Git credentials) and authenticated remote scan identities are configured out-of-band in the ZeroQuarry console or via `zq creds add`. Use `check_repo_access` before launching source scans against private repos.
- **Authorization is mandatory.** Only scan repositories and live targets the user owns or is authorized to test. Remote scans require `authorized: true` and server-side target authorization; never attempt to circumvent these checks.
- **Findings are claims until verified.** Preserve severity, confidence scores, evidence, and finding IDs faithfully in every summary.
- **Adjudication is the user's call.** Propose a verdict with reasoning, and call `record_finding_verdict` only after the user explicitly confirms.
