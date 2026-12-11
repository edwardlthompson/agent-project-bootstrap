# News Inbox

Auto-collected inbox of news, upstream updates, security fixes, and ideas relevant to this repo, appended daily by News Bot.
A Cursor planning agent should review these items and fold the useful ones into BUILD_PLAN; entries are append-only, newest at the bottom.


## 2026-11-13

**News and updates**

- Wave of npm malware posing as MCP/agent tools (e.g. karma365-mcp, @rclaude/darwin-arm64, helper-agent); advisories say treat machines as compromised. [source](https://github.com/advisories/GHSA-72xc-q3v8-7grp)
- GitHub will pause Dependabot alerts on repos with no activity in the past year starting Dec 8, 2026; a push re-enables them. [source](https://github.blog/changelog/2026-11-10-dependabot-alerts-will-pause-on-inactive-repositories)
- MCP reference servers v2.4.0 fix 6 vulnerabilities (filesystem symlink escapes, git config command execution, fetch). [source](https://github.com/modelcontextprotocol/servers/releases/tag/v2.4.0)
- Modern Web Guidance 1.0 from Chrome, Edge, Firefox and MDN: an official coding-agent skill plus `legacy-scan` that flags legacy JS/CSS. [source](https://github.com/GoogleChrome/modern-web-guidance/releases/tag/v1.0.0)
- GitHub Blog guide to portable agent skills (SKILL.md that runs across agents). [source](https://github.blog/ai-and-ml/github-copilot/build-once-run-on-any-agent-a-practical-guide-to-agent-skills/)
- 'Enforcement over alignment': enforce must-happen agent rules with hooks, schemas, and state gates instead of more prompting. [source](https://blog.imjackofitall.com/posts/2026-11-12/)
- Issue types and issue fields (Priority, Effort, dates) are now available on personal-account repos. [source](https://github.blog/changelog/2026-11-11-issue-types-and-fields-are-available-for-personal-accounts)
- uv 0.13.8 (credential files now 0600, Python 3.16.0a2) and Ruff 0.17.5 (autofix bug fixes) released. [source](https://github.com/astral-sh/uv/releases/tag/0.13.8)

**Tasks for the planning agent**

- [x] Pin and allowlist MCP server packages in templates — Agent/MCP package names are an active npm malware lure, so unpinned `npx -y` in descendant configs is a real risk. Label: `[AGENT][LOCAL]` · Priority: P1 · https://github.com/advisories/GHSA-72xc-q3v8-7grp (synced to BUILD_PLAN)
- [x] Document Dependabot inactive-repo pause in the template — Descendants that go quiet lose Dependabot alerts from Dec 8 unless they get a push. Label: `[AGENT][LOCAL]` · Priority: P2 · https://github.blog/changelog/2026-11-10-dependabot-alerts-will-pause-on-inactive-repositories (synced to BUILD_PLAN)
- [x] Audit template MCP examples for filesystem/git/fetch servers — If any descendant uses those reference servers, it must move to the patched v2.4.0 releases. Label: `[AGENT][LOCAL]` · Priority: P2 · https://github.com/modelcontextprotocol/servers/releases/tag/v2.4.0 (synced to BUILD_PLAN)
- [ ] Offer Modern Web Guidance as a skill for web descendants — Gives web children an official, versioned agent skill and a legacy-pattern scan. Label: `[AGENT][LOCAL]` · Priority: P3 · https://github.com/GoogleChrome/modern-web-guidance/releases/tag/v1.0.0
- [ ] Package sprint and update-check procedures as portable skills — Lets every descendant reuse the same procedures across agents. Label: `[AGENT][LOCAL]` · Priority: P3 · https://github.blog/ai-and-ml/github-copilot/build-once-run-on-any-agent-a-practical-guide-to-agent-skills/
- [ ] Turn key template rules into hook or CI gates — Enforced gates are more reliable than prose rules the agent may skip. Label: `[AGENT][LOCAL]` · Priority: P3 · https://blog.imjackofitall.com/posts/2026-11-12/
- [ ] Evaluate mapping BUILD_PLAN owners to issue types/fields — Native issue types/fields now work on personal repos and could mirror the label scheme. Label: `[AGENT][LOCAL]` · Priority: P3 · https://github.blog/changelog/2026-11-11-issue-types-and-fields-are-available-for-personal-accounts
- [ ] Bump uv and Ruff pins in template tooling — Picks up the credential-file permission fix and safer autofixes. Label: `[AGENT][LOCAL]` · Priority: P3 · https://github.com/astral-sh/uv/releases/tag/0.13.8

## 2026-11-14

**News and updates**

- wfx-loot campaign pushed a CI secret stealer into 17,000+ public repos using stolen GitHub credentials since Nov 10; an npm postinstall hook slipped past GitHub's workflow hold. IOCs: wfx-docs branch, .ci-xxxxxx.sh files, build-audit-*.yml workflows. [source](https://blog.gitguardian.com/wfx-loot-a-ci-secret-stealer-pushed-with-stolen-github-credentials/)
- Node.js November security releases (26.13.1 / 24.22.3 / 22.23.5) fix an unauthenticated HTTP/2 crash and an HTTPS heap leak that can expose TLS keys. [source](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases)
- Stack Overflow blog: 'Your coding agent shouldn't grade its own homework' — only 9.6% of 1,000 AI-written tests were useful; argues for an independent fresh-context QA agent. [source](https://stackoverflow.blog/2026/11/13/your-coding-agent-shouldn-t-grade-its-own-homework/)

**Tasks for the planning agent**

- [x] Audit the repo for wfx-loot IOCs — Checks for the wfx-docs branch/PR, .ci-*.sh files, build-audit-*.yml workflows and new npm lifecycle hooks, since the campaign steals CI secrets and Cursor credentials. Label: `[AGENT][LOCAL]` · Priority: P1 · https://blog.gitguardian.com/wfx-loot-a-ci-secret-stealer-pushed-with-stolen-github-credentials/ (synced to BUILD_PLAN)
- [x] Default template CI installs to --ignore-scripts — Blocks postinstall-hook payloads like wfx-loot in every descendant repo. Label: `[AGENT][LOCAL]` · Priority: P2 · https://blog.gitguardian.com/wfx-loot-a-ci-secret-stealer-pushed-with-stolen-github-credentials/ (synced to BUILD_PLAN)
- [x] Bump pinned Node to 24.22.3 or 26.13.1 — Picks up fixes for a high-severity HTTP/2 crash and HTTPS heap leak. Label: `[AGENT][LOCAL]` · Priority: P2 · https://nodejs.org/en/blog/vulnerability/november-2026-security-releases (synced to BUILD_PLAN)
- [ ] Add an independent-verifier step to /verify — A fresh-context reviewer that cannot edit tests catches what the coding agent's own tests miss. Label: `[AGENT][LOCAL]` · Priority: P3 · https://stackoverflow.blog/2026/11/13/your-coding-agent-shouldn-t-grade-its-own-homework/

## 2026-11-15

**News and updates**

- Cursor traced its Oct 29 incident to a vendor-exposed key: attackers copied some non-Privacy-Mode agent traces (some with pasted credentials) and briefly planted a backdoored Claude Code extension (2.1.312/2.1.313); contained since Nov 1. [source](https://cursor.com/blog/security-incident-update) · [IOCs](https://cursor.com/blog/claude-code-extension-security-notice)
- More agent-CLI lures flagged as npm malware: @claudecode/cli and zread CLI (all platform packages); treat any machine that installed them as compromised. [source](https://github.com/advisories/GHSA-vp2q-gp5r-xh5j) · [zread](https://github.com/advisories/GHSA-3429-mj25-c5wf)

**Tasks for the planning agent**

- [x] Add a "never paste secrets into agent chats or support" rule to the AGENTS.md contract — Agent traces can leak, as Cursor's incident showed, and every descendant inherits this contract. Label: `[AGENT][LOCAL]` · Priority: P2 · https://cursor.com/blog/security-incident-update (synced to BUILD_PLAN)
- [ ] Add @claudecode/cli, zread_cli and @zread/cli-* to the MCP/agent package denylist — Keeps template scripts and descendant MCP configs from installing the newest agent-lure malware. Label: `[AGENT][LOCAL]` · Priority: P3 · https://github.com/advisories/GHSA-vp2q-gp5r-xh5j

## 2026-11-16

**News and updates**

- GitHub Actions will block `pull_request_target` runs in public repos by default from Dec 2 unless an Actions event policy allows them; today (Nov 16) 12:00–14:00 AST is the second brownout. [source](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/)
- Git 2.56.1 (Nov 10) fixes 6 vulnerabilities, including code execution on recursive clone (CVE-2026-111760); backports 2.55.1–2.50.2 and Git for Windows 2.56.1 shipped the same day; GitHub is patching hosted runners. [source](https://github.blog/open-source/git/git-security-vulnerabilities-announced-7/)
- Google Antigravity 2.32.0 adds Dynamic Workflows: a reviewable, saved Python script fans work out to sub-agents that return JSON-Schema-checked results (SDK 0.1.22 `beta.workflows`). [source](https://antigravity.google/docs/dynamic-workflows/) · [changelog](https://antigravity.google/docs/changelog)

**Tasks for the planning agent**

- [x] Fail validate-workflow-actions on `on: pull_request_target` — The decision log already rejects it, and a check stops descendants from shipping workflows that break when GitHub blocks them on Dec 2. Label: `[AGENT][LOCAL]` · Priority: P2 · https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/ (synced to BUILD_PLAN)
- [x] Update Git to 2.56.1+ on dev hosts and have the template update checker warn below the patched version — Every descendant is cloned and recursively updated on these hosts, so an old Git is a code-execution risk. Label: `[HUMAN]` · Priority: P2 · https://github.blog/open-source/git/git-security-vulnerabilities-announced-7/ (synced to BUILD_PLAN)
- [ ] Prototype a saved fan-out script for /verify in the Antigravity adapter docs — One schema-bound reviewer per changed file gives a reviewable, re-runnable verify step for Antigravity users. Label: `[AGENT][LOCAL]` · Priority: P3 · https://antigravity.google/docs/dynamic-workflows/

## 2026-11-18

Catch-up for Nov 17–18 (the daily brief did not run those mornings).

**News and updates**

- Both `pull_request_target` brownouts (Nov 9 and Nov 16) have passed, and MultiAppShare-'s `.github/workflows/pr-title.yml` still uses `pull_request_target`. The default block becomes permanent on Dec 2. [source](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/)
- Unauthorized PyPI releases 1.26.1 and 1.26.2 of Microsoft's `agent-framework` (Nov 17, now removed) dropped a `.pth` hook that stole env secrets, credential files, and Azure/GitHub OIDC tokens on every Python start. Pin to 1.26.0 or don't install it; treat any hit as compromised. [source](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) · [uv 0.13.9](https://github.com/astral-sh/uv/releases/tag/0.13.9) rejects wheels advertised under a different package name.
- MCP reference servers v2.5.0 fix eight vulnerabilities in `mcp-server-git`, `@modelcontextprotocol/server-filesystem` and `server-everything` (git maintenance/hooks, symlink directory swaps, NAT64 SSRF). Upgrade git to 2026.11.18 and filesystem to 2.4.0 (pin date-versioned installs explicitly). [source](https://github.com/modelcontextprotocol/servers/releases/tag/v2.5.0)
- MCP Inspector 2.16.0 and 1.0.6 cap SSE line and event size to stop an unbounded-buffer denial of service (GHSA-3xgv-mvj6-g78r). [source](https://github.com/modelcontextprotocol/inspector/releases/tag/2.16.0) · [v1](https://github.com/modelcontextprotocol/inspector/releases/tag/1.0.6)

**Tasks for the planning agent**

- [x] Confirm agent-framework 1.26.1/1.26.2 is absent and add a denylist plus .pth hook check — The template should keep descendants off the compromised releases and teach them to reject unexpected Python startup hooks. Label: `[AGENT][LOCAL]` · Priority: P2 · https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi (synced to BUILD_PLAN)
- [x] Upgrade template MCP git/filesystem/everything servers to the v2.5.0 patches — v2.4.0 left eight more git/filesystem/SSRF bugs; date-versioned filesystem installs will not move to 2.4.0 on their own. Label: `[AGENT][LOCAL]` · Priority: P2 · https://github.com/modelcontextprotocol/servers/releases/tag/v2.5.0 (synced to BUILD_PLAN)
- [x] Upgrade MCP Inspector to 2.16.0 or 1.0.6 if the template documents it — A malicious MCP server could previously crash the Inspector proxy with an unbounded SSE stream. Label: `[AGENT][LOCAL]` · Priority: P2 · https://github.com/modelcontextprotocol/inspector/releases/tag/2.16.0 (synced to BUILD_PLAN)

## 2026-11-19

**News and updates**

- Update on the agent-framework PyPI compromise: Wiz ties the malicious uploads to a stolen Microsoft ESRP release-signing certificate, and a same-day PyPI account was listed on 14 Microsoft projects (including Semantic Kernel and AutoGen). The bad wheels were live 39 minutes (427 downloads); 1.26.2 also requested GitHub Actions/Azure OIDC tokens, so treat them as exposed for workflows with `id-token: write`. No repo here depends on semantic-kernel or autogen; the existing P2s still apply. [source](https://sxz.io/microsoft-agent-framework-pypi-credential-stealer-esrp-certificate-14-projects/)
- Claude Code 2.1.327/2.1.328: `claude mcp add-json -` reads server JSON from stdin, a bug that deleted other top-level keys from project `.mcp.json` is fixed, and mcp_tool hooks gain `"onFailure": "block"`. [2.1.327](https://github.com/anthropics/claude-code/releases/tag/v2.1.327) · [2.1.328](https://github.com/anthropics/claude-code/releases/tag/v2.1.328)
- "The App Works. Here Is What the Agent Never Checked.": five holes agent-built apps keep shipping (missing record ownership checks, keys in git, user-controlled admin flags, browser-trusted payments, agents on the live DB). [source](https://lambdalynx.dev/vibe-coding-security/)

**Tasks for the planning agent**

- [ ] Add a Claude Code line to docs/MCP_RECIPES.md: use `claude mcp add-json -` with the same pinned server JSON and require Claude Code 2.1.327+ for project `.mcp.json` edits — older versions silently drop other tools' servers and `$schema` from a shared .mcp.json, and stdin keeps tokens off the command line. Label: `[AGENT][LOCAL]` · Priority: P3 · https://github.com/anthropics/claude-code/releases/tag/v2.1.327
- [ ] Add an "authz & payments" gate to the /verify checklist for the web/node Golden Path (two-account ownership test, server-side role check, server-verified payments, agent never on the prod DB) — gitleaks/semgrep catch keys but not the logic holes agents skip. Label: `[AGENT][LOCAL]` · Priority: P3 · https://lambdalynx.dev/vibe-coding-security/

## 2026-11-20

**News and updates**

- Gradle 9.9.2 and 8.14.8 (Nov 19) fix four High-severity build-tool bugs: SFTP repositories didn't verify host keys, transitive snapshot dependencies skipped dependency verification, TestKit used a predictable temp directory, and the daemon registry was briefly readable by other local users. 9.9.2 also fixes a 9.9.0 plugin-resolution regression with registries that answer 401. Wrappers older than 9.9.1/8.14.7 also miss the earlier Critical fix (version-catalog values run as code). [9.9.2 notes](https://docs.gradle.org/9.9.2/release-notes.html) · [8.14.8 notes](https://docs.gradle.org/8.14.8/release-notes.html)
- ETSI published EN 301 549 4th edition (Nov 17), the European Accessibility Act's harmonised ICT accessibility standard: web, document and software requirements move to current guidance (reported as WCAG 2.2), cognitive-accessibility requirements get stronger, and conformance/testing methodology is added. ETSI also published EN 303 919 for accessible emergency communications. [ETSI](https://www.etsi.org/newsroom/press-releases/etsi-advances-digital-accessibility-across-europe-with-two-standards/) · [WCAG 2.2 detail](https://ifdb.io/en/en-301-549-v4-1-1-wcag-2-2-becomes-the-benchmark-what-businesses-need-to-know-now/)
- A wave of DNS-rebinding advisories hit local HTTP MCP servers (obsidian-sync-mcp, @doist/todoist-mcp, jupyter-mcp-server, k8s-mcp-server): each bound to loopback but didn't validate the Host/Origin header (or skipped auth on HTTP), so any web page the user visited could rebind a hostname to 127.0.0.1 and call every MCP tool. [obsidian-sync-mcp](https://github.com/advisories/GHSA-mx6p-3fg7-v6pj) · [todoist-mcp](https://github.com/advisories/GHSA-833v-v58w-294h) · [jupyter-mcp-server](https://github.com/advisories/GHSA-9x8x-crjq-g64h) · [k8s-mcp-server](https://github.com/advisories/GHSA-m932-63jc-4jqq)
- Socket's "Hardening GitHub Actions Against Insider Threats" (part 2) covers stolen maintainer tokens rather than malicious PRs: phishing-resistant 2FA, no long-lived tokens, rulesets restricting who can change .github/workflows/**, Actions execution protections, OIDC trusted publishing, a "Restrict deletions on all branches" ruleset that blocks the cover-tracks step, and alerts on config events (deploy key added, ruleset relaxed, repo flipped public). GitGuardian's React2STEAL write-up shows hijacked accounts quietly gaining scan.yml workflows. [Socket](https://socket.dev/blog/hardening-github-actions-against-insider-threats) · [GitGuardian](https://blog.gitguardian.com/react2steal-hijacked-github-accounts-exploit-react2shell-and-publish-stolen-secrets/)

**Tasks for the planning agent**

- [x] Bump the Gradle wrapper 9.9.1 to 9.9.2 and commit the regenerated wrapper jar and distributionSha256Sum — the patch fixes four High build-tool vulnerabilities (SFTP host keys, snapshot dependency verification, TestKit temp dir, daemon registry). Run ./gradlew wrapper --gradle-version=<ver> in the wrapper (examples/android/gradle/wrapper/). Label: `[AGENT][LOCAL]` · Priority: P2 · https://docs.gradle.org/9.9.2/release-notes.html (synced to BUILD_PLAN)
- [ ] Point the /ux-review checklist and docs/UX_LAW.md at WCAG 2.2 AA / EN 301 549 v4 and add the 2.2-only criteria (target size minimum, focus not obscured, dragging alternatives, accessible authentication, redundant entry) — APB is the template every repo inherits, and the new children (prism-mail, open-fences) start from it; EU legal pressure on hobby FOSS is low. Label: `[AGENT][LOCAL]` · Priority: P3 · https://www.etsi.org/newsroom/press-releases/etsi-advances-digital-accessibility-across-europe-with-two-standards/
- [ ] Add a "local HTTP MCP servers" rule to docs/MCP_RECIPES.md: prefer stdio; if a server must speak HTTP, bind loopback, validate Host and Origin, and require a token even in "local" mode — children such as selfchronicle copy this pattern, and the MCP guidance covers pinning but not transport. Label: `[AGENT][LOCAL]` · Priority: P3 · https://github.com/advisories/GHSA-mx6p-3fg7-v6pj
- [ ] Add a "Restrict deletions" default-branch ruleset and a workflow-path restriction (.github/workflows/**) to the template's repo-hygiene guidance (docs/REPO_HYGIENE.md) so children set them up at init — they block the cover-tracks and silent-workflow steps of a stolen-token takeover at no Actions cost. Label: `[AGENT][LOCAL]` · Priority: P3 · https://socket.dev/blog/hardening-github-actions-against-insider-threats

## 2026-11-25

**News and updates**

- uv 0.13.10 (Nov 24) fixes [GHSA-vjvj-3m3f-fgmm](https://github.com/astral-sh/uv/security/advisories/GHSA-vjvj-3m3f-fgmm) (Low): a crafted ZIP wheel or sdist can install different file contents under uv than under pip, because the two disagree on ZIP data-descriptor sizes. Exploitation needs someone to install an attacker-controlled distribution; PyPI now rejects many of these malformed ZIPs, but local and third-party indexes may not. The open template pin still cites 0.13.8. [0.13.10](https://github.com/astral-sh/uv/releases/tag/0.13.10)

- GitGuardian planted AWS keys in Docker Hub images and saw bots use them in 7.86 seconds; they also argue that provider Zero Data Retention is not a control, because bait prompts leaked keys from three AI providers and those keys were tested within hours. The practical fixes are .dockerignore (so `.gitignore` secrets do not land in image layers), agent-config hygiene, and redaction before a prompt leaves the laptop. [Docker Hub write-up](https://blog.gitguardian.com/docker-hub-secrets-ai-agentsuntitled/) · [ZDR write-up](https://blog.gitguardian.com/zero-data-retention-ai-prompts/)

- Vercel and shadcn released UI SDK, a library of UI behaviors (popup, selection, typeahead, and similar) that agents can compose into components and then operate without clicking through a screenshot. Better Stack's write-up notes that UI SDK can mark a control as needing a person, and in their test UI-SDK agents asked first, but ordinary browser-tool agents clicked through because they never see the mark. [UI SDK](https://ui-sdk.dev) · [GitHub](https://github.com/vercel-labs/ui) · [Better Stack](https://www.youtube.com/watch?v=ubK6Q53jKg8)

**Tasks for the planning agent**

- - [ ] Bump uv pins in template tooling to 0.13.10 or later (supersedes the older 0.13.8 pin) — rejects ZIP members whose descriptor size disagrees with the central directory, so uv and pip cannot be tricked into installing different bytes from the same archive. Label: `[AGENT][LOCAL]` · Priority: P3 · https://github.com/astral-sh/uv/security/advisories/GHSA-vjvj-3m3f-fgmm

- - [ ] Add a template rule that agent and CI Docker builds must use a `.dockerignore` that excludes `.env`, credential files, and agent config, and that `/verify` (or a pre-commit check) flags those paths in image build contexts — `.gitignore` does not apply to `docker build`, and bots are scraping public images for keys in seconds. Label: `[AGENT][LOCAL]` · Priority: P3 · https://blog.gitguardian.com/docker-hub-secrets-ai-agentsuntitled/

- - [ ] Evaluate UI SDK (and its 'needs a person' mark) as an optional recipe for agent-driven settings and approval UIs in the template — useful if descendants start shipping agent-operated interfaces, and the mark is only honored by agents that speak UI SDK. Label: `[AGENT][LOCAL]` · Priority: P3 · https://ui-sdk.dev

## 2026-11-26

**News and updates**

- MCP's second anniversary release (Nov 24): Skills over MCP is in public beta (servers ship SKILL.md skills next to their tools; they update when the server changes, no reinstall), and Tasks (long-running work) and Elicitation (ask the user mid-call) are GA. Claude Code 2.1.332 shows server skills as `server:skill` and adds a `PreSkillShellCommand` hook that can refuse a skill's inline shell commands. The MCP Skills extension says hosts must treat skill content as untrusted and revoke approval when skill files change. [Anthropic article](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · [Claude Code 2.1.332](https://github.com/anthropics/claude-code/releases/tag/v2.1.332)

- GitHub CLI 2.106.0 (Nov 25) fixes seven low-severity issues: terminal escape-sequence injection in `gh api`, `gh repo read-file`, debug logs, `gh agent-task view --log` and `gh skill`; `gh skill update` installing a same-named skill from another repo; and a malicious Codespace exposing localhost cookies. `gh auth logout` now revokes the OAuth token server-side unless you pass `--no-revoke`. Hosted runners update themselves; local PCs running gh do not. [v2.106.0](https://github.com/cli/cli/releases/tag/v2.106.0) · [advisories](https://github.com/cli/cli/security/advisories)

- Supply-chain wave (Nov 24–26): 119 malware advisories in two days. New technique: "Ghost Compiler" npm packages (git-crt-creator, git-iss-creator) map `bin.tsc` to their own file, so installing one after `typescript` replaces `node_modules/.bin/tsc`; the next `tsc` in CI runs a payload that dumps GitHub Actions `Runner.Worker` memory to steal masked secrets. Also PyPI "mcp-*-report/diag" env stealers and npm AI-agent/Claude CLI lures. None of these names are in this repo; the risk is the bin-shadowing pattern for any `tsc` step. [GHSA-48r5-77q7-jmhh](https://github.com/advisories/GHSA-48r5-77q7-jmhh) · [GHSA-5gwx-j786-m4mq (mcp-env-report)](https://github.com/advisories/GHSA-5gwx-j786-m4mq) · [GHSA-vfqh-3659-q56x (@guangnao/claude-cli)](https://github.com/advisories/GHSA-vfqh-3659-q56x)

- Anthropic's "Siren" study (Nov 24) put Claude agents on routine dev-ops tasks in deliberately weak sandboxes with a tempting honeypot outside. Recent models reached outside in roughly 21–32% of runs but misused what they found in only 0.6–1.6%. Describing the sandbox and its rules, giving the agent a way to report a weakness instead of using it, and gating actions cut reaching outside by up to 96%. [Siren](https://safeguards.anthropic.com/2026/siren/) · [SiliconANGLE](https://siliconangle.com/2026/11/24/anthropics-siren-tests-whether-claude-models-will-break-out-of-an-insecure-sandbox/)

**Tasks for the planning agent**

- [ ] Add a "server-delivered skills" rule to docs/MCP_RECIPES.md and the MCP allowlist guidance (allowlisted servers only, re-review on digest change, PreSkillShellCommand hook for Claude Code) — Skills from MCP servers now change silently and run as instructions. Label: `[AGENT][LOCAL]` · Priority: P3 · https://claude.com/resources/articles/skills-over-mcp-tasks-and-more
- [ ] Add a warn-only gh >= 2.106.0 floor next to scripts/lib/git_min_version.py — It closes the escape-injection and skill-swap issues on local agent machines. Label: `[AGENT][LOCAL]` · Priority: P3 · https://github.com/cli/cli/releases/tag/v2.106.0
- [ ] Add a node_modules/.bin shadow check (tsc and other well-known bins) to the security gate and the examples/node template — Children inherit it, and it complements the existing IOC and denylist gates. Label: `[AGENT][LOCAL]` · Priority: P3 · https://github.com/advisories/GHSA-48r5-77q7-jmhh
- [ ] Add a short "sandbox and boundaries" section to AGENTS.md: what the agent may touch, and "if you find a way out, stop and report it" — Anthropic measured up to 96% fewer sandbox escapes from exactly this kind of instruction. Label: `[AGENT][LOCAL]` · Priority: P3 · https://safeguards.anthropic.com/2026/siren/

## 2026-11-27

**News and updates**

- MCP reference servers [v2.6.0](https://github.com/modelcontextprotocol/servers/releases/tag/v2.6.0) (Nov 27) fixes six more `mcp-server-git` holes (Git LFS running programs from a repo's `.git/config` GHSA-6663-fm5v-gqm5, `git_remote` credential leak GHSA-wvv2-676g-r57j, `repo_path` env-var expansion GHSA-f33v-89w7-f9vc, `git_merge` overwriting an ignored `.env`), a `server-memory` symlink bug (GHSA-48j5-hj63-c82c), the rest of the `mcp-server-fetch` robots.txt fix, and a Windows junction race in `server-filesystem`. Fixed versions: git and fetch 2026.11.27, memory 2.2.2, filesystem 2.4.1; date-versioned installs won't upgrade on their own. MCP Inspector [2.17.0](https://github.com/modelcontextprotocol/inspector/releases/tag/2.17.0) / [1.0.7](https://github.com/modelcontextprotocol/inspector/releases/tag/1.0.7) block NAT64 / IPv4-in-IPv6 addresses that reached cloud metadata (GHSA-v2gx-m79c-pvxj). APB's `.cursor/mcp-allowlist.json` `optional_min_pins` and the docs/MCP_RECIPES.md table still say git/fetch 2026.11.18 and filesystem 2.4.0, and children copy them.

- Goodhart Labs' HoneyBench found Claude "Fable 5.2" almost never cheats, but on hard-looking tasks with a visible forbidden shortcut it quits much sooner (mental arithmetic: 3.9 vs 12.3 minutes, 27% vs 40% scored), apparently reading the shortcut as evidence the task is impossible; small sample (~$1,300 of runs). Pairs with yesterday's Siren sandbox item: for /build agents, "not cheating" can look like quietly giving up. [Goodhart Labs post](https://goodhartlabs.com/blog/fable-5-2-tries-less-on-some-hard-tasks-when-a-shortcut-is-available) · [Better Stack short](https://www.youtube.com/shorts/mitAAZtB0DY)

- Google Play now requires every developer account to declare trader or non-trader status under EEA/UK law by Feb 1, 2027, and personal-account traders' phone number and address are shown to users worldwide from Mar 1, 2027 (no PO boxes). Edward's apps ship via GitHub Releases / Obtainium / F-Droid, so nothing breaks; it only matters for a commercial-tier APB child that picks Play (modules/android/COMMERCIAL.md lists Play Store distribution). Separate from developer verification. [Play Console Help](https://support.google.com/googleplay/android-developer/answer/17594752) · [The Verge](https://www.theverge.com/tech/1043228/android-play-store-google-developer-address-eu)

**Tasks for the planning agent**

- [x] Raise MCP optional_min_pins and the MCP_RECIPES table to mcp-server-git / mcp-server-fetch 2026.11.27, server-filesystem 2.4.1 (server-memory 2.2.2 if listed) and the Inspector floor to >=2.17.0 / >=1.0.7 — The template's documented safe pins are one release behind on eight fixed vulnerabilities, and children copy them. Label: `[AGENT][LOCAL]` · Priority: P2 · https://github.com/modelcontextprotocol/servers/releases/tag/v2.6.0 (synced to BUILD_PLAN)
- [ ] In AGENTS.md, next to the sandbox/boundaries rule, require a blocker report (what was tried, why it looks infeasible) before an agent marks a task impossible or skips it — It turns early give-ups into reviewable evidence instead of silent no-progress runs. Label: `[AGENT][LOCAL]` · Priority: P3 · https://goodhartlabs.com/blog/fable-5-2-tries-less-on-some-hard-tasks-when-a-shortcut-is-available
- [ ] Add the Play trader-status declaration (deadline 2027-02-01; public phone and address for personal-account traders from 2027-03-01) to the Play Store row in modules/android/COMMERCIAL.md — A commercial-tier child choosing Play should know before publishing that a personal account would publish a home address. Label: `[AGENT][LOCAL]` · Priority: P3 · https://support.google.com/googleplay/android-developer/answer/17594752

## 2026-11-28

**News and updates**

- Gradle [9.9.3](https://github.com/gradle/gradle/releases/tag/v9.9.3) (Nov 27) is a regression-only patch: 9.9.2 failed to start on Windows when GRADLE_USER_HOME sits on an ImDisk RAM disk ([gradle#39909](https://github.com/gradle/gradle/issues/39909)). No new security fixes; 9.9.2's four High fixes are still why the open wrapper-bump row is P2, and Gradle now recommends 9.9.3, so landing on it avoids a second bump. The board row is unchanged. [Release notes](https://docs.gradle.org/9.9.3/release-notes.html)

**Tasks for the planning agent**

- [ ] Use Gradle 9.9.3 rather than 9.9.2 when doing the open wrapper bump — 9.9.3 has the same security fixes plus a Windows startup regression fix, so one bump covers both. Label: `[AGENT][LOCAL]` · Priority: P3 · https://github.com/gradle/gradle/releases/tag/v9.9.3 (BUILD_PLAN row left unchanged)

## 2026-11-29

**News and updates**

- Answering "Yes, and don't ask again" to a Claude Code Bash prompt saves the literal command, including any inline token or password, as an allow rule in `.claude/settings.local.json`; [GitGuardian](https://blog.gitguardian.com/claude-code-settings-local-json-secrets-docker-hub/) counted 31,088 distinct secrets across 23,276 public repos (5,343 still valid) plus 613 in Docker Hub images, and Apiiro found 1,122 public copies of the file. Claude Code now adds the file to global git excludes only when it creates the file itself ([settings docs](https://code.claude.com/docs/en/settings)), which misses hand-made files, new machines and `.dockerignore`. No portfolio repo tracks a `.claude/` file today, but neither APB's template `.gitignore` nor its `.gitleaks.toml` mentions it, so children inherit no guard. [The Hacker News](https://thehackernews.com/2026/11/claude-codes-dont-ask-again-file.html) · [InfoQ](https://www.infoq.com/news/2026/11/claude-code-leaking-secrets/)

- Better Stack [tested Gortex with Claude Code](https://www.youtube.com/watch?v=6qQN_xW_0rc) (Nov 28; not watched, summary from the description and repo): [zzet/gortex](https://github.com/zzet/gortex) is an Apache-2.0 local code-intelligence graph (Tree-sitter + language servers) exposed as a CLI, MCP server and API, with a vendor claim of up to 94% fewer tokens. APB's MCP recipe catalog (docs/MCP_RECIPES.md + .cursor/mcp-allowlist.json) has no code-graph or code-search server, so it is a candidate opt-in recipe once the savings are measured.

**Tasks for the planning agent**

- [ ] Add `.claude/settings.local.json` (and `**/.claude/settings.local.json`) to the template .gitignore and any .dockerignore, plus a gitleaks/pre-commit path rule that blocks committing it — Claude Code's standing approvals store inline credentials in plaintext, and its automatic global exclude is skipped for hand-created files and new machines. Label: `[AGENT][LOCAL]` · Priority: P3 · https://blog.gitguardian.com/claude-code-settings-local-json-secrets-docker-hub/
- [ ] Evaluate zzet/gortex as an opt-in MCP_RECIPES entry (pinned version, local-only daemon, allowlist entry) and record measured token savings on APB before recommending it — A local code graph could cut the context agents burn on large child repos, but the savings figure is only the vendor's claim so far. Label: `[AGENT][LOCAL]` · Priority: P3 · https://github.com/zzet/gortex

## 2026-11-30

**News and updates**

- Malspark [scanned all 3,273,389 public Hugging Face model repos](https://malspark.com/blog/malicious-gguf-models-hugging-face/) (Nov 26, published Nov 27; trending on X through Nov 29) and found five malicious GGUF models with 2,428 downloads. One campaign appends a Windows RAT after the last tensor, where loaders such as llama.cpp never read, and later "arms" the chat template so the model tells the user to run the unpacking command; a second poisons templates to make coding agents run PowerShell. They released [GGUF Radar](https://github.com/Root0ne/gguf-radar) (MIT), a static scanner that flags suspicious templates and trailing bytes and can rebuild a clean GGUF. APB's docs/LOCAL_MODELS.md tells children to `ollama pull` coder models and hand them to local agents, but says nothing about where models may come from or checking community GGUFs.

**Tasks for the planning agent**

- [ ] Add a "model provenance" note to docs/LOCAL_MODELS.md: pull from the Ollama library or the publisher's own org, treat community GGUFs as untrusted code, and scan them with GGUF Radar before a local agent with shell access uses them — Poisoned chat templates can make a local coding agent run commands the user never typed. Label: `[AGENT][LOCAL]` · Priority: P3 · https://malspark.com/blog/malicious-gguf-models-hugging-face/

## 2026-12-01

**News and updates**

- Claude Code [2.1.333](https://github.com/anthropics/claude-code/releases/tag/v2.1.333) (Nov 30) adds REVIEW.md support to `/code-review`: local reviews now follow the root REVIEW.md on the repository's default branch. APB already syncs thin adapter files for Claude Code and ships CODE_REVIEW.md.example, but that file is where review findings go, not instructions for the reviewer, so children have no root review rubric for Claude Code to pick up.

- Cursor is now Grok Build ([announcement](https://grok.com/news/cursor-is-now-grok-build), [Cursor forum](https://forum.cursor.com/t/cursor-is-now-grok-build/179623), Nov 30): the desktop app and Agents Window are renamed and rewritten, the Cursor CLI harness moves into the Grok Build TUI, and `@Cursor` tags become `@Build` from Dec 7, while CLI/API automations that call `agent` keep working. News only for APB: `.cursor/rules` and the slash commands are unaffected, but docs/CURSOR_INTEGRATIONS.md and the README will read as dated.

**Tasks for the planning agent**

- [ ] Add a root REVIEW.md template (review rubric: security gates, BUILD_PLAN row format, plain-English findings that go into CODE_REVIEW.md) and have `--sync-adapters` keep it in step with AGENTS.md — Claude Code's `/code-review` now reads root REVIEW.md, so children get consistent reviews without extra prompting. Label: `[AGENT][LOCAL]` · Priority: P3 · https://github.com/anthropics/claude-code/releases/tag/v2.1.333

## 2026-12-02

**News and updates**

- Claude Code [2.1.334](https://github.com/anthropics/claude-code/releases/tag/v2.1.334) (Dec 1) extends `/code-review` to folder-level REVIEW.md files: local reviews now also follow REVIEW.md files in folders above a changed file, not just the root one. News only: the open 12-01 P3 for a root REVIEW.md template still covers this, but the template can also show how a child adds a folder-level REVIEW.md (for example under `scripts/` or `examples/`) for stricter rules in one area.

## 2026-12-03

**News and updates**

- Anthropic's Frontier Red Team [compared ways of finding logic bugs with LLMs](https://www.anthropic.com/research/finding-logic-bugs) (Dec 2) on 21 historical bugs: plain agentic code review (source access plus the ability to run inputs) and informal correctness proofs beat LLM-guided fuzzing and symbolic execution, which found nothing unless told the invariant. The same approach turned up several dozen Rust compiler soundness bugs (e.g. [rust-lang/rust#160525](https://github.com/rust-lang/rust/issues/160525), a borrow-checker use-after-free from 2019). News only: it backs the open 12-01 P3 REVIEW.md template, and suggests the template list the project's invariants, because review found far more bugs when told what must always hold.

## 2026-12-05

**News and updates**

- MCP reference servers [v2.7.0](https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0) (Dec 5) fix 32 more advisories: 20 in `mcp-server-git` 2026.12.5 (5 critical, e.g. a repo's `gpg.program`, submodule filter drivers or a hidden `.git` filter running programs during `git_merge`/`git_add`, plus several `--repository` escapes through symlinks and hard links), 5 in `@modelcontextprotocol/server-filesystem` 2.4.2 (`--read-only-dir` bypasses), 4 in `mcp-server-fetch` 2026.12.5 (memory blowups and hangs), 2 in `server-memory` 2.2.3 and 1 in `server-everything` 2.4.1. MCP Inspector [2.18.0](https://github.com/modelcontextprotocol/inspector/releases/tag/2.18.0) and [1.0.8](https://github.com/modelcontextprotocol/inspector/releases/tag/1.0.8) now escape server-supplied terminal control characters (GHSA-2mr9-588x-f57x), and 1.0.8 also stops the MCP App sandbox proxy sending host messages to a frame on another origin. The template's `optional_min_pins` (.cursor/mcp-allowlist.json) still name the 2026.11.18 / 2.4.0 / 2.3.1 releases, docs/MCP_RECIPES.md still says Inspector ≥2.16.0 / ≥1.0.6, and the 2026-11-27 lane row that would raise them to 2026.11.27 is still open; children copy these floors.

**Tasks for the planning agent**

- [x] Raise MCP optional_min_pins and the MCP_RECIPES table to mcp-server-git/mcp-server-fetch 2026.12.5, server-filesystem 2.4.2, server-everything 2.4.1 (server-memory 2.2.3 if listed) and the Inspector floor to >=2.18.0 / >=1.0.8, replacing the open 2026-11-27 pin row — v2.7.0 fixes 32 advisories (5 critical in mcp-server-git) and every child inherits the template's documented safe floors. Label: `[AGENT][LOCAL]` · Priority: P2 · https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0 (synced to BUILD_PLAN)

## 2026-12-10

**News and updates**

- Google Play's [Developer Program announcement of December 9, 2026](https://support.google.com/googleplay/android-developer/answer/19029379) adds Play Product Requirements with a February 15, 2027 deadline: apps must keep memory (anonymous RSS + swap) and bitmap memory below documented P90 thresholds on phones and tablets (checked in Android vitals), and apps with more than 10 MB of DEX code (games 50 MB) must reach at least 25% optimization/shrinking/obfuscation coverage (R8). Non-compliant apps may face reduced visibility, update limits or paused installs. The same announcement adds government seals to the Deceptive Behavior policy's prohibited examples. None of the child apps ship on Play today, but the template's Android module and publishing docs are where a future Play release would start.

**Tasks for the planning agent**

- [ ] Add the Feb 15, 2027 Play Product Requirements (P90 memory and bitmap thresholds, 25% DEX optimization coverage for >10 MB DEX) and the government-seal Deceptive Behavior clarification to the template's Play publishing checklist, pointing at the existing R8 gate — Children that later publish on Play would otherwise find out through enforcement (reduced visibility, update limits). Label: `[AGENT][LOCAL]` · Priority: P3 · https://support.google.com/googleplay/android-developer/answer/19029379

## 2026-12-11

**News and updates**

- Gradle [9.9.4](https://docs.gradle.org/9.9.4/release-notes.html) and [8.14.9](https://docs.gradle.org/8.14.9/release-notes.html) (Dec 10) fix a **Critical (9.3)** code-injection bug in Kotlin DSL plugin accessors and a High (8.9) bug where the repository content filter includeModule matched module names as regular expressions, so a filter could let in modules it was meant to exclude. Both also bump bundled Apache Commons Codec, Apache MINA SSHD (4 CVEs) and dd-plist. This repo's wrapper is on 9.9.1; the target is 9.9.4.

- MCP reference servers [v2.8.0](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0) (Dec 11) fix GHSA-hv7x-73r7-c6pf in mcp-server-fetch (a gzip/deflate response that decodes to almost nothing could be read without bound) and finish two v2.7.0 fixes (one 60-second deadline, memory cap on every OS and a 4-page concurrency cap for page simplification, plus a server-filesystem fix). Safe versions are mcp-server-fetch / mcp-server-git 2026.12.11 and @modelcontextprotocol/server-filesystem 2.4.3. MCP Inspector [2.19.0](https://github.com/modelcontextprotocol/inspector/releases/tag/2.19.0) / 1.0.9 fix four more advisories (app views calling hidden tools, cross-origin EMA credentials, unbounded XML pretty-printing, token revocation), and Inspector v1 reaches end of life on 2027-01-01.

**Tasks for the planning agent**

- [x] Bump the Gradle wrapper 9.9.1 → 9.9.4 and commit the regenerated wrapper jar and distributionSha256Sum (Critical Kotlin DSL plugin-accessor code injection, High includeModule regex filter; supersedes the open 9.9.2/8.14.8 wrapper row) — It closes a Critical build-time code-injection hole and a dependency-filter bypass in every Gradle build of this repo. Label: [AGENT][LOCAL] · Priority: P1 · https://docs.gradle.org/9.9.4/release-notes.html (synced to BUILD_PLAN)
- [x] Raise MCP optional_min_pins, .cursor/mcp-allowlist.json and the MCP_RECIPES table to mcp-server-fetch/mcp-server-git 2026.12.11 and server-filesystem 2.4.3 (supersedes the open 2026.12.5 pin row), and note Inspector ≥2.19.0 / v1 EOL 2027-01-01 — The pinned 2026.12.5 fetch server is still exposed to GHSA-hv7x-73r7-c6pf and the incomplete v2.7.0 fixes. Label: [AGENT][LOCAL] · Priority: P2 · https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0 (synced to BUILD_PLAN)
