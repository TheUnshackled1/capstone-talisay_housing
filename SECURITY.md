# 🛡️ Security Policy

> Security policy and vulnerability reporting guidelines for the **Integrated Housing Services and Monitoring System (IHSMS)**.

---

## 📋 Supported Versions

The table below details which versions of the system currently receive security updates and bug fixes:

| Version | Supported | Minimum Python | Minimum Django |
|---|---|---|---|
| `1.0.x` | ✅ Yes | `3.12+` | `6.0+` |
| `< 1.0` | ❌ No | — | — |

---

## 🔒 Reporting a Vulnerability

The security of the **Integrated Housing Services and Monitoring System (IHSMS)** and the integrity of sensitive citizen housing and beneficiary data is a top priority.

If you discover a security vulnerability or suspect a security flaw within the application:

1. **Do NOT open a public GitHub issue** or publicly disclose the vulnerability.
2. **Email the Security Team privately**: Send a detailed report to the system administrators at `jtcoronel.chmsu@gmail.com` or contact the **Talisay City Housing Authority (THA)** directly.
3. **Include Key Details**:
   - Type of issue (e.g., CSRF, Authentication / Authorization Bypass, XSS, Information Disclosure).
   - Step-by-step instructions or proof-of-concept to reproduce the issue.
   - Affected views, endpoints, or templates.

### ⏱️ Response Timeline

- **Acknowledgment**: Within 24 hours of receipt.
- **Assessment & Triage**: Within 48 hours.
- **Patch & Fix Release**: Critical fixes released within 7 days.

---

## 🛡️ Built-in Security Measures

![Security Architecture Defense Layers](docs/security_architecture.drawio.svg)
> ✏️ **Draw.io Source File:** [`docs/security_architecture.drawio`](docs/security_architecture.drawio) *(Editable in [Draw.io / app.diagrams.net](https://app.diagrams.net/))*

The system enforces several security controls out of the box:

- **CSRF Protection**: `django.middleware.csrf.CsrfViewMiddleware` active with `{% csrf_token %}` tags across 100% of POST forms, reinforced by strict `CSRF_TRUSTED_ORIGINS` validation.
- **Authentication & Role-Gated Access Control**: Session-based authentication (`SESSION_EXPIRE_AT_BROWSER_CLOSE`, 5-hour lifetime) with `@login_required` and `@verify_position` decorators protecting all staff portals (`second_member`, `fourth_member`, `ronda`, `field`) against URL role-tampering.
- **Google OAuth & Domain Allowlisting**: Powered by `django-allauth` (`THAAccountAdapter` / `THASocialAccountAdapter`) with cryptographic OAuth state verification, disabled auto-signup (`SOCIALACCOUNT_AUTO_SIGNUP = False`), and strict `GOOGLE_OAUTH_ALLOWED_DOMAINS` validation.
- **Document Vault Sanitization & Hardware Sandbox**: Server-side document parsing and PDF generation via PyMuPDF (`fitz`) with MIME/size validation, paired with local desktop localhost sandboxing for Dynamic Web TWAIN scanner integration.
- **Cross-Module Audit Trail**: Every applicant registration, eligibility disposition, CDRRMO/Ronda field verification, lot award, caretaker monitoring report, community case timeline action, and Semaphore `SMSLog` dispatch is recorded with timestamps and staff attribution.
- **Environment Isolation**: `SECRET_KEY`, `DATABASE_URL`, `GOOGLE_OAUTH_CLIENT_SECRET`, and `SEMAPHORE_API_KEY` load dynamically via `os.environ.get(...)` / `.env` with fallback safety and zero hardcoded production secrets.

---

## 📜 Disclosure Policy

We follow a **Responsible Disclosure** process. Once a reported vulnerability is fixed and verified, security advisories will be published alongside updated patch releases.
