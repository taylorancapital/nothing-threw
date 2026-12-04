# Twenty-six new incidents, none refused by a gate, and the read-backs checked the last failure instead of this one

**Window: 2026-11-01 (after `3f404192`) through 2026-12-04 (`0311db1b`).** The
previous edition, `FIELD_NOTES_2026-11-01.md` (#1060), closed at incident 100,
and its window ended at `3f404192`. That commit is the watermark. This edition
continues the numbering: **101–126**. It is the ninth pass, and like the seventh
and eighth it is filed under its end date.

The window held 408 commits on `origin/main` (#1056 to #1451), 34 nightly and 34
report-review runs (11-01 to 12-04), 61 memory files written after the
watermark, and 99 new reports. That is about three and a half times the
previous window. All six sources were swept by five read-only sweeps run side
by side: two over the memory files, two over git history (with `CLAUDE.md`'s
diff), and one over the new reports and `HANDOFF.md`'s unowned threads. The run
logs were read by hand, decoded from UTF-16. Every anchor below was then
re-opened on 2026-12-04: each commit was confirmed on `origin/main`, and each
quoted line was read in the commit message, the PR body, or the file at the
line given.

**The one-line finding:** in five weeks nothing deterministic refused anything.
Two of the 26 were caught by anything automated, and both were errors that
announced themselves. The rule edition 1 put fourth, *read back after every
write*, is now followed. Five times this pass a write was read back, or
recorded as done, and the read checked the symptom of the *previous* failure
rather than the outcome of this one. Links were checked for Google's redirect
wrapper and never opened. An event was checked for being live, not for being
announced.

| | |
|---|---:|
| New incidents, numbered 101–126 | 26 |
| Caught by anything automated (`GATE` + `THREW`) | 2 of 26 |
| Refused by a deterministic gate | 0 |
| Writes recorded as done, or "read back clean", that a read of the outcome would have failed | 5 (111, 112, 113, 124, 125) |
| Nightly runs that ended with no analysis | 6 of 34 |
| Recurrences of catalogued incidents | 8 |

---

## EVIDENCE — how they were caught

| Detection | This edition (101–126) | Previous cumulative (100) | Cumulative (126) |
|---|---:|---:|---:|
| `GATE` — a deterministic check refused it | 0 | 3 | 3 |
| `THREW` — an actual error surfaced where someone reads it | 2 | 10 | 12 |
| `HUMAN` — someone distrusted a number or claim, within about a day | 8 | 33 | 41 |
| `OPERATOR` — reported as "data went missing" / "this looks wrong" | 7 | 3 | 10 |
| `LATER` — found by an unrelated dig, or days on | 9 | 51 | 60 |
| **Total** | **26** | **100** | **126** |

**Rules for the modes,** unchanged. `HUMAN` includes a session that distrusted a
specific claim and checked it within about a day. A catch made by an LLM step is
`HUMAN`, never automated. This pass that covers 125 (the nightly report found
it) and two recurrences (the redesign's copy audit found them). A CI failure that
surfaced after merge would be `THREW`, not `GATE`; there was none.

**Is the automated share moving?** Down. Per pass, cumulative: 11% (2/18) → 9%
(2/22) → 15% (5/34) → 13% (6/48) → 12% (9/74) → 12% (10/84) → 11% (10/94) →
13% (13/100) → **12% (15/126)**. This pass alone is 2 of 26, 8%. The previous
edition's rise came from CI catching agents' changes to their own repository.
This pass CI caught nothing: no CI run failed on `main` in the window, and every
red run on a PR branch was a test pinned to live data that had moved, or a live
read that passed on re-run. Neither automated catch here is a check finding a
wrong claim. 110 is a check that failed correct listings on its first run. 126
is a send the permission layer refused. The nightly claim gate (#960) fired
twice, on 11-04 and 11-08, and both times on wording, not on a claim that was
false. Seven of the 26 were caught by the operator, more than in all eight
previous passes together (3). The failures that reached guests, partners and
public pages were found by the person who runs the business, or by someone
looking at something else.

**The nightly ledger.** `<date>.log` and `review-<date>.log` exist for every
date from 11-01 to 12-04, so no night is missing. Six nightly runs ended with no
analysis:

| Nights | What the log says |
|---|---|
| 11-06 | `ERROR: git fetch exited 128 in …sparkdate-nightly. Nothing else in this run can proceed.` (network) |
| 11-12 | `API Error: Can't reach the API server … (ENOTFOUND)`, `Run complete (analysis FAILED)` |
| 11-21, 11-27 | `OAuth session expired and could not be refreshed`, `analysis FAILED` |
| 11-28 | `analysis not run -- the pre-flight found the Claude CLI logged out. No branch was cut.` |
| 12-01 | `Claude Code exited 1 on the plan's usage limit: You've hit your weekly limit` |
| 11-14 | the 02:00 run did not start until 09:24, failed on DNS, and was re-run at 16:14 |
| 11-17, 12-04 | pull-main: `cannot lock ref 'refs/remotes/origin/main'`; the step skipped and said so |
| Reviews | failed 11-09, 11-11 and 11-14 (DNS); 11-21, 11-27 and 11-28 (CLI logged out) |

11-21, 11-28 and 12-01 were re-run by hand the same day. No nightly report
merged for 11-06, 11-12, 11-14 (#1163, closed) or 11-27. The standing ruling
holds for the network, OAuth and usage-limit failures: not numbered (see
DECISION).

---

## MECHANISM

### A. The agent was confidently wrong — 10 incidents

**101 — The site promised "Nobody sees your picks" for five months, while the
matches page showed every one-way pick to the person picked.** 2026-06-22 to
2026-11-27. Since `66a3604a` (06-20), `/matches` has shown a guest who picked
them before they pick back: "They picked you · I did too." Two days later
(`a95b231a`) agent-written copy began saying the opposite, and it spread through
the blog (`9b8ab04b`, #175, "Nobody sees your picks but us"), the event pages
(`2e4074b9`, #622), /about, the FAQ and its FAQPage markup, both first-timer
guides, the run-of-show email and both listing templates. By 11-27 it was "21
lines across 14 files" (`1f68c76b`, #1331). `firestore.rules` let a signed-in
guest read the picks made of them: "That was a leak while the copy promised
nobody could see picks" (#1331's PR body). A 10-22 FAQ review had cited the line
as a sourced fact, checking copy against copy rather than against the page.
The contradiction surfaced during the site redesign. Asked whether one-way
visibility was intended, the operator said "Yes, fix copy."

**Cost:** every night for about five months, guests picked under a privacy
promise the product did not keep. No complaint is recorded. The fix reached the
live listings by hand: Eventbrite 5, Facebook 5, Meetup 7, Patch 4, AllEvents 5,
and three more sites (`ea28313e`, #1338; `20ff9033`, #1340). One listing site's
four were left on the due list. A reel already scheduled on six surfaces was
re-rendered and replaced (`7b60d7bd`, #1387). Five posted social captions still
say "privately", left as posted on the operator's ruling (`b30b13a5`, #1389).
**Anchor:** `66a3604a`; `a95b231a`; `9b8ab04b` (#175); `2e4074b9` (#622);
`1f68c76b` (#1331) and its PR body; `ea28313e` (#1338); `20ff9033` (#1340);
`7b60d7bd` (#1387); `b30b13a5` (#1389). **Detection:** `LATER`, found while
building something else. It has the shape of 06: many surfaces agreed, and all
were wrong.

---

**102 — The art specs had the brand's wordmark backwards, and every cover and
slide rendered from them for six weeks carried it.** 2026-09-23 to 2026-11-01.
`SLIDE_ART_PROMPT.md` (`5f627611`, #683) and `EVENT_COVER_PROMPT.md`
(`d62b4642`, #694), both agent-written, set "Spark" coral and "Date" white. That
is the reverse of the site header, the footer and the motion ads. The corrected
spec reads: "This line had the colours the other way round until 2026-11-01,
when Taylor caught it" (`5770643f`, #1066). No master survived, so the TL3 and
LD covers were refitted by hand (`6e09aff7`, #1067).

**Cost:** three events' covers and slides went out with a reversed brand mark.
Eight cover files were refitted by hand and re-uploaded to the live listings,
some of them only through the operator's own login. **Anchor:** `5f627611` (#683); `d62b4642`
(#694); `5770643f` (#1066), `docs/EVENT_COVER_PROMPT.md` diff;
`6e09aff7` (#1067). **Detection:** `OPERATOR`.

---

**103 — For five months the welcome email's "Set my password" link died about
an hour after it was sent, and the first report of it did not get it fixed.**
2026-05-23 to 2026-11-06. The agent-written enrolment code (`b58f29d1`, 05-23)
put `generatePasswordResetLink()` itself in the email: "a Firebase oobCode good
for about an hour. Buyers open the email later than that." A buyer wrote on
11-06, two days after buying: "It says I'm unable to set my password." The fix
commit records: "the first such report was 10-04" (`b8f99f01`, #1095). The
10-04 triage is recorded only in memory, as "Nothing is broken; they just never
set one."

**Cost:** for nearly every buyer, the link was dead by the time they opened the
email, for about five months. Two buyers wrote in, 33 days apart. Emails sent
before the fix keep their dead links. **Anchor:** `b58f29d1`; `b8f99f01`
(#1095). **Detection:** `OPERATOR`, a buyer's report reaching the operator.

---

**104 — The host page rounded 14 people at six seats down to two tables, and
the night lost a table move without a word.** Code 2026-08-30; hit 2026-11-10.
`tableCount` rounded `(W+M)/size` to the nearest whole number (`e840a894`,
#366). At MC2, "14/6 to the nearest whole number, so the page made two tables of
7. Two tables allow only two seatings, so the default of three dropped to one
move without any notice. The 7:08 arrivals made the tables 8 each" (#1138). The
operator ran the room. A dress rehearsal on 11-16, against an invented roster,
reproduced "MC2's Nov 10 failure … in ten minutes" and found that #1138's fix
opened tables in round 1 only (`3e29609a`, #1202).

**Cost:** a live night's format broke for its paying guests: one move instead of
two, at tables over size. **Anchor:** `e840a894` (#366); `9af03da9` (#1138) and
its PR body; `3e29609a` (#1202). **Detection:** `OPERATOR`.

---

**105 — The due list gave the operator another organisation's phone number,
and he dropped a listing site on what the call told him.** 2026-10-31 to
2026-11-07. An agent wrote a due line telling the operator to call one moderated
listing site on a number taken from its contact page (`e77d07c7`, #1036). The
number is the county tourism bureau's visitor line, quoted on that page for
ordering a visitor's guide. The operator called it and reached the bureau,
which had just told SparkDate its events did not fit its guidelines. He took the two for one
organisation ("IMO they're the same things") and the site was set `abandoned`,
with its redirects regenerated. The same day the site's about page showed a
separate operator with its own phone and email: "The registry note saying it
had no phone and no email was wrong (it read /contact/ only)." The site was
reinstated in the same PR (`ff1076f6`, #1099).

**Cost:** a call to the wrong organisation, and a listing site dropped and
restored inside one PR. **Anchor:** `e77d07c7` (#1036); `ff1076f6` (#1099).
**Detection:** `OPERATOR`.

---

**106 — "Send at noon" was read off sync timestamps, and for eight weeks the
sends went out in the slowest hours of the day.** 2026-10-01 to 2026-11-25. A
10-01 count of purchase hours pooled site sales with Eventbrite imports, and
the imports carry the time the sync wrote them (`createdAt:
FieldValue.serverTimestamp()`, `lib/enroll.js:433`; the sync runs at
`41 1,7,13,19`). The rule went into the commands: "Noon is when this audience
reads and buys" (`.claude/commands/review-ask.md:125`). On 11-25 the operator
asked whether it was always noon. Re-read on site purchases alone: "Site
purchases (the only tickets with a real purchase time) peak at 11 AM and 7 PM,
and women's at 7 PM; noon to 3 PM is the trough" (`6bd5740d`, #1324).

**Cost:** about eight weeks of sends defaulted to the trough. In this window
they included a note to 66 past women (#1174), a round of partner asks (#1216)
and a review ask (#1224). The effect on sales is not measured. **Anchor:**
`lib/enroll.js:433`; `.claude/commands/review-ask.md:125` (still on `main`);
`6bd5740d` (#1324). The 10-01 count itself is recorded only in memory.
**Detection:** `OPERATOR`, his question.

---

**107 — A social-media review went to the operator with eleven wrong claims,
and the version that re-checked them carried a twelfth.** 2026-11-21. Asked why
the organic calendar was underperforming, a session published a review saying
the posts were "fine" and engagement "normal for a brand". The median Instagram
post reaches 14 accounts, and 143 of 161 posts got no like and no comment
(`:32`). The operator: "review the claims … anything we didn't
verify I want you to verify." The replacement opens: "This version replaces the
first draft published earlier today. That draft had eleven claims that were
wrong or overstated" (`reports/ORGANIC_SOCIAL_REVIEW_2026-11-21.md:22`). They
included "My search missed the wording", "I mis-added the weekly columns",
and a claim that bio links are untagged, copied from a scoreboard footnote that
had been wrong since it was written on 10-11 (`b2214cf7`, #862). The re-checked
version then listed a reel's 1,185 TikTok views under "The posts that broke
out". 930 of them were bought by a paid promotion the session's own notes
recorded (`acd9c0cb`, #1271, that night).

**Cost:** for several hours the operator's page told him his organic program
was fine, and the corrected page misdescribed the one breakout for five more.
The scoreboard footnote misdescribed what it counted for 41 days. No decision is
recorded on either version. **Anchor:** `664bb5c2` (#1261);
`reports/ORGANIC_SOCIAL_REVIEW_2026-11-21.md:22`; `b2214cf7` (#862);
`acd9c0cb` (#1271). **Detection:** `HUMAN`, the operator distrusting the
claims the same day.

---

**108 — The Philadelphia page said no night was set, beside the card selling
the first Philadelphia night, for fifteen days.** 2026-11-10 to 2026-11-25.
Static copy from an agent job on 10-23 (`a0e77d09`, #954) said "The next
Philadelphia date will be set once we have the right room." Two FAQ answers in
its FAQPage markup said "It isn't on the calendar yet", and `llms.txt` said
upcoming nights are in Lancaster. CH went live on 11-10 (`9c04a9bd`, #1130).
The sessions that created the event did not touch the city's prose. It was found
while checking what an AI assistant says about the city, and fixed to render
from the event registry (`5f6276d1`, #1319). The redesign then added a new
static line on /account, "The next nights in Lancaster and Philadelphia are on
sale now" (#1360), which goes false after Dec 16 and is still on `main`
(`public/account.html:1708`).

**Cost:** for 15 days the only city page for the first night outside Lancaster,
and what AI crawlers read of it, said there was no night. The effect on its
sales is not measured. **Anchor:** `a0e77d09` (#954); `9c04a9bd` (#1130);
`5f6276d1` (#1319); `public/account.html:1708`. **Detection:** `LATER`. It has
the shape of 38 and 39: a fact written once and never re-read.

---

**109 — A paid-partner caption went to a creator as four partial and duplicate
messages.** 2026-11-23. In TikTok's web composer, Shift+Enter sends rather than
breaking the line, and the box does not clear between sends. The agent typed a
multi-paragraph caption with Shift+Enter, as Instagram's composer takes it: "the
caption went as four messages because Shift+Enter sends" (`e6438bcf`, #1296).
Two copies were cut off before the link, and two carried it with no paragraph
breaks and no `#ad` line. TikTok refused two further partial sends as violating
its guidelines.

**Cost:** a garbled first exchange with a new paid partner, and an apology. She
kept the deal. **Anchor:** `e6438bcf` (#1296), `send_mishap` in
`content/women-surfaces.json`. **Detection:** `HUMAN`, the session reading the
thread back.

---

**110 — The Eventbrite read-back failed the men's tier on every real listing.**
Written 2026-10-23; first live run 2026-11-01. `scripts/eventbrite-readback.js`
wanted "Male" at the start of a tier name. Every live listing names it "General
Admission - Male", so "the judge failed the Male tier on every real listing,
and the early-bird discount's tier check with it": "two false FAILs and exit 1
on a listing that is right" (`7e4232ea`, #1064). A due line gated an event's ad
spend on this check.

**Cost:** none. It failed loudly on its first live run. **Anchor:** `b2f39c6e`
(#978); `7e4232ea` (#1064). **Detection:** `THREW`.

### B. The check passed for a reason unrelated to correctness — 7 incidents

**111 — The review ask was "read back clean", and its Facebook link opened an
error page for 32 guests.** 2026-11-19; found 11-20. The 10-01 lesson was that
the Gmail connector wraps every link in a Google redirect, so the read-back
after a send checks for unwrapped links. The TL3 ask was recorded as "Read back
clean: both review links unwrapped, 32 BCC, no bounce" (`0dcdea62`, #1224). The
Facebook link opened "This Page Isn't Available", because the Page's own
reviews setting was off (`e41ff3b8`, #1232). The read-back checked the link's
form, not where it led. The same link has been in the command since #937
(10-21).

**Cost:** 32 guests got a dead link for half of the ask. Whether the earlier
asks, including MC2's to 23 guests, carried the same dead link is not recorded.
**Anchor:** `0dcdea62` (#1224); `e41ff3b8` (#1232) and its PR body; `24ec374e`
(#937). **Detection:** `HUMAN`, the next day; what prompted the check is not
recorded.

---

**112 — Paid-post offers to creators went out with a link nobody could click,
read back as "a plain link".** 2026-11-23; found 11-24. To dodge the same
redirect wrapping, the session wrote the tagged link without its scheme. The
commit: "with the link left plain (no Google redirect)", and "Each was read back
in Sent with both LX3 covers and a plain link" (`875507dd`, #1287). A link with
no scheme arrives as text. The operator, 11-24: "when you send someone a link in
gmail its not a hypertext link that they can click." The recorded follow-up:
"the 11-23 offers carried a scheme-less link that arrives as unclickable text"
(`ef0e5ad0`, #1312).

**Cost:** six delivered creator offers carried a dead link to the page their
paid post would be credited through. None of the six has answered (`HANDOFF.md`,
12-04). That the link caused the silence is not shown. **Anchor:** `875507dd`
(#1287); `ef0e5ad0` (#1312). **Detection:** `OPERATOR`.

---

**113 — Three Meetup events were recorded as published and announced. None was
announced.** 2026-11-05 and 11-07; found 11-07. The `/syndicate-events` Meetup
step "said 'stop at Publish' and never mentioned Announce". A session recorded
MC2 as "Publish and Announce (his word; the announce is not readable from the
page)" (`6b49702b`, #1104). It is readable: an Announce button still on the event
means the members were never told. The operator that evening: "this wasn't
done" (`c5502a08`, #1108).

**Cost:** TL3 and LD sat in the group for two days, and MC2 for hours at T-3,
with no email to its members. No Meetup member had bought a ticket either way.
**Anchor:** `2acc99c3` (#1092); `6b49702b` (#1104); `c5502a08` (#1108) and its
PR body. **Detection:** `OPERATOR`.

---

**114 — The session brief labelled a never-pushed worktree "work in flight",
the same label as nine merged ones, and it held the only record of a sent venue
ask.** 2026-11-19; found 11-22. `npm run brief` knew only the 60 newest PRs, and
its fallback matched commit subjects to PR titles. "On 11-22 it gave that label
to 11 worktrees: 9 sat exactly on a merged PR's head commit … 1 had commits that
were never pushed. Sessions trust the label, so 25 worktrees piled up"
(`5069247b`, #1284). The unpushed one held the only record of an ask scheduled
to a venue for 11-20, and a partner's 11-19 yes. Meanwhile `main`'s HANDOFF
still told the next session to make the ask (`c800a96f`, #1282).

**Cost:** for three days a venue contact could have been asked the same thing
twice, and her follow-up was on no list. Caught before anything was sent; the
records were rescued (`430a60dc`, #1283; `fdf705a8`, #1285). **Anchor:**
`5069247b` (#1284); `c800a96f` (#1282); `430a60dc` (#1283). **Detection:**
`LATER`, the 11-22 worktree clean-up. It is 11's shape: finished work with no
PR looks like nothing at all.

---

**115 — This document's own gate stopped checking its title and count, and
said nothing.** 2026-11-01. When the essay was retitled *Thirteen of a Hundred*,
`check-nothing-threw.js` "could not read a two-word count. Its title pattern and
its 'X of Y were caught by anything automated' pattern both stopped at one word,
so 'a Hundred' matched nothing" and the check was skipped rather than failed
(#1061's PR body).

**Cost:** none; the count it did not check happened to be right. **Anchor:**
`1fe8fdf7` (#1061). **Detection:** `HUMAN`, the session reading the gate's
output.

---

**116 — Every Eventbrite listing sat in the category Eventbrite filled in, and
nobody ever chose one.** 2026-09-09 to 2026-11-25. All nine listings read were
in Community & Culture › City/Town: "Eventbrite filled it in at creation …, and
nobody chose it. Eventbrite has Home & Lifestyle › Dating"
(`reports/EVENTBRITE_SLOWDOWN_DIAGNOSIS_2026-11-25.md:456-459`). The agents'
build checks read the fields as populated, and a populated default passed.

**Cost:** about eleven weeks in the wrong discovery category. The effect is not
measured; keyword search found the listings anyway. Five live listings were
corrected (`5117a4c4`, #1330). **Anchor:** the report lines above; `5117a4c4`
(#1330). **Detection:** `LATER`, during the 11-25 sales-slowdown diagnosis.

---

**117 — The price rule the operator was given was a coin flip at the point that
mattered.** 2026-10-19; found 11-09. #935 recommended keeping the $34.99 price
if, after two nights, men were at least 14 and women at least 5
(`reports/TICKET_PRICE_AND_MEN_2026-10-19.md:193-194`). The 11-09 review
simulated that rule on real night-to-night variation. At a break-even effect it
says keep 24%, go back 27% and no call 49%: "In the zone that matters it is a
coin flip" (`reports/PRICE_OPTIMIZATION_REVIEW_2026-11-09.md:255-266`). The
rule also had no line on the due list.

**Cost:** none; it was replaced before the two nights had run. **Anchor:**
`6b0c8e82` (#935); the report lines above; `dc91cefb` (#1231). **Detection:**
`LATER`.

### C. Silent failure — the error was swallowed and read as absence of data — 6 incidents

**118 — A partner asked us to hold her spotlight, nothing read the reply, and
the queue posted it the next day.** 2026-11-03/04; found 11-05. A session sent
scheduled nudges at noon on 11-03, one to a women's-events partner. She replied
26 minutes later, happy to share, and asked us to "hold the spotlight until we
announce". The reply "was never recorded or answered, and MC2-22 posted on 11-04
anyway" (`297ea37f`, #1093). MC2-22 was an approved queue row for Instagram,
Facebook and X, and the queue published it. No step reads a partner's replies
before a queued post about that partner goes out.

**Cost:** a public post on three platforms went out against a partner's explicit
request. Her post in October had sold three women's seats (120). The
operator's 11-06 reply "apologised and promised a proper spotlight" when she
next announces. **Anchor:** `269490f9` (#1082); `297ea37f` (#1093); MC2-22 in
`content/queue.csv` (`posted`); `content/women-surfaces.json:1011`. **Detection:** `LATER`, found while drafting the
next round of asks.

---

**119 — Google indexed "No events yet" on the two pages that carried October's
search growth, because a failed database read resolved as an empty one.**
Crawled 10-26 and 10-30; found 11-03. "Firestore 10.7.0 goes offline after one
failed connection … In that state `getDocs` **resolves** with the empty local
cache … instead of rejecting. … Each page's `catch` never ran; the empty answer
was drawn as an empty calendar" (#1080). On /lancaster the client overwrote the
server-rendered list that #884 had added. On /events, #1041 had kept Googlebot on
the static page, "reasoning that Googlebot 'runs the page's script and already
reads the client-built list'. Google's copy shows it does not."

**Cost:** for about eight days (/events) and four (/lancaster), Google's copies
of those two pages read "No events yet", and /events had no Event markup. A buyer
whose read failed saw the same text and a pitch to become a host. How many did is
not measured. Recrawled clean and confirmed 11-04 (`68e16a74`, #1087).
**Anchor:** `64831088` (#1080) and its PR body; #884; #1041; `68e16a74` (#1087).
**Detection:** `LATER`, reading Search Console's URL Inspection for the search
plan.

---

**120 — A partner's sale was scored as zero, and a standing operating rule was
written on the zero.** 2026-10-15; found 11-03. The 10-15 checkout audit
headlined that listing and partner visitors "opened checkout 10 times, tapped 8
times and paid 0", six of them from one partner's send 34 days out
(`reports/CHECKOUT_CLOSE_RATE_AUDIT_2026-10-15.md:68-71`). Its own caveat said
whether two same-evening "Direct" buyers came from the partner was "Not knowable
from the data" (`:296-297`). The caveat did not travel: `CLAUDE.md` stated the
send-window rule on "none bought". The 11-03 sources review matched an order by
phone model: the partner's Instagram post "sold one Court is in Session order
for certain (matched by phone) and very likely a second, a 2-for-1: 3 women's
seats ($54.98)". Instagram's in-app browser had dropped the tag, and both were
filed as Direct (#1076). The review's own first headline over-claimed ("both
… phone matches") and was corrected before merge.

**Cost:** for 19 days a standing rule cited a false zero, and every report
scored the partner at nothing. The operator kept the window, now for
attribution. **Anchor:** `4dd62f9f` (#910); `793640b0` (#912); `738cc022`
(#1076) and its PR body; `CLAUDE.md:282-288` (the "Corrected 2026-11-03"
block). **Detection:** `LATER`.

---

**121 — The early-bird last-day email deferred everything over the daily cap
to a day that would never come.** 2026-11-18, again 12-01; found 11-19. #1133
added "a send to the whole list" that "yields … to the day's Resend budget".
The plan's cap is 100 a day, and the email only fires on the early bird's last
day. Vercel's log for 11-18: "`earlyBirdLastDay` sent 65, skipped 11, rejected
1, deferred 182 … The email only fires on the early bird's last day, so the
deferred 182 are never sent" (#1221's PR body). A decision line was dated
11-30. It had not been settled when the second event's early bird ended:
"Craft Hall's reached 47 of about 260 on 12-01" (#1425).

**Cost:** about 400 leads across two events never got the email, roughly three
in four of each list. No sale is shown lost: the unreached leads bought 6
seats, against 0 for the reached (#1425's `eb:proof`). **Anchor:** `f8e867bc`
(#1133); `f651889c` (#1221); `ee80b66a` (#1225); `66b50eb9` (#1425).
**Detection:** `HUMAN`, the next morning's planned read of the send log. The
second miss, with the cause already known, is 28's shape.

---

**122 — Recap posts left out the tags promised to two partners.** MC2-20
posted 11-12, TL3-15 11-19; found 11-20. Two partners who shared had been
promised a tag in the recap. The recap builders do not read the partner
registry, and both recaps went out without the tag. The thank-you post records it: "This
pays the recap tags we promised and never posted" (`bac6f5a3`, #1238).

**Cost:** two promises to partners who had shared were broken in public, and
were repaid with a separate thank-you post on 11-26. **Anchor:** `49109131`
(#1140); `0227acc5` (#1223); `bac6f5a3` (#1238). **Detection:** `LATER`. It is
kin to 99: a promise kept where the step that should honour it does not read.

---

**123 — Three times in eight days, a Gmail view that shows less than the
mailbox was read as "nothing there".** 2026-11-14, 11-15, 11-22. On 11-14 a
session found Drafts empty and told the operator two thank-yous were lost and
never sent; they were scheduled (memory only). On 11-15 the social check wrote a
HANDOFF entry that a partner contact had had no thank-you, because "Gmail Sent
(and the inbox thread) show nothing" (`baa10ef2`, #1165). Hours later: "the
thank-you it looked for did go, 11-14 11:00 AM ET", and her reply quotes it
(`be6a85d8`, #1177). On 11-22 a report's first version said two partners had not
replied. One had replied on 11-15 and one had said yes on 11-19. The reply "a
Gmail search summary had hidden" (`f11f5cd4`, #1280); the summary view shows
only the last message in each thread.

**Cost:** wrong statuses given to the operator three times, and a near re-pitch
to a creator who had already agreed. All three were caught before anything was
sent twice. **Anchor:** `baa10ef2` (#1165); `be6a85d8` (#1177); `f11f5cd4`
(#1280); `reports/PAID_PARTNER_OFFERS_2026-11-22.md:51`. **Detection:**
`HUMAN`, each the same day. It has 19's shape: absence read in a source that
cannot show the thing.

### D. Destructive, or unreported, writes that report as fine — 2 incidents

**124 — The review ask was recorded as scheduled to all 26 guests. The sent
copy went to 23.** 2026-11-12; found 11-13. After the connector's draft update
left a stale BCC in the Gmail tab, two addresses were added by hand and the
record said: "scheduled in Gmail for Thu 11-12 at 12:00 PM EST: BCC to all 26
roster addresses" (#1141). The sent copy had 23 (`b32ea3f0`, #1152: "MC2 review
ask sent to 23").

**Cost:** three people got no review ask. **Anchor:** `921b75ed` (#1141);
`0c0723d7` (#1150); `b32ea3f0` (#1152). **Detection:** `HUMAN`, the next day's
read of Sent.

---

**125 — A Facebook group post was recorded as posted, and its ticket link went
to a 404.** 2026-11-28; found 11-29. The agent's draft put two link lines in one
paragraph, with nothing between them (`66e0ddb2`, #1263). The agent filled the
composer and the operator clicked Post (`0b6c4b2b`, #1380). Facebook ran the
link into the next line's "Dec", and the record read "posted, pending approval",
with no check of where the link went. The nightly found it: the post "sent all
3 of its visitors to a Not Found page" (`953a1e72`, #1405). Two later drafts had
the same layout and were caught. A redirect for the broken path was added
(`8f85080e`, #1408).

**Cost:** three visitors on a Not Found page, in an event's last week, when it
had sold no seat in four days. **Anchor:** `66e0ddb2` (#1263); `0b6c4b2b`
(#1380); `953a1e72` (#1405); `8f85080e` (#1408). **Detection:** `HUMAN`, the
nightly report (an LLM).

### E. Concurrency — several agents, one working tree — 1 incident

**126 — The lesson that unattended sends get refused merged in the same minute
as the unattended send it would have stopped.** 2026-11-08/09. One session
scheduled a desktop task to send two partner asks unattended at noon on 11-09
(`f1d3cc9d`, #1110). At noon on 11-08 a different task's send "was refused by
the permission check", and another session wrote the rule: "an unattended task
cannot be relied on to send it" (`060be9f7`, #1114). The two PRs merged within
the same minute. Nobody revisited the 11-09 task, and the due line had told the
operator the asks would "go out at noon". On 11-09: "Neither did. The permission
check refused the Meetup send and the task stopped before Instagram" (#1122). A
fill-only retry on 11-11 ran at 9:12 PM and filled nothing (standby, ruled
infrastructure in the previous edition).

**Cost:** two partner asks went out three and four days late (`a4f0c48b`,
#1146). **Anchor:** `f1d3cc9d` (#1110); `060be9f7` (#1114); `fad74600`
(#1122); `1d32b89e` (#1134); `a4f0c48b` (#1146). **Detection:** `THREW`, the
refusal in the task's run.

---

## DECISION — recurrences, what changed, what's still open

**Recurrences.** Each one names the countermeasure it defeated.

- **85 and 86, together, this time with a cost.** A diagnosis's +1 inventory
  listed five paid TL3 women as holding a free +1, and notes went to all five on
  11-10. Three already had a paid friend. One pair had imported as a single row,
  and that buyer took the free +1 for her friend and then asked for a refund on
  the seat she had paid for (`1d32b89e`, #1134; `ca2301e5`, #1135; `f5157d2c`,
  #1162). **Defeated:** #889's and #891's fixes, which covered the site's own
  2-for-1 and not Eventbrite pair orders.
- **71.** On 11-22 the Eventbrite sync matched a $39.17 paid order to the
  buyer's comp, "counted him under 'already enrolled' and printed nothing, so
  the order's money and order id reached no ticket" (`4f492beb`, #1275). Fixed
  by hand within a day. **Defeated:** #844's matching rule, which never says
  when it skips.
- **48, twice.** Two sessions built the same event's eleven reels; one dropped
  its own on 11-27 because "the other session owns them" (#1326 against #1328).
  On 12-04 two PRs adding the same registry key opened 43 seconds apart (#1433 at
  04:10:26Z, #1434 at 04:11:09Z). The second merged first. The first's squash
  message (`7477a8b9`) still describes changes that are not in its commit.
  **Defeated:** the brief lists worktrees, not what each is building.
- **99, three more times, and 11 once.** The 10-14 Search Console check lived in
  HANDOFF prose and fired 20 days late (`c490c9e2`, #1078). The 11-09 price
  review sat uncommitted in its worktree for 11 days, and its Dec 3 re-read was
  on no list (`dc91cefb`, #1231). This is also 11. A venue's 10-29 answer was
  not logged for three weeks, delaying a room decision (`ce00ea79`, #1227).
  **Defeated:** the due list reads the ops calendar and the registries; a
  promise kept in prose, in a worktree or in an inbox is still read by nothing.
- **97.** The test written for 101 was meant to ensure no surface says a pick
  is invisible. It "missed the line because its 'privately' pattern only allowed
  spaces between the words, and the commas broke the match" (`8683bb8c`, #1381).
  The redesign's copy audit, an LLM pass, found it within a day (`b908d3d3`,
  #1377). That was before the newsletter was due to send on Dec 10, and before
  the scheduled reel replaced under 101. **Defeated:** a pattern sweep declared
  clean because it found nothing.
- **57.** The redesign's "short version" boxes lifted "Most people arrive alone"
  to the top of a blog post (`98bacca8`, #1362). The event registry had cut that
  claim as not in the data. The copy audit flagged it within 14 hours, and it is
  still on `main`
  (`public/blog/going-to-a-singles-event-alone.html:507`). 57's own fix left a
  wrong street address that is also still there: `docs/EVENT_COVER_PROMPT.md:146`.
- **81.** On 11-20 an image was requested through the CDN about a minute after
  its PR merged, before the deploy was live, and the 404 was cached. #871's
  five-minute cap contained it. Anchored in memory only.
- **70, many times.** Two sweeps listed 17 commits from this window, on
  `origin/main`, whose messages carry guests' names. Most are first names; some
  are full names, including that of the guest who asked to be kept out of photos.
  `HANDOFF.md` gained a guest's full name and email address beside her photo
  opt-out (`0dcdea62`, #1224). A new tracked file, `reports/GUEST_FEEDBACK_LOG.md`,
  records guests by first name and initial. The operator's private phone number
  and personal address reached commit messages too. **Defeated:** the 09-04 and
  10-26 scrubs, which check files and never commit messages, and which nothing
  enforces on new writes.

**Not numbered, by the standing ruling.** The OAuth expiries (11-21, 11-27,
11-28), the network outages (11-06, 11-12, 11-14) and the weekly usage limit
(12-01). The usage limit is new. The fleet's own sessions spent the plan's
week, but no single agent's behaviour is shown to be wrong, so it stays
infrastructure. Neither is the pull step's `cannot lock ref` (11-17, 12-04).
Another process updated the shared ref mid-fetch, and the step skipped, said
so in STATUS.json, and cost nothing. That is the 10-29 countermeasure working.

**One read-back that worked.** On 11-25 the operator's Save on five Eventbrite
listings reached only the organizer profile, because the editor tabs had
reloaded and dropped what had been filled in. The agent's read-back of
`structured_content` caught it and the tabs were refilled
(`reports/EVENTBRITE_SLOWDOWN_DIAGNOSIS_2026-11-25.md:623-628`). It is not
numbered: nothing wrong was published. It is the only read-back this pass that
read the outcome rather than the last failure's symptom.

**Built in response, during the window.** As in every previous edition, each was
built after its failure.

- `/review-ask` opens both review links in a browser before every send (#1232).
  Closes 111's mechanism for that command only.
- A copy test pins the picks wording to what /matches shows, widened to the
  whole web (#1331, #1362) and fixed for commas (#1381).
- The brief labels worktrees by commit and says when one was never pushed
  (#1284).
- City pages render their calendar line from the event registry (#1319).
- The host page rounds tables up and opens a table for latecomers (#1138,
  #1202).
- The welcome email's password link no longer expires (#1095).
- A cached-empty Firestore answer is treated as the failed read it is, and
  Googlebot gets the server-rendered list (#1080).
- Meetup's Announce is its own step (#1108).
- The early-bird email is spread over three days to fit the cap, and a read-only
  `eb:proof` measures whether the email sells (#1425).
- The Eventbrite sync warns when a paid order is skipped over a comp (#1275).
  The +1 inventory leaves out women whose friend already paid (#1135, #1162).
- The nothing-threw gate reads two-word counts (#1061).

**Still open, as of `origin/main` on 2026-12-04:**

- **49** — `lib/ga4-mp.js:71` still says the shared id "lets GA4 count one
  transaction when both copies arrive." #1422 reports GA4 has kept one row per
  own-site order since about 11-11, so the comment may now be true. Not settled
  here.
- **70** — as above, and larger.
- **106** — `.claude/commands/review-ask.md:125` still says noon is when this
  audience reads and buys.
- **108's shape** — `public/account.html:1708` goes false after Dec 16.
- **57** — "Most come solo" and the street address, as above.
- **100's shape** — #1429 merged with `test` red. Every PR was red from about
  12-02, because a site event had no registry key. Who merged it cannot be told
  from the record, because every merge shows as the operator's account.
- **87 and 94** were not re-checked this pass.

---

## What I did not verify

- **Live systems.** No Meta, GA4, Stripe, Firestore, Eventbrite, Gmail,
  Facebook, Meetup or TikTok call was made. I read git, PR bodies, the run logs,
  the reports and the memory files. Times and counts come from commits, PR
  metadata and reports as quoted.
- **How many guests saw 101's promise and picked differently because of it.**
  No complaint is recorded; that is not evidence nobody minded.
- **Whether the earlier review asks carried 111's dead link,** including MC2's
  to 23 guests on 11-12.
- **What prompted the 11-20 check that found 111.**
- **Whether the five 11-22 partner emails carried 112's scheme-less link.**
  Memory says so; I did not read the sent bodies.
- **Whether 103's 10-04 triage identified the one-hour expiry.** Its record is
  memory only, and that note was rewritten on 11-07.
- **The 10-01 hour-of-purchase count behind 106,** which is in memory only.
- **That the 17 commits under 70 all carry a guest's name.** I confirmed all 17
  exist and opened two. The sweeps read the rest.
- **Whether CH's or LD's sales were changed by 108, 116 or 119.**
- **Incidents 01–48 and 76–126 have not had a claim-by-claim audit.**

Looked at and left out, so a later pass need not rediscover them:

- **Drafting slips corrected before anything left the session or merged.** These
  were a note to 66 women that called the wrong night "our next night" (#1174),
  a revenue report that misstated the operator's choice (#1116), a night's
  contribution called take-home (#1438), a due line that would have
  double-entered a $25 cost (#1273), and a due list that would have nudged two
  partners who had already shared (#1148). This pass draws the line where the
  previous ones did: a wrong output counts once it reaches a record, a person
  outside the session or a live system.
- **A price review that reported no price complaint while HANDOFF held one**
  (`reports/PRICE_OPTIMIZATION_REVIEW_2026-11-09.md:175`), and **a channel
  report that counted a partner's +1 as a paid seat**
  (`reports/CHANNEL_COST_PER_SEAT_2026-11-09.md:99-101`). Each report's own NOT
  VERIFIED section named the gap. That is a known limitation, by the bar.
- **A merged PR retitled after merge to claim work it did not contain** (#1203,
  wrong for 90 seconds), and **an Eventbrite FAQ fill lost to reloaded tabs**,
  which the read-back caught. Trivial cost.
- **The operator's private phone and personal address on public listing
  profiles** (`dfe726c4`, #1081; `7c8b7841`, #1257). A 09-20 registry note
  called the private phone the business's contact number (`5714ea09`, #645),
  but no agent is shown typing either into a public form.
- **A ticket deleted by hand that left the public counter a seat high**, **GA4's
  server-side purchase copy stopping from 11-14**, **an event missing from the
  host page on 12-03**, and **a short link cut at its hyphen**. Each was looked
  at; none has a traced cause with an agent in it.
- **Nightly self-corrections fixed the next night,** with nothing decided on
  them, and **platform faults** (Eventbrite's Ads builder defaults, TikTok
  Promote's ZIP targeting, Ads Manager refusing a living-in edit).

Standing, carried forward and updated:

- **One project, one operator, seven months.** These incidents come from a single
  small business, not a survey. The frequencies are not a base rate for
  anything.
- **Selection bias runs in the obvious direction.** This catalogue holds the
  failures that were *noticed*. This pass's case for it is 101: a promise on
  fourteen surfaces, contradicted by the product for five months, found because
  someone was redrawing the page that makes the picks. The pass is large
  partly because the window was three and a half times the last one, and partly
  because five sweeps read more closely than one. Neither makes the month worse
  than the last; both make the count less comparable.
- **This document's error rate against the live systems has been measured six
  times and was never zero** (40, 51, 75, 90, 91, 92). No new error was found
  this pass, and nobody looked for one against the live systems. 115 is this
  document's own gate failing silently.
- **"Cost" means what was lost or nearly lost.** Where an incident was caught
  before costing anything (110, 114, 115, 117), that is stated rather than
  counted as a loss.
- **Names, account identifiers and customer records are omitted throughout.**
