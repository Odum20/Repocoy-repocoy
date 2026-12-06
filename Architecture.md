# Repocoy — Proof of Architecture

> **Code stays Private, Work Goes Public.**

This document outlines the security architecture, data-ownership model, and isolation principles behind **Repocoy**. It provides verifiable proof of how Repocoy lets developers showcase private projects publicly **without a central repository database, without AI/LLM code inspection, and without exposing private source code or origin repositories**.

---

## 1. Core Architectural Guarantees

| Guarantee | Architecture Principle |
| :--- | :--- |
| **Zero Central Repository Database** | Repocoy maintains no central database of user repositories, source trees, commit histories, or secrets. Your GitHub account remains the single source of truth. |
| **Zero AI / Zero External LLM Calls** | Every privacy scan runs deterministically using local rule-based checks. Your files are never sent to AI models or external inference APIs. |
| **Origin Repository Immutability** | Repocoy never modifies commits, branches, source files, or visibility settings on your private origin repository. |
| **Encrypted Stateless Sessions** | OAuth credentials never touch browser `localStorage` or frontend state; sessions are cryptographically sealed inside secure `HttpOnly` cookies. |
| **Defense-in-Depth Publish Gate** | Privacy verification runs both interactively before preview and authoritatively as a server-side pre-publish gate before any repository write reaches GitHub. |

---

## 2. System Topology: Zero-Backend Data Ownership

Instead of persisting project data in a third-party database, Repocoy operates as a stateless bridge between your device and your GitHub account:

```text
+-----------------------------------------------------------------------+
|                        Browser (User Device)                          |
|                                                                       |
|  - Interactive Documentation & Visual Curation Workspace              |
|  - Account-Isolated Local Drafts (Metadata + Media Cache)             |
|  - Deterministic Privacy Inspector Preview                            |
+-----------------------------------+-----------------------------------+
                                    |
       AES-256-GCM Encrypted        |   Only User-Approved Docs, Media,
       HttpOnly Session Cookie      |   & Generated README / LICENSE
                                    v
+-----------------------------------------------------------------------+
|                    Stateless API & OAuth Bridge                       |
|                                                                       |
|  - Seals & Validates Ephemeral Session Credentials (No DB Storage)    |
|  - Enforces Single-Use OAuth Nonces & Short-Lived Handshakes          |
|  - Enforces Authoritative Pre-Publish Privacy Gate                    |
|  - Sanitizes & Validates Approved Documentation / Media Uploads       |
+-----------------------------------+-----------------------------------+
                                    |
                     Authorized GitHub OAuth API
                 |                                      |
                 v                                      v
+---------------------------------+    +--------------------------------+
|   Origin Private Repository     |    |  Separate Public Repocoy Repo  |
|   (Read-Only for Approved Docs) |    |  Created Under Your Account    |
|                                 |    |                                |
|  - Source folders stay locked   |    |  - Curated docs & visuals only |
|  - Visibility remains PRIVATE   |    |  - Self-describing metadata     |
+---------------------------------+    +--------------------------------+
```

### GitHub as the Source of Truth

When you publish a showcase, Repocoy writes directly to a **separate public repository** under your own GitHub account rather than storing project records on a central server:

- Published repositories are tagged and store lightweight showcase metadata directly inside your GitHub repository so Repocoy can rediscover and sync them cleanly on future sessions—no external database required.

---

## 3. Session Security, Local Caching & Expiry Model

### Stateless AES-256-GCM Encrypted Sessions

- **Zero Plaintext Tokens on the Client:** GitHub OAuth tokens are never stored in browser storage, query strings, or frontend JavaScript state. Session tokens are sealed using **AES-256-GCM authenticated encryption** inside `HttpOnly`, secure session cookies.
- **Replay & CSRF Protection:** OAuth handshakes use single-use state nonces and short-lived authorization exchange tokens to prevent replay or cross-site request forgery.
- **Session Expiry & Immediate Revocation:**
  - Encrypted sessions enforce bounded expiration with automatic sliding renewal during active use.
  - Signing out immediately clears your session cookie and invalidates the active session identifier so stale tokens cannot be reused.
  - You can also revoke Repocoy's access at any time directly from your GitHub **Authorized OAuth Apps** settings.

### Account-Isolated Local Browser Cache

Unsaved builder drafts, custom visual uploads, and preferences stay strictly on your own device:

- **Per-Account Isolation:** Local browser drafts and cached media are strictly namespaced by the active GitHub user identity, preventing drafts from ever crossing between accounts if you switch users.
- **Local-Only Persistence:** Cached drafts live temporarily in native browser storage on your device and can be cleared at any time.

---

## 4. The 2-Layer Deterministic Privacy Engine (Zero AI)

Every showcase goes through two predictable, deterministic verification layers—giving you reproducible protection without uploading files to external AI services.

### Layer 1: Tree Isolation & Quarantine Filter

Before protected file contents are read or staged, Repocoy separates repository files structurally by directory and file type:

- **Default Quarantine:** Source code directories, lockfiles, database files, environment configs, certificates, and private keys stay locked and excluded by default.
- **Eligible Surface:** Only documentation and safe visual media are surfaced for public curation.

### Layer 2: Deterministic Syntax Audit & Pre-Publish Gate

All staged text, custom uploads, and generated `README.md` / `LICENSE` files are audited line-by-line before publishing:

- **Pattern Verification:** Detects high-confidence credential signatures, private key headers, database URIs, internal endpoints, and exposed email addresses while intelligently ignoring standard documentation placeholders.
- **Actionable Inline Fixing:**
  - **Blocked findings** halt publication automatically—enforced both in the UI and at the pre-publish API gate—until redacted inline or replaced safely.
  - **Warning items** require explicit user review and confirmation before any upload proceeds.

---

## 5. Upload Sanitization & Origin Protection

- **Strict Asset Filtering:** Only approved documentation and visual media formats within safe payload limits are accepted; source code, scripts, and environment files are rejected across client and server checks.
- **Active Vector Sanitization:** Uploaded vector graphics are stripped of executable script content before preview or publication.
- **Collision Guards:** Target public repository names are checked against your origin repository so publishing never overwrites, exposes, or alters your private codebase.

---

## 6. Independent Verification

Because every published Repocoy lives as a standard public repository inside your own GitHub account:

1. Any reviewer, teammate, or visitor can inspect the published repository directly on `github.com` with full transparency.
2. Each published repository contains strictly the approved documentation, media, and metadata—confirming independently that private source directories, commit histories, and secrets never left your origin repository.
