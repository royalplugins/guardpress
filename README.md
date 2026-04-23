# GuardPress

**WordPress security hardening — firewall, malware scanner, 2FA, brute-force protection, file integrity monitoring, and security activity logging.**

[![Download](https://img.shields.io/badge/Download-royalplugins.com-blue?style=for-the-badge)](https://royalplugins.com/guardpress/)

## About

GuardPress is a WordPress security plugin that covers brute-force protection, Web Application Firewall rules, malware scanning, two-factor authentication, file integrity monitoring, core hardening, and a full audit log — all running inside WordPress with no SaaS subscription or cloud round-trip for the core feature set.

The firewall blocks SQL injection, XSS, RFI, and known attack patterns before they reach PHP. Brute-force protection auto-locks IPs after failed login attempts, and per-role 2FA enforcement lets you require TOTP on admin accounts while leaving subscribers untouched. The malware scanner runs on a schedule and on demand, comparing core files against official WordPress.org checksums and flagging plugins and themes against known CVEs via the WPScan vulnerability database.

Every security-relevant action — logins, content changes, settings modifications, user creations — lands in the activity log with timestamps, IP, and user agent. An emergency lockdown toggle pulls the site down to admins only with one click, and login notifications email admins on new-location signins so compromised credentials surface fast.

## Features

### Login and authentication
- Brute-force protection with automatic IP lockout
- Two-factor authentication (TOTP) with per-role enforcement
- Login CAPTCHA — reCAPTCHA, hCaptcha, or Cloudflare Turnstile
- Custom login URL to defuse bot traffic on `wp-login.php`
- Emergency lockdown — one-click admin-only mode
- Login notifications — email alerts on new-location admin signins

### Firewall and filtering
- Web Application Firewall with SQL injection, XSS, and RFI pattern blocking
- IP block lists — manual, automatic, and country-level
- Bot and bad-user-agent filtering
- Rate limiting before WordPress loads

### Malware and file integrity
- Scheduled and on-demand malware scanner
- File integrity monitoring for core, plugins, and themes
- Core file verification against WordPress.org checksums
- Vulnerability scanner against the WPScan CVE database

### Hardening and headers
- One-click hardening — disable XML-RPC, file editing, user enumeration, directory browsing
- Security headers — HSTS, CSP, X-Frame-Options, Permissions-Policy
- PHP execution blocked in uploads and other writable directories
- Full audit log for logins, content changes, and settings changes

## More Royal Plugins

- [SiteVault](https://royalplugins.com/sitevault/) — WordPress backups and migration
- [ForgeCache](https://royalplugins.com/forgecache/) — Caching and performance
- [SEObolt](https://royalplugins.com/seobolt/) — SEO toolkit for WordPress
- [FormForge](https://royalplugins.com/formforge/) — Form builder with PDF generation
- [RoyalComply](https://royalplugins.com/royal-comply/) — Cookie compliance with real script blocking

## Free WordPress Tools

- [WordPress Security Scanner](https://royalplugins.com/tools/wordpress-security-scanner/) — Scan any WordPress site
- [Plugin Security Scanner](https://royalplugins.com/tools/wordpress-plugin-security-scanner/) — Audit plugin code
- [HTTP Headers Checker](https://royalplugins.com/tools/http-headers-checker/) — Audit security headers
- [SSL Checker](https://royalplugins.com/tools/ssl-checker/) — Verify certificate configuration

## Disclaimer

GuardPress significantly reduces common WordPress attack surfaces but does not guarantee invulnerability. No security plugin substitutes for operational practices — keeping WordPress, PHP, plugins, and themes updated, using strong passwords, maintaining current backups, and restricting access to admin accounts. GuardPress is one layer of defence in depth, not a replacement for any of the others.

---
<p align="center">
  <strong>Built by <a href="https://royalplugins.com">Royal Plugins</a></strong><br/>
  Lightweight, security-first WordPress plugins.<br/>
  © 2026 Royal Plugins. All rights reserved.
</p>
