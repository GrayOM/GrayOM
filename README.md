<div align="center">

# Hi, I'm GrayOM 👋

**Vulnerability Assessment** · finding, proving and helping fix real security weaknesses

<br>

[![Published CVEs](https://img.shields.io/badge/Published_CVEs-7-d73a49?style=for-the-badge)](#-published-findings--cves--credits)
[![Credited findings](https://img.shields.io/badge/Credited_findings-9-0969da?style=for-the-badge)](#-published-findings--cves--credits)
[![Bug bounties](https://img.shields.io/badge/Bug_bounties-7-2da44e?style=for-the-badge)](#-bug-bounties)
[![In coordinated disclosure](https://img.shields.io/badge/In_coordinated_disclosure-6-bf8700?style=for-the-badge)](#-in-coordinated-disclosure)

</div>

---

I work in **vulnerability assessment**: finding real security weaknesses, proving them, and helping vendors fix them.
My methods and tooling get better every day, and every finding below was confirmed by the vendor.

## 🔐 Published findings — CVEs & credits

| Project | Finding | Severity | Reference |
|---|---|:---:|---|
| [frain-dev/convoy](https://github.com/frain-dev/convoy) | Insecure Direct Object Reference (IDOR) | ![High](https://img.shields.io/badge/-High-d73a49?style=flat-square) | **CVE-2026-81505** · [GHSA-p5vg-v7mj-f6q4](https://github.com/frain-dev/convoy/security/advisories/GHSA-p5vg-v7mj-f6q4) |
| [Swetrix/swetrix](https://github.com/Swetrix/swetrix) | Server-Side Request Forgery (SSRF) | ![High](https://img.shields.io/badge/-High-d73a49?style=flat-square) | **CVE-2026-81506** · [GHSA-fcm9-fvcm-3p55](https://github.com/Swetrix/swetrix/security/advisories/GHSA-fcm9-fvcm-3p55) |
| [NangoHQ/nango](https://github.com/NangoHQ/nango) | SQL Injection | ![High](https://img.shields.io/badge/-High-d73a49?style=flat-square) | **CVE-2026-125759** · [GHSA-8m28-9wcj-v8ww](https://github.com/NangoHQ/nango/security/advisories/GHSA-8m28-9wcj-v8ww) |
| [teableio/teable](https://github.com/teableio/teable) | SQL Injection | ![High](https://img.shields.io/badge/-High-d73a49?style=flat-square) | [GHSA-gj7m-w85q-hrj7](https://github.com/teableio/teable/security/advisories/GHSA-gj7m-w85q-hrj7) |
| [teableio/teable](https://github.com/teableio/teable) | Broken Access Control | ![High](https://img.shields.io/badge/-High-d73a49?style=flat-square) | [GHSA-2333-p777-m9ww](https://github.com/teableio/teable/security/advisories/GHSA-2333-p777-m9ww) |
| [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot) | Cross-Account Authorization Bypass (IDOR via source_id) | ![Low](https://img.shields.io/badge/-Low-0969da?style=flat-square) | **CVE-2026-115725** · [VulnCheck advisory](https://www.vulncheck.com/advisories/chatwoot-before-4.17.0-cross-account-authorization-bypass-via-source-id) (VulnCheck CNA) |
| [aptabase/aptabase](https://github.com/aptabase/aptabase) | Account Takeover via Published Default Secret (forged sign-in links) | ![Low](https://img.shields.io/badge/-Low-0969da?style=flat-square) | **CVE-2026-125758** · [GHSA-gc76-cqm4-vqcf](https://github.com/aptabase/aptabase/security/advisories/GHSA-gc76-cqm4-vqcf) |
| [gravitl/netmaker](https://github.com/gravitl/netmaker) | Improper Authorization (cross-network signaling & sender identity spoofing) | ![Medium](https://img.shields.io/badge/-Medium-bf8700?style=flat-square) | [GHSA-whf3-wf84-xjh2](https://github.com/gravitl/netmaker/security/advisories/GHSA-whf3-wf84-xjh2) |
| [GamiPress](https://wordpress.org/plugins/gamipress/) (WordPress plugin) | Stored Cross-Site Scripting (Subscriber → Administrator) | ![Medium](https://img.shields.io/badge/-Medium-bf8700?style=flat-square) | **CVE-2026-138521** · Patchstack (fixed in 8.2.0) |


## 💰 Bug bounties

Findings the vendor rewarded at its own discretion. Amounts are not listed.

| Project | Finding | Severity | Reference |
|---|---|:---:|---|
| [ubicloud/ubicloud](https://github.com/ubicloud/ubicloud) | Information Disclosure | ![Low](https://img.shields.io/badge/-Low-0969da?style=flat-square) | [#6399](https://github.com/ubicloud/ubicloud/pull/6399) · [#6407](https://github.com/ubicloud/ubicloud/pull/6407) |
| [strangerstudios/paid-memberships-pro](https://github.com/strangerstudios/paid-memberships-pro) | Sensitive File Exposure | ![Medium](https://img.shields.io/badge/-Medium-bf8700?style=flat-square) | [3.8.8 release](https://github.com/strangerstudios/paid-memberships-pro/releases/tag/3.8.8) · [#3847](https://github.com/strangerstudios/paid-memberships-pro/pull/3847) |
| [Countly/countly-server](https://github.com/Countly/countly-server) | Unauthenticated Stored Prototype Pollution | ![High](https://img.shields.io/badge/-High-d73a49?style=flat-square) | [GHSA-p78q-3v9r-c8qg](https://github.com/Countly/countly-server/security/advisories/GHSA-p78q-3v9r-c8qg) |
| [supertokens/supertokens-core](https://github.com/supertokens/supertokens-core) | App-scoped API key takes over sibling applications | ![Critical](https://img.shields.io/badge/-Critical-8b0000?style=flat-square) | **CVE-2026-123800** · [GHSA-4rf2-xqvf-8rcx](https://github.com/supertokens/supertokens-core/security/advisories/GHSA-4rf2-xqvf-8rcx) |
| [supertokens/supertokens-core](https://github.com/supertokens/supertokens-core) | API Key & IP Checks Skipped for Unknown App IDs (App ID Existence Oracle) | ![Medium](https://img.shields.io/badge/-Medium-bf8700?style=flat-square) | [GHSA-8q27-96vx-r652](https://github.com/supertokens/supertokens-core/security/advisories/GHSA-8q27-96vx-r652) |
| [supertokens/supertokens-node](https://github.com/supertokens/supertokens-node) | Path Confusion | ![Medium](https://img.shields.io/badge/-Medium-bf8700?style=flat-square) | [GHSA-46hr-c4pm-7mx5](https://github.com/supertokens/supertokens-node/security/advisories/GHSA-46hr-c4pm-7mx5) |
| KakaoStyle (카카오스타일) | Not disclosed | — | KISA KNVD bug bounty (Korea Internet & Security Agency) |


## ⏳ In coordinated disclosure

> **6** more findings have been confirmed by their vendor or the programme's CNA and are waiting for publication.
> Details will appear here once each vendor publishes.

## 🛠️ How I work

<table>
<tr>
<td width="50%" valign="top">

**🔍 Every file, not a sample**<br>
Most AI-agent audits read only part of a codebase, typically the files that look most important.
My review runs an exhaustive chain that covers every file of the project, so issues outside the "core" are not missed.

</td>
<td width="50%" valign="top">

**🧩 A 14-stage review chain**<br>
Each project goes through a fixed sequence of stages, and each stage hands its results to the next: from running the
software and measuring what each kind of user can reach, through full-tree analysis, to the final verified report.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**📸 Reproduced before reported**<br>
Nothing is reported until it has been reproduced and captured on screen. That keeps false positives rare,
and every report comes with a working reproduction, a negative control and the exact code path.

</td>
<td width="50%" valign="top">

**🔁 Patch re-testing, private by default**<br>
I re-test the vendor's patch before it ships and report it when the fix is incomplete.
Nothing is published until the vendor is ready.

</td>
</tr>
</table>

## 📬 Security review for your open-source project

Maintainers who want a security review of their project are welcome to reach me at **[tmdals7205@gmail.com](mailto:tmdals7205@gmail.com)**.
My process has a few distinctive points, and I'm happy to explain them in detail.
