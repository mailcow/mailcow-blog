---
title: "🎄🐮 Moocember 2026 | Feature & Security Update: PHP 8.5, ECDSA Certificates & Rspamd 4.3.2"
date: 2026-12-31T09:00:00+01:00
draft: false

author: The Infrastructure Company GmbH
toc: true

license: ""

description: "2026-12c bringt SOGo 5.12.15 mit weiteren Sicherheitskorrekturen, neue Images mit aktuellen Basissystemen und Post-Quanten-Schlüsselaustausch für SMTP."
keywords: ["mailcow", "2026-12c", "2026-12b", "2026-12a", "2026-12", "PHP 8.5.14", "PHP 8.5", "ECDSA", "ACME", "Rspamd 4.3.2", "SOGo 5.12.15", "Post-Quantum"]

tags: ["Security", "Major", "PHP", "Rspamd", "SOGo", "Nginx", "Unbound"]
categories: ["Updates"]

---

## 2026-12c (Veröffentlichung: 31. Dezember 2026)

Dieses Revisions-Update bringt SOGo 5.12.15, das weitere Sicherheitslücken schließt, neue Images mit aktuellen Basissystemen und den Post-Quanten-Schlüsselaustausch für SMTP.

<!--more-->

### Gut zu wissen

* Alle mailcow-Images sind neu und enthalten die aktuellen Sicherheitsupdates ihrer Basissysteme. Das Update lädt sie alle herunter.
* Kalender und Adressbücher, die für alle Benutzer freigegeben sind, sind nur noch innerhalb der eigenen Domain und der Domains in `SOGoDomainsVisibility` sichtbar. Das gilt auch für öffentliche Termine, die bisher standardmäßig alle Benutzer des Servers lesen konnten.
* SOGo zeigt eine Warnung, wenn die Änderung oder Absage eines Termins nicht vom Organisator kommt. Alle Änderungen stehen in den [Release Notes von SOGo](https://github.com/Alinto/sogo/releases/tag/SOGo-5.12.15). Das dort genannte Problem mit HTML-Signaturen ist in unserem Image schon behoben.
* SMTP bevorzugt jetzt den hybriden Post-Quanten-Schlüsselaustausch X25519MLKEM768, wie es HTTPS, IMAP und POP3 schon tun. Mails zwischen Servern, die ihn unterstützen, sind damit davor geschützt, heute aufgezeichnet und später entschlüsselt zu werden. Eigene Einstellungen in der `extra.cf` haben weiterhin Vorrang.

### Noch nicht bereit für 2027-01? Bleibt auf 2026-12c

2027-01 wird ein größeres Update. Wer damit noch warten möchte, wechselt auf den legacy-Branch: Er bleibt auf 2026-12c und bekommt bis zum 31. Juli 2027 Sicherheitsupdates.

* Wechseln mit `./update.sh --legacy`, zurück zu den normalen Updates mit `./update.sh --stable`.
* Wechselt vor dem Update auf 2027-01, danach gibt es keinen Weg zurück. Automatische Updates mit `--force` fragen nicht nach.
* Schon auf dem alten legacy-Branch (2025-02)? Euer nächstes Update installiert 2026-12c.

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

## 2026-12b (Veröffentlichung: 28. Dezember 2026)

Dieses Revisions-Update schließt eine **kritische Sicherheitslücke in SOGo**. Damit kann jeder ohne Login Dateien des SOGo-Containers lesen und so auf alle Postfächer zugreifen. Betroffen sind alle Installationen mit aktivem SOGo (Standard), und uns liegen Meldungen vor, dass die Lücke bereits ausgenutzt wird. **Bitte aktualisiert jetzt.**

{{< admonition type=danger title="Kritisches Sicherheitsupdate" open=true >}}
**Bitte aktualisiert eure mailcow sofort.**
Der Fix ist seit mehr als drei Wochen öffentlich im Quellcode von SOGo, ein SOGo-Release damit gibt es aber noch nicht. Scanner können das leicht aufgreifen, deshalb haben wir den Fix selbst in unser SOGo-Image übernommen.

Wer `DOVECOT_MASTER_PASS` in der `mailcow.conf` gesetzt hat, ändert das Passwort nach dem Update.
{{< /admonition >}}

Das Update enthält außerdem weitere Sicherheitsfixes in mailcow. Details folgen als Security Advisories.

### Ihr könnt gerade nicht aktualisieren?

Nutzt einen dieser Workarounds und führt danach `docker compose restart` aus:

* `SKIP_SOGO=y` in der `mailcow.conf` setzen und `docker compose up -d` ausführen. Damit sind Webmail, CalDAV/CardDAV und ActiveSync abgeschaltet.
* Oder `data/conf/nginx/site.sogo-workaround.custom` mit diesen Zeilen anlegen:

```nginx
if ($request_uri ~* "^[^?]*(\x5c|%5c|%255c|%00)") { return 403; }
if ($request_uri ~* "^[^?]*(/|%2f|%252f)(\.|%2e|%252e){2}(/|%2f|%252f|;|\?|$)") { return 403; }
if ($request_uri ~* "^/*[^/?]*(%2f|%252f)") { return 403; }
```

Danke an @TeamAggroDEV für die Meldung und die nginx-Regeln.

### Gut zu wissen

* Beim Löschen einer Domain werden jetzt auch ihr DKIM-Schlüssel, ihre BCC-Maps und ihre Alias-Domains gelöscht. Legt ihr die Domain neu an oder macht ihr sie zu einer Alias-Domain, entsteht ein neuer DKIM-Schlüssel: Passt dann den DNS-Eintrag an.
* `backup_and_restore.sh` endet mit Exit-Code 1 und behält alte Backups, wenn ein Teil des Backups fehlschlägt.
* JSON-Anfragen an die API brauchen den Content-Type `application/json`.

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

## 2026-12a (Veröffentlichung: 17. Dezember 2026)

Dieses Revisions-Update aktualisiert **PHP auf 8.5.14** und behebt damit mehrere **Sicherheitslücken** in PHP. Die als kritisch eingestuften Lücken betreffen mailcow in der Standardkonfiguration nicht (sie setzen Apache mod_php, den OPcache-JIT, den Datenbank-Zeichensatz gb18030 oder `mail()` mit zusätzlichen Parametern voraus), **wir empfehlen das Update trotzdem zeitnah**. Außerdem behebt es eine leere Seite nach dem Login mit Yubico OTP.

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
