# PotK Revival — FAQ, Resources, Known Issues & Roadmap

**DRAFT — prepared 8 December 2026 for Fernando, project lead, to approve and post.**
Suggested by don_is_plain, who pinged the main PotK server for more testers on 8 December.
Nothing in this draft is a promise of dates or features — where the team is still deciding, it says so.

**Status: Part 1 is already LIVE in #faq on Discord** (posted 8 December, header pinned, message
1579942595814236171). Parts 2–4 below are drafts awaiting approval. Part 1 is included here
so this file stays the single copy of the whole set — if the live FAQ changes again, update
both places.

**Before posting Parts 2–4:** check #apk-versions and #testing for the live build status.
The current test was announced on 5 December as closing on Monday for a move to a bigger server,
with a new build expected Wednesday/Thursday — confirm which build is live on the day you post.

## How to use this draft

- **Each part** is a separate post. Post Part 1 in your FAQ / welcome area, Part 2 in resources,
  Part 3 in testing / known-issues, and Part 4 in announcements or roadmap.
- **Post in blocks.** Discord message limits are 2,000 characters. Each part is written in short
  blocks so it can be split across consecutive messages without editing.

---

# Part 1 — General FAQ

*Status: LIVE in #faq. Text below matches the live post as of 8 December 2026.*

Suggested channel: #faq (pinned). Suggested post title: "Phantom of the Kill Revival — FAQ: start here"

### What is the Phantom of the Kill Revival Project?

A fan-led, non-commercial preservation project bringing Phantom of the Kill (PotK) back to a
playable state after the official servers closed. A local server built by @dedicatus answers the
game's API calls, so the patched client can log in, play story quests, summon, and progress again.
This is not an official relaunch.

### Who owns Phantom of the Kill?

The game and its assets belong to Fuji&gumi Games. This project does not claim ownership of the
game, its art, music, or story, and it does not sell the game or access to it.

### Who is running it?

@RoyalChristFer is project lead. The technical side is Fernando, @cilantro07, and @dedicatus —
dedicatus built and runs the test server. @hirotokagami (hiroto) works on client data, the summon
UI, and translation. Many more members help with testing, assets, and translation.
Questions for the team? Tag @Core Dev.

### Who is Freikrugel?

Frei, the pink-haired gunslinger from Phantom of the Kill — a Killer Princess, the server's helper
bot and the star of the nightly anime in #showcase. She answers questions, posts announcements,
and keeps watch over the server. Tag @Freikrugel if you have a question for her.

### Is this the full game?

Not yet. This is a test build. Core play works — see Part 3 for exactly what works, what does not
work yet, and what is in development. Some modes load forever, some shops are empty, and content
is still being restored and translated.

### How do I join the test?

Join the server at discord.gg/potk-revival, read #welcome-and-rules and pick your platform role
(PC or Android/iOS), then follow the install guide in #apk-versions for the current build.
Tester numbers grow in waves, so if a wave is full, stay in the server — the next test is
announced here first.

### How do I play?

1. Pick your platform role (PC or Android/iOS) in #welcome-and-rules.
2. Follow the install guide in #apk-versions — always use the build pinned there. Current test
   build: beta-2026-11-23 (patched APK + IPA), plus a 64-bit arm64 APK for newer devices and
   emulators like BlueStacks.
3. Testers start with a gift: 50,000,000 zenny + 10,000 princess stones.

### The APK won't install — what do I do?

- Uninstall the original PotK app first. The patched build is older than the original client, so
  Android refuses to install it over the top.
- Play Protect warning: tap More details → Install anyway. Play Protect flags any app installed
  outside the Play Store; @dedicatus confirmed there is no malware in the patched build.
- Download stuck at 0%: try the arm64 build, reinstall cleanly, then report your device + OS
  version in the issue-report forum if it still fails.

### What about iOS?

Sideload the IPA (Sideloadly from a Mac works). Free sideloading expires every 7 days — a paid
Apple Developer account ($99/year) would make installs last a year and unlock push notifications.
Tips toward it in #support are voluntary, no perks.

### Is there a PC version?

Yes! A Windows PC client (.exe) is available for download — @hirotokagami is building it. Grab
the download link in #pc-client (it's a big file, about 13 GB, via Google Drive). Two versions
are planned: one vanilla synced with mobile, and a second with rebalanced characters. Still a work
in progress, so you can also play on PC/Mac through an emulator like BlueStacks.

### Why is the game in Japanese?

It was never translated. Google Translate is your friend for now. Translation is in progress —
about 185,000 story lines done, about 170,000 to go. The next build adds an English/Japanese
choice: English UI only + the Integral Noah story at first.

### When is the next test / new build?

The current test closed Monday, Dec 7 so @dedicatus can move to a bigger server. The new build is
expected Dec 9 or Dec 10 — watch #announcements, Frei will shout it there the second it drops.
No dates are promised until a build is ready.

### Will my progress carry over?

The next test starts with a database cleanup, so expect to start fresh on the new patch. Don't get
attached to a beta account, and don't pay anyone for one.

### Is it free? Will gacha cost money?

Yes, free. Non-commercial: no cash shop, no paid access, no paywalled test slots, ever. The gacha
economy is still being decided by the team — free-only, stones earned from playing, has been
proposed, but nothing is final until the team announces it in-game and here. Chat proposals are
not promises.
Want to chip in anyway? Voluntary tips live in #support — no perks, no paywall.

### Are units being buffed or nerfed?

Discussed openly in #unit-buffs. Only changes announced through in-game news count — chat debate
is not an announcement, and nothing is decided yet.

### Will there be new characters?

On mobile, the revival restores the original game's roster from its own data — units tied to
events still being restored (like the Artemis, Dainsleif and Mai events) arrive as those events
are added. But hiroto's PC client has more planned: two versions, one vanilla synced with mobile,
and a second one with rebalanced characters — PvP nerfs and PvE buffs for old units. He's also
talked about adding One Piece characters to the PC client — one idea among others for characters
to be added. All still being worked out, nothing promised yet. You get new units by summoning:
the gacha tab has trial banners (single roll and 10-roll with princess stones), plus a mana gacha.
Character quests are on the programme for the next test.

### How do I report a bug?

Use the test form in the issue-report forum — title it "Platform – Issue" (e.g. "Android – Bulk
fusion hangs on Loading"), with your platform, build, steps, what you expected vs. what happened,
and a screenshot if you can. If you play the beta, filling out the form is required, not
optional. Check this FAQ first — if it's already listed, add your details to the existing report.

### Is this legal?

Fan preservation: we rebuild server code ourselves and don't distribute gumi assets. All assets
belong to Fuji&gumi Games. If the rights holder asks, content comes down — DM @RoyalChristFer.

**Can I share my APK?** Only in DMs with people you trust, and only if you downloaded it
yourself from the Play Store before shutdown.

### How can I help?

Test, file clear bug reports, help translate, share discord.gg/potk-revival. Tips are voluntary
personal tip jars in #support — no perks, no paywall. Nobody will ever ask you to pay for access,
a unit, or a fix.

### Where do I ask questions that are not answered here?

Ask in #general for general questions and in #testing for test-build questions. For unit, menu,
and skill background, the main PotK server's pinned messages are a useful reference — see Part 2.

---

# Part 2 — Resources

*Status: DRAFT — needs Fernando's approval before posting.*

Suggested channel: #resources. Suggested post title: "Resources — downloads, guides, and where
everything lives"

Everything a tester needs, in one place. If a link here and a pinned message disagree, the pinned
message in #apk-versions wins — builds change between tests.

## Start here

| Resource | Where it is | What it is for |
| --- | --- | --- |
| Server invite | discord.gg/potk-revival | The link to share with new testers. |
| Install guide | #apk-versions | Step-by-step install for the current patched build. Read this before asking for help. |
| Welcome & roles | #welcome-and-rules | Pick the PC or Android/iOS platform role so you see the right channels. |
| This FAQ | Part 1 of this document | First stop for new testers. |

## Downloads and code

- **GitHub organisation:** github.com/phantom-of-the-kill-revival — the project's GitHub
  organisation.
- **Downloads repository:** the organisation's downloads repository holds the v1.0 original files
  and the beta release. The beta-2026-11-23 release included potk-patched.apk and
  potk-patched.ipa; a 64-bit arm64 APK followed on 27 November.
- **PC / DMM client:** a Windows PC client (.exe) is available for download — @hirotokagami is
  building it. The download link is in #pc-client (about 13 GB, via Google Drive):
  https://drive.usercontent.google.com/download?id=1Ln21SVlRxIlrfxr8-BnQ_poiFRmWm58y&export=download&authuser=0
  The full PC client is too large for GitHub (over GitHub's 2 GB release-file limit), so it is
  distributed by Drive link instead.

*Only download builds linked from this server or the GitHub organisation above. Builds from
anywhere else are not ours and may not connect — or may not be safe.*

## Help, bugs, and testing

- **Issue-report forum (🐛 issue-report-and-test-forms):** post bugs here, titled
  "Platform – Issue", with platform, build, steps, expected vs. actual result, and a screenshot
  or recording if possible.
- **#testing:** day-to-day test discussion, questions about the current build, and re-tests after
  a fix.
- **Known issues list:** read Part 3 before reporting — it lists what is already known, so you do
  not file a duplicate.

## Translation

- **Translation forum:** translation tasks and discussion live in the translation forum /
  #translation-jp. hiroto coordinates the English text; as of 5 December about 185,000 lines were
  done and about 170,000 remained.
- **How to help:** wording and grammar passes on the English text are welcome once the handover
  file is posted — watch the translation channels for it.

## Game knowledge

- **Main PotK server pins:** don_is_plain pointed testers to the main PotK server's pinned
  messages in its general and questions channels for unit information and menu / skill resources.
  Useful background while our own guides are being built.
- **Balance discussion:** in this server, balance discussion lives in #unit-buffs. Balance
  changes, when they happen, are announced through in-game news — chat debate is not an
  announcement.
- **Freikugel: The Seventh Bullet:** the revival's own show, posted in #showcase, is community
  content, not a game guide — enjoy it, but do not cite it for game facts.

---

# Part 3 — Known issues & in development

*Status: DRAFT — needs Fernando's approval before posting.*

Suggested channel: pinned in #testing. Suggested post title: "Known issues — read before you report"

Last updated for this draft: 8 December 2026. This list reflects the beta test builds up to
beta-2026-11-23 and the arm64 build that followed. Confirm against the newest build in #testing
before posting.

## What works in the current test

- Logging in and getting past the title screen, name entry, and the opening scenes.
- Story quests end to end, including the tutorial and the summoning tutorial.
- Viewing and merging units and gear; forming parties and playing battles.
- The shop (core functions) and the gacha / summon flow.
- Daily login tab (other tabs not yet).
- Custom stamps in guild chat, and guilds — the first test guild, "Gremlin", is already founded.
- Local notifications such as AP/BP and exploration reminders on the client.

## Known issues — do not re-report, add details instead

| Issue | What you will see | Status / workaround |
| --- | --- | --- |
| Tower, Colosseum, Multiplay | Mode loads forever and never starts. | Not yet available in this test. No workaround — play other modes. |
| Account transfer | Transfer between devices/accounts does not work. | Known broken in beta. Stay on one device for the test. |
| Gacha background | Magenta / missing background behind the gacha screen. | Known — the background bundle is served separately and is being fixed. Summons still work. |
| Collab gacha bug | One collab banner can give other collabs' units. | Known — fix lands in the next build, with a separate banner per collab. |
| Special Shop | Shop is empty or shows as coming soon. | Known — not stocked in this test build. |
| Bulk fusion | Bulk fusion (一括淘汰) hangs on an infinite Loading screen. | Known. Use manual fusion one unit at a time — manual fusion works. Force-stop recovers the app if you hit the hang. |
| Downloads stuck at 0% | Download never moves on some devices. | Try the arm64 build, reinstall cleanly, then report device + OS version in the forum if it persists. |
| Mission rewards | Some mission rewards (notably mana) may not land even when a mission shows cleared. | Known from playtesting — report the specific mission if you see it. |
| Remote push notifications | No remote push from the server. | Expected — remote push needs the original publisher's server credentials. Local in-client reminders do work. |

## Not a bug — by design in the test

- **Revives:** revives in this build do not deduct as they did in the original game, and chapter
  clear stones (+5) do land. Both were confirmed repeatedly in playtesting.
- **Rarity display:** a unit's true rarity is its maximum level (3★ caps at 40, 4★ at 50, 5★ at
  60, 6★ at 70). Stars shown on some result screens can be unreliable.
- **Level-ups:** 強化 raises a unit's individual stats, not its level. Levels rise from battle EXP
  only.
- **Leader skills:** the "leader" for leader skills is your party leader, not your guild leader.
- **Title screens:** title screens are built into the app itself (image + music), not served by
  the server, so a title-screen change needs a new build. Only plain PotK title screens will be
  added to the app — collaboration titles stay archive-only, for copyright and app-size reasons.
- **Outfits:** character outfits are separate unit variants. They were never swappable in the
  original game and will not become swappable here.

## In development — announced, not in your build yet

- **Bigger test server + database cleanup.** Announced 5 December: the current test closes on
  Monday so the team can switch to a bigger server, with a database cleanup so new accounts start
  on the new patch.
- **Multi-play and guild vs guild.** Planned as headline features of the next test on the bigger
  server.
- **Character quests.** Confirmed by dedicatus on 1 December as in the programme for that week
  and the next test. Not available in the current build — asking in #general will not unlock them
  early.
- **Colosseum, exploration, and guild features.** Hoped for in the next test phase, alongside
  character stories. Treat as goals, not guarantees, until a build notes them as live.
- **Missing events.** Events testers flagged as missing (including Artemis, Dainsleif, and Mai)
  are confirmed present in the master data and will be added along with seasonal events — they are
  queued, not lost, and not yet prioritised.
- **PC client — two versions.** hiroto's PC client is available for download now (see Part 2),
  with two versions planned: one vanilla synced with mobile, and a second with rebalanced
  characters (PvP nerfs, PvE buffs for old units).
- **New characters for the PC client.** hiroto has talked about adding One Piece characters —
  one idea among others for characters to be added. All still being worked out, nothing promised
  yet.
- **JP/EN UI choice.** Planned for a later build — UI language only, not a full story translation
  switch.
- **Balance changes.** Discussed openly in #unit-buffs, but only activated changes count, and
  those are announced through in-game news.

---

# Part 4 — Roadmap

*Status: DRAFT — needs Fernando's approval before posting.*

Suggested channel: #announcements or #roadmap. Suggested post title: "Roadmap — where the revival
is, and what comes next"

This roadmap is in phases, not dates. The team is small, works in its own time, and will not
promise a date it cannot keep. A phase is done when its build is posted in #apk-versions — not
when it is discussed in chat.

## Where we are now

The revival went from a stalled project to a playable beta in November 2026. dedicatus's local
server answered the game's API calls, story quests ran end to end, and the first public test
build — beta-2026-11-23, Android and iOS — went live on 23 November, followed by a 64-bit arm64
Android build. Since then the team has been playtesting in depth, filing a concise server-side
bug list, restoring title screens, planning the gacha economy, and translating.

## Phase 1 — Close the current test (in progress)

- Close the current test, as announced on 5 December.
- Move to a bigger server and clean up the database, so new accounts start fresh on the new patch.
- Fold in the known-issues fixes that are ready — see Part 3.

## Phase 2 — Next test on the bigger server

- New build first — expected Wednesday/Thursday in the 5 December announcement. Confirm the
  actual build name and date once it is live.
- Multi-play and guild vs guild as the headline additions.
- Character quests in the test programme.
- A larger tester wave. New testers arriving from the main PotK server: start with Parts 1–3 of
  this document.
- JP/EN UI choice if it is ready in this build — it ships when it is ready, not before.
- Collab gacha fix: a separate banner per collab.
- PC client: two versions — vanilla synced with mobile, and a second with rebalanced characters.
  One Piece characters are one idea among others for characters to be added to the PC client —
  being worked out, not promised.

## Phase 3 — Content and systems catch-up

- Restore the missing events confirmed in the master data (including Artemis, Dainsleif, and Mai)
  and bring in seasonal events.
- Bring Tower, Colosseum, and exploration from "loads forever" to playable, in that order of
  priority as the server work allows.
- Finish and stock the Special Shop, fix the gacha background for good, and repair account
  transfer.
- Continue translation — about 185,000 lines done, about 170,000 to go — with community wording
  and grammar passes after the English text handover.
- Decide and announce the gacha economy as a team, through in-game news and this server. Until
  then, everything in chat is discussion, not policy.

## Phase 4 — Towards a stable release

- A production build separate from the beta database, with a clean start for everyone — beta
  accounts do not carry over.
- PC / DMM client in step with the mobile builds.
- Ongoing balance passes, announced through in-game news.

*Longer-term ideas — including community-created story content — are feasibility studies only at
this stage. They will appear here as roadmap items only if and when the team confirms they can be
built and served.*

## What will not change

- The project stays non-commercial and fan-led, and the game's assets stay the property of
  Fuji&gumi Games.
- No paid access, no paywalled test slots, and no perks for tips — ever.
- No release date will be announced until there is a build ready to back it up.

---

# Posting checklist — for Fernando only, do not post this page

1. Part 1 is DONE — posted in #faq on 8 December and pinned (message 1579942595814236171).
   If the live FAQ changes again, update this file to match.
2. Confirm the live build in #apk-versions / #testing and update any build-status lines in
   Parts 2–4 before posting them.
3. Post Part 2 to #resources and pin it.
4. Post Part 3 in #testing and pin it; link it from Part 1.
5. Post Part 4 to #announcements / #roadmap.
6. Reply to don_is_plain's DM with links to the four posts — he earned the follow-up, and his
   ping is what brings the new testers in.
