---
name: security
description: >-
  Master Cybersecurity, Defense & Antivirus Suite: Architectural Threat Modeling (STRIDE/DREAD),
  Application Security (OWASP Top 10, CWE-25), 10-Engine Malware & Trojan Hunter, AI Agent Skill
  Supply-Chain Antivirus, CLI Command Injection Guardian, ClawSec Runtime Guard, Custom Semgrep AST
  Rules, and Modern Auth Hardening (Better Auth).
argument-hint: "[fast|supply-chain|audit|threat-model|auth|scan|antivirus|guardian|semgrep|all] [target]"
---

# 🛡️ Security — Master Cybersecurity, Defense & Antivirus Suite

Unified 8-pillar cybersecurity engine with **3-Tier SLA Execution**: load ONLY the module matching the required tier.

---

## ⚡ 3-Tier Execution SLA & Fast-Path Router

| Tier / Sub-Command | SLA | Primary Scope & Modules Loaded | Output / Gate |
| :--- | :-: | :--- | :--- |
| **Tier 1: `/security fast [path]`** | **<10s** | Secrets grep, raw shell interpolation, `eval`/obfuscation & dangerous flags | Instant terminal gate check |
| **Tier 2: `/security supply-chain [path]`** | **<60s** | [`agent-skill-antivirus`](modules/agent-skill-antivirus/SKILL.md) (`npx claude-skill-antivirus`) + [`clawsec`](modules/clawsec/SKILL.md) + deps | `<Artifact Dir>/supply_chain_report.md` |
| **Tier 2: `/security audit [path]`** | **<60s** | [`appsec-guardrails`](modules/appsec-guardrails/SKILL.md) (OWASP Top 10, SQLi/XSS/CSRF) + [`cli-security-guardian`](modules/cli-security-guardian/SKILL.md) | `<Artifact Dir>/security_audit.md` |
| **Tier 2: `/security auth [path]`** | **<60s** | [`better-auth`](modules/better-auth/SKILL.md) (Passkeys, OAuth 2.0, TOTP, CSRF, cookie flags) | `<Artifact Dir>/auth_audit.md` |
| **Tier 2: `/security scan [path]`** | **<60s** | [`malware-trojan-antivirus`](modules/malware-trojan-antivirus/SKILL.md) (10-engine static scanner, reverse shells) | `<Artifact Dir>/malware_scan.md` |
| **Tier 3: `/security threat-model [path]`** | **Deep** | [`threat-modeling`](modules/threat-modeling/SKILL.md) (STRIDE/DREAD matrix, trust boundaries) | `<Artifact Dir>/threat_model.md` |
| **Tier 3: `/security semgrep [path]`** | **Deep** | [`semgrep-rules`](modules/semgrep-rules/SKILL.md) (Custom AST Semgrep rules, 30+ languages) | `<Artifact Dir>/semgrep_rules.md` |
| **Full 360°: `/security all [path]`** | **Full** | Threat Model + AppSec + Malware + Supply-Chain + Auth | `<Artifact Dir>/security_master_report.md` |

---

## 🛡️ The 8 Core Defense Pillars (Lazy Module Index)

1. **Threat Modeling** — [`modules/threat-modeling/SKILL.md`](modules/threat-modeling/SKILL.md): STRIDE/DREAD scoring, entrypoints, trust boundaries.
2. **AppSec Hardening** — [`modules/appsec-guardrails/SKILL.md`](modules/appsec-guardrails/SKILL.md): Parameterized SQL, CSP/HSTS headers, `HttpOnly`/`SameSite=Strict` cookies, CWE-25.
3. **10-Engine Malware Hunter** — [`modules/malware-trojan-antivirus/SKILL.md`](modules/malware-trojan-antivirus/SKILL.md): Reverse shells (`/dev/tcp`, netcat, PowerShell TCP), `eval(atob)`, credential harvesting (`~/.ssh`, `~/.aws`).
4. **Agent Skill Antivirus** — [`modules/agent-skill-antivirus/SKILL.md`](modules/agent-skill-antivirus/SKILL.md): Audit untrusted skills/plugins via `npx claude-skill-antivirus <target> --scan-only`.
5. **CLI Security Guardian** — [`modules/cli-security-guardian/SKILL.md`](modules/cli-security-guardian/SKILL.md): Ban raw shell string interpolation (`Command::new().arg()`, `shlex.quote`), guard POSIX & PowerShell metacharacters (`;`, `|`, `&`, `$`, `` ` ``).
6. **ClawSec Integrity Guard** — [`modules/clawsec/SKILL.md`](modules/clawsec/SKILL.md): Prompt injection shields, advisory CVE feeds, config drift checks.
7. **Custom Semgrep AST** — [`modules/semgrep-rules/SKILL.md`](modules/semgrep-rules/SKILL.md): Trail of Bits organization-specific AST vulnerability rules.
8. **Modern Auth (Better Auth)** — [`modules/better-auth/SKILL.md`](modules/better-auth/SKILL.md): Passkeys, TOTP 2FA, OAuth 2.0, RBAC, session hardening.

---

## 🚦 Mandatory Pre-Flight Security Gate

Before claiming completion on scripts, backends, or third-party imports:
1. Run `/security fast` (verify zero exposed secrets, API keys, or unescaped shell calls).
2. Scan any imported agent skill with `npx claude-skill-antivirus <dir> --scan-only`.
3. Confirm auth/public endpoints validate types & enforce RBAC/ownership checks (zero IDOR).

Module index (name, use, size): [modules/INDEX.md](modules/INDEX.md)
