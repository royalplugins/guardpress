<div align="center">

# GuardPress

**A WordPress security plugin with a firewall, malware scanner, two-factor login and vulnerability alerts that tell you what to patch first.**

[Website](https://royalplugins.com/guardpress/) · [Features](https://royalplugins.com/guardpress/features/) · [Pricing](https://royalplugins.com/guardpress/pricing/) · [Docs](https://royalplugins.com/support/guardpress/)

</div>

---

Bots try WordPress login pages day and night, and one outdated plugin can be enough to get a site hacked. Cleaning up costs you days of work, search traffic and customer trust. GuardPress blocks hostile traffic, locks down sign-ins, checks your files for malware and warns you when something you have installed has a known vulnerability.

## Contents

- [At a glance](#at-a-glance)
- [Stop bots from guessing your WordPress password](#stop-bots-from-guessing-your-wordpress-password)
- [Keep administrator accounts out of the wrong hands](#keep-administrator-accounts-out-of-the-wrong-hands)
- [Block bad traffic and unwanted countries](#block-bad-traffic-and-unwanted-countries)
- [Find malware and changed files](#find-malware-and-changed-files)
- [Know which plugins to patch first](#know-which-plugins-to-patch-first)
- [Close the gaps WordPress leaves open](#close-the-gaps-wordpress-leaves-open)
- [Find problems hidden in your database](#find-problems-hidden-in-your-database)
- [Get alerts you can act on](#get-alerts-you-can-act-on)
- [See who did what on your site](#see-who-did-what-on-your-site)
- [Look after client sites](#look-after-client-sites)
- [What each plan includes](#what-each-plan-includes)
- [Works with](#works-with)
- [For developers](#for-developers)
- [Use it with an AI agent](#use-it-with-an-ai-agent)
- [Getting started](#getting-started)
- [Privacy and data](#privacy-and-data)
- [Questions](#questions)

## At a glance

| Area | What you get |
|---|---|
| Login security | Attempt limits, CAPTCHA, custom login address, lockdown |
| Account safeguards | Two-factor login, strong passwords, idle sign-out |
| Firewall | Attack filtering, automatic bans, rate limits, IP lists and country rules |
| Malware and files | Scheduled scans, quarantine, change monitoring and file restore |
| Vulnerabilities | CVE IDs, severity scores, fixed versions and known-exploited flags |
| Hardening | Security headers, XML-RPC and uploads protection |
| Database | Checks for injected content and unexpected accounts |
| Alerts and records | Email, Slack, Discord and webhook alerts, an audit log and a security score |
| Client work | Your own branding and scheduled PDF reports |

## Stop bots from guessing your WordPress password

GuardPress slows automated login attempts down, then shuts them out.

- **Login limits:** repeated failed attempts lock the address out for a while. You choose how many attempts to allow, how long the lockout lasts and when repeat offenders are banned for good. Failed application password sign-ins count too.
- **CAPTCHA:** pick a simple math question, which needs no account anywhere, or Cloudflare Turnstile with your own keys. It appears on WordPress and WooCommerce login, registration and lost-password forms, and on the Elementor login widget.
- **Custom login address:** replace the standard login page with an address you choose.
- **Username privacy:** author lookups, the public user list and login error messages no longer reveal which usernames exist.
- **Emergency lockdown:** one switch refuses new sign-ins while you deal with an attack. People already signed in keep working, and a notice in the dashboard reminds you it is on.

## Keep administrator accounts out of the wrong hands

These features limit what a stolen password or an unattended browser can do. Anything marked Business on this page is also in the Agency plan.

- **Two-factor login:** a six-digit code from an app such as Google Authenticator or Authy, set up by scanning a QR code. Each user gets 10 single-use backup codes, and application passwords are switched off for them.
- **Required for the roles you choose:** make two-factor compulsory for administrators, shop managers or any other role. Existing users see a reminder and get 7 days to set it up.
- **Strong passwords:** passwords must meet length and character rules on profiles, registration, password resets, and WooCommerce accounts and checkout.
- **Sign-in emails:** users get an email when their account signs in. Administrators are covered from the start, and you can add other roles.
- **Idle sign-out (Business):** sign administrators out after 5 to 480 minutes without activity.
- **Password check (Business):** ask administrators to confirm their password before installing plugins, editing users, changing roles or changing security settings. You can extend it to every settings screen.
- **Verified email changes (Business):** a change to an administrator's email address waits until the current address confirms it.

## Block bad traffic and unwanted countries

The firewall runs on your own server, early in the WordPress load. There is no DNS change to make.

### Firewall

| Protection | What it does for you |
|---|---|
| SQL injection | Protects your database from hostile requests |
| Script injection | Stops scripts being planted in your pages |
| Path traversal and file inclusion | Keeps private files private |
| Internal address requests | Protects private systems behind your site |
| WordPress core rules | Covers certain known core vulnerabilities until you update |
| Attack tools | Blocks known hacking tools |
| Fake crawlers | Checks by DNS that a visitor claiming to be Googlebot is genuine |

- **Automatic bans:** optionally ban an address for good after a confirmed attack. You can pause new bans for 24 hours.
- **Rate limits:** optionally limit how many requests one address can make. You set the number, the time window and the lockout.
- **Early blocking:** an optional setting for single sites that refuses blocked addresses and countries before WordPress or a page cache answers.
- **Traffic log:** record blocked requests, blocked and suspicious requests, or everything, and see the most blocked addresses.

### IP lists and country rules

- **Whitelist and blacklist:** add single addresses or whole ranges, IPv4 or IPv6. Export both lists as a file and import them on another site.
- **Country rules:** block the countries you pick, or allow just the ones you serve.
- **Extras:** look up the country of any address, and block the Tor network if your site is behind Cloudflare.

## Find malware and changed files

A hacked site can look normal to its owner, so GuardPress checks the files themselves.

### Malware scanner

- **What it scans:** plugins, themes, uploads, must-use plugins, the site root and unexpected files inside the WordPress folders. It reads PHP, JavaScript, HTML and SVG files, and finds PHP hidden in images.
- **When it runs:** daily in the background, or when you press the button. Large sites are scanned in batches so the scan doesn't time out.
- **Your choices:** quarantine a file so it can no longer run, delete it, or ignore the finding with a note. Quarantined files can be put back, and ignored findings can be restored.

### File monitoring

- **What it reports:** files added, changed or deleted in WordPress, plugins and themes, plus key configuration files such as `wp-config.php` and `.htaccess`.
- **Quiet during updates:** changes from plugin and theme updates that WordPress installed itself are recorded as expected.
- **File restore (Business):** put a changed file back from its official source. This works for WordPress core and for plugins and themes hosted on WordPress.org. The replacement is verified before it is written.

## Know which plugins to patch first

An update list shows what is old, not what is dangerous. The vulnerability scanner checks WordPress, plugins and themes every day against Wordfence Intelligence data, with no API key for you to manage.

Each vulnerability shows its CVE ID, CVSS severity score and the version that fixes it. Anything in the CISA catalog of known exploited vulnerabilities gets its own flag, so you can deal with it first.

The same scan also reports:

- **Upkeep:** pending updates, active plugins with no update in more than two years, and a PHP version that has lost security support or is about to.
- **Exposed files:** public debug logs and stray copies of `wp-config.php`.
- **Risky setup:** no HTTPS, errors shown to visitors, an account named "admin", and the dashboard file editor left on.

GuardPress also alerts you when a plugin you use is closed on WordPress.org, because it no longer gets updates from there. Fixed problems drop off the list when you update.

## Close the gaps WordPress leaves open

WordPress leaves some doors open that most sites never use. Each row below has its own switch.

| Setting | What it does |
|---|---|
| Security hardening | Removes the plugin and theme code editors from the dashboard, hides version details and drops page header links most sites don't use |
| Disable XML-RPC | Closes an older remote access feature |
| Disable directory listing | Stops visitors browsing your folders (Apache servers) |
| Block PHP in uploads | Stops PHP files in the uploads folder from running |

If the directory listing rule stops your site loading, GuardPress removes it again. Before you block PHP in uploads, a scan lists any PHP files already there. On Nginx, you get the rule to add yourself.

### Security headers

Turn on the whole set with one switch, then switch off any header that doesn't suit your site.

<details>
<summary>The seven headers and what each one does</summary>

| Header | What it does |
|---|---|
| X-Frame-Options | Stops other sites showing yours inside a frame |
| X-Content-Type-Options | Stops browsers guessing file types |
| X-XSS-Protection | Turns on the script filter in older browsers |
| Referrer-Policy | Limits what other sites learn about where a visitor came from |
| Permissions-Policy | Blocks location, microphone, camera, payment and USB access |
| Strict-Transport-Security | Tells browsers to use HTTPS, with subdomains optional |
| Content-Security-Policy | Limits where scripts and other content load from, in a moderate or strict mode |

</details>

### Comment spam

Hidden trap fields, a minimum time to submit, a link limit and a blocked word list stop spam comments without a puzzle for your readers. You can adjust the limits and add your own words.

## Find problems hidden in your database

The database scan (Business) covers:

- **Injected content:** suspicious code in posts and settings.
- **Accounts:** too many administrators, recently created ones, an unusual rush of sign-ups, and accounts whose permissions look tampered with.
- **Setup:** suspicious scheduled tasks, unexpected active plugins and an outdated database version.
- **Clutter:** orphaned data, expired temporary data, old revisions, spam and trash, with one-click clean-ups.

Passwords and keys that turn up in the results are masked.

## Get alerts you can act on

GuardPress groups repeats and holds back routine noise, so an email is worth opening.

- **What triggers an alert:** blocked attacks, lockouts, malware, file changes, vulnerabilities, closed plugins and downtime.
- **Account and plugin events:** a new administrator, a user promoted to administrator, a plugin switched on or off, and a changed administrator email. Each one has its own switch and a test button.
- **Uptime check:** optionally test your homepage every hour and get an alert when it doesn't load properly.
- **Grouping:** repeat alerts about the same address arrive as one summary. Business lets you choose the window, from 5 minutes to 24 hours, and turn the noise filter off.
- **Context and buttons:** address alerts include details about the address. Business adds links to block it, whitelist it or see its history, with a way to undo.
- **Slack, Discord and webhooks (Business):** send the same alerts to your team. Choose all alerts, medium and above, high and critical, or critical only.

## See who did what on your site

- **Audit log:** records sign-ins and sign-outs, new and deleted users, profile and role changes, plugin and theme switches, menu edits, posts saved or deleted, and changes to important settings. Setting values are never written to the log.
- **Search and export:** filter by date, user, action, severity, address or text. Business can download up to 10,000 matching entries as CSV or JSON.
- **History:** Pro keeps 30 days. Business and Agency keep a year by default.
- **Security score:** a grade and a score out of 100, with open threats and critical vulnerabilities, on the WordPress dashboard.

## Look after client sites

- **White label (Agency):** use your own plugin name, description, author, website and menu icon. The name appears in the plugins list, menu, page headers, alert emails and reports. You can hide our support links, and hide these settings from other administrators.
- **Client security reports (Agency):** a PDF by email every Monday or on the 1st of the month, to up to five people, with the client's name on it. You can also send one at any time.
- **What the report shows:** the score, blocked requests, sign-ins, malware, file changes, open vulnerabilities and serious alerts.

## What each plan includes

| Feature | Pro | Business | Agency |
|---|---|---|---|
| Sites | 1 | 5 | 100 |
| Firewall, IP lists and country rules | Yes | Yes | Yes |
| Login protection, including two-factor | Yes | Yes | Yes |
| Malware scanner and file monitoring | Daily | Up to hourly | Up to hourly |
| Vulnerability scanner | Yes | Yes | Yes |
| Hardening, headers and spam protection | Yes | Yes | Yes |
| Email and uptime alerts | Yes | Yes | Yes |
| Import from another security plugin | Yes | Yes | Yes |
| Audit log | 30 days | 1 year | 1 year |
| Audit log export and file restore | No | Yes | Yes |
| Database scan and clean-ups | No | Yes | Yes |
| Idle sign-out, password checks and verified email changes | No | Yes | Yes |
| Alert buttons, grouping and filter settings | No | Yes | Yes |
| Slack, Discord and webhook alerts | No | Yes | Yes |
| White label and PDF client reports | No | No | Yes |

## Works with

| Category | Details |
|---|---|
| Stores | WooCommerce: CAPTCHA and two-factor on account forms, password rules at checkout |
| Page builders | Elementor login widget (CAPTCHA) |
| Proxies | Cloudflare, or your own proxy once you add its address in the settings |
| Networks | WordPress multisite, with settings limited to network administrators |
| Backups | Detects popular backup plugins, including SiteVault, UpdraftPlus and Duplicator, and links to their settings |
| AI connections | Royal MCP, with a setting that lets AI apps connect while attack checks stay on |

## For developers

**WP-CLI**

| Command | What it does |
|---|---|
| `wp guardpress access unban <ip>` | Removes a block from an address |
| `wp guardpress access whitelist <ip>` | Adds an address or range to the whitelist |
| `wp guardpress access lockdown <on or off>` | Switches emergency lockdown |
| `wp guardpress alerts list` | Lists alert events and whether they are on (`toggle` and `test` also available) |
| `wp guardpress email-verification status` | Shows the setting (`enable`, `disable`, `pending` and `cancel` also available) |
| `wp guardpress hardening uploads-php-block status` | Shows the uploads rule (`scan`, `enable` and `disable` also available) |

**REST API:** administrators can manage alert events, email-change verification and the uploads PHP block under `guardpress/v1`.

**Webhooks:** alerts arrive as a JSON POST with the site, alert type, severity, title, message and address. Each request has a timestamp and an HMAC SHA-256 signature.

**Action hooks**

| Hook | Runs when |
|---|---|
| `guardpress_malware_scan_completed` | A malware scan finishes, with file and threat counts |
| `guardpress_plugin_closed` | An installed plugin is closed on WordPress.org |
| `guardpress_firewall_autoban_banned` | An address is banned automatically |
| `guardpress_ip_block_changed` | A block is added or removed |

## Use it with an AI agent

Install the free [Royal MCP](https://github.com/royalplugins/royal-mcp) plugin and an AI agent such as Claude can check your site's security for you. It can read the security score, failed logins, audit log, scan results and hardening settings, run a vulnerability scan and block an address for good or for a set time.

[Royal MCP Pro](https://royalplugins.com/royal-mcp-pro/) adds unblocking, blocking up to 50 addresses at once, managing the whitelist, quarantining a flagged file and changing hardening settings.

Things you could ask:

- "Summarize this week's failed logins and tell me if anything looks unusual."
- "Run a vulnerability scan and list what I should update first."
- "Block these 20 addresses." (needs Royal MCP Pro)

## Getting started

1. Upload and activate the plugin, then enter your key under **GuardPress → License**. The firewall, login limits, scans, audit log and email alerts are on from the start for a new site.
2. Run your first check under **GuardPress → Malware Scanner**, then **GuardPress → Vulnerabilities**.
3. Turn on two-factor login under **GuardPress → Settings**, set it up on your own profile and save your backup codes.
4. Check the alert address on the same screen and send a test email.
5. Review the optional extras, such as security headers, rate limits, automatic bans and the uptime check.

Coming from another security plugin? Open **GuardPress → Migration** first. The [quick start guide](https://royalplugins.com/support/guardpress/quick-start/) has more detail.

## Privacy and data

Settings, logs and scan results stay in your own WordPress database. Scans run on your server and your files are not uploaded.

| Service | When it is contacted | What is sent |
|---|---|---|
| Royal Plugins | License checks, updates and daily vulnerability data | License key, site address, WordPress version, names of installed plugins and themes |
| WordPress.org | Update, checksum and plugin status checks, and file restores | Names and versions of WordPress, plugins and themes |
| DB-IP | Monthly, while country rules are on | Nothing about visitors. The country database is downloaded and lookups happen on your site |
| Cloudflare Turnstile | When you choose it as your CAPTCHA | The visitor's address and challenge answer |
| Slack, Discord or your webhook | When you add one | The alert, which can include an address |

Checking a search crawler uses a DNS lookup of its address.

Deleting the plugin keeps your settings, logs and two-factor setups by default, so you can reinstall and carry on. A setting removes everything instead.

## Questions

**What if I lock myself out?**
GuardPress can email administrators a one-time link that lets them back in, and turning on emergency lockdown emails a link that ends it.

**Can I switch from another security plugin?**
Yes. The import from Wordfence, Sucuri or Solid Security copies banned addresses and your alert email, plus login limits where they are available. Users set up two-factor login again.

**What happens if my license ends?**
The firewall, malware and file scans, spam protection and two-factor login stop. Login limits, hardening and the audit log keep running, and your settings are kept.

**What if your licensing server is down?**
Your protection keeps running for 3 days on the last known license status, and GuardPress tells you if it can't reach us.

**Does a staging site use up a license?**
No. Up to three staging or localhost sites per license don't count.

**Can GuardPress clean a hacked site for me?**
Partly. It can quarantine or delete infected files, and Business can restore official files and clean up some database problems. It doesn't repair custom code or make backups, so run a backup plugin such as [SiteVault](https://royalplugins.com/sitevault/) too.

**Will strict security headers break my theme?**
They can. The moderate mode is the default because it allows the inline scripts many themes use. Test the strict mode on a staging site first.

## Get GuardPress

GuardPress is a paid plugin. Every plan includes a year of updates, email support and a 30-day money-back guarantee. **[See plans and pricing](https://royalplugins.com/guardpress/pricing/)**

Want to check your site first? Try the free [WordPress security scanner](https://royalplugins.com/tools/wordpress-security-scanner/) and [hardening checklist](https://royalplugins.com/hardening-checklist/).

**Requirements:** WordPress 5.8 or later, PHP 7.4 or later.

## About this repository

This is the product page for GuardPress. The plugin itself is delivered through [royalplugins.com](https://royalplugins.com), so its code isn't here. The `tools/` folder holds three free browser tools under the Apache-2.0 license: a password strength analyzer, a security checklist and a security headers checker. For help, see the [documentation](https://royalplugins.com/support/guardpress/).

---

More from Royal Plugins: [SiteVault](https://github.com/royalplugins/sitevault) · [ForgeCache](https://github.com/royalplugins/forgecache) · [SEObolt](https://github.com/royalplugins/seobolt) · [FormForge](https://github.com/royalplugins/formforge) · [Royal Affiliates](https://github.com/royalplugins/royal-affiliates) · [Royal MCP](https://github.com/royalplugins/royal-mcp)
