---
title: "🐮 mailcow Moo-ments 2026: The Year in Commits, Issues and Pings"
date: 2026-12-22T12:00:00+01:00
draft: false
author: Lynn
github: FreddleSpl0it
description: "19 releases, 1,973 comments, 24 times “Ping” and a bot nagging a bot: our 2026 year in review as cards, with numbers from Git and GitHub."
keywords: ["mailcow", "year in review", "2026", "open source", "AI", "open source maintainers", "pull requests", "GitHub", "statistics", "community"]
featuredImage: "/images/2026/December/mailcow-moo-ments-2026.jpg"
images: ["/images/2026/December/mailcow-moo-ments-2026.jpg"]
toc: true
license: ""
tags: ["Community"]
categories: ["News"]
---

**Moohoo everyone!**

2026 was a full year: 19 releases, one long Wednesday in October and more pull requests than ever. With this post we're signing off for this year. In early 2027 we'll be back working on mailcow, refreshed.

Before we go, one last look back. Others get their year in music, we get our year in commits: we ran 2026 through Git and GitHub and turned the results into cards. Featuring our top genres, our earworm, your finest complaints, the day of the year and a bot nagging a bot.

Alongside the fun, we also take a serious look: we have never received this many pull requests and security reports, and AI tools likely play a part in that.

<!--more-->

First comes our year in code, then the year in your comments, and finally a more serious look at the work that reached us in 2026.

## The year in code

{{< wrapped >}}

{{< wrapped-card color="green" span="2" kicker="Your year with the cow" big="2026" title="mailcow Moo-ments" cow="true" >}}
What happened in 2026 in commits, issues and comments. And everything that went sideways along the way.
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Hotfix speedrun" big="12" title="minutes from promise to merge" >}}
10 March, release day of 2026-03:

<dl>
<dt>10:29</dt><dd>Fix will be shipped in a few minutes :)</dd>
<dt>10:41</dt><dd>it's merged. please update again.</dd>
</dl>

On 21 October, a sentence by @FreddleSpl0it with “as soon as” in it twice got the most hearts of the year (58 ❤️):

> I'll try to release the update as soon as possible today, as soon as the PHP patches are available.

Delivered at 19:39.
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="Bug report speedrun" big="25" title="minutes from release to the first bug report about it" >}}
10 March: 2026-03 went out at 08:47. At 09:12:

> mysql/mariadb not healthy after upgrade to 2026-03

An hour later: “Should be fixed now”. <span style="white-space:nowrap">2026-11</span> held out for 38 minutes until “App passwords do not work anymore after upgrade to 2026-11”.

The fastest QA team in the world: unpaid, unannounced and always online on release day.
{{< /wrapped-card >}}

{{< wrapped-card color="dark" kicker="Releases" big="19" title="releases from 2026-01 to 2026-12a" >}}
Record month **May**: 2026-05, 05a, 05b and 05c within 15 days, all named “Mooay 2026 | Just another security update”.

The release months were called Moorch, Mooay, Mooly, Mootember, Mooctober, Moovember and Moocember. Only January stayed a plain “January 2026 Update”. The community noticed:

> Todays January release is named January instead of Janmooary.
> <cite>A whole issue, titled “Release name wrong”.</cite>

We appreciate the effort to keep our release names funny. Noted for January 2027: Janmooary.

On **19 November** we shipped two in one day: 2026-11a and 2026-11b.
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Your top genres" title="Prefixes in commit messages" >}}
1. `[Web]` 157 commits
2. `[Rspamd]` 21
3. `[ACME]` 18
4. `[SOGo]` 17
5. `[Nginx]` 14

Newly discovered genre: **`[Nignx]`**. One commit, one hit. Probably the underground side project of `[Nginx]`.
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Your top artists" title="330 commits by 50 humans" >}}
1. FreddleSpl0it · 252
2. smpaz7467 · 7
3. DerLinkman · 6
4. pReya · 4
5. SYNLINQ · 4

A big thank you to all **50 humans** who contributed code in 2026! We're taking your word for the human part since we didn't make anyone click on traffic lights.

Our bots get an honorable mention for their 70 commits: 41 from milkmaker, our automation account, and 29 from Renovate.
{{< /wrapped-card >}}

{{< wrapped-card color="orange" kicker="On repeat" big="86" title="commits changed `docker-compose.yml`" >}}
Favourite chorus: the **SOGo image**, 13 different tags from 5.12.4-1 to 5.12.14-1.
{{< /wrapped-card >}}

{{< wrapped-card color="green" kicker="Earworm of the year" big="12×" title="`update postscreen_access.cidr`" >}}
One a month, as reliable as the morning milk. Written by a workflow that never gets tired of the chorus.

The most loyal commit of the year.
{{< /wrapped-card >}}

{{< wrapped-card color="dark" kicker="Your commit clock" big="12:00" title="favourite hour with 41 commits" >}}
But: **26 commits** were written between midnight and 2 a.m. The latest one landed at **03:56** in the night to Tuesday, 1 December.

Wednesday is commit day (89). Sunday is almost a day of rest (17).
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Commit poetry" title="Favourite word: Update (125×)" >}}
- Shortest messages, 17 characters each: “Update Dockerfile” (2×) and “Update image tags”
- Reverts: 0
- With Claude as co-author: 11
- Longest subject line, 151 characters:

> [Web][Postfix][Dovecot] Mail policies: compare addresses like Postfix, close bypasses via alias forms, temporary aliases, Sieve and cross-domain groups
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="Typo of the year" title="“Fixed typo (changing RESOVLER to RESOLVER).”" >}}
By the way, the first pull request for it was called:

> Fix/typo resovler

We love it. Fixing a typo with a fresh typo: we call that sustainable.
{{< /wrapped-card >}}

{{< wrapped-card color="orange" kicker="Biggest commit" big="95,679" title="lines changed in “[Web] Update composer libraries”" >}}
Over the whole year: **+190,425** and **−92,969** lines in 2,418 files, libraries included.
{{< /wrapped-card >}}

{{< wrapped-card color="green" kicker="New languages" title="Uzbek and Arabic" >}}
Uzbek joined in May, Arabic, right to left, with the 2026-12 update.

Most new translation lines:

1. Uzbek · 1,471
2. Arabic · 1,217
3. German · 1,121
{{< /wrapped-card >}}

{{< /wrapped >}}

## The year in your comments

This is what our tracker sounds like, and what the mailcow team reads every day: questions, complaints, declarations of love and the occasional Kubernetes choir. We read the posts of the year and sorted the finest into categories. Quotes are anonymous and unedited, typos included.

{{< wrapped >}}

{{< wrapped-card color="green" kicker="Complaint charts" big="138" title="of 265 complaints are about waiting" >}}
{{< bars h="true" max="172" title="Complaints per category" hl="Ping,Stale bot,My PR gathers dust" data="Ping:82|Unkillable:44|My PR gathers dust:29|Stale bot:27|Update blues:25|Plot twist:24|Sarcasm:18|CVE alarm:16" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Praise charts" big="188" title="community posts with thanks or praise" >}}
{{< bars h="true" max="172" title="Posts per category" hl="Thanks" data="Thanks:172|Works again:17|Project praise:17" >}}

Across all comments in 2026: 372 × ❤️ and 640 × 👍, but only 15 × 👎.
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Ping charts" big="24" title="comments that just say “Ping”" >}}
> Come on.

> @… Aaand?
> <cite>The whole comment.</cite>

> hello @FreddleSpl0it , do you think you can check this PR soon? thank you 🙏
> <cite>Before that “Ready for review 🙂”, after that “Do you plan to review it soon? Thank you 🙏”. Roughly once a month, emoji included.</cite>

> @FreddleSpl0it any chance that SOGo could be updated together with PHP today?
> <cite>On the day of the PHP emergency. Might as well.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="Stale bot vs. community" big="229" title="stale markings" >}}
> its not stale, it was ignored.

> I hate this bot. It's like the maintainers really just don't want to ever acknowledge any GitHub issue. Pfft.

> This bug report should at least get the *neverstale* label, if there’s still nix fix in sight.
> <cite>“nix fix”: bonus points for Denglish.</cite>

> unstale
> <cite>One word. That's all it takes.</cite>

Meanwhile, the stale bot itself got four updates in 2026. Nobody had to ping it once.
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="My PR gathers dust" title="Who waited longer?" >}}
> dont want to be too pushy ... but waiting for 2 month now. Is contribution wanted or not?

> Only 2 months ? I've been waiting for a full year+ for my quarantine related PRs. […]
> <cite>The reply, in the same PR. Complaining as a competitive sport.</cite>

> After 1.5 years, clearly there's no intent on this ever being merged, so I can't see the point in investing my time into it further.
> <cite>The farewell, on 14 December.</cite>

We get the frustration. Why it takes so long is explained further down, no ping required.
{{< /wrapped-card >}}

{{< wrapped-card color="orange" kicker="Broken since the update" title="The classic" >}}
> How is it now a bug if nothing changed from 2026-10 besides running update.sh?

> Mailcow should NOT automatically activate IPv6 on Updates
> <cite>Issue title, capitals in the original.</cite>

> I just disabled webui completely until fix will be released.
> <cite>After NGINX2Root. Consistent.</cite>

> After updating Mailcow to the latest version yesterday, my beautiful custom SOGo theme was gone (and the quite ugly standard SOGo theme was back).
> <cite>A week later: “obviously I had always overlooked the slightly changed URL”.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="dark" kicker="The unkillables" title="Bugs that survive every update" >}}
> Memory munching still an issue
> <cite>In September. In May it was “Still munching memory.” ofelia keeps eating memory.</cite>

> another one bites the dust
> <cite>Netfilter creates duplicate chains. The whole comment.</cite>

> This bug is still unsolved. Furthermore, tags are frequently assigned wrongly, even if filters (incl. tag assignations) are defined correctly.
> <cite>Next bug included free of charge.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="UPDATE NOW!" title="The CVE fire brigade" >}}
> lease update as soon as possible: redis:7.4.10-alpine
> <cite>Issue title. The P got lost in the heat of the moment.</cite>

> Here we go again... some new nginx CVEs are available

> Given the recent (still unconfirmed) rumors about potential AI-assisted breakthroughs in cryptanalysis, including a possible break of RSA-2048, would it make sense to reconsider the priority of this feature?
> <cite>ED25519 for DKIM. Reason: rumours.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Plot twist" title="It was something else after all" >}}
> After upgrading to 2026-11 I have massive login problems.
> <cite>The whole issue, one sentence. Later that day: “Sorry, it was my fault.”</cite>

> Applications menu appears as Spanish "Aplicaciones" in any language
> <cite>Issue title. Resolved the same day: “It is entirely on our side.”</cite>

> I think it fixed itself for me... Don't know how or why :/
{{< /wrapped-card >}}

{{< wrapped-card color="dark" kicker="The Kubernetes choir" big="6" title="people, six weeks, one chorus: “+1 for kubernetes”" >}}
The bridge, with a dissenting voice:

> +1 for kubernetes.\
> -1 for helm chart.

In September the stale bot marked the issue, in October it was closed.
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Thank-you charts" big="5" title="comments that just say “Thanks”" >}}
> Many thanks

> Thanks guys! 🔥
> <cite>On the day of the PHP emergency.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="green" kicker="Working since the update" title="The other classic" >}}
> After the update everything works again. Thank you for your help and create support. :-)
> <cite>On release day of 2026-03.</cite>

> Updated my instance and the bug is gone 👍 Thank you for the work!
> <cite>About an hour and a half after the bug report for 2026-11.</cite>

> works like a charm 👌🏻
> <cite>The whole comment.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Fan mail" title="Praise on the side" >}}
> We’ve been using mailcow for years, and it’s genuinely been a fantastic project. We really appreciate all the work that goes into it.
> <cite>From a feature request. The “That said” came next.</cite>

> By the way, awesome work team. Mailcow is outstanding.
> <cite>As a P.S. to a question.</cite>

> Thanks for all the great work on the project.
> <cite>At the end of a request for a fix. That's how you ask.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="Speed praise" title="Faster than expected" >}}
> Thank you for the quick fix. I will wait till it get merged so i can update normally. Isnt that bad because I am the only user ;)

> Thank you very much for the fast and good support!
> <cite>Under the issue “Activesync broken”.</cite>

> Thanks to the team for this super quick fix! […] Thx a lot! Don´t forget to donate for this guys!
> <cite>After the PHP emergency in October.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="brown" span="2" kicker="Plot twist of the year" title="Four months, the stale bot twice, one maths problem" >}}
<dl>
<dt>2 Feb</dt><dd>“any news on this issue?”</dd>
<dt>3 Apr</dt><dd><em>The stale bot marks the issue.</em> Reply the same day: “NOSTALE”</dd>
<dt>2 Jun</dt><dd><em>The stale bot marks it again.</em> “I just checked, still same problem and no reply”</dd>
<dt>2 Jun</dt><dd><em>A contributor does the maths on the quotas of the three mailboxes.</em></dd>
<dt>2 Jun</dt><dd>“okay, thank you so much, it is solved, was never an issue... just the way how to calculate”</dd>
</dl>
{{< /wrapped-card >}}

{{< wrapped-card color="orange" span="2" kicker="Greetings from the past" big="2017" title="The oldest issue with a new comment: #76, “How to reset admin password Mailcow Docker?”" >}}
> I come from the future (2026) and I still see this happening. any solution?
> <cite>On an issue from 2019.</cite>

> It's 2026, still no fix ?

> ED25519 + RSA ? If we wait any longer we get PQC DKIM support
> <cite>On the request for ED25519 for DKIM, also from 2019.</cite>

> already resolved with 2025-01
> <cite>From the team, in November 2026. Almost two years after the fix.</cite>
{{< /wrapped-card >}}

{{< /wrapped >}}

## Community, bots and a long Wednesday

{{< wrapped >}}

{{< wrapped-card color="brown" kicker="Community in numbers" title="2026 on GitHub" >}}
- **345** issues
- **483** pull requests, **279** merged
- **1,973** comments
- 640 × 👍 · 372 × ❤️ · 87 × 🎉 · 15 × 👎

Most 👎 of the year, 3 each:

> Don't you guys forget us poor admins who have to maintain backwards compatibility with 15 year old printers

Tied with: a stale message from our bot.
{{< /wrapped-card >}}

{{< wrapped-card color="dark" kicker="Comment champion" big="516" title="comments by milkmaker, our bot account" >}}
283 of them say:

> Thanks for contributing! I noticed that you didn't select `staging` as your base branch.

**113 times** to the same PR: “Automatic PR to nightly”. It can't change its base branch. It's a bot itself. Two bots, 113 messages, and neither of them ever lost patience.

And some people talk to it directly:

> @milkmaker may someone from the team review this please?

> @milkmaker I've changed the base branch to staging.
{{< /wrapped-card >}}

{{< wrapped-card color="coral" span="2" kicker="Day of the year" big="91" title="posts on 21 October: PHP2Shell" >}}
<dl>
<dt>08:34</dt><dd>As an immediate mitigation, which services can be temporarily suspendend safely without compromising mail itself too severely?</dd>
<dt>09:11</dt><dd>And pecl.php.net is already returning 504 Gateway Timeout errors. This is going to be fun today. <em>(@FreddleSpl0it, mailcow Team)</em></dd>
<dt>10:57</dt><dd>Rebound port 80 and 443 in mailcow.conf until php is patched.</dd>
<dt>17:53</dt><dd>Everyone just calm down and wait until FreddleSpl0it tells you to run update.sh ;) <em>(10 × 😄, record of the year)</em></dd>
<dt>18:05</dt><dd>damn it</dd>
<dt>18:39</dt><dd>A new exploit was found. Yay :D <em>(8 × 😕, record of the year)</em></dd>
<dt>19:02</dt><dd>Crash-out is real 🥇</dd>
<dt>19:45</dt><dd>You may update <em>(@MAGICCC, mailcow Team)</em></dd>
<dt>19:45</dt><dd>Mailcow is so good, literally the first software that I use which launches the update. Thank you so much!</dd>
</dl>

Somewhere in between: “waiting for the new alpine image” with 41 × 👀. Also a record of the year. Times in CEST.
{{< /wrapped-card >}}

{{< wrapped-card color="orange" kicker="Favourite line" big="17×" title="“will be fixed in 2026-11a”" >}}
By @FreddleSpl0it, 17 times in 189 comments. No other human commented more in the tracker in 2026.

Close behind, also by @FreddleSpl0it: “should be resolved with 2026-11 release” (16×).
{{< /wrapped-card >}}

{{< wrapped-card color="green" kicker="And then there was love" big="15" title="thank-yous until 21:25" >}}
> Thanks guys, you are the goat (or cow)

> You guys absolutely rock. Thank you very much for the enterprise-speed update!!

> This is why I LOVE Mailcow! Many thanks for your damn aweseome work guys! Bought my SAL a bit ealier this year! <3

Seven comments in the same thread mention the Stay Awesome License. ❤️

And during the rest of the year:

> YOU ARE A LEGEND. This fixed it for me at least.

> It's work MANY MANY THANKS, you are GREAT .

> Look like I am getting old...\
> Thx DerLinkman
{{< /wrapped-card >}}

{{< /wrapped >}}

## The year on X

People talked about mailcow on X in 2026, too: around 85 posts in at least ten languages, from declarations of love to complaints in Turkish. The one recommending us most often was a chatbot.

{{< wrapped >}}

{{< wrapped-card color="coral" kicker="Marriage saved" title="Moved to mailcow in under 30 minutes, allegedly" >}}
> My wife was pretty upset this morning because of her Outlook[.]com account. So I set her up with a Hetzner CX23 server using her own domain and MailCow, and now everything is fine. It took less than 30 minutes. You can just fix things.
> <cite>14 April</cite>

> So you set up a VM with mailcow, PTR, SPF, DKIM and DMARC in 30min and also got your IP whitelisted on big ISPs that usually block unkown subnets? Congrats
> <cite>The reply, the next day.</cite>
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Mid-November" title="Microsoft 365 has a bad day, X discovers mailcow" >}}
> As a Microsoft IT admin I'm starting to learn real fast about MailCow right now.

> This is why we self-host. What's more, I've had nearly zero SPAM in the past 22 hours. Mailcow > Microsoft 😉

Joke of the week: on X, Microsoft 365 was renamed “Microsoft364”, then “Microsoft363”. Finally, a Microsoft product with a built-in countdown.
{{< /wrapped-card >}}

{{< wrapped-card color="dark" kicker="Our biggest fan" title="is a chatbot" >}}
Grok recommended mailcow more than a dozen times in 2026, in Polish, Russian and Danish, too. Then, on 13 November:

> Popular free open-source options for companies include mailcow …

> Most IT teams would not recommend pure self-hosted options like mailcow without solid internal expertise …
> <cite>Also on 13 November.</cite>

Grok, we need to talk. We'll take your first answer, you can keep the second one.
{{< /wrapped-card >}}

{{< wrapped-card color="green" kicker="Overkill of the year" title="“Completely overkill. Works perfectly.”" >}}
> Finally found a way to filter out fundraising emails … Requires hosting my own email server on a 24x CPU machine with 64GB RAM, and Opus 5.5.....\
> My fix: mailcow in Docker. Very complicated. Completely overkill. Works perfectly.

We'll take that as a testimonial. For the brochure, we'll just drop the “Very complicated”.
{{< /wrapped-card >}}

{{< wrapped-card color="orange" kicker="Rookie of the year" big="12" title="years old and already setting up his own mailcow server" >}}
> I gave my 12 year old son a MacBook Pro … He does not use AI because he hates it...\
> One month later i am receiving this email...\
> “I am setting up a mailcow server and have already set up most of the records except for the rdns/ptr record …”

Setting up your own mail server at 12? That's seriously impressive.
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="AI-powered mail server" title="Prompt instead of docs" >}}
> unlimited self hosted emails with opensource mailcow with 1 prompt.

> I'm a frontend developer, with zero prior experience with email servers, Mailcow, or DNS yet recently I streamlined the entire email infrastructure for a civil engineering company from scratch

We're genuinely happy. Prompt number two usually shows up in our issue tracker.
{{< /wrapped-card >}}

{{< wrapped-card color="brown" span="2" kicker="And the criticism" title="It wouldn't be X without a few complaints" >}}
> mailcow çok sıkıntılı hocam. birinde kurulu görünce bana darlanma geliyor :D
> <cite>From Turkish, roughly: “mailcow is a real pain. Whenever I see it installed somewhere, I get anxious :D”</cite>

> 相比之前装老牌 Mailcow，起步就得 6GB 内存，光买服务器的钱都比买付费邮箱贵
> <cite>From Chinese, roughly: “The old heavyweight Mailcow needs 6 GB of RAM just to start. The server alone costs more than a paid mailbox.”</cite>

> Might be the right one to get rid of my last mailcow box with.
> <cite>About Stalwart. The “last” hurts.</cite>

> une personne n'a pas pu m'envoyer un mail car mailcow est assez restrictif sur la sécurité
> <cite>From French: “Someone couldn't send me an email because mailcow is pretty strict about security.” We'll take that as a compliment.</cite>
{{< /wrapped-card >}}

{{< /wrapped >}}

## More work because of AI?

A year in review is meant to make you smile, but one trend kept us seriously busy in 2026: we have never received this many pull requests and security reports. Other open source projects report the same since AI tools started writing code, PR descriptions and reports in minutes.

{{< wrapped >}}

{{< wrapped-card color="coral" kicker="Workload check" big="384" title="pull requests by humans, more than ever" >}}
72% more than in 2025. The previous record was 237 in 2017.

**138** people opened a PR. Before, it was never more than 84.
{{< /wrapped-card >}}

{{< wrapped-card color="dark" kicker="AI-assisted" big="26" title="PRs explicitly mention AI help" >}}
- From 15 different people. Until 2024: not a single one. In 2025 the Copilot agent opened 12 PRs itself.
- The own text of a PR description, without the template, grew to a median of **829 characters**: 2.3 times as long as in 2025.

> The change and tests were prepared with AI assistance.
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Security" big="21" title="security advisories, more than 2022 to 2025 combined" >}}
- 2 critical, 9 high, 6 medium, 4 low. 10 of them on 10 November, 5 on 17 December.
- **17** issues and PRs with a CVE in the title, before that at most 3 a year. Mostly nginx (9) and Unbound (4), plus Dovecot, PHP, ClamAV and brotli.
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Sigh of the year" title="A perfectly normal day in May" >}}
> I just can't keep up with all these CVEs lately.\
> The update will be available next Tuesday.

The reply:

> yes, that's understandable. crazy times...

Little did we know that October and November had PHP2Shell and NGINX2Root in store for us. Apparently, CVEs don't take summer holidays either.
{{< /wrapped-card >}}

{{< /wrapped >}}

### 2017 to 2026 compared

{{< wrapped >}}

{{< wrapped-card color="green" kicker="What comes in" title="Issues" >}}
Opened per year

{{< bars label="Issues" data="2017:602|2018:1084|2019:864|2020:430|2021:283|2022:286|2023:315|2024:303|2025:368|2026:345" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="green" kicker="What comes in" title="Pull requests by humans" >}}
Opened per year, without bots

{{< bars label="Pull requests by humans" data="2017:237|2018:203|2019:232|2020:205|2021:174|2022:195|2023:190|2024:200|2025:223|2026:384" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="green" kicker="What comes in" title="Comments" >}}
On the issues and PRs of the year

{{< bars label="Comments" data="2017:4546|2018:7438|2019:6626|2020:2422|2021:2104|2022:2043|2023:1864|2024:2299|2025:2197|2026:1572" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Who writes, and how" title="People with a PR" >}}
At least one PR in the year

{{< bars label="People with a PR" data="2017:56|2018:76|2019:84|2020:81|2021:74|2022:66|2023:62|2024:77|2025:74|2026:138" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Who writes, and how" title="Own PR text" >}}
Median in characters, without the PR template

{{< bars label="Own PR text" data="2017:80|2018:105|2019:133|2020:72|2021:106|2022:188|2023:144|2024:223|2025:354|2026:829" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="blue" kicker="Who writes, and how" title="PRs mentioning AI" >}}
Naming Claude, Copilot, ChatGPT & co.

{{< bars label="PRs mentioning AI" data="2017:0|2018:0|2019:0|2020:0|2021:0|2022:0|2023:0|2024:0|2025:0|2026:26" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="Security" title="CVE in the title" >}}
Issues and PRs per year

{{< bars label="CVE in the title" data="2017:0|2018:0|2019:3|2020:1|2021:1|2022:0|2023:1|2024:0|2025:2|2026:17" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="Security" title="Security in the title" >}}
Issues and PRs with CVE, security, vulnerability, RCE or exploit

{{< bars label="Security in the title" data="2017:10|2018:15|2019:21|2020:10|2021:5|2022:9|2023:7|2024:11|2025:16|2026:44" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="coral" kicker="Security" title="Security advisories" >}}
Published per year, used by mailcow since 2022

{{< bars label="Security advisories" data="2022:3|2023:3|2024:7|2025:3|2026:21" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="What goes out" title="Merged PRs by humans" >}}
By year opened

{{< bars label="Merged PRs by humans" data="2017:176|2018:134|2019:172|2020:167|2021:128|2022:159|2023:148|2024:146|2025:149|2026:196" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="What goes out" title="Merge rate" >}}
Share of PRs by humans that were merged. We merged more than ever, but even more came in.

{{< bars label="Merge rate" unit="%" data="2017:74|2018:66|2019:74|2020:81|2021:74|2022:82|2023:78|2024:73|2025:67|2026:51" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="What goes out" title="Commits on master" >}}
Without merge commits. Much bigger in 2026: 123 changed lines per commit on average, 33 in 2025.

{{< bars label="Commits on master" data="2017:1051|2018:789|2019:949|2020:761|2021:528|2022:549|2023:405|2024:439|2025:355|2026:371" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="What goes out" title="Lines of code changed on master" >}}
In thousands, added and deleted. Without third-party code, translations and the API spec.

{{< bars label="Lines of code changed on master, in thousands" lbl="2017,2025,2026" data="2017:130|2018:64|2019:29|2020:47|2021:36|2022:40|2023:24|2024:20|2025:12|2026:46" extra="2026:24" extra_note="still waiting in nightly, ships with the next release" >}}
{{< /wrapped-card >}}

{{< wrapped-card color="brown" kicker="Still to come" big="23,721" title="lines waiting in nightly" >}}
That many lines of code from 2026 are in nightly but not on master yet: restic backups, retention, archive integration and mail policies. They ship with the next release.
{{< /wrapped-card >}}

{{< /wrapped >}}

What we read from this:

- **More in, and more out.** 72% more pull requests by humans than in 2025, more than in any year since 2017. We merged 196, also more than ever (128 to 176 a year before). The merge rate still dropped to 51%, and the rest has to be read, tested and answered.
- **More code.** master got 371 commits in 2026, a few more than in 2025, but more than three times as many changed lines of code. On top of that, 23,721 lines are waiting in nightly for the next release.
- **New faces:** 138 people opened a PR in 2026. Before, it was never more than 84.
- **Longer texts:** Without the PR template, the typical description is 2.3 times as long as in 2025. Long texts with a test section help with reviews, but someone has to read them.
- **Security:** 21 advisories, more than in the four years before combined (16). Plus 44 issues and PRs with a security reference in the title, more than twice as many as in the previous peak year 2019 (21).
- **Less discussion in issues:** Issues and comments peaked in 2018 and 2019 and have gone down a lot since. The work grew in pull requests.

We cannot prove the link to AI. Only 26 PRs mention AI help explicitly; how many used it without saying so, nobody knows. But the direction is clear: with AI, code, a PR description or a security report is written in minutes. Reading, testing and then maintaining all of it for years is still done by humans, and by the same few people. Their workload grew a lot in 2026. Even a security report that turns out to be wrong has to be checked first. More coming in with the same number of hands means: some PRs wait longer, and the merge rate drops even though we merged more than ever. The numbers run until 22 December, and 43 PRs from 2026 are still open.

Still, we want mailcow to stay a great open source tool. If you sometimes have to wait longer for an answer, a review or a fix because of this, please bear with us.

AI help remains welcome here. If you contribute with it: say so in the PR, keep it small, test the change on a real mailcow instance and tell us how in two sentences. That helps our review more than any long description.

<details>
<summary>All numbers as a table</summary>

| Year | Issues | PRs by humans | PRs by bots | Comments | People with a PR | Own PR text | AI mention | CVE in title | Security in title | Advisories | merged | Merge rate | Commits | Lines of code |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2017 | 602 | 237 | 0 | 4,546 | 56 | 80 | 0 | 0 | 10 | – | 176 | 74% | 1,051 | 130,086 |
| 2018 | 1,084 | 203 | 0 | 7,438 | 76 | 105 | 0 | 0 | 15 | – | 134 | 66% | 789 | 64,225 |
| 2019 | 864 | 232 | 0 | 6,626 | 84 | 133 | 0 | 3 | 21 | – | 172 | 74% | 949 | 29,147 |
| 2020 | 430 | 205 | 0 | 2,422 | 81 | 72 | 0 | 1 | 10 | – | 167 | 81% | 761 | 47,280 |
| 2021 | 283 | 174 | 12 | 2,104 | 74 | 106 | 0 | 1 | 5 | – | 128 | 74% | 528 | 36,253 |
| 2022 | 286 | 195 | 45 | 2,043 | 66 | 188 | 0 | 0 | 9 | 3 | 159 | 82% | 549 | 40,451 |
| 2023 | 315 | 190 | 157 | 1,864 | 62 | 144 | 0 | 1 | 7 | 3 | 148 | 78% | 405 | 23,698 |
| 2024 | 303 | 200 | 103 | 2,299 | 77 | 223 | 0 | 0 | 11 | 7 | 146 | 73% | 439 | 19,966 |
| 2025 | 368 | 223 | 158 | 2,197 | 74 | 354 | 0 | 2 | 16 | 3 | 149 | 67% | 355 | 11,841 |
| 2026 | 345 | 384 | 99 | 1,572 | 138 | 829 | 26 | 17 | 44 | 21 | 196 | 51% | 371 | 45,636 |

</details>

## One more thing

{{< wrapped >}}

{{< wrapped-card color="orange" span="2" kicker="Special awards" title="And the award goes to …" >}}
- **Time traveller of the year:** “SoGo high memory consumption after 2027-07b”, reported in September 2026. Finally, someone testing our releases before we've even written them.
- **Minimalist of the year:** “Firewall”. That's the entire issue title, and most fields in the bug template just say “a”. Why describe the problem when you can make it a guessing game?
- **Literary achievement:** “pcre greed”. Sounds like a techno DJ. Unfortunately, it's about regular expressions.
- **Sunday shift of the year:** 24 comments on a single Sunday, 22 of them on two of their own PRs, culminating in “I've pushed a tenth commit”. Some people go to brunch.
- **Transparency award:** “Debug made by claude code.” At least someone is giving the AI proper credit. We look forward to Claude opening its own support tickets.
- **Word of the year:** “AI vulernpocalypse”. A word so devastating that even the spell checker didn't survive.
{{< /wrapped-card >}}

{{< wrapped-card color="green" span="2" kicker="Thank you!" title="See you in 2027. Moo!" cow="true" >}}
13,968 stars, 1,898 forks and plenty of pings. **2,106 stars** came in since January alone; in 2022 it was around 1,300 for the whole year.

{{< line title="Stars on GitHub" sub="Count on the repo page according to the Internet Archive, July 2018 to December 2026" from="2026-01-01" data="2018-07-24:1078|2019-02-10:1600|2019-07-24:2077|2019-11-12:2333|2020-03-31:2668|2020-07-26:3049|2020-11-01:3343|2021-04-19:3884|2021-08-21:4231|2021-12-23:4584|2022-05-05:5143|2022-09-04:5486|2022-12-29:5892|2023-05-14:6437|2023-09-01:6892|2024-01-01:7414|2024-05-05:7987|2024-09-01:8532|2024-12-24:9246|2025-05-09:10230|2025-09-06:11081|2025-12-10:11698|2026-01-07:11862|2026-05-11:12725|2026-09-05:13378|2026-12-01:13899|2026-12-22:13968" >}}

Thanks to everyone who uses, tests, reports, translates and supports mailcow.
{{< /wrapped-card >}}

{{< /wrapped >}}

## How we counted

- **Sources:** git history of master, staging and nightly without merge commits and the GitHub API for mailcow/mailcow-dockerized, as of 22 December 2026. X as of 14 December.
- **Bots** (Renovate, milkmaker, the Copilot agent) don't count as humans.
- **Lines of code:** master only, without bundled libraries, translations and lock files.
- **Stars:** snapshots from the Internet Archive plus the current count on GitHub.
- **Quotes** are anonymous and unedited. The complaint and praise charts were sorted by hand.

## Thank you!

Behind every number there are people: everyone who contributes code, translations and documentation, helps others in the [forum](https://community.mailcow.email) and on [Telegram](https://t.me/mailcow) and reports bugs. Even those who write “Ping”.

A few people I'd like to thank personally:

- [@patschi](https://github.com/patschi)
- [@rarepaypay](https://github.com/mcmufffin)
- [@ntimo](https://github.com/ntimo)
- [@dragoangel](https://github.com/dragoangel)
- [@MAGICCC](https://github.com/MAGICCC)

And all admins of the Telegram groups and all the heroes in the forum.

Thank you!

If you want to support mailcow: a [Stay Awesome License](https://cp.servercow.de/product/mailcow-stay-awesome-lizenz-sal) or [GitHub Sponsors](https://github.com/sponsors/mailcow) fund development directly.

Cheers,\
Lynn ([@FreddleSpl0it](https://github.com/FreddleSpl0it))
