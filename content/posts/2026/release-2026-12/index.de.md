---
title: "🎄🐮 Moocember 2026 | Feature & Security Update: PHP 8.5, ECDSA Certificates & Rspamd 4.3.2"
date: 2026-12-17T17:16:00+01:00
draft: false

author: The Infrastructure Company GmbH
toc: true

license: ""

description: "2026-12a bringt PHP 8.5.14. 2026-12: PHP 8.5, ACME-Einstellungen in der UI mit ECDSA-Zertifikaten, Rspamd 4.3.2 und Sicherheitsfixes in mailcow, SOGo, Nginx und Unbound."
keywords: ["mailcow", "2026-12a", "2026-12", "PHP 8.5.14", "PHP 8.5", "ECDSA", "ACME", "Rspamd 4.3.2", "SOGo 5.12.14"]

tags: ["Security", "Major", "PHP", "Rspamd", "SOGo", "Nginx", "Unbound"]
categories: ["Updates"]

---

## 2026-12a (Veröffentlichung: 17. Dezember 2026)

Dieses Revisions-Update aktualisiert **PHP auf 8.5.14** und behebt damit mehrere **Sicherheitslücken** in PHP. Die als kritisch eingestuften Lücken betreffen mailcow in der Standardkonfiguration nicht (sie setzen Apache mod_php, den OPcache-JIT, den Datenbank-Zeichensatz gb18030 oder `mail()` mit zusätzlichen Parametern voraus), **wir empfehlen das Update trotzdem zeitnah**. Außerdem behebt es eine leere Seite nach dem Login mit Yubico OTP.

<!--more-->

### Updates & Security

* [PHP] Update to 8.5.14 by @FreddleSpl0it ➡️ [PR #7801](https://github.com/mailcow/mailcow-dockerized/pull/7801)
* [Docs] Security reports via GitHub, rework README by @FreddleSpl0it ➡️ [PR #7797](https://github.com/mailcow/mailcow-dockerized/pull/7797)

### Bug Fixes

* [Web] Fix blank page after Yubico OTP login on PHP 8.5 by @FreddleSpl0it ➡️ [PR #7795](https://github.com/mailcow/mailcow-dockerized/pull/7795)

### Full Changelog
[https://github.com/mailcow/mailcow-dockerized/compare/2026-12...2026-12a](https://github.com/mailcow/mailcow-dockerized/compare/2026-12...2026-12a)

---

## 2026-12 (Veröffentlichung: 16. Dezember 2026)

**Moohoo zusammen!**

Das **Update 2026-12** bringt **PHP 8.5**, **ACME-Einstellungen in der UI** mit **ECDSA-Zertifikaten** und **Rspamd 4.3.2**. Außerdem behebt es mehrere **Sicherheitslücken** in mailcow und enthält Sicherheits-Releases von SOGo, Nginx und Unbound.

{{< admonition type=danger title="Backup" open=true >}}
**Bitte erstellt vor dem Update ein [Backup](https://docs.mailcow.email/de/backup_restore/b_n_r-backup/).**
{{< /admonition >}}

{{< admonition type=warning title="Sicherheitsupdate" open=true >}}
**Wir empfehlen, so bald wie möglich zu aktualisieren.**
Dieses Release behebt fünf Sicherheitslücken in mailcow. Details veröffentlichen wir nach dem Release als Security Advisories.
{{< /admonition >}}

### 🔐 Sicherheit

* Fünf Sicherheitsfixes in mailcow (Details nach dem Release)
* Anmeldung an der SOGo-Weboberfläche nur über den mailcow-Login, jetzt auch serverseitig erzwungen (CalDAV, CardDAV und ActiveSync unverändert)
* Der alte U2F-Login (2022 durch WebAuthn ersetzt) entfällt, verbliebene U2F-Schlüssel werden gelöscht
* **SOGo 5.12.14**, ein Sicherheits-Release von SOGo ➡️ [Release Notes](https://github.com/Alinto/sogo/releases/tag/SOGo-5.12.14)
* **Nginx 1.30.9** behebt CVE-2026-141128 und CVE-2026-137663
* **Unbound 1.26.3** behebt CVE-2026-134909
* **Rspamd 4.3.2** mit Sicherheits- und Parser-Fixes

### 🚀 Neue Features

* **ACME-Einstellungen in der UI** (System > Konfiguration > Services > ACME): Zertifikate, eigene ACME-Dienste neben Let's Encrypt (HTTP- oder DNS-Validierung, External Account Binding, eigenes CA-Zertifikat) und die Zugangsdaten von DNS-Anbietern. Änderungen greifen sofort, die `mailcow.conf` bleibt der Standard. Dafür läuft im acme-Container der neue mailcow-Prozessmanager. ➡️ [Doku](https://docs.mailcow.email/de/post_installation/firststeps-ssl/)
* **ECDSA-Zertifikate:** Neue Installationen bekommen ECDSA-Zertifikate. Updates behalten den Schlüsseltyp des aktuellen Zertifikats (`ACME_KEY_TYPE`) und ändern kein Zertifikat. Beide Schlüssel bleiben erhalten, der Typ lässt sich in der UI wechseln. Mit DANE vorher die TLSA-Einträge beider Schlüssel veröffentlichen (stehen im DNS-Check). Manche ältere Geräte können nur RSA.
* **PHP 8.5** für Weboberfläche und API
* **Hybrider Post-Quanten-Schlüsselaustausch** (X25519MLKEM768) für HTTPS mit Clients, die ihn unterstützen
* **Arabisch** als neue Sprache der UI, Domain-Suche im Dialog für Domain-Admins, Watchdog-Webhooks mit der Ausgabe der fehlgeschlagenen Prüfung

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

Bleibt sicher und happy mailing!

Euer mailcow-Team von **The Infrastructure Company GmbH** (oder kurz **tinc**)
