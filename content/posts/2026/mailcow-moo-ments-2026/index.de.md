---
title: "🐮 mailcow Moo-ments 2026: Das Jahr in Commits, Issues und Pings"
date: 2026-12-22T12:00:00+01:00
draft: false
author: Lynn
github: FreddleSpl0it
description: "19 Releases, 1.973 Kommentare, 24-mal „Ping“ und ein Bot, der einen Bot ermahnt: unser Jahresrückblick 2026 in Karten, mit Zahlen aus Git und GitHub."
keywords: ["mailcow", "Jahresrückblick", "2026", "Open Source", "KI", "Open-Source-Maintainer", "Pull Requests", "GitHub", "Statistik", "Community"]
featuredImage: "/images/2026/December/mailcow-moo-ments-2026.jpg"
images: ["/images/2026/December/mailcow-moo-ments-2026.jpg"]
toc: true
license: ""
tags: ["Community"]
categories: ["News"]
---

**Moohoo zusammen!**

2026 war ein volles Jahr: 19 Releases, ein langer Mittwoch im Oktober und mehr Pull Requests als je zuvor. Mit diesem Post verabschieden wir uns für dieses Jahr. Anfang 2027 geht es mit frischem Kopf an mailcow weiter.

Vorher schauen wir noch einmal zurück. Andere haben ihr Musikjahr, wir haben unser Commit-Jahr: Wir haben 2026 durch Git und GitHub gejagt und das Ergebnis in Karten gepackt. Mit dabei sind unsere Top-Genres, unser Ohrwurm, eure schönsten Klagen, der Tag des Jahres und ein Bot, der einen Bot ermahnt.

Neben dem Spaß schauen wir auch ernsthaft hin: Noch nie kamen so viele Pull Requests und Sicherheitsmeldungen, und KI-Werkzeuge spielen dabei wohl eine Rolle.

<!--more-->

Erst kommt unser Jahr im Code, dann das Jahr in euren Kommentaren und zum Schluss ein ernsterer Blick auf die Arbeit, die 2026 bei uns angekommen ist.

## Das Jahr im Code

{{< wrapped >}}

{{< wrapped-card color="green" span="2" kicker="Dein Jahr mit der Kuh" big="2026" title="mailcow Moo-ments" cow="true" >}}
Was 2026 in Commits, Issues und Kommentaren passiert ist. Und was dabei so alles schiefging.
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Hotfix-Speedrun" big="12" title="Minuten vom Versprechen bis zum Merge" >}}
10\. März, Release-Tag von 2026-03:

<dl>
<dt>10:29</dt><dd>Fix will be shipped in a few minutes :)</dd>
<dt>10:41</dt><dd>it's merged. please update again.</dd>
</dl>

Die meisten Herzen des Jahres (58 ❤️) bekam am 21. Oktober ein Satz von @FreddleSpl0it mit zweimal „as soon as“:

> I'll try to release the update as soon as possible today, as soon as the PHP patches are available.

Geliefert um 19:39 Uhr.
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="Bug-Report-Speedrun" big="25" title="Minuten vom Release bis zum ersten Bug-Report dazu" >}}
10\. März: 2026-03 ging um 08:47 Uhr raus. Um 09:12 Uhr kam:

> mysql/mariadb not healthy after upgrade to 2026-03

Eine Stunde später: „Should be fixed now“. <span style="white-space:nowrap">2026-11</span> hielt 38 Minuten durch, bis „App passwords do not work anymore after upgrade to 2026-11“ kam.

Das schnellste QA-Team der Welt: unbezahlt, unangekündigt und am Release-Tag immer online.
{{< /wrapped-card >}}

{{< wrapped-card color="dark" kicker="Releases" big="19" title="Releases von 2026-01 bis 2026-12a" >}}
Rekordmonat **Mai**: 2026-05, 05a, 05b und 05c in 15 Tagen, alle mit dem Namen „Mooay 2026 | Just another security update“.

Die Release-Monate hießen Moorch, Mooay, Mooly, Mootember, Mooctober, Moovember und Moocember. Nur der Januar blieb schlicht „January 2026 Update“. Das fiel auch der Community auf:

> Todays January release is named January instead of Janmooary.
> <cite>Ein ganzes Issue, Titel: „Release name wrong“.</cite>

Wir schätzen den Einsatz für lustige Release-Namen. Für Januar 2027 ist notiert: Janmooary.

Am **19. November** kamen gleich zwei an einem Tag: 2026-11a und 2026-11b.
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Deine Top-Genres" title="Präfixe in den Commit-Nachrichten" >}}
1. `[Web]` 157 Commits
2. `[Rspamd]` 21
3. `[ACME]` 18
4. `[SOGo]` 17
5. `[Nginx]` 14

Neu entdeckt: das Genre **`[Nignx]`**. Ein Commit, ein Hit. Vermutlich das Underground-Nebenprojekt von `[Nginx]`.
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Deine Top-Artists" title="330 Commits von 50 Menschen" >}}
1. FreddleSpl0it · 252
2. smpaz7467 · 7
3. DerLinkman · 6
4. pReya · 4
5. SYNLINQ · 4

Ein großes Dankeschön an alle **50 Menschen**, die 2026 Code beigetragen haben! Dass ihr Menschen seid, glauben wir euch einfach. Ampeln anklicken musste schließlich niemand.

Unsere Bots bekommen für ihre 70 Commits eine lobende Erwähnung: 41 von milkmaker, unserem Konto für Automatisierungen, und 29 von Renovate.
{{< /wrapped-card >}}

{{< wrapped-card color="orange" kicker="Auf Repeat" big="86" title="Commits haben `docker-compose.yml` geändert" >}}
Lieblingsrefrain: das **SOGo-Image**, 13 verschiedene Tags von 5.12.4-1 bis 5.12.14-1.
{{< /wrapped-card >}}

{{< wrapped-card color="green" kicker="Ohrwurm des Jahres" big="12×" title="`update postscreen_access.cidr`" >}}
Einer pro Monat, zuverlässig wie die Morgenmilch. Geschrieben von einem Workflow, der den Refrain nie leid wird.

Der treueste Commit des Jahres.
{{< /wrapped-card >}}

{{< wrapped-card color="dark" kicker="Deine Commit-Uhr" big="12 Uhr" title="Lieblingszeit mit 41 Commits" >}}
Aber: **26 Commits** entstanden zwischen Mitternacht und zwei Uhr. Der späteste kam um **03:56 Uhr** in der Nacht zum Dienstag, 1. Dezember.

Mittwoch ist Commit-Tag (89). Sonntag ist fast Ruhetag (17).
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Commit-Poesie" title="Lieblingswort: Update (125×)" >}}
- Kürzeste Nachrichten, je 17 Zeichen: „Update Dockerfile“ (2×) und „Update image tags“
- Reverts: 0
- Mit Claude als Co-Autor: 11
- Längste Betreffzeile, 151 Zeichen:

> [Web][Postfix][Dovecot] Mail policies: compare addresses like Postfix, close bypasses via alias forms, temporary aliases, Sieve and cross-domain groups
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="Typo des Jahres" title="„Fixed typo (changing RESOVLER to RESOLVER).“" >}}
Der erste Pull Request dafür hieß übrigens:

> Fix/typo resovler

Wir lieben es. Einen Tippfehler mit einem frischen Tippfehler beheben: Das nennen wir nachhaltig.
{{< /wrapped-card >}}

{{< wrapped-card color="orange" kicker="Größter Commit" big="95.679" title="geänderte Zeilen in „[Web] Update composer libraries“" >}}
Übers ganze Jahr: **+190.425** und **−92.969** Zeilen in 2.418 Dateien, Bibliotheken mitgezählt.
{{< /wrapped-card >}}

{{< wrapped-card color="green" kicker="Neue Sprachen" title="Usbekisch und Arabisch" >}}
Usbekisch ist seit Mai dabei, Arabisch, von rechts nach links, seit dem Update 2026-12.

Die meisten neuen Übersetzungszeilen:

1. Usbekisch · 1.471
2. Arabisch · 1.217
3. Deutsch · 1.121
{{< /wrapped-card >}}

{{< /wrapped >}}

## Das Jahr in euren Kommentaren

So klingt unser Tracker, und das liest das mailcow-Team jeden Tag: Fragen, Klagen, Liebeserklärungen und gelegentlich einen Kubernetes-Chor. Wir haben die Beiträge des Jahres gelesen und die schönsten nach Kategorien sortiert. Zitate stehen ohne Namen und im Original, samt Tippfehlern.

{{< wrapped >}}

{{< wrapped-card color="green" kicker="Jammer-Hitparade" big="138" title="von 265 Klagen drehen sich ums Warten" >}}
{{< bars h="true" max="172" title="Klagen pro Kategorie" hl="Ping,Stale-Bot,Mein PR verstaubt" data="Ping:82|Unkaputtbar:44|Mein PR verstaubt:29|Stale-Bot:27|Update-Frust:25|Plot-Twist:24|Sarkasmus:18|CVE-Alarm:16" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Lob-Hitparade" big="188" title="Beiträge der Community mit Dank oder Lob" >}}
{{< bars h="true" max="172" title="Beiträge pro Kategorie" hl="Danke" data="Danke:172|Funktioniert wieder:17|Lob fürs Projekt:17" >}}

Unter allen Kommentaren 2026: 372 × ❤️ und 640 × 👍, aber nur 15 × 👎.
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Ping-Charts" big="24" title="Kommentare, die nur aus „Ping“ bestehen" >}}
> Come on.

> @… Aaand?
> <cite>Der ganze Kommentar.</cite>

> hello @FreddleSpl0it , do you think you can check this PR soon? thank you 🙏
> <cite>Davor „Ready for review 🙂“, danach „Do you plan to review it soon? Thank you 🙏“. Etwa im Monatstakt, Emoji inklusive.</cite>

> @FreddleSpl0it any chance that SOGo could be updated together with PHP today?
> <cite>Am Tag des PHP-Notfalls. Wenn schon, denn schon.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="Stale-Bot gegen Community" big="229" title="Stale-Markierungen" >}}
> its not stale, it was ignored.

> I hate this bot. It's like the maintainers really just don't want to ever acknowledge any GitHub issue. Pfft.

> This bug report should at least get the *neverstale* label, if there’s still nix fix in sight.
> <cite>„nix fix“: Denglisch-Bonus.</cite>

> unstale
> <cite>Ein Wort. Mehr braucht es nicht.</cite>

Der Stale-Bot selbst bekam 2026 übrigens vier Updates. Anpingen musste ihn dafür niemand.
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Mein PR verstaubt" title="Wer hat länger gewartet?" >}}
> dont want to be too pushy ... but waiting for 2 month now. Is contribution wanted or not?

> Only 2 months ? I've been waiting for a full year+ for my quarantine related PRs. […]
> <cite>Die Antwort darauf, im selben PR. Jammern als Überbietungswettbewerb.</cite>

> After 1.5 years, clearly there's no intent on this ever being merged, so I can't see the point in investing my time into it further.
> <cite>Der Abschied, am 14. Dezember.</cite>

Wir verstehen den Frust. Warum es dauert, steht weiter unten, ganz ohne Ping.
{{< /wrapped-card >}}

{{< wrapped-card color="orange" kicker="Seit dem Update geht nix mehr" title="Der Klassiker" >}}
> How is it now a bug if nothing changed from 2026-10 besides running update.sh?

> Mailcow should NOT automatically activate IPv6 on Updates
> <cite>Issue-Titel, Großbuchstaben im Original.</cite>

> I just disabled webui completely until fix will be released.
> <cite>Nach NGINX2Root. Konsequent.</cite>

> After updating Mailcow to the latest version yesterday, my beautiful custom SOGo theme was gone (and the quite ugly standard SOGo theme was back).
> <cite>Eine Woche später: „obviously I had always overlooked the slightly changed URL“.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="dark" kicker="Die Unkaputtbaren" title="Bugs, die jedes Update überleben" >}}
> Memory munching still an issue
> <cite>Im September. Im Mai hieß es noch „Still munching memory.“ ofelia frisst weiter Speicher.</cite>

> another one bites the dust
> <cite>Netfilter legt doppelte Chains an. Der ganze Kommentar.</cite>

> This bug is still unsolved. Furthermore, tags are frequently assigned wrongly, even if filters (incl. tag assignations) are defined correctly.
> <cite>Den nächsten Bug gleich mitgeliefert.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="UPDATE NOW!" title="Die CVE-Feuerwehr" >}}
> lease update as soon as possible: redis:7.4.10-alpine
> <cite>Issue-Titel. Das P ist im Eifer verloren gegangen.</cite>

> Here we go again... some new nginx CVEs are available

> Given the recent (still unconfirmed) rumors about potential AI-assisted breakthroughs in cryptanalysis, including a possible break of RSA-2048, would it make sense to reconsider the priority of this feature?
> <cite>ED25519 für DKIM. Begründung: Gerüchte.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Plot-Twist" title="War doch was anderes" >}}
> After upgrading to 2026-11 I have massive login problems.
> <cite>Das ganze Issue, ein Satz. Später am Tag: „Sorry, it was my fault.“</cite>

> Applications menu appears as Spanish "Aplicaciones" in any language
> <cite>Issue-Titel. Auflösung am selben Tag: „It is entirely on our side.“</cite>

> I think it fixed itself for me... Don't know how or why :/
{{< /wrapped-card >}}

{{< wrapped-card color="dark" kicker="Der Kubernetes-Chor" big="6" title="Menschen, sechs Wochen, ein Refrain: „+1 for kubernetes“" >}}
Die Bridge, mit Gegenstimme:

> +1 for kubernetes.\
> -1 for helm chart.

Im September markierte der Stale-Bot das Issue, im Oktober war es geschlossen.
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Danke-Charts" big="5" title="Kommentare, die nur aus „Danke“ bestehen" >}}
> Many thanks

> Thanks guys! 🔥
> <cite>Am Tag des PHP-Notfalls.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="green" kicker="Seit dem Update läuft's" title="Der andere Klassiker" >}}
> After the update everything works again. Thank you for your help and create support. :-)
> <cite>Am Release-Tag von 2026-03.</cite>

> Updated my instance and the bug is gone 👍 Thank you for the work!
> <cite>Gut anderthalb Stunden nach dem Bug-Report zu 2026-11.</cite>

> works like a charm 👌🏻
> <cite>Der ganze Kommentar.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Fanpost" title="Lob nebenbei" >}}
> We’ve been using mailcow for years, and it’s genuinely been a fantastic project. We really appreciate all the work that goes into it.
> <cite>Aus einem Feature-Wunsch. Danach kam das „That said“.</cite>

> By the way, awesome work team. Mailcow is outstanding.
> <cite>Als Nachsatz unter einer Frage.</cite>

> Thanks for all the great work on the project.
> <cite>Am Ende einer Bitte um einen Fix. So geht Nachfragen auch.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="Tempo-Lob" title="Schneller als gedacht" >}}
> Thank you for the quick fix. I will wait till it get merged so i can update normally. Isnt that bad because I am the only user ;)

> Thank you very much for the fast and good support!
> <cite>Unter dem Issue „Activesync broken“.</cite>

> Thanks to the team for this super quick fix! […] Thx a lot! Don´t forget to donate for this guys!
> <cite>Nach dem PHP-Notfall im Oktober.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="brown" span="2" kicker="Plot-Twist des Jahres" title="Vier Monate, zweimal Stale-Bot, eine Rechenaufgabe" >}}
<dl>
<dt>02.02.</dt><dd>„any news on this issue?“</dd>
<dt>03.04.</dt><dd><em>Der Stale-Bot markiert das Issue.</em> Antwort am selben Tag: „NOSTALE“</dd>
<dt>02.06.</dt><dd><em>Der Stale-Bot markiert es wieder.</em> „I just checked, still same problem and no reply“</dd>
<dt>02.06.</dt><dd><em>Ein Contributor rechnet die Quotas der drei Postfächer vor.</em></dd>
<dt>02.06.</dt><dd>„okay, thank you so much, it is solved, was never an issue... just the way how to calculate“</dd>
</dl>
{{< /wrapped-card >}}

{{< wrapped-card color="orange" span="2" kicker="Grüße aus der Vergangenheit" big="2017" title="Das älteste Issue mit neuem Kommentar: #76, „How to reset admin password Mailcow Docker?“" >}}
> I come from the future (2026) and I still see this happening. any solution?
> <cite>Unter einem Issue von 2019.</cite>

> It's 2026, still no fix ?

> ED25519 + RSA ? If we wait any longer we get PQC DKIM support
> <cite>Unter dem Wunsch nach ED25519 für DKIM, ebenfalls von 2019.</cite>

> already resolved with 2025-01
> <cite>Vom Team, im November 2026. Fast zwei Jahre nach dem Fix.</cite>
{{< /wrapped-card >}}

{{< /wrapped >}}

## Community, Bots und ein langer Mittwoch

{{< wrapped >}}

{{< wrapped-card color="brown" kicker="Community in Zahlen" title="2026 auf GitHub" >}}
- **345** Issues
- **483** Pull Requests, **279** gemergt
- **1.973** Kommentare
- 640 × 👍 · 372 × ❤️ · 87 × 🎉 · 15 × 👎

Die meisten 👎 des Jahres, je 3:

> Don't you guys forget us poor admins who have to maintain backwards compatibility with 15 year old printers

Gleichauf: eine Stale-Meldung unseres Bots.
{{< /wrapped-card >}}

{{< wrapped-card color="dark" kicker="Kommentar-Champion" big="516" title="Kommentare von milkmaker, unserem Bot-Konto" >}}
283 davon lauten:

> Thanks for contributing! I noticed that you didn't select `staging` as your base branch.

**113-mal** ging das an denselben PR: „Automatic PR to nightly“. Der kann seinen Ziel-Branch nicht ändern. Er ist selbst ein Bot. Zwei Bots, 113 Nachrichten, und keiner von beiden hat je die Geduld verloren.

Und manche reden direkt mit ihm:

> @milkmaker may someone from the team review this please?

> @milkmaker I've changed the base branch to staging.
{{< /wrapped-card >}}

{{< wrapped-card color="coral" span="2" kicker="Der Tag des Jahres" big="91" title="Beiträge am 21. Oktober: PHP2Shell" >}}
<dl>
<dt>08:34</dt><dd>As an immediate mitigation, which services can be temporarily suspendend safely without compromising mail itself too severely?</dd>
<dt>09:11</dt><dd>And pecl.php.net is already returning 504 Gateway Timeout errors. This is going to be fun today. <em>(@FreddleSpl0it, mailcow-Team)</em></dd>
<dt>10:57</dt><dd>Rebound port 80 and 443 in mailcow.conf until php is patched.</dd>
<dt>17:53</dt><dd>Everyone just calm down and wait until FreddleSpl0it tells you to run update.sh ;) <em>(10 × 😄, Jahresrekord)</em></dd>
<dt>18:05</dt><dd>damn it</dd>
<dt>18:39</dt><dd>A new exploit was found. Yay :D <em>(8 × 😕, Jahresrekord)</em></dd>
<dt>19:02</dt><dd>Crash-out is real 🥇</dd>
<dt>19:45</dt><dd>You may update <em>(@MAGICCC, mailcow-Team)</em></dd>
<dt>19:45</dt><dd>Mailcow is so good, literally the first software that I use which launches the update. Thank you so much!</dd>
</dl>

Irgendwo dazwischen: „waiting for the new alpine image“ mit 41 × 👀. Auch Jahresrekord.
{{< /wrapped-card >}}

{{< wrapped-card color="orange" kicker="Lieblingssatz" big="17×" title="„will be fixed in 2026-11a“" >}}
Von @FreddleSpl0it, 17-mal in 189 Kommentaren. Mehr hat 2026 kein anderer Mensch im Tracker kommentiert.

Knapp dahinter, auch von @FreddleSpl0it: „should be resolved with 2026-11 release“ (16×).
{{< /wrapped-card >}}

{{< wrapped-card color="green" kicker="Und dann war da noch die Liebe" big="15" title="Dankeschöns bis 21:25 Uhr" >}}
> Thanks guys, you are the goat (or cow)

> You guys absolutely rock. Thank you very much for the enterprise-speed update!!

> This is why I LOVE Mailcow! Many thanks for your damn aweseome work guys! Bought my SAL a bit ealier this year! <3

Sieben Kommentare im selben Thread erwähnen die Stay Awesome License. ❤️

Und im Rest des Jahres:

> YOU ARE A LEGEND. This fixed it for me at least.

> It's work MANY MANY THANKS, you are GREAT .

> Look like I am getting old...\
> Thx DerLinkman
{{< /wrapped-card >}}

{{< /wrapped >}}

## Das Jahr auf X

Auch auf X wurde 2026 über mailcow geredet: rund 85 Posts in mindestens zehn Sprachen, von Liebeserklärungen bis zu Beschwerden auf Türkisch. Am häufigsten empfohlen hat uns ein Chatbot.

{{< wrapped >}}

{{< wrapped-card color="coral" kicker="Ehe gerettet" title="In unter 30 Minuten zu mailcow, angeblich" >}}
> My wife was pretty upset this morning because of her Outlook[.]com account. So I set her up with a Hetzner CX23 server using her own domain and MailCow, and now everything is fine. It took less than 30 minutes. You can just fix things.
> <cite>14. April</cite>

> So you set up a VM with mailcow, PTR, SPF, DKIM and DMARC in 30min and also got your IP whitelisted on big ISPs that usually block unkown subnets? Congrats
> <cite>Die Antwort, am nächsten Tag.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Mitte November" title="Microsoft 365 hat einen schlechten Tag, X entdeckt mailcow" >}}
> As a Microsoft IT admin I'm starting to learn real fast about MailCow right now.

> This is why we self-host. What's more, I've had nearly zero SPAM in the past 22 hours. Mailcow > Microsoft 😉

Witz der Woche: Microsoft 365 hieß auf X erst „Microsoft364“, dann „Microsoft363“. Endlich ein Microsoft-Produkt mit eingebautem Countdown.
{{< /wrapped-card >}}

{{< wrapped-card color="dark" kicker="Unser größter Fan" title="ist ein Chatbot" >}}
Mehr als ein Dutzend Mal hat Grok 2026 mailcow empfohlen, auch auf Polnisch, Russisch und Dänisch. Am 13. November dann:

> Popular free open-source options for companies include mailcow …

> Most IT teams would not recommend pure self-hosted options like mailcow without solid internal expertise …
> <cite>Ebenfalls am 13. November.</cite>

Grok, wir müssen reden. Wir nehmen deine erste Antwort, die zweite darfst du behalten.
{{< /wrapped-card >}}

{{< wrapped-card color="green" kicker="Overkill des Jahres" title="„Completely overkill. Works perfectly.“" >}}
> Finally found a way to filter out fundraising emails … Requires hosting my own email server on a 24x CPU machine with 64GB RAM, and Opus 5.5.....\
> My fix: mailcow in Docker. Very complicated. Completely overkill. Works perfectly.

Wir nehmen das als Testimonial. Für den Prospekt lassen wir das „Very complicated“ einfach weg.
{{< /wrapped-card >}}

{{< wrapped-card color="orange" kicker="Nachwuchs des Jahres" big="12" title="Jahre alt und setzt schon seinen eigenen mailcow-Server auf" >}}
> I gave my 12 year old son a MacBook Pro … He does not use AI because he hates it...\
> One month later i am receiving this email...\
> “I am setting up a mailcow server and have already set up most of the records except for the rdns/ptr record …”

Mit 12 den eigenen Mailserver aufsetzen? Das ist wirklich beeindruckend.
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Mit KI zum Mailserver" title="Prompt statt Doku" >}}
> unlimited self hosted emails with opensource mailcow with 1 prompt.

> I'm a frontend developer, with zero prior experience with email servers, Mailcow, or DNS yet recently I streamlined the entire email infrastructure for a civil engineering company from scratch

Wir freuen uns ehrlich. Prompt Nummer zwei landet erfahrungsgemäß in unserem Issue-Tracker.
{{< /wrapped-card >}}

{{< wrapped-card color="brown" span="2" kicker="Und die Kritik" title="Ohne ein bisschen Gemecker wäre X nicht X" >}}
> mailcow çok sıkıntılı hocam. birinde kurulu görünce bana darlanma geliyor :D
> <cite>Aus dem Türkischen, sinngemäß: „mailcow ist echt anstrengend. Wenn ich es irgendwo installiert sehe, krieg ich Beklemmungen :D“</cite>

> 相比之前装老牌 Mailcow，起步就得 6GB 内存，光买服务器的钱都比买付费邮箱贵
> <cite>Aus dem Chinesischen, sinngemäß: „Der alte Platzhirsch Mailcow braucht schon zum Start 6 GB RAM. Allein der Server kostet mehr als ein bezahltes Postfach.“</cite>

> Might be the right one to get rid of my last mailcow box with.
> <cite>Über Stalwart. Das „last“ tut weh.</cite>

> une personne n'a pas pu m'envoyer un mail car mailcow est assez restrictif sur la sécurité
> <cite>Aus dem Französischen: „Jemand konnte mir keine Mail schicken, weil mailcow bei der Sicherheit ziemlich streng ist.“ Nehmen wir als Kompliment.</cite>
{{< /wrapped-card >}}

{{< /wrapped >}}

## Mehr Arbeit durch KI?

Ein Jahresrückblick ist zum Schmunzeln da, aber eine Entwicklung hat uns 2026 ernsthaft beschäftigt: Noch nie kamen so viele Pull Requests und Sicherheitsmeldungen herein. Andere Open-Source-Projekte berichten Ähnliches, seit KI-Werkzeuge Code, PR-Texte und Reports in Minuten schreiben.

{{< wrapped >}}

{{< wrapped-card color="coral" kicker="Workload-Check" big="384" title="Pull Requests von Menschen, so viele wie nie" >}}
72 % mehr als 2025. Der bisherige Rekord waren 237 im Jahr 2017.

**138** Menschen haben einen PR geöffnet. Bisher waren es nie mehr als 84.
{{< /wrapped-card >}}

{{< wrapped-card color="dark" kicker="Mit KI-Unterstützung" big="26" title="PRs nennen KI-Hilfe ausdrücklich" >}}
- Von 15 verschiedenen Menschen. Bis 2024: kein einziger. 2025 öffnete der Copilot-Agent 12 PRs selbst.
- Der eigene Text einer PR-Beschreibung, ohne Vorlage, ist im Median auf **829 Zeichen** gewachsen: 2,3-mal so lang wie 2025.

> The change and tests were prepared with AI assistance.
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Sicherheit" big="21" title="Security Advisories, mehr als 2022 bis 2025 zusammen" >}}
- 2 kritisch, 9 hoch, 6 mittel, 4 niedrig. 10 davon am 10. November, 5 am 17. Dezember.
- **17** Issues und PRs mit einer CVE im Titel, vorher höchstens 3 im Jahr. Meist nginx (9) und Unbound (4), dazu Dovecot, PHP, ClamAV und brotli.
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Stoßseufzer des Jahres" title="Ein ganz normaler Tag im Mai" >}}
> I just can't keep up with all these CVEs lately.\
> The update will be available next Tuesday.

Die Antwort darauf:

> yes, that's understandable. crazy times...

Da ahnten wir noch nicht, dass Oktober und November PHP2Shell und NGINX2Root für uns bereithielten. CVEs machen offenbar auch keinen Sommerurlaub.
{{< /wrapped-card >}}

{{< /wrapped >}}

### 2017 bis 2026 im Vergleich

{{< wrapped >}}

{{< wrapped-card color="green" kicker="Was reinkommt" title="Issues" >}}
Geöffnet pro Jahr

{{< bars label="Issues" data="2017:602|2018:1084|2019:864|2020:430|2021:283|2022:286|2023:315|2024:303|2025:368|2026:345" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="green" kicker="Was reinkommt" title="Pull Requests von Menschen" >}}
Geöffnet pro Jahr, ohne Bots

{{< bars label="Pull Requests von Menschen" data="2017:237|2018:203|2019:232|2020:205|2021:174|2022:195|2023:190|2024:200|2025:223|2026:384" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="green" kicker="Was reinkommt" title="Kommentare" >}}
Unter den Issues und PRs des Jahres

{{< bars label="Kommentare" data="2017:4546|2018:7438|2019:6626|2020:2422|2021:2104|2022:2043|2023:1864|2024:2299|2025:2197|2026:1572" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Wer schreibt und wie" title="Menschen mit PR" >}}
Mindestens ein PR im Jahr

{{< bars label="Menschen mit PR" data="2017:56|2018:76|2019:84|2020:81|2021:74|2022:66|2023:62|2024:77|2025:74|2026:138" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Wer schreibt und wie" title="Eigener PR-Text" >}}
Median in Zeichen, ohne PR-Vorlage

{{< bars label="Eigener PR-Text" data="2017:80|2018:105|2019:133|2020:72|2021:106|2022:188|2023:144|2024:223|2025:354|2026:829" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Wer schreibt und wie" title="PRs mit KI-Hinweis" >}}
Nennen Claude, Copilot, ChatGPT & Co.

{{< bars label="PRs mit KI-Hinweis" data="2017:0|2018:0|2019:0|2020:0|2021:0|2022:0|2023:0|2024:0|2025:0|2026:26" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="Sicherheit" title="CVE im Titel" >}}
Issues und PRs pro Jahr

{{< bars label="CVE im Titel" data="2017:0|2018:0|2019:3|2020:1|2021:1|2022:0|2023:1|2024:0|2025:2|2026:17" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="Sicherheit" title="Sicherheit im Titel" >}}
Issues und PRs mit CVE, security, vulnerability, RCE oder exploit

{{< bars label="Sicherheit im Titel" data="2017:10|2018:15|2019:21|2020:10|2021:5|2022:9|2023:7|2024:11|2025:16|2026:44" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="Sicherheit" title="Security Advisories" >}}
Veröffentlicht pro Jahr, bei mailcow seit 2022

{{< bars label="Security Advisories" data="2022:3|2023:3|2024:7|2025:3|2026:21" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Was rausgeht" title="Gemergte PRs von Menschen" >}}
Nach Jahr der Eröffnung

{{< bars label="Gemergte PRs von Menschen" data="2017:176|2018:134|2019:172|2020:167|2021:128|2022:159|2023:148|2024:146|2025:149|2026:196" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Was rausgeht" title="Merge-Quote" >}}
Anteil gemergter PRs von Menschen. Gemergt wurde so viel wie nie, es kam aber noch mehr rein.

{{< bars label="Merge-Quote" unit=" %" data="2017:74|2018:66|2019:74|2020:81|2021:74|2022:82|2023:78|2024:73|2025:67|2026:51" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Was rausgeht" title="Commits auf master" >}}
Ohne Merge-Commits. 2026 waren sie deutlich größer: im Schnitt 123 geänderte Zeilen pro Commit, 2025 waren es 33.

{{< bars label="Commits auf master" data="2017:1051|2018:789|2019:949|2020:761|2021:528|2022:549|2023:405|2024:439|2025:355|2026:371" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Was rausgeht" title="Geänderte Codezeilen auf master" >}}
In Tausend, hinzugefügt und gelöscht. Ohne Fremdcode, Übersetzungen und API-Beschreibung.

{{< bars label="Geänderte Codezeilen auf master in Tausend" lbl="2017,2025,2026" data="2017:130|2018:64|2019:29|2020:47|2021:36|2022:40|2023:24|2024:20|2025:12|2026:46" extra="2026:24" extra_note="wartet noch in nightly und kommt mit dem nächsten Release" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Was noch kommt" big="23.721" title="Zeilen warten in nightly" >}}
So viele Codezeilen von 2026 sind in nightly, aber noch nicht auf master: Backups mit restic, Aufbewahrung, Archiv-Anbindung und Mail-Policies. Sie kommen mit dem nächsten Release.
{{< /wrapped-card >}}

{{< /wrapped >}}

Was wir daraus lesen:

- **Mehr Eingang, auch mehr Ausgang.** 72 % mehr Pull Requests von Menschen als 2025, mehr als in jedem Jahr seit 2017. Gemergt haben wir 196, auch das so viele wie nie (bisher 128 bis 176 im Jahr). Die Quote sank trotzdem auf 51 %, und der Rest will gelesen, getestet und beantwortet werden.
- **Mehr Code.** Auf master landeten 2026 mit 371 etwas mehr Commits als 2025, aber mehr als dreimal so viele geänderte Codezeilen. Dazu kommen 23.721 Zeilen in nightly, die erst mit dem nächsten Release erscheinen.
- **Neue Gesichter:** 138 Menschen haben 2026 einen PR geöffnet. Bisher waren es nie mehr als 84.
- **Längere Texte:** Ohne die PR-Vorlage ist die typische Beschreibung 2,3-mal so lang wie 2025. Lange Texte mit Testabschnitt helfen beim Review, sie müssen aber auch gelesen werden.
- **Sicherheit:** 21 Advisories, mehr als in den vier Jahren davor zusammen (16). Dazu 44 Issues und PRs mit Sicherheitsbezug im Titel, mehr als doppelt so viele wie im bisherigen Spitzenjahr 2019 (21).
- **Weniger Diskussion in Issues:** Issues und Kommentare hatten 2018 und 2019 ihren Höhepunkt und sind seitdem deutlich zurückgegangen. Gewachsen ist die Arbeit bei den Pull Requests.

Beweisen können wir den Zusammenhang mit KI nicht. Nur 26 PRs nennen KI-Hilfe ausdrücklich; wie viele es ohne Hinweis waren, weiß niemand. Die Richtung ist aber klar: Mit KI sind Code, PR-Beschreibung und Sicherheitsmeldung in Minuten geschrieben. Gelesen, getestet und danach jahrelang gepflegt wird all das aber weiterhin von Menschen, und zwar von denselben wenigen. Für sie ist die Arbeit 2026 stark gestiegen. Auch eine Sicherheitsmeldung, die sich am Ende als falsch herausstellt, muss erst einmal geprüft werden. Mehr Eingang bei gleich vielen Händen heißt: Manche PRs warten länger, und die Merge-Quote sinkt, obwohl wir so viel gemergt haben wie nie. Die Zahlen reichen bis zum 22. Dezember, 43 PRs von 2026 sind noch offen.

Trotzdem soll mailcow weiterhin ein tolles Open-Source-Tool bleiben. Falls ihr deshalb mal länger auf eine Antwort, ein Review oder einen Fix warten müsst, bitten wir um Nachsicht.

KI-Hilfe ist bei uns weiterhin willkommen. Wenn ihr damit beitragt: Sagt es im PR, haltet ihn klein, testet die Änderung auf einer echten mailcow-Instanz und schreibt in zwei Sätzen, wie. Das hilft uns beim Review mehr als jede lange Beschreibung.

<details>
<summary>Alle Zahlen als Tabelle</summary>

| Jahr | Issues | PRs von Menschen | PRs von Bots | Kommentare | Menschen mit PR | Eigener PR-Text | KI-Hinweis | CVE im Titel | Sicherheit im Titel | Advisories | gemergt | Merge-Quote | Commits | Codezeilen |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2017 | 602 | 237 | 0 | 4.546 | 56 | 80 | 0 | 0 | 10 | – | 176 | 74 % | 1.051 | 130.086 |
| 2018 | 1.084 | 203 | 0 | 7.438 | 76 | 105 | 0 | 0 | 15 | – | 134 | 66 % | 789 | 64.225 |
| 2019 | 864 | 232 | 0 | 6.626 | 84 | 133 | 0 | 3 | 21 | – | 172 | 74 % | 949 | 29.147 |
| 2020 | 430 | 205 | 0 | 2.422 | 81 | 72 | 0 | 1 | 10 | – | 167 | 81 % | 761 | 47.280 |
| 2021 | 283 | 174 | 12 | 2.104 | 74 | 106 | 0 | 1 | 5 | – | 128 | 74 % | 528 | 36.253 |
| 2022 | 286 | 195 | 45 | 2.043 | 66 | 188 | 0 | 0 | 9 | 3 | 159 | 82 % | 549 | 40.451 |
| 2023 | 315 | 190 | 157 | 1.864 | 62 | 144 | 0 | 1 | 7 | 3 | 148 | 78 % | 405 | 23.698 |
| 2024 | 303 | 200 | 103 | 2.299 | 77 | 223 | 0 | 0 | 11 | 7 | 146 | 73 % | 439 | 19.966 |
| 2025 | 368 | 223 | 158 | 2.197 | 74 | 354 | 0 | 2 | 16 | 3 | 149 | 67 % | 355 | 11.841 |
| 2026 | 345 | 384 | 99 | 1.572 | 138 | 829 | 26 | 17 | 44 | 21 | 196 | 51 % | 371 | 45.636 |

</details>

## Und zum Schluss

{{< wrapped >}}

{{< wrapped-card color="orange" span="2" kicker="Sonderpreise" title="Und der Award geht an …" >}}
- **Zeitreise des Jahres:** „SoGo high memory consumption after 2027-07b“, gemeldet im September 2026. Endlich testet jemand unsere Releases, bevor wir sie überhaupt geschrieben haben.
- **Minimalismus des Jahres:** „Firewall“. Das ist der komplette Issue-Titel, und in den meisten Feldern der Bug-Vorlage steht nur „a“. Warum das Problem beschreiben, wenn man ein Ratespiel daraus machen kann?
- **Literarische Leistung:** „pcre greed“. Klingt nach einem Techno-DJ, geht aber leider um reguläre Ausdrücke.
- **Sonntagsschicht des Jahres:** 24 Kommentare an einem einzigen Sonntag, 22 davon auf zwei eigenen PRs, bis zum krönenden „I've pushed a tenth commit“. Andere gehen sonntags brunchen.
- **Transparenzpreis:** „Debug made by claude code.“ Wenigstens bekommt die KI hier die Anerkennung, die ihr zusteht. Wir freuen uns schon auf die ersten Support-Tickets von Claude selbst.
- **Wort des Jahres:** „AI vulernpocalypse“. Ein Wort so verheerend, dass nicht einmal die Rechtschreibprüfung überlebt hat.
{{< /wrapped-card >}}

{{< wrapped-card color="green" span="2" kicker="Danke!" title="Bis 2027. Moo!" cow="true" >}}
13.968 Sterne, 1.898 Forks und jede Menge Pings. Allein seit Januar kamen **2.106 Sterne** dazu, 2022 waren es im ganzen Jahr noch rund 1.300.

{{< line title="Sterne auf GitHub" sub="Stand der Repo-Seite laut Internet Archive, Juli 2018 bis Dezember 2026" from="2026-01-01" data="2018-07-24:1078|2019-02-10:1600|2019-07-24:2077|2019-11-12:2333|2020-03-31:2668|2020-07-26:3049|2020-11-01:3343|2021-04-19:3884|2021-08-21:4231|2021-12-23:4584|2022-05-05:5143|2022-09-04:5486|2022-12-29:5892|2023-05-14:6437|2023-09-01:6892|2024-01-01:7414|2024-05-05:7987|2024-09-01:8532|2024-12-24:9246|2025-05-09:10230|2025-09-06:11081|2025-12-10:11698|2026-01-07:11862|2026-05-11:12725|2026-09-05:13378|2026-12-01:13899|2026-12-22:13968" >}}

Danke an alle, die mailcow nutzen, testen, Fehler melden, übersetzen und unterstützen.
{{< /wrapped-card >}}

{{< /wrapped >}}

## So haben wir gezählt

- **Quellen:** Git-Historie von master, staging und nightly ohne Merge-Commits und die GitHub-API für mailcow/mailcow-dockerized, Stand 22. Dezember 2026. X mit Stand 14. Dezember.
- **Bots** (Renovate, milkmaker, Copilot-Agent) zählen nicht als Menschen.
- **Codezeilen:** nur master, ohne mitgelieferte Bibliotheken, Übersetzungen und Lock-Dateien.
- **Sterne:** Snapshots aus dem Internet Archive und der Stand auf GitHub.
- **Zitate** stehen ohne Namen und im Original. Jammer- und Lob-Hitparade sind von Hand sortiert.

## Danke!

Hinter jeder Zahl stehen Menschen: alle, die Code, Übersetzungen und Dokumentation beitragen, im [Forum](https://community.mailcow.email) und auf [Telegram](https://t.me/mailcow) helfen und Fehler melden. Auch die, die „Ping“ schreiben.

Ein paar Menschen möchte ich persönlich danken:

- [@patschi](https://github.com/patschi)
- [@rarepaypay](https://github.com/mcmufffin)
- [@ntimo](https://github.com/ntimo)
- [@dragoangel](https://github.com/dragoangel)
- [@MAGICCC](https://github.com/MAGICCC)

Und allen Admins der Telegram-Gruppen und allen Heldinnen und Helden im Forum.

Danke euch!

Wenn ihr mailcow unterstützen wollt: Eine [Stay Awesome License](https://cp.servercow.de/product/mailcow-stay-awesome-lizenz-sal) oder [GitHub Sponsors](https://github.com/sponsors/mailcow) finanzieren die Entwicklung direkt.

Viele Grüße\
Lynn ([@FreddleSpl0it](https://github.com/FreddleSpl0it))
