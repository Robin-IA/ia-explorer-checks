# Watch history

What was consulted to keep the checks current, when, and what came of it.
Newest first. [sources.md](sources.md) says what to read; this file says
what was read.

Each entry gives the date, who ran it (the weekly task or a manual
check), the window, and one row per source:

- **read**: read, with what was there.
- **not read**: did not load or was skipped, with why. Not the same as
  "no news".

Issues filed are linked from the row that led to them. Entries are added,
never edited.

## 2026-12-28: weekly task

Window 2026-12-20 to 2026-12-28.

| Source | Result | Outcome |
|---|---|---|
| OWASP Top 10 | read: no commits in the window | none |
| OWASP ASVS | read: no commits in the window; `latest` release still v5.0.0 | none |
| OWASP AISVS | read: 3 commits, all 1.02 development (AGENTS.md process note, a glossary appendix addition, a models-used update); no release since v1.01 (2026-10-16), which the checklist cites | none |
| OWASP Secure Headers | read: mostly dashboard file syncs and Analysis Tools list additions (alexi.sh, Goose Tools, an automatic QA grader) plus a PR-template reorganization; no header recommendation or value changed | none |
| OWASP Cheat Sheet Series | read: dozens of commits. Checked the files the checklist cites directly: the CSRF sheet only added framework doc links to its standard header-name list (no change to the SameSite requirement this checklist already states); the CSP sheet had a non-breaking-space cleanup; the XSS sheet's CSS-context guidance was reworded to recommend `element.style.setProperty` with an allowlisted value over raw CSS hex encoding — this checklist's CSS-context item (security-review.md:30-37) already says exactly that, from issue #7; no SSRF or File Upload sheet changes | none |
| MDN blog feed | read: no entries in the window (newest 2026-06-15) | none |
| Xygeni: OWASP Top 10 2025 explained | not read: background only, not watched | none |
| GitHub Advisory Database (pip, npm) | read: pip advisories for WsgiDAV, zeep, Snowflake drivers, AbstractIntegratedModule (x3), mcp-shell-server, suricata-update, pypdf, Wildcard Match, svglib, sqlparse, Pillow, numcodecs, ujson; npm for Novu, line/liff, OpenClaw (x7), domutils (x5), enclave-vm, sanitize-html, chrome-devtools-axi, KeyGuard Express, Hono, pnpm, es-toolkit, postcss-selector-parser, better-auth, axios, vm2 (x2), Highcharts/Vaadin, probe-image-size. None is on the explorer stack | none |
| OSV.dev | not read: answers only queries for a named package and version, and none was needed; `js_libraries.py` queries it live | none |
| Retire.js | read: entries added to `jsrepository.json` for axios, es-toolkit and handlebars (2026-12-23 and 2026-12-27), which `js_libraries.py` reads live | none |
| CISA KEV | read: 6 added with `dateAdded` in the window (Quantum CatDV x2, Movable Type x2, ServiceNow AI Platform, Apple iOS/iPadOS); none is a Chromium/Chrome entry and none touches the explorer stack | none |
| Wordfence | not read: HTTP 202 bot challenge; WordPress only | none |
| Playwright for Python | read: still v1.66.1 (2026-12-18), no release in the window; `requirements.txt`'s `playwright>=1.66.1` floor already matches | none |
| Git security advisories | read: no advisory in the window; the latest is GHSA-vp2w-7xxj-jvxr (2026-11-10), already handled | none |
| Mozilla HTTP Observatory | read: two dependency-bump commits only; no release since 1.7.2 (2026-10-26); nothing changes the scoring rubric | none |
| securityheaders.com | not read: HTTP 403 | none |
| SSL Labs | read: a test form with no news; TLS is left to the host | none |
| axe-core releases | read: latest is still 4.14.1 (2026-11-16), already `AXE_VERSION` | none |
| W3C WAI feed | read: no entry published in the window; newest is still 2026-11-10 | none |
| WCAG | read: two commits, a grammar fix and markup-indentation cleanup only; no criteria wording changed | none |
| `requirements.txt` floors | read: latest html5lib 1.1, playwright 1.66.1, ruff 0.17.8, bandit 1.9.4, pip-audit 2.10.1, pytest 9.2.0; all at or above their floors | none |

## 2026-12-21: weekly task

Window 2026-12-13 to 2026-12-21.

| Source | Result | Outcome |
|---|---|---|
| OWASP Top 10 | read: no commits in the window | none |
| OWASP ASVS | read: no commits in the window; `latest` release still v5.0.0, re-tagged 2026-12-08 | none |
| OWASP AISVS | read: 15 commits, all 1.02 development (kill-switch wording, retired/added controls, a glossary appendix, streamed-response output controls); no release since v1.01 (2026-10-16), which the checklist cites | none |
| OWASP Secure Headers | read: two dashboard file syncs only, no content change | none |
| OWASP Cheat Sheet Series | read: 31 commits. Mostly broken-link and typo fixes, a new SSH Security Cheat Sheet, and non-breaking-space/whitespace cleanups in several sheets including the CSP and SSRF sheets. The HTML5 Security and Clickjacking Defense sheets were both updated to note that browsers now ignore any `X-Frame-Options` value other than `DENY`/`SAMEORIGIN` and to recommend CSP `frame-ancestors` as the modern defense — but `check_security.py`'s `check_headers` checks neither header today, so there is no existing recommendation for this to replace | none |
| MDN blog feed | read: no entries in the window (newest 2026-06-15) | none |
| Xygeni: OWASP Top 10 2025 explained | not read: background only, not watched | none |
| GitHub Advisory Database (pip, npm) | read: pip advisories for pretalx, MONAILabel, vllm (x2); npm for Vaadin Icon/Rich Text Editor/Charts, TerriaJS Server, Node.js V8 JSON parser, Vite dev server, node-semver, Coder VS Code extension, network-ai (x2), tedious, parse-nested-form-data, Convex Auth/CLI (x5). None is on the explorer stack; the Node.js V8 advisory is handled through the Playwright row below | [#62](https://github.com/Robin-IA/ia-explorer-checks/issues/62) |
| OSV.dev | not read: answers only queries for a named package and version, and none was needed; `js_libraries.py` queries it live | none |
| Retire.js | read: a quill entry added to `jsrepository.json` (2026-12-18), which `js_libraries.py` reads live | none |
| CISA KEV | read: 37 added with `dateAdded` in the window, including one Chromium entry (CVE-2024-3157, out-of-bounds write in the Compositing component, added 2026-12-16). Fixed in Chrome's April 2024 stable update, long before the Chromium (161) that Playwright 1.66.1 bundles — already fixed, no action | none |
| Wordfence | not read: HTTP 202 bot challenge; WordPress only | none |
| Playwright for Python | read: v1.66.0 (2026-12-10, new APIs, MP4 recordings, breaking changes to `wait_for_function`, aria snapshots, cookie paths and Python-regex translation — none used by `check_browser.py`) and v1.66.1 (2026-12-18, bundled Node.js 26.15.0 → 26.15.1, fixing GHSA-x786-6gw9-p85p, a critical V8 JSON-parser use-after-free). `requirements.txt`'s `playwright>=1.65.2` floor is behind the fix | [#62](https://github.com/Robin-IA/ia-explorer-checks/issues/62) |
| Git security advisories | read: no advisory in the window; the latest is GHSA-vp2w-7xxj-jvxr (2026-11-10), already handled | none |
| Mozilla HTTP Observatory | read: dependency bumps and CI-tooling updates only; no release since 1.7.2 (2026-10-26); nothing changes the scoring rubric | none |
| securityheaders.com | not read: HTTP 403 | none |
| SSL Labs | read: a test form with no news; TLS is left to the host | none |
| axe-core releases | read: latest is still 4.14.1 (2026-11-16), already `AXE_VERSION` | none |
| W3C WAI feed | read: feed regenerated 2026-12-18 but no entry published since 2026-11-10; none changes the standard named in the report | none |
| WCAG | read: seven commits — grammar and formatting fixes, dependency bumps, and Understanding-document clarifications for 1.4.11 Non-text Contrast (icon/label-only boundary examples, a modal-dialog context example) and 2.5.7 Dragging Movements (a sentence on direct value entry being more efficient than nudging). Both are non-normative examples consistent with what the checklist already says; no criteria wording changed | none |
| `requirements.txt` floors | read: latest html5lib 1.1, playwright 1.66.1, ruff 0.17.8, bandit 1.9.4, pip-audit 2.10.1; all at or above their floors except playwright (see above) | [#62](https://github.com/Robin-IA/ia-explorer-checks/issues/62) |

## 2026-12-08: weekly task

Window 2026-11-30 to 2026-12-08.

| Source | Result | Outcome |
|---|---|---|
| OWASP Top 10 | read: no commits in the window | none |
| OWASP ASVS | read: editorial fixes (a requirement-count correction, "reauthentication" spelling, HSTS clarification) and contribution-tag documentation; the `latest` release was re-tagged 2026-12-08 over v5.0.0, no chapter names changed | none |
| OWASP AISVS | read: 1.02 development only (C10.4.23 cross-server tool name collision control, workflow fixes); no release since v1.01 (2026-10-16), which the checklist cites | none |
| OWASP Secure Headers | read: two more analysis tools added to the list, dashboard and stats syncs | none |
| OWASP Cheat Sheet Series | read: 30 commits, mostly post-quantum migration guidance across many sheets (the checklist has no PQC item) and CI/build fixes. The SSRF Prevention Cheat Sheet was rewritten (a35ce33, 2026-12-02): domain-allowlist comparison is now case-insensitive-normalized, a DNS-rebinding warning was added, and multicast addresses must now be explicitly flagged since `ipaddress.is_global` treats them as global — confirmed locally (`ipaddress.ip_address("224.0.0.1").is_global` is `True`). The checklist's SSRF item has no multicast mention | [#59](https://github.com/Robin-IA/ia-explorer-checks/issues/59) |
| MDN blog feed | read: no entries in the window (newest 2026-06-15) | none |
| Xygeni: OWASP Top 10 2025 explained | not read: background only, not watched | none |
| GitHub Advisory Database (pip, npm) | read: pip advisories for morgan, nextcloud-mcp-server, llm-council-core, everos, filelock (many), pymonocypher; npm for whatsapp-api-js, express-restify-mongoose, unzipper, tar (several), vue-i18n, websocket-driver, engine.io, minimatch, glob, cross-spawn, mongoose, dompurify, @theia/core, @waline/client, @convex-dev/auth. None is on the explorer stack or in a tool the checks run beyond what pip-audit reports | none |
| OSV.dev | not read: answers only queries for a named package and version, and none was needed; `js_libraries.py` queries it live | none |
| Retire.js | read: gsap, preact, bootstrap and dompurify entries added or refreshed in `jsrepository.json` (2026-12-04 to 2026-12-08), which `js_libraries.py` reads live | none |
| CISA KEV | read: 7 added with `dateAdded` in the window (Microsoft Exchange Server, Azure API Management, Ping Identity PingIDM x2, Acronis Backup, TYPO3 CMS, Rejetto HFS). No Chromium or Chrome entry | none |
| Wordfence | not read: HTTP 202 bot challenge; WordPress only | none |
| Playwright for Python | read: 1.65.3 released 2026-12-01, bumping the bundled driver's `cross-spawn` (7.0.6 to 7.1.0) and Node.js (26.13.1 to 26.14.0) for a dependency advisory; no Browser Versions change, so no Chromium bump. `requirements.txt`'s `playwright>=1.65.2` floor still holds | none |
| Git security advisories | read: no advisory in the window; the latest is GHSA-vp2w-7xxj-jvxr (2026-11-10), already handled | none |
| Mozilla HTTP Observatory | read: dependency bumps, a Windows CA-bundle path fix, and an HSTS preload download auth fix; no release since 1.7.2 (2026-10-26); nothing changes the scoring rubric | none |
| securityheaders.com | not read: HTTP 403 | none |
| SSL Labs | read: a test form with no news; TLS is left to the host | none |
| axe-core releases | read: latest is still 4.14.1 (2026-11-16), already `AXE_VERSION` | none |
| W3C WAI feed | read: feed regenerated 2026-12-08 but no entry published since 2026-11-10; none changes the standard named in the report | none |
| WCAG | read: two editorial commits (a stylesheet class fix, a wording rephrase in Understanding 1.4.5); no criteria changes | none |
| `requirements.txt` floors | read: latest html5lib 1.1, playwright 1.65.3, ruff 0.17.6, bandit 1.9.4, pip-audit 2.10.1; all at or above the floors | none |

## 2026-11-30: weekly task

Window 2026-11-22 to 2026-11-30.

| Source | Result | Outcome |
|---|---|---|
| OWASP Top 10 | read: no commits in the window | none |
| OWASP ASVS | read: contribution-tag documentation and a regex raw-string fix (#3458, #3450); the `latest` release was re-tagged 2026-11-27 over v5.0.0, no chapter names changed | none |
| OWASP AISVS | read: 1.02 development only (C8.3.1 wording, C10.4 retiring 10.4.2 into 2.1.3); no release since v1.01 (2026-10-16), which the checklist cites | none |
| OWASP Secure Headers | read: dead-link cleanup and three more directives added to the proposed Permissions-Policy value (local-fonts, bluetooth, compute-pressure); the checks do not check Permissions-Policy | none |
| OWASP Cheat Sheet Series | read: 32 commits. New Server-Side Document and Media Rendering, Service Hardening and Secure Application Development cheat sheets; OAuth2, REST, NPM, MCP, Docker and logging updates. The Input Validation Cheat Sheet added a CRLF-in-response-header-values section (892d118, 2026-11-28): the checklist's "Server input is validated" item has nothing for request data reaching a response header (a redirect, a cookie) | [#56](https://github.com/Robin-IA/ia-explorer-checks/issues/56) |
| MDN blog feed | read: no entries in the window (newest 2026-06-15) | none |
| Xygeni: OWASP Top 10 2025 explained | not read: background only, not watched | none |
| GitHub Advisory Database (pip, npm) | read: pip advisories for codebase-memory-mcp, PyTables, Jupyter MCP Server, soapbar; npm for codebase-memory-mcp, PowerShell MCP, mcp-ssh-manager, isomorphic-git, node-opcua-client, @waline/client, ruflo MCP bridge, i18next, Xen Orchestra. None is on the explorer stack or in a tool the checks run beyond what pip-audit reports | none |
| OSV.dev | not read: answers only queries for a named package and version, and none was needed; `js_libraries.py` queries it live | none |
| Retire.js | read: es-toolkit added and several packages' advisory entries refreshed in `jsrepository.json` (2026-11-24), which `js_libraries.py` reads live | none |
| CISA KEV | read: 20 added with `dateAdded` in the window (TYPO3, Rejetto HFS, GeoServer, Drupal, Juniper, Xen Orchestra, Danfoss, Mitel MiCollab, Optimizely, Idunno AntiCsrf, MONAI, N-able MailAssure). No Chromium or Chrome entry | none |
| Wordfence | not read: HTTP 202 bot challenge; WordPress only | none |
| Playwright for Python | read: no release since 1.65.2 (2026-11-14), the floor | none |
| Git security advisories | read: no advisory in the window; the latest is GHSA-vp2w-7xxj-jvxr (2026-11-10), already handled | none |
| Mozilla HTTP Observatory | read: dependency bumps only; no release since 1.7.2 (2026-10-26) | none |
| securityheaders.com | not read: HTTP 403 | none |
| SSL Labs | not read: a test form with no news; TLS is left to the host | none |
| axe-core releases | read: latest is 4.14.1 (2026-11-16), already `AXE_VERSION` | none |
| W3C WAI feed | read: feed regenerated 2026-11-23 but no entry published since 2026-11-10 (ATAG blog, already noted); none changes the standard named in the report | none |
| WCAG | read: no releases, no commits in the window | none |
| `requirements.txt` floors | read: latest html5lib 1.1, playwright 1.65.2, ruff 0.17.6, bandit 1.9.4, pip-audit 2.10.1; all at or above the floors | none |

## 2026-11-23: weekly task

Window 2026-11-15 to 2026-11-23.

| Source | Result | Outcome |
|---|---|---|
| OWASP Top 10 | read: no commits in the window | none |
| OWASP ASVS | read: Appendix C wording and links (wrapping keys, RFC and FIPS links), funding links. The `latest` release was re-tagged 2026-11-22 over v5.0.0; no chapter names changed | none |
| OWASP AISVS | read: 1.02 development only (C9.5.8 fail-closed PDP, C2.1.1 locale-independent normalization, C5.1 retire 5.1.1, C9.3 agent skills); no release since v1.01 (2026-10-16), which the checklist cites | none |
| OWASP Secure Headers | read: two analysis tools added to the list, dashboard syncs | none |
| OWASP Cheat Sheet Series | read: 26 commits. New Path Traversal Prevention and CORS Security sheets (2026-11-16); Access-Control-Allow-Credentials added to HTTP Headers; Django, PHP, Rails, Docker, Node.js, XML and multi-tenant edits. The path-traversal sheet shows the checklist's "cannot escape their folder" wording is too thin. The CORS sheet was considered and not filed: explorers are same-origin and the checklist has no CORS item to correct | [#53](https://github.com/Robin-IA/ia-explorer-checks/issues/53) |
| MDN blog feed | read: no entries in the window (newest 2026-06-15) | none |
| Xygeni: OWASP Top 10 2025 explained | not read: background only, not watched | none |
| GitHub Advisory Database (pip, npm) | read: pip advisories for NLTK (many), mail-parser, Mistune, Flyto2 Core, CKAN, django-docutils, Jupyter MCP Server and others; npm for Next.js, Nuxt, SvelteKit, Budibase, Etherpad and others. None is on the explorer stack or in a tool the checks run beyond what pip-audit reports | none |
| OSV.dev | not read: answers only queries for a named package and version, and none was needed; `js_libraries.py` queries it live | none |
| Retire.js | read: no changes to `jsrepository.json` in the window | none |
| CISA KEV | read: 9 added with `dateAdded` in the window (Apache Roller, vCenter, SAP NetWeaver, Cisco Expressway, Synology DSM, LiteLLM, REDCap, Apache Axis, Puppet Enterprise). No Chromium or Chrome entry | none |
| Wordfence | not read: HTTP 202 bot challenge; WordPress only | none |
| Playwright for Python | read: no release since 1.65.2 (2026-11-14, Chromium 159.0.8154.6), the floor | none |
| Git security advisories | read: no advisory in the window; the latest is GHSA-vp2w-7xxj-jvxr (2026-11-10), already handled | none |
| Mozilla HTTP Observatory | read: dependency bumps only; no release since 1.7.2 (2026-10-26) | none |
| securityheaders.com | not read: HTTP 403 | none |
| SSL Labs | not read: a test form with no news; TLS is left to the host | none |
| axe-core releases | read: 4.14.1 (2026-11-16), a patch release: false-positive fixes, `meta-viewport-scale` reports invalid values, absolute and fixed elements stacked correctly. `AXE_VERSION` is 4.14.0 | [#52](https://github.com/Robin-IA/ia-explorer-checks/issues/52) |
| W3C WAI feed | read: nothing new since the 2026-11-10 entry (feed updated 2026-11-20); none changes the standard named in the report | none |
| WCAG | read: no releases. Editorial fixes (capitalization, grammar, a PDF technique image) | none |
| `requirements.txt` floors | read: latest html5lib 1.1, playwright 1.65.2, ruff 0.17.6, bandit 1.9.4, pip-audit 2.10.1; all at or above the floors | none |

## 2026-11-16: weekly task

Window 2026-11-08 to 2026-11-16.

| Source | Result | Outcome |
|---|---|---|
| OWASP Top 10 | read: no commits in the window | none |
| OWASP ASVS | read: no commits; the latest release is tagged 2026-10-26 (`latest`, over v5.0.0 of 2025-05-30), nothing new | none |
| OWASP AISVS | read: 1.02 development only (10.4.7 and 10.4.22 on MCP servers, Appendix C removed, federated-learning secure-aggregation 4.3.6 and 4.3.7); no release since v1.01 (2026-10-16), which the checklist cites | none |
| OWASP Secure Headers | read: dashboard syncs only | none |
| OWASP Cheat Sheet Series | read: 35 commits. Nothing changes a fix the checklist recommends: TLS 1.3 early data and X25519MLKEM768, MFA TOTP window, ReDoS under input validation, nginx `add_header` inheritance, Docker, Kubernetes, multi-tenant and supply-chain wording. The SSRF IPv4-mapped and NAT64 ranges (2026-11-08) are already in the checklist (#30) | none |
| MDN blog feed | read: no entries in the window (newest 2026-06-15) | none |
| Xygeni: OWASP Top 10 2025 explained | not read: background only, not watched | none |
| GitHub Advisory Database (pip, npm) | read: pip advisories for nltk, soupsieve, Pillow, tornado, dnspython, rucio and others; npm for node-forge, mongoose, hono, SvelteKit, Astro, Nuxt, a React Server Components package and others. None is on the explorer stack or in a tool the checks run beyond what pip-audit reports | none |
| OSV.dev | not read: answers only queries for a named package and version, and none was needed; `js_libraries.py` queries it live | none |
| Retire.js | read: quill (2026-11-11) and dojox (2026-11-09) updates to `jsrepository.json`, which `js_libraries.py` reads live | none |
| CISA KEV | read: 12 added with `dateAdded` in the window (UnrealIRCd, Check Point, Outlook, Openwave, Cisco BroadWorks, Barracuda x2, Chromium, GPUStack, OpenSSH, FreeSwitch, Aspera Faspex). The only browser entry is CVE-2026-125350 (2026-11-10), already handled | new information on [#43](https://github.com/Robin-IA/ia-explorer-checks/issues/43) |
| Wordfence | not read: HTTP 202 bot challenge; WordPress only | none |
| Playwright for Python | read: 1.65.1 (2026-11-11, Node.js security release, Chromium 158.0.8127.18) and 1.65.2 (2026-11-14, Chromium 159.0.8154.6). 159 is past the fixed Chrome 157.0.8103.50 and was rolled after CVE-2026-125350 was reported | floor raised to 1.65.2; closes [#43](https://github.com/Robin-IA/ia-explorer-checks/issues/43) |
| Git security advisories | read: no advisory in the window beyond GHSA-vp2w-7xxj-jvxr (2026-11-10), already handled. Homebrew's `git` formula is now 2.56.1 | SETUP.md requires 2.56.1; closes [#42](https://github.com/Robin-IA/ia-explorer-checks/issues/42) |
| Mozilla HTTP Observatory | read: dependency bumps only; no release since 1.7.2 (2026-10-26); no scoring change | none |
| securityheaders.com | not read: HTTP 403 | none |
| SSL Labs | not read: a test form with no news; TLS is left to the host | none |
| axe-core releases | read: 4.14.0 (2026-10-05) is still the latest and matches `AXE_VERSION`; window commits are dependency bumps and a selector-matching fix | none |
| W3C WAI feed | read: one entry in the window's reach, 2026-11-10 (authoring tools); none changes the standard named in the report | none |
| WCAG | read: no releases. Editorial changes to understanding notes (1.4.1, non-text contrast, glossary) and a typo fix (2026-11-09) | none |
| `requirements.txt` floors | read: latest html5lib 1.1, playwright 1.65.2, ruff 0.17.5, bandit 1.9.4, pip-audit 2.10.1, pytest 9.2.0; all above the floors, `playwright` (floor 1.48) by far | covered by [#43](https://github.com/Robin-IA/ia-explorer-checks/issues/43) |

## 2026-11-10: weekly task

Window 2026-11-02 to 2026-11-10.

| Source | Result | Outcome |
|---|---|---|
| OWASP Top 10 | read: no commits in the window | none |
| OWASP ASVS | read: one CI dependency bump (2026-11-04); v5.0.0 still the stable release | none |
| OWASP AISVS | read: research folders and wiki references removed (2026-11-08), a level fix (2026-11-04); v1.01 still the latest release, and the checklist cites it since #39 | none |
| OWASP Secure Headers | read: statistics and dashboard syncs only | none |
| OWASP Cheat Sheet Series | read: since the 2026-11-09 run, obsolete HTTP RFC references replaced with RFC 9110 in the CSRF, Error Handling and Session Management sheets (2026-11-10; the checks cite no RFC) and dependency bumps. The SSRF deny-list change is already in the checklist (#30); the other window commits (Docker, Kubernetes, multi-tenant, MCP, LLM prompt injection, NPM, Node.js CSRF, SQLi and LDAP dedup) do not affect the checks | none |
| MDN blog feed | read: no entries in the window (newest 2026-06-15) | none |
| Xygeni: OWASP Top 10 2025 explained | not read: background only, not watched | none |
| GitHub Advisory Database (pip, npm) | read: 28 pip and 34 npm advisories (GPUStack, compose-lint, GeoNode, fastapi-code-generator, node-forge, mongoose, isomorphic-git, Claude Code's Edit tool and others); none in the explorer stack or the tools the checks run | none |
| OSV.dev | not read: answers only queries for a named package and version, and none was needed; `js_libraries.py` queries it live | none |
| Retire.js | read: dojox (2026-11-09) and lodash, next, protobufjs (2026-11-06) updates to `jsrepository.json`, which `js_libraries.py` reads live | none |
| CISA KEV | read: 13 added. CVE-2026-125350, Google Chromium use-after-free in XML (2026-11-10), is the browser the checks run; the rest (Outlook, Openwave, Cisco BroadWorks, Barracuda, GPUStack, OpenSSH, FreeSwitch, Aspera Faspex, SonicWall, Apple, WordPress core) are not on the explorer stack | [#43](https://github.com/Robin-IA/ia-explorer-checks/issues/43) Raise the Playwright floor to one whose Chromium fixes CVE-2026-125350 |
| Wordfence | not read: HTTP 202 bot challenge; WordPress only | none |
| Playwright for Python | read: 1.65.0 (2026-11-09) bundles Chromium 158.0.8127.18; fixed Chrome is 157.0.8103.50, but 158.0.8127.18 was built before CVE-2026-125350 was reported, so not proof of the fix. 1.64.1 bundles 156.0.8078.4, not fixed | covered by [#43](https://github.com/Robin-IA/ia-explorer-checks/issues/43), left open for a decision |
| Git security advisories | read: GHSA-vp2w-7xxj-jvxr, CVE-2026-111760 (2026-11-10), recursive clones can run code; fixed in 2.56.1 and backports 2.50.2 to 2.55.1, with five more CVEs (unborn HEAD path traversal, merge heap overflow and others). Homebrew's `git` is still 2.56.0 | [#41](https://github.com/Robin-IA/ia-explorer-checks/issues/41) Never clone or update explorer submodules; [#42](https://github.com/Robin-IA/ia-explorer-checks/issues/42) Require Git 2.56.1 or a patched backport in SETUP.md |
| Mozilla HTTP Observatory | read: dependency bumps only; no release since 1.7.2; no scoring change | none |
| securityheaders.com | not read: HTTP 403 | none |
| SSL Labs | not read: a test form with no news; TLS is left to the host | none |
| axe-core releases | read: 4.14.0 (2026-10-05) is still the latest, and it matches `AXE_VERSION` | none |
| W3C WAI feed | read: no entries in the window (newest 2026-09-25) | none |
| WCAG | read: no releases. Since the 2026-11-09 run, a typo fix in the touch target explanation (2026-11-09); F114 for 1.4.13 is covered by #31 | none |
| `requirements.txt` floors | read: latest html5lib 1.1, playwright 1.65.0, ruff 0.17.4, bandit 1.9.4, pip-audit 2.10.1, pytest 9.2.0; all above the floors | none |

## 2026-11-10: manual check

After Chrome's 2026-11-09 stable update, which the weekly run of the same
day did not read. Not a full watch: only the sources below.

| Source | Result | Outcome |
|---|---|---|
| [Chrome Releases: Stable Channel Update for Desktop](https://chromereleases.googleblog.com/2026/11/stable-channel-update-for-desktop_018223192.html), 2026-11-09 | read (in a browser: the page's text is built by script and a plain fetch returns none): 157.0.8103.50, 9 security fixes, 7 high; Google says CVE-2026-125350 (use after free in XML) is exploited in the wild | The checks ran Chromium 156.0.8078.4 (Playwright 1.64.1), before the fix. Nothing watched the checks' own browser, so [sources.md](sources.md) now reads Playwright releases and counts Chromium entries in the CISA feed |
| Playwright for Python releases | read: 1.65.0 (2026-11-09) bundles Chromium 158.0.8127.18, built before CVE-2026-125350 was reported (2026-11-06), so it is not proof of the fix | none yet; the next weekly run reads this source |

## 2026-11-09: weekly task

Window 2026-11-01 to 2026-11-09.

| Source | Result | Outcome |
|---|---|---|
| OWASP Top 10 | read: no commits in the window | none |
| OWASP ASVS | read: one CI dependency bump; v5.0.0 still the stable release | none |
| OWASP AISVS | read: v1.01 (2026-10-16) is current, and the checklist and README cite 1.0. Chapter titles are the same in both versions. Window commits removed research folders | [#29](https://github.com/Robin-IA/ia-explorer-checks/issues/29) Cite AISVS 1.01 instead of 1.0 for the AI checklist items |
| OWASP Secure Headers | read: statistics syncs only | none |
| OWASP Cheat Sheet Series | read: SSRF deny-list adds IPv4-mapped IPv6 and NAT64 ranges and says to normalize before comparing (2026-11-08). XSS and SameSite edits of 2026-11-01 were already covered by #7 and #8; "escape every rendered value by default" is already in the checklist. Node.js CSRF, NPM "project you did not write", Docker, Kubernetes, multi-tenant, MCP, LLM prompt injection and SQLi/LDAP dedup do not affect the checks | [#30](https://github.com/Robin-IA/ia-explorer-checks/issues/30) Normalize IPv4-mapped and NAT64 addresses in the SSRF checklist item |
| MDN blog feed | read: no entries in the window (newest 2026-06-15) | none |
| GitHub Advisory Database (pip, npm) | read: 5 pip and 8 npm advisories (GeoNode, stanza, banks, elo, sd-jwt and others); none in the explorer stack | none |
| OSV.dev | not read: answers only queries for a named package and version, and none was needed. `js_libraries.py` already queries it live | none |
| Retire.js | read: new lodash, next and protobufjs advisories (2026-11-06) and a dojox split. `js_libraries.py` reads `jsrepository.json` live, so they are picked up without a change | none |
| CISA KEV | read: three added (SonicWall SSLVPN, Apple CVE-2024-27834, WordPress core); none on the explorer stack the checks cover | none |
| Wordfence | not read: HTTP 202 bot challenge; WordPress only | none |
| Mozilla HTTP Observatory | read: dependency bumps only; no release since 1.7.2; no scoring change | none |
| securityheaders.com | not read: HTTP 403 | none |
| SSL Labs | not read: a test form with no news; TLS is left to the host | none |
| axe-core releases | read: 4.14.0 (2026-10-05) is still the latest, and it matches `AXE_VERSION` | none |
| W3C WAI feed | read: no entries in the window (newest 2026-09-25) | none |
| WCAG | read: no releases. Commits on 2026-11-02 add failure technique F114 for 1.4.13 Content on hover or focus, which the manual checklist does not cover. F13 now also counts as a 1.3.3 failure. Understanding edits to 2.5.8, 3.3.1, 3.3.2, 3.3.9 and 4.1.2 | [#31](https://github.com/Robin-IA/ia-explorer-checks/issues/31) Add 1.4.13 Content on hover or focus to the manual WCAG checklist |
| `requirements.txt` floors | read: latest html5lib 1.1, playwright 1.64.1, ruff 0.17.4, bandit 1.9.4, pip-audit 2.10.1, pytest 9.2.0; all above the floors | none |

## 2026-11-05: manual check

While writing the README's list of sources. Not a full watch: only the
sources below.

| Source | Result | Outcome |
|---|---|---|
| Every resource linked from the README's "What the checks draw on" | read: all returned 200 | `OWASP/ASVS/releases/tag/v5.0.0` returned 404; the release tag is `v5.0.0_release`, and the README links that |
| [OWASP AISVS](https://github.com/OWASP/AISVS) releases | read: v1.0 and v1.01, both 2026-10-16 | The security checklist cites 1.0. Nothing read AISVS, so it was added to [sources.md](sources.md) ([#13](https://github.com/Robin-IA/ia-explorer-checks/pull/13)), and the next weekly run should raise the version |

## 2026-11-03: weekly task

Window 2026-10-26 to 2026-11-03. First run.

| Source | Result | Outcome |
|---|---|---|
| axe-core releases | read: 4.14.0 (2026-10-05); the checks pinned 4.10.3 | [#5](https://github.com/Robin-IA/ia-explorer-checks/issues/5) Update axe-core from 4.10.3 to 4.14.0 |
| Retire.js | read: DOMPurify advisories below 3.4.17 (2026-10-29), Highcharts batch (2026-10-30) | [#6](https://github.com/Robin-IA/ia-explorer-checks/issues/6) Check CDN and vendored JavaScript versions against known advisories |
| OWASP Cheat Sheet Series | read: XSS cheat sheet's CSS-context rewrite and CSRF cheat sheet's SameSite correction (both 2026-11-01); other commits were links, dependency bumps and cloud or C guidance | [#7](https://github.com/Robin-IA/ia-explorer-checks/issues/7) Treat CSS contexts separately when clearing an XSS sink; [#8](https://github.com/Robin-IA/ia-explorer-checks/issues/8) Require SameSite to be set explicitly |
| OWASP Top 10 | read: no commits in the window | none |
| OWASP ASVS | read: a Persian translation and a rebuild of the unstable "latest" release; v5.0.0 still the stable release | none |
| OWASP Secure Headers | read: statistics syncs only | none |
| MDN blog feed | read: no entries in the window | none |
| W3C WAI feed | read: no entries in the window | none |
| WCAG | read: wording edits to Understanding 2.5.8, 3.3.2 and 4.1.2; no errata | none |
| Mozilla HTTP Observatory | read: 1.7.2, a redirect-handling fix; no scoring change | none |
| GitHub Advisory Database (pip, npm) | read: nothing in the explorer stack beyond the Highcharts batch | covered by #6 |
| CISA KEV | read: nothing in the explorer stack | none |
| `requirements.txt` floors | read: minimum versions, none below the floor | none |
| Wordfence | not read: HTTP 202 bot challenge; WordPress only | — |
| securityheaders.com | not read: HTTP 403 | — |
| SSL Labs | not read: a test form with no news; TLS is left to the host | — |
| OSV.dev | not read: answers only queries for a named package and version, and none was needed | — |
