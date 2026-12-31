---
title: "🎄🐮 Moocember 2026 | Feature & Security Update: PHP 8.5, ECDSA Certificates & Rspamd 4.3.2"
date: 2026-12-31T09:00:00+01:00
draft: false

author: The Infrastructure Company GmbH
toc: true

license: ""

description: "2026-12c brings SOGo 5.12.15 with further security fixes, new images with current base systems and post-quantum key exchange for SMTP."
keywords: ["mailcow", "2026-12c", "2026-12b", "2026-12a", "2026-12", "PHP 8.5.14", "PHP 8.5", "ECDSA", "ACME", "Rspamd 4.3.2", "SOGo 5.12.15", "Post-Quantum"]

tags: ["Security", "Major", "PHP", "Rspamd", "SOGo", "Nginx", "Unbound"]
categories: ["Updates"]

---

## 2026-12c (Release: 31st December 2026)

This revision update brings SOGo 5.12.15, which closes further security vulnerabilities, new images with current base systems and post-quantum key exchange for SMTP.

<!--more-->

### Good to know

* All mailcow images are new and contain the latest security updates of their base systems. The update downloads all of them.
* Calendars and address books that are shared with all users are only visible within the own domain and the domains in `SOGoDomainsVisibility`. The same applies to public events, which all users of the server could read by default until now.
* SOGo shows a warning if the update or cancellation of an event was not sent by its organizer. All changes are listed in the [SOGo release notes](https://github.com/Alinto/sogo/releases/tag/SOGo-5.12.15). The known issue with HTML signatures mentioned there is already fixed in our image.
* SMTP now prefers the hybrid post-quantum key exchange X25519MLKEM768, like HTTPS, IMAP and POP3 already do. Mails between servers that support it are protected against being recorded today and decrypted later. Own settings in `extra.cf` still win.

### Not ready for 2027-01? Stay on 2026-12c

2027-01 will be a bigger update. If you want to wait with it, switch to the legacy branch: it stays on 2026-12c and gets security updates until 31 July 2027.

* Switch with `./update.sh --legacy`, go back to the regular updates with `./update.sh --stable`.
* Switch before you update to 2027-01, there is no way back afterwards. Automatic updates with `--force` do not ask.
* Already on the old legacy branch (2025-02)? Your next update installs 2026-12c.

### Updates & Security

* [SOGo] Update to 5.12.15 by @FreddleSpl0it ➡️ [PR #7887](https://github.com/mailcow/mailcow-dockerized/pull/7887)
* [Images] Upgrade base packages, build SOGo on trixie, verify downloads by @FreddleSpl0it ➡️ [PR #7799](https://github.com/mailcow/mailcow-dockerized/pull/7799)
* [Compose] Pin ofelia to 0.3.23 by @FreddleSpl0it ➡️ [PR #7896](https://github.com/mailcow/mailcow-dockerized/pull/7896)

### Features

* [Postfix] Prefer hybrid post-quantum key exchange X25519MLKEM768 by @FreddleSpl0it ➡️ [PR #7873](https://github.com/mailcow/mailcow-dockerized/pull/7873)
* [Update] Raise the legacy branch to 2026-12c by @FreddleSpl0it ➡️ [PR #7889](https://github.com/mailcow/mailcow-dockerized/pull/7889)
* [Ofelia] Stagger scheduled jobs to reduce peak memory usage by @mfuryto ➡️ [PR #7861](https://github.com/mailcow/mailcow-dockerized/pull/7861)

### Bug Fixes

* [Update] Keep local changes when switching back to stable by @FreddleSpl0it ➡️ [PR #7895](https://github.com/mailcow/mailcow-dockerized/pull/7895)
* [Scripts] Detect the Compose version when generating mailcow.conf by @MAGICCC ➡️ [PR #7872](https://github.com/mailcow/mailcow-dockerized/pull/7872)
* [Ofelia] Register jobs for stopped Compose services at startup by @mfuryto ➡️ [PR #7880](https://github.com/mailcow/mailcow-dockerized/pull/7880)
* Fix initial DKIM row visibility with Bootstrap 5 by @pi0n00r ➡️ [PR #7689](https://github.com/mailcow/mailcow-dockerized/pull/7689)
* [Update] Check for root privileges before running git commands by @MrNullingo ➡️ [PR #7851](https://github.com/mailcow/mailcow-dockerized/pull/7851)

### Translations

* [Web] Complete Turkish translation (tr-tr) by @ceceys ➡️ [PR #7881](https://github.com/mailcow/mailcow-dockerized/pull/7881)
* [Web] Updated lang.de-de.json by @milkmaker ➡️ [PR #7886](https://github.com/mailcow/mailcow-dockerized/pull/7886)
* [Web] Updated lang.nb-no.json by @milkmaker ➡️ [PR #7879](https://github.com/mailcow/mailcow-dockerized/pull/7879)
* [Web] Updated lang.nb-no.json by @milkmaker ➡️ [PR #7884](https://github.com/mailcow/mailcow-dockerized/pull/7884)
* Translations update from Weblate by @milkmaker ➡️ [PR #7869](https://github.com/mailcow/mailcow-dockerized/pull/7869)
* Translations update from Weblate by @milkmaker ➡️ [PR #7870](https://github.com/mailcow/mailcow-dockerized/pull/7870)

### Full Changelog
[https://github.com/mailcow/mailcow-dockerized/compare/2026-12b...2026-12c](https://github.com/mailcow/mailcow-dockerized/compare/2026-12b...2026-12c)

---

## 2026-12b (Release: 28th December 2026)

This revision update closes a **critical security vulnerability in SOGo**. It lets anyone read files of the SOGo container without a login, and with them get access to every mailbox. All installations with SOGo enabled (the default) are affected, and we have reports that it is already being exploited. **Please update now.**

{{< admonition type=danger title="Critical security update" open=true >}}
**Please update your mailcow right away.**
The fix has been public in the SOGo sources for more than three weeks, but there is still no SOGo release with it. Scanners can easily pick that up, so we cherry-picked the fix into our SOGo image.

If you set `DOVECOT_MASTER_PASS` in `mailcow.conf`, change it after the update.
{{< /admonition >}}

The update also contains further security fixes in mailcow. Details follow as security advisories.

### You cannot update right now?

Use one of these workarounds, then run `docker compose restart`:

* Set `SKIP_SOGO=y` in `mailcow.conf` and run `docker compose up -d`. This turns off webmail, CalDAV/CardDAV and ActiveSync.
* Or create `data/conf/nginx/site.sogo-workaround.custom` with these lines:

```nginx
if ($request_uri ~* "^[^?]*(\x5c|%5c|%255c|%00)") { return 403; }
if ($request_uri ~* "^[^?]*(/|%2f|%252f)(\.|%2e|%252e){2}(/|%2f|%252f|;|\?|$)") { return 403; }
if ($request_uri ~* "^/*[^/?]*(%2f|%252f)") { return 403; }
```

Thanks to @TeamAggroDEV for the report and the nginx rules.

### Good to know

* Deleting a domain now also deletes its DKIM key, BCC maps and alias domains. If you add the domain again or turn it into an alias domain, a new DKIM key is created: update the DNS record.
* `backup_and_restore.sh` ends with exit code 1 and keeps old backups if a part of the backup fails.
* JSON requests to the API need the Content-Type `application/json`.

### Updates & Security

* [SOGo][Dovecot] Apply SOPE fixes and restrict the internal master login by @FreddleSpl0it ➡️ [PR #7866](https://github.com/mailcow/mailcow-dockerized/pull/7866)
* [Web][Rspamd] Security fixes by @FreddleSpl0it ➡️ [PR #7863](https://github.com/mailcow/mailcow-dockerized/pull/7863)
* [Web] Do not hand out quarantine tokens to read-only API keys by @FreddleSpl0it ➡️ [PR #7864](https://github.com/mailcow/mailcow-dockerized/pull/7864)
* [Postfix] Anchor the mailcow.local exception on port 588 by @FreddleSpl0it ➡️ [PR #7865](https://github.com/mailcow/mailcow-dockerized/pull/7865)
* Update dependency phpredis/phpredis to v6.4.0 by @renovate[bot] ➡️ [PR #7825](https://github.com/mailcow/mailcow-dockerized/pull/7825)
* Update dependency php/pecl-mail-mailparse to v3.2.3 by @renovate[bot] ➡️ [PR #7820](https://github.com/mailcow/mailcow-dockerized/pull/7820)
* Update dependency krakjoe/apcu to v5.2.0 by @renovate[bot] ➡️ [PR #7812](https://github.com/mailcow/mailcow-dockerized/pull/7812)
* [PHP] Bump the image tag to 8.5.14-2 by @FreddleSpl0it ➡️ [Commit f9324ee](https://github.com/mailcow/mailcow-dockerized/commit/f9324ee6e0c9f6407eb1fbb6a4179a277546fa0d)
* Update devops-infra/action-pull-request action to v1.4.2 by @renovate[bot] ➡️ [PR #7822](https://github.com/mailcow/mailcow-dockerized/pull/7822)

### Features

* [ACME] Generate new ECDSA keys on P-384 instead of P-256 by @apio-sys ➡️ [PR #7805](https://github.com/mailcow/mailcow-dockerized/pull/7805)
* [Web] Edit the description of spam aliases by @FreddleSpl0it ➡️ [PR #7831](https://github.com/mailcow/mailcow-dockerized/pull/7831)
* [Web] Redirect /.well-known/change-password to the password settings by @FreddleSpl0it ➡️ [PR #7829](https://github.com/mailcow/mailcow-dockerized/pull/7829)
* [Watchdog] Report certificates relative to their lifetime by @FreddleSpl0it ➡️ [PR #7843](https://github.com/mailcow/mailcow-dockerized/pull/7843)
* [Scripts] Make the host key check of the cold standby configurable by @FreddleSpl0it ➡️ [PR #7846](https://github.com/mailcow/mailcow-dockerized/pull/7846)

### Bug Fixes

* [Web] Use the selected template for mailboxes added by domain admins by @FreddleSpl0it ➡️ [PR #7868](https://github.com/mailcow/mailcow-dockerized/pull/7868)
* [Web] Show every alert type after an action by @FreddleSpl0it ➡️ [PR #7827](https://github.com/mailcow/mailcow-dockerized/pull/7827)
* [Web] Delete the DKIM key together with its domain by @FreddleSpl0it ➡️ [PR #7828](https://github.com/mailcow/mailcow-dockerized/pull/7828)
* [Web] Delete the BCC maps of a domain together with the domain by @FreddleSpl0it ➡️ [PR #7841](https://github.com/mailcow/mailcow-dockerized/pull/7841)
* [Web] Delete the alias domains of a domain together with the domain by @FreddleSpl0it ➡️ [PR #7842](https://github.com/mailcow/mailcow-dockerized/pull/7842)
* [Web] Accept IDN domains in the login name by @FreddleSpl0it ➡️ [PR #7840](https://github.com/mailcow/mailcow-dockerized/pull/7840)
* [Web] Show newest spam aliases first by @FreddleSpl0it ➡️ [PR #7832](https://github.com/mailcow/mailcow-dockerized/pull/7832)
* [Web] Show the app password hint in the 2FA setup dialogs by @FreddleSpl0it ➡️ [PR #7833](https://github.com/mailcow/mailcow-dockerized/pull/7833)
* [Web] Show the password rules on the password reset page by @FreddleSpl0it ➡️ [PR #7834](https://github.com/mailcow/mailcow-dockerized/pull/7834)
* [Web] Ask for the email address on the password reset page by @FreddleSpl0it ➡️ [PR #7835](https://github.com/mailcow/mailcow-dockerized/pull/7835)
* [Web] Translate the hint for hidden DKIM private keys by @FreddleSpl0it ➡️ [PR #7837](https://github.com/mailcow/mailcow-dockerized/pull/7837)
* [Web] Show the unlimited quota hint only with the permission for it by @FreddleSpl0it ➡️ [PR #7838](https://github.com/mailcow/mailcow-dockerized/pull/7838)
* [API] Return the address of a new spam alias by @FreddleSpl0it ➡️ [PR #7830](https://github.com/mailcow/mailcow-dockerized/pull/7830)
* [API] Set the password recovery email when adding a mailbox by @FreddleSpl0it ➡️ [PR #7839](https://github.com/mailcow/mailcow-dockerized/pull/7839)
* [Rspamd] Fix footer.php returning 500 when no footer applies by @mhupfauer ➡️ [PR #7814](https://github.com/mailcow/mailcow-dockerized/pull/7814)
* [Helper] Rotate old backups only after a successful backup by @FreddleSpl0it ➡️ [PR #7836](https://github.com/mailcow/mailcow-dockerized/pull/7836)
* [ACME] Log why the HTTP validation failed by @FreddleSpl0it ➡️ [PR #7845](https://github.com/mailcow/mailcow-dockerized/pull/7845)
* [Netfilter][Watchdog] Query WHOIS with the address that caused a network ban by @gitterdoneplease ➡️ [PR #7745](https://github.com/mailcow/mailcow-dockerized/pull/7745)
* [Netfilter] Add tests for the ban source addresses by @FreddleSpl0it ➡️ [PR #7844](https://github.com/mailcow/mailcow-dockerized/pull/7844)

### Translations

* [Web] Complete Swedish translation (sv-se) lang.sv-se.json by @0xNorin ➡️ [PR #7808](https://github.com/mailcow/mailcow-dockerized/pull/7808)
* Translations update from Weblate by @milkmaker ➡️ [PR #7819](https://github.com/mailcow/mailcow-dockerized/pull/7819)
* Translations update from Weblate by @milkmaker ➡️ [PR #7847](https://github.com/mailcow/mailcow-dockerized/pull/7847)

### Full Changelog
[https://github.com/mailcow/mailcow-dockerized/compare/2026-12a...2026-12b](https://github.com/mailcow/mailcow-dockerized/compare/2026-12a...2026-12b)

---

## 2026-12a (Release: 17th December 2026)

This revision update brings **PHP 8.5.14**, which fixes several **security issues** in PHP. The issues rated critical don't affect mailcow in its default configuration (they need Apache mod_php, the OPcache JIT, the gb18030 database charset or `mail()` with extra parameters), but **we recommend updating soon**. It also fixes a blank page after logging in with Yubico OTP.

### Updates & Security

* [PHP] Update to 8.5.14 by @FreddleSpl0it ➡️ [PR #7801](https://github.com/mailcow/mailcow-dockerized/pull/7801)
* [Docs] Security reports via GitHub, rework README by @FreddleSpl0it ➡️ [PR #7797](https://github.com/mailcow/mailcow-dockerized/pull/7797)

### Bug Fixes

* [Web] Fix blank page after Yubico OTP login on PHP 8.5 by @FreddleSpl0it ➡️ [PR #7795](https://github.com/mailcow/mailcow-dockerized/pull/7795)

### Full Changelog
[https://github.com/mailcow/mailcow-dockerized/compare/2026-12...2026-12a](https://github.com/mailcow/mailcow-dockerized/compare/2026-12...2026-12a)

---

## 2026-12 (Release: 16th December 2026)

**Moohoo everyone!**

The **2026-12 Update** brings **PHP 8.5**, **ACME settings in the UI** with **ECDSA certificates** and **Rspamd 4.3.2**. It also fixes several **security issues** in mailcow and ships security releases of SOGo, Nginx and Unbound.

{{< admonition type=danger title="Backup" open=true >}}
**Please create a [backup](https://docs.mailcow.email/backup_restore/b_n_r-backup/) before updating.**
{{< /admonition >}}

{{< admonition type=warning title="Security update" open=true >}}
**We recommend updating as soon as possible.**
This release fixes five security issues in mailcow. Details will be published as security advisories after the release.
{{< /admonition >}}

### 🔐 Security

* Five security fixes in mailcow (details after the release)
* SOGo web logins only through the mailcow login, now enforced by the server (CalDAV, CardDAV and ActiveSync unchanged)
* The legacy U2F login (replaced by WebAuthn in 2022) is removed, remaining U2F keys are deleted
* **SOGo 5.12.14**, an upstream security release ➡️ [Release notes](https://github.com/Alinto/sogo/releases/tag/SOGo-5.12.14)
* **Nginx 1.30.9** fixes CVE-2026-141128 and CVE-2026-137663
* **Unbound 1.26.3** fixes CVE-2026-134909
* **Rspamd 4.3.2** with security and parser fixes

### 🚀 New Features

* **ACME settings in the UI** (System > Configuration > Services > ACME): certificates, own ACME services next to Let's Encrypt (HTTP or DNS validation, external account binding, own CA certificate) and the access data of DNS providers. Changes apply right away, `mailcow.conf` stays the default. For this, the acme container runs the new mailcow process manager. ➡️ [Docs](https://docs.mailcow.email/post_installation/firststeps-ssl/)
* **ECDSA certificates:** new installations get ECDSA certificates. Updates keep the key type of the current certificate (`ACME_KEY_TYPE`) and change no certificate. Both keys are kept, so you can switch in the UI. With DANE, publish the TLSA records of both keys first (shown in the DNS check). Some older devices only support RSA.
* **PHP 8.5** for the web UI and the API
* **Hybrid post-quantum key exchange** (X25519MLKEM768) for HTTPS with clients that support it
* **Arabic** as new UI language, domain search in the domain admin dialog, Watchdog webhooks with the output of the failing check

### What's Changed

#### Features

* [ACME][PM][Web] ACME settings in the UI, mailcow process manager by @FreddleSpl0it ➡️ [PR #7764](https://github.com/mailcow/mailcow-dockerized/pull/7764)
* [Web] Add domain search to the domain admin creation dialog by @piRGoif ➡️ [PR #7685](https://github.com/mailcow/mailcow-dockerized/pull/7685)
* Enable hybrid TLS key exchange in NGINX by @dh1011 ➡️ [PR #7724](https://github.com/mailcow/mailcow-dockerized/pull/7724)

#### Fixes & Security

* [Web][SOGo][Nginx] Security fixes and hardening by @FreddleSpl0it ➡️ [PR #7791](https://github.com/mailcow/mailcow-dockerized/pull/7791)
* Update HSTS max-age to 31536000 seconds by @bobvandevijver ➡️ [PR #7176](https://github.com/mailcow/mailcow-dockerized/pull/7176)
* [Web] Autodiscover: answer 401 when the Basic auth username is not the requested address by @jorgeavlobo ➡️ [PR #7686](https://github.com/mailcow/mailcow-dockerized/pull/7686)
* [Web] Fix CardDAV port in Autodiscover and CalDAVPort type in mobileconfig by @emailshelp ➡️ [PR #7732](https://github.com/mailcow/mailcow-dockerized/pull/7732)
* [Web] Keep the app password option of mobileconfig after login by @FreddleSpl0it ➡️ [PR #7782](https://github.com/mailcow/mailcow-dockerized/pull/7782)
* [Web] Send WebAuthn/FIDO2 registration data as application/json by @catalinpetrisor ➡️ [PR #7770](https://github.com/mailcow/mailcow-dockerized/pull/7770)
* [Web] Use the selected redirect URL in the OIDC token request by @FreddleSpl0it ➡️ [PR #7781](https://github.com/mailcow/mailcow-dockerized/pull/7781)
* [Web] Accept successful 2xx responses in generic OIDC checks by @Darkflame72 ➡️ [PR #7788](https://github.com/mailcow/mailcow-dockerized/pull/7788)
* [Web] Read mailcow_template from Keycloak groups in the IdP sync by @FreddleSpl0it ➡️ [PR #7784](https://github.com/mailcow/mailcow-dockerized/pull/7784)
* [Web] Return empty alias and domain rate limit lists for mailbox users by @FreddleSpl0it ➡️ [PR #7780](https://github.com/mailcow/mailcow-dockerized/pull/7780)
* [Web] Wait for the full SMTP greeting in the TLSA STARTTLS check by @FreddleSpl0it ➡️ [PR #7783](https://github.com/mailcow/mailcow-dockerized/pull/7783)
* Clamp the session reload timer to the setTimeout maximum by @canblmz1 ➡️ [PR #7726](https://github.com/mailcow/mailcow-dockerized/pull/7726)
* [Web] Refresh _sogo_static_view after the schema update by @FreddleSpl0it ➡️ [PR #7793](https://github.com/mailcow/mailcow-dockerized/pull/7793)
* [SOGo] Trust Mozilla roots for S/MIME signatures by @FreddleSpl0it ➡️ [PR #7776](https://github.com/mailcow/mailcow-dockerized/pull/7776)
* [SOGo] Create the Defaults directory as sogo user by @FreddleSpl0it ➡️ [PR #7792](https://github.com/mailcow/mailcow-dockerized/pull/7792)
* Guard SOGo CKEditor styling when editor is unavailable by @jcianci12 ➡️ [PR #7583](https://github.com/mailcow/mailcow-dockerized/pull/7583)
* [Rspamd] Keep ratelimit state when adding domain footers by @FreddleSpl0it ➡️ [PR #7777](https://github.com/mailcow/mailcow-dockerized/pull/7777)
* [Rspamd] Do not dot-stuff BCC copies twice by @FreddleSpl0it ➡️ [PR #7778](https://github.com/mailcow/mailcow-dockerized/pull/7778)
* [Rspamd] Prefer alias domain mailboxes over catch-all in rcpt lookups by @FreddleSpl0it ➡️ [PR #7779](https://github.com/mailcow/mailcow-dockerized/pull/7779)
* [Rspamd] Restore rspamd default tables in mime_types.conf by @krzsztf1 ➡️ [PR #7517](https://github.com/mailcow/mailcow-dockerized/pull/7517)
* [Postfix] Keep Spamhaus blocklists enabled after a host reboot by @FreddleSpl0it ➡️ [PR #7785](https://github.com/mailcow/mailcow-dockerized/pull/7785)
* [ACME] Match the server IP against all A/AAAA records of a name by @luxend0 ➡️ [PR #7663](https://github.com/mailcow/mailcow-dockerized/pull/7663)
* fix(watchdog): continue notifications after missing MX by @pcbeingused33 ➡️ [PR #7719](https://github.com/mailcow/mailcow-dockerized/pull/7719)
* [Watchdog] Send the check output in webhook notifications by @FreddleSpl0it ➡️ [PR #7786](https://github.com/mailcow/mailcow-dockerized/pull/7786)

#### Updates

* [PHP] Update to PHP 8.5 by @FreddleSpl0it ➡️ [PR #7702](https://github.com/mailcow/mailcow-dockerized/pull/7702)
* [SOGo] Update to 5.12.14 by @FreddleSpl0it ➡️ [PR #7775](https://github.com/mailcow/mailcow-dockerized/pull/7775)
* [Rspamd] Update to 4.3.2 by @FreddleSpl0it ➡️ [PR #7787](https://github.com/mailcow/mailcow-dockerized/pull/7787)
* [Unbound] Update to 1.26.3 by @FreddleSpl0it ➡️ [PR #7789](https://github.com/mailcow/mailcow-dockerized/pull/7789)
* [Nginx] Update to 1.30.9 by @FreddleSpl0it ➡️ [PR #7790](https://github.com/mailcow/mailcow-dockerized/pull/7790)
* Update alpine Docker tag to v3.25 by @renovate[bot] ➡️ [PR #7727](https://github.com/mailcow/mailcow-dockerized/pull/7727)
* Update dependency php/pecl-mail-mailparse to v3.2.2 by @renovate[bot] ➡️ [PR #7708](https://github.com/mailcow/mailcow-dockerized/pull/7708)
* Update dependency composer/composer to v2.11.4 by @renovate[bot] ➡️ [PR #7439](https://github.com/mailcow/mailcow-dockerized/pull/7439)
* Update devops-infra/action-pull-request action to v1.4.1 by @renovate[bot] ➡️ [PR #7771](https://github.com/mailcow/mailcow-dockerized/pull/7771)
* [Postfix] update postscreen_access.cidr by @milkmaker ➡️ [PR #7718](https://github.com/mailcow/mailcow-dockerized/pull/7718)

#### Translations

* [Web] Add Arabic (ar-sa) language by @ebrahim5529 ➡️ [PR #7604](https://github.com/mailcow/mailcow-dockerized/pull/7604)
* [Web] Translate Arabic success, danger, and admin (ar-sa) by @ebrahim5529 ➡️ [PR #7697](https://github.com/mailcow/mailcow-dockerized/pull/7697)
* Update Ukrainian translation (uk-ua) lang.uk-ua.json by @John-Wik ➡️ [PR #7710](https://github.com/mailcow/mailcow-dockerized/pull/7710)
* [Web] Add missing pt-PT login translations by @jorgeavlobo ➡️ [PR #7713](https://github.com/mailcow/mailcow-dockerized/pull/7713)
* Translations update from Weblate by @milkmaker ➡️ [PR #7693](https://github.com/mailcow/mailcow-dockerized/pull/7693)
* Translations update from Weblate by @milkmaker ➡️ [PR #7699](https://github.com/mailcow/mailcow-dockerized/pull/7699)

### New Contributors

* @ebrahim5529 made their first contribution ➡️ [PR #7604](https://github.com/mailcow/mailcow-dockerized/pull/7604)
* @John-Wik made their first contribution ➡️ [PR #7710](https://github.com/mailcow/mailcow-dockerized/pull/7710)
* @emailshelp made their first contribution ➡️ [PR #7732](https://github.com/mailcow/mailcow-dockerized/pull/7732)
* @catalinpetrisor made their first contribution ➡️ [PR #7770](https://github.com/mailcow/mailcow-dockerized/pull/7770)
* @pcbeingused33 made their first contribution ➡️ [PR #7719](https://github.com/mailcow/mailcow-dockerized/pull/7719)
* @canblmz1 made their first contribution ➡️ [PR #7726](https://github.com/mailcow/mailcow-dockerized/pull/7726)
* @bobvandevijver made their first contribution ➡️ [PR #7176](https://github.com/mailcow/mailcow-dockerized/pull/7176)
* @luxend0 made their first contribution ➡️ [PR #7663](https://github.com/mailcow/mailcow-dockerized/pull/7663)
* @jcianci12 made their first contribution ➡️ [PR #7583](https://github.com/mailcow/mailcow-dockerized/pull/7583)
* @Darkflame72 made their first contribution ➡️ [PR #7788](https://github.com/mailcow/mailcow-dockerized/pull/7788)
* @piRGoif made their first contribution ➡️ [PR #7685](https://github.com/mailcow/mailcow-dockerized/pull/7685)
* @dh1011 made their first contribution ➡️ [PR #7724](https://github.com/mailcow/mailcow-dockerized/pull/7724)

### Full Changelog
[https://github.com/mailcow/mailcow-dockerized/compare/2026-11b...2026-12](https://github.com/mailcow/mailcow-dockerized/compare/2026-11b...2026-12)

---

Stay safe and enjoy!

Your mailcow Team from **The Infrastructure Company GmbH** (or shortly **tinc**)
