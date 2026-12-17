---
title: "🎄🐮 Moocember 2026 | Feature & Security Update: PHP 8.5, ECDSA Certificates & Rspamd 4.3.2"
date: 2026-12-17T17:16:00+01:00
draft: false

author: The Infrastructure Company GmbH
toc: true

license: ""

description: "2026-12a brings PHP 8.5.14. 2026-12: PHP 8.5, ACME settings in the UI with ECDSA certificates, Rspamd 4.3.2 and security fixes in mailcow, SOGo, Nginx and Unbound."
keywords: ["mailcow", "2026-12a", "2026-12", "PHP 8.5.14", "PHP 8.5", "ECDSA", "ACME", "Rspamd 4.3.2", "SOGo 5.12.14"]

tags: ["Security", "Major", "PHP", "Rspamd", "SOGo", "Nginx", "Unbound"]
categories: ["Updates"]

---

## 2026-12a (Release: 17th December 2026)

This revision update brings **PHP 8.5.14**, which fixes several **security issues** in PHP. The issues rated critical don't affect mailcow in its default configuration (they need Apache mod_php, the OPcache JIT, the gb18030 database charset or `mail()` with extra parameters), but **we recommend updating soon**. It also fixes a blank page after logging in with Yubico OTP.

<!--more-->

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
