<div align="center">

# GuardPress

**Free, open-source WordPress security tools — built by the team behind [GuardPress](https://royalplugins.com/guardpress/)**

[GuardPress](https://royalplugins.com/guardpress/) · [GuardPress WP Plugin](https://wordpress.org/plugins/guardpress/) · [Free Security Tools](https://royalplugins.com/tools) · [Royal Plugins](https://royalplugins.com)

</div>

---

GuardPress is a comprehensive WordPress security plugin that handles brute-force protection, malware scanning, firewalls, two-factor authentication, file monitoring, and hardening — without slowing down your site. A free version is available on [WordPress.org](https://wordpress.org/plugins/guardpress/) with core protections, and [GuardPress Pro](https://royalplugins.com/guardpress/) adds advanced features like real-time malware scanning, database security, and automated backups.

This repo contains **free, standalone security tools** you can run locally or share with your team.

## 🛠 Free Tools

### [Password Strength Analyzer](tools/password-strength/)
Test any password's strength instantly. Measures entropy, detects common patterns and keyboard sequences, and checks against the Have I Been Pwned breach database using k-anonymity (only the first 5 characters of a SHA-1 hash leave your browser).

- Entropy calculation and crack time estimate
- Common password and keyboard pattern detection
- Live breach check via HIBP k-anonymity API
- Built-in strong password generator
- **100% client-side** — your password never leaves your device

### [HTTP Security Headers Checker](tools/security-headers/)
Paste your HTTP response headers and get a full security audit. Checks for missing or misconfigured headers that leave your site vulnerable to clickjacking, XSS, MIME sniffing, and downgrade attacks.

- Strict-Transport-Security (HSTS)
- Content-Security-Policy (CSP)
- X-Frame-Options, X-Content-Type-Options, Referrer-Policy
- Permissions-Policy, Cross-Origin policies
- Server/X-Powered-By information exposure warnings
- Fix recommendations with copy-paste header values

### [WordPress Security Checklist](tools/security-checklist/)
Interactive hardening checklist with 40+ checks across 7 categories. Step-by-step guidance with severity ratings. Your progress is saved in your browser so you can work through it over time.

- Authentication & Login (2FA, brute-force, CAPTCHA)
- Core Hardening (updates, file editing, XML-RPC)
- Firewall & Monitoring (WAF, file changes, audit logs)
- Database Security (table prefix, permissions, backups)
- Server & Hosting (SSL, headers, file permissions, PHP version)
- Spam & Content Protection
- Backup & Recovery

## 🛡 GuardPress — WordPress Plugin

These free tools are a taste of what [GuardPress](https://royalplugins.com/guardpress/) does inside WordPress. The plugin runs on your site and provides continuous, automated protection:

### Login & Authentication Security
- **Brute-Force Protection** — automatically block IPs after failed login attempts
- **Two-Factor Authentication (2FA)** — TOTP-based 2FA for all user roles
- **Login CAPTCHA** — reCAPTCHA, hCaptcha, or Turnstile on login, registration, and password reset
- **Custom Login URL** — move wp-login.php to a custom URL to stop bot traffic
- **Login Rate Limiting** — throttle login attempts per IP and per username
- **Session Management** — force logout inactive sessions, limit concurrent logins

### Firewall & Request Filtering
- **Web Application Firewall (WAF)** — block SQL injection, XSS, RFI, and known attack patterns
- **IP Blocking** — manual and automatic IP blacklisting with country-level blocking
- **Bot Protection** — block known malicious user agents and scanners
- **Rate Limiting** — throttle excessive requests before they hit WordPress

### Malware Detection & Cleanup
- **Malware Scanner** — scheduled and on-demand scans for malicious code, backdoors, and injected content
- **File Integrity Monitoring** — detect unauthorized changes to core files, plugins, and themes
- **Quarantine** — isolate suspicious files for review before deletion
- **Core File Verification** — compare your WordPress files against official checksums

### Hardening & Configuration
- **One-Click Hardening** — disable XML-RPC, file editing, user enumeration, and directory browsing
- **Security Headers** — automatically add HSTS, CSP, X-Frame-Options, and other protective headers
- **Hide WordPress Version** — remove version meta tags and query strings
- **Disable REST API** — restrict public REST API access to authenticated users
- **PHP Execution Blocking** — prevent PHP execution in uploads and other writable directories

### Database Security
- **Database Hardening** — change default table prefix and enforce strong database credentials
- **Database Backup** — scheduled backups with off-server storage support
- **Query Monitoring** — detect suspicious database queries in real time

### Monitoring & Alerting
- **Audit Log** — track every action: logins, content changes, plugin installs, settings modifications
- **Uptime Monitoring** — get alerted when your site goes down
- **Vulnerability Scanner** — check installed plugins and themes against known vulnerability databases
- **Email Alerts** — instant notifications for critical security events

### Spam Protection
- **Comment Spam Filtering** — honeypot and CAPTCHA-based spam blocking
- **Registration Spam** — block fake account creation
- **Form Protection** — protect contact forms and custom forms from bot submissions

### Backup & Recovery
- **Automated Backups** — schedule full site backups (files + database)
- **Off-Server Storage** — store backups in cloud storage or remote locations
- **One-Click Restore** — restore from any backup point with a single click

### WordPress.org (Free) vs Pro

| Feature | Free | Pro |
|---------|:----:|:---:|
| Brute-Force Protection | ✅ | ✅ |
| Login Security & CAPTCHA | ✅ | ✅ |
| One-Click Hardening | ✅ | ✅ |
| Uptime Monitoring | ✅ | ✅ |
| Audit Log | ✅ | ✅ |
| Vulnerability Scanner | ✅ | ✅ |
| Two-Factor Authentication | — | ✅ |
| Web Application Firewall | — | ✅ |
| Malware Scanner & Cleanup | — | ✅ |
| File Integrity Monitoring | — | ✅ |
| Database Security & Backups | — | ✅ |
| Spam Protection | — | ✅ |
| Priority Support | — | ✅ |

👉 [**Get GuardPress Pro**](https://royalplugins.com/guardpress/) · [**Free on WordPress.org**](https://wordpress.org/plugins/guardpress/)

## 🔗 More Free Security Tools

We maintain additional free tools at [royalplugins.com/tools](https://royalplugins.com/tools):

- [**WordPress Security Scanner**](https://royalplugins.com/tools) — Scan any WordPress site for 12 common vulnerabilities
- [**SSL Checker**](https://royalplugins.com/tools) — Verify SSL certificate configuration and expiration
- [**HTTP Headers Checker**](https://royalplugins.com/tools) — Test security headers on any live URL
- [**Hardening Checklist**](https://royalplugins.com/tools) — Step-by-step WordPress security guide

## 📝 From the Blog

- [I Audited 50 Popular WordPress Plugins. Here's What Scared Me.](https://royalplugins.substack.com/p/i-audited-50-popular-wordpress-plugins)
- [WordPress Security in 2026: The Complete Hardening Guide](https://royalplugins.medium.com/wordpress-security-in-2026-the-complete-hardening-guide-756d4579c7f8)

## License

Apache 2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE) for details.

The source code is free to use, modify, and redistribute. However, **"GuardPress" and "Royal Plugins" are trademarks** and may not be used in derivative product names, marketing, or branding. See the [NOTICE](NOTICE) file for full trademark terms.

---

<div align="center">

**Built by [Royal Plugins](https://royalplugins.com) — lightweight, security-first WordPress plugins.**

[royalplugins.com/guardpress](https://royalplugins.com/guardpress/)

</div>
