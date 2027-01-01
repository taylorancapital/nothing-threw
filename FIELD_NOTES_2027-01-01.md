# Fourteen new incidents, one caught by a machine, and three that the test suite had passed

**Window: 2026-12-04 (after `0311db1b`) through 2026-12-31 (`e981a6b6`), written
2027-01-01.** The previous edition, `FIELD_NOTES_2026-12-04.md`, closed at
incident 126, and its window ended at `0311db1b`. That commit is the watermark.
This edition continues the numbering: **127–140**. It is the tenth pass.

The window held 399 commits on `origin/main` (to #1860), 28 nightly and 28
report-review runs (12-05 to 01-01), 42 memory files changed after the
watermark, 67 new files under `reports/`, and 28 commits to `CLAUDE.md`. One
session read all of it, with no parallel sweeps. Commit messages up to
`d89ef70c` (12-10) were read in full. After that, subjects were read in full and
bodies were searched for the words failures are written in, and the matches were
opened. That is a thinner read than the last pass, and the lower count should be
taken with that in mind.

**The one-line finding:** a green test run vouched for three of the fourteen.
One suite passed only because the CI file supplied a secret the tests should
have set (130). One pair of tests had the wrong countdown written in as the right
answer (131). Two pull requests were each green alone and red together (140).
Six more failures were swallowed: a write that did not save, a timer that did
not fire, a variable reset after it was filled. No gate refused anything.

| | |
|---|---:|
| New incidents, numbered 127–140 | 14 |
| Caught by anything automated (`GATE` + `THREW`) | 1 of 14 |
| Refused by a deterministic gate | 0 |
| Incidents a green test run had passed | 3 (130, 131, 140) |
| Nightly runs that ended with no analysis on the first attempt | 5 of 28 |
| Recurrences of catalogued incidents | 8 entries, 11 numbers |

---

## EVIDENCE — how they were caught

| Detection | This edition (127–140) | Previous cumulative (126) | Cumulative (140) |
|---|---:|---:|---:|
| `GATE` — a deterministic check refused it | 0 | 3 | 3 |
| `THREW` — an actual error surfaced where someone reads it | 1 | 12 | 13 |
| `HUMAN` — someone distrusted a number or claim, within about a day | 5 | 41 | 46 |
| `OPERATOR` — reported as "data went missing" / "this looks wrong" | 4 | 10 | 14 |
| `LATER` — found by an unrelated dig, or days on | 4 | 60 | 64 |
| **Total** | **14** | **126** | **140** |

**Rules for the modes,** unchanged. `HUMAN` includes a session that distrusted a
specific claim and checked it within about a day. A catch made by an LLM step is
`HUMAN`, never automated. 140 is `THREW`, not `GATE`: the test failed after both
changes had merged, on other people's pull requests.

**Is the automated share moving?** No. Per pass, cumulative: 11% (2/18) → 9%
(2/22) → 15% (5/34) → 13% (6/48) → 12% (9/74) → 12% (10/84) → 11% (10/94) →
13% (13/100) → 12% (15/126) → **11% (16/140)**. This pass alone is 1 of 14, 7%.
The one automated catch is the test suite catching agents' changes to their own
repository, as in the eighth pass. Nothing automated caught a failure that
reached a guest, a venue or a public page. The operator found four, one of them
because a venue told him.

**A correction to the last edition.** It said "no CI run failed on `main` in the
window". That was true and meant nothing: the test suite has not run on `main` since
2026-10-15 (`.github/workflows/test.yml`), so it could not have failed there. No
count changes.

**The nightly ledger.** `<date>.log` and `review-<date>.log` exist for every date
from 12-05 to 01-01, so no night is missing. Five nightly runs ended with no
analysis on the first attempt:

| Nights | What happened |
|---|---|
| 12-08 | the plan's usage limit: "You've hit your weekly limit". Re-run by hand the same day (#1489) |
| 12-14 | `fetch-ga4-tables.js exited -1073740791`; the analysis was skipped, and the log still ends "Run complete". No report |
| 12-20 | network: `git fetch` exited 128. No report |
| 12-27 | the CLI's login had expired; neither the analysis nor the review ran. No report |
| 12-30 | DNS failure at 08:40, then re-run; the report's PR (#1853) opened at 09:40. That morning's review failed at 08:43 |

By the standing ruling these are infrastructure and are not numbered. The
nightly claim gate fired once, on 12-07, on wording and not on a false claim.

---

## MECHANISM

### A. The agent was confidently wrong — 3 incidents

**127 — Every event cover and video ad was rendered soft, and the operator saw
it before any check did.** Motion renderer since 2026-09-28 (`2476a8ad`), cover
renderer since 2026-11-10 (`9c04a9bd`); found 12-09. Covers were "rendered at 1x
and written by Chrome as JPEG quality 90 with 4:2:0 chroma, which stores colour
at half resolution: the coral eyebrow and logo washed to pink and white headlines
grew blue and orange fringes" (`1a255dd3`, #1504). The ads had the same fault.
The operator called them "fuzzy around the letters" (`ec13a89c`, #1505). Measured
against a clean render of one frame, the live ad scored 26.5 dB and the new
render 35.1 dB. The existing checks looked at layout, words and photos, never at
whether the finished file was sharp.

**Cost:** about ten weeks of paid ads and four of covers went out with soft
lettering. Covers were replaced by hand on 32 live listings across eight sites,
and the Eventbrite ones were left to the operator. The effect on sales is not
measured. **Anchor:** `2476a8ad`; `9c04a9bd`; `1a255dd3` (#1504) and its PR body;
`ec13a89c` (#1505); `dd5660d0` (#1508). **Detection:** `OPERATOR`.

---

**128 — A review of the business's own sales copy quoted two-month-old reports
instead of the live listings, and three of its findings were wrong.** 2026-12-08.
The report said the listings contradicted each other on who can see a guest's
picks, that the titles should change, and that the FAQ was missing. The operator:
"I'm pretty sure I corrected this on the syndicated listings". He had. "The first
version took three findings about SparkDate's own copy from listing-copy reports
written in October and November, not from the live listings" (`b672438b`, #1493).
Read live, the picks line had been right on all five upcoming Eventbrite pages
since 11-27. The title format was a deliberate choice, and the FAQ had eight
questions.

**Cost:** the operator was handed three false findings, one about a fix he had
already ordered. They were corrected before the report merged, and nothing live
was changed on them. **Anchor:** `b672438b` (#1493) and its PR body.
**Detection:** `HUMAN`, the operator distrusting the claim the same day.

---

**129 — A public comment told a venue's followers there would be eggnog. There
was none, and the venue asked whether we use AI.** 2026-12-22. An agent-drafted
comment on a partner venue's holiday-hours post said "either way there's eggnog
waiting". The post said nothing about eggnog. The venue's contact asked the
operator whether AI was writing the comments, then added: "I don't mind the
comments I just want to make sure they are correct" (#1761's PR body). Working
from the first half of that, a session took the venue off the comment list
(`5cf76607`, #1760). Eight minutes later another PR put it back, because #1760
had acted "on a misreading" (`32c53c33`, #1761). The operator had approved the
comment's text. Approval is a check on tone, and it does not catch a fact the
approver has no reason to doubt.

**Cost:** a false statement about a partner's business, on its own page, and a
partner wondering whether it was talking to a bot. The comment was edited.
**Anchor:** `5cf76607` (#1760); `32c53c33` (#1761) and its PR body, which also
says "No code catches it". **Detection:** `OPERATOR`, told by the venue.

### B. The check passed for a reason unrelated to correctness — 2 incidents

**130 — The email tests passed in CI because the CI file supplied the secret the
tests forgot to set.** 2026-10-31 to 2026-12-08. A test helper set
`UNSUBSCRIBE_SECRET` once, when it was first loaded (`ebafa37a`, #953). From
10-31 test files shared a worker (`3f404192`, #1054) and the environment was
reset after each, so "only the first cron file on a worker saw the secret". "12
to 25 cron tests failed whenever the shell lacked the secret. CI hid it because
test.yml sets UNSUBSCRIBE_SECRET" (`6af88aa3`, #1495). With the old helper and
the secret taken out of CI, 19 tests fail.

**Cost:** none shown. For 38 days CI and a local run could give different answers
on the same code. **Anchor:** `ebafa37a` (#953); `3f404192` (#1054); `6af88aa3`
(#1495). **Detection:** `LATER`; what prompted the look is not recorded.

---

**131 — On the morning of an event the site said "Tomorrow", and two tests said
that was right.** Code since 2026-06-04; found 2026-12-26. The countdown rounded
hours up to days. "On the morning of a 6:30 PM night they said 'Tomorrow', and on
earlier mornings and afternoons they read one day too many" (`8869cf54`, #1820).
It was on the landing page, the homepage and the event card in emails. "Two
next-event tests had pinned the old counts (Oct 18 and Oct 29 to Nov 10 are 23 and
12 days, not 24 and 13)." The expected values agreed with the code and not with a
calendar.

**Cost:** for about 205 days, guests who looked on the day of a night were told it
was the next day. Whether anyone missed one is not known. **Anchor:** `ce394a16`;
`c0194876`; `10b52ba6`; `8869cf54` (#1820). **Detection:** `LATER`.

### C. Silent failure — the error was swallowed and read as absence of data — 6 incidents

**132 — On a phone that could not save, the host's page un-seated the whole room
at the next tap, and said nothing.** Code since 2026-09-01; hit 2026-12-02;
reported 12-06. The page cleared the seating and the clock on every tap and read
them back from the phone's storage, "and a failed write was swallowed. On a phone
that cannot save, the room un-seated itself at the next tap" (`ed7f60b1`, #1471).
At the 12-02 night the hostess's page froze and lost its place. "Nothing anywhere
had recorded it" (#1471's PR body). The fault was reproduced in a test and in a
browser. Whether her phone was in that state was not established, and the freeze
was "not pinned down".

**Cost:** a hostess lost her place while running a live, paid night. **Anchor:**
`ded29c1d` (#379); `1638d701`; `ed7f60b1` (#1471) and its PR body. **Detection:**
`OPERATOR`, four days later.

---

**133 — A session promised two posts for noon on a timer that died with no
message.** 2026-12-09. Just after midnight a session told the operator that two
one-week reminders would go out at noon, and started a twelve-hour background
sleep to do it. "The in-session timer was killed before it fired" (`630041a3`,
#1512). The sleep exited with code 4, and nothing reads that code. At 7 PM the
operator asked.

**Cost:** two reminders went out seven hours late, and only because he asked.
**Anchor:** `630041a3` (#1512); the exit code and the promise are in memory only.
**Detection:** `OPERATOR`.

---

**134 — The first tap on "Get Tickets" left the ad landing page instead of
opening the form, for 73 days.** 2026-10-14 to 2026-12-26. To save a second, the
page began carrying its event inside itself (`95dd37be`, #890). That event was
applied early in the script, and an older line further down then ran `var coEvent =
null` (`2af52ea8`, #419). "The embedded event was wiped by a later 'var coEvent =
null', so it left for /events instead of opening the form" (`e8dd277d`, #1821).
The fallback, a link to the events page, worked, so nothing looked broken. Choosing
a date or city first repaired it. Every paid ad lands on this page.

**Cost:** for 73 days, the main button on the page the ads pay for took buyers
one step further from paying. The number of sales lost is not measured.
**Anchor:** `2af52ea8` (#419); `95dd37be` (#890); `e8dd277d` (#1821).
**Detection:** `LATER`, while rebuilding that page's first screen.

---

**135 — The card that asks the host for the door count appeared only after the
night was over.** 2026-10-18 to 2026-12-16. The "End of night" card was set to
show at the last 1-on-1 round. "The default plan is 111 minutes, so a night ending
on time never reached it" (`bf25c7fe`, #1675). The card was added to get a counted
room instead of an estimate (`63709d55`, #929).

**Cost:** a night that ended on time was never asked for its count. One recent
night's count is blank; whether this is why was not established. **Anchor:**
`63709d55` (#929); `bf25c7fe` (#1675). **Detection:** `LATER`.

---

**136 — The ignore file dropped a new folder from its own pull request, and the
PR merged without it.** 2026-12-09. `content/` is ignored by default, with
exceptions by name. #1518 (`e66a0565`) added a weekly chain that writes to
`content/trends/`, without the exception, "so #1518's README never reached git and
the Monday task could not have committed its file" (`7c5a6bc8`, #1520). Git does
not warn about a file it is told to ignore.

**Cost:** none. It was found 19 minutes after the merge, when the first list was
committed. **Anchor:** `e66a0565` (#1518); `7c5a6bc8` (#1520). **Detection:**
`HUMAN`, the session committing the next file.

---

**137 — The script that scores posts printed empty tables when it was refused,
the same as if nothing had been posted.** Written 2026-12-09; first scheduled run
12-14. `trend-results` "used to swallow those errors and print empty tables"
(`3f5776f1`, #1626): the key it wanted was not on the machine, and the one that
was lacked permission. Underneath was a second gap. Posts scheduled by hand had no
recorded id, so the script "had nothing to read for them (W50 read 0 of 7 rows)"
(`cf190d39`, #1630).

**Cost:** the first week's results went unread, and the operator had to create a
new key. 107 post ids on 56 rows were filled in afterwards. **Anchor:** `3f5776f1`
(#1626); `cf190d39` (#1630); `b82ca4c5` (#1629). **Detection:** `HUMAN`, the day
of its first scheduled run. It is 119's shape: a refused read drawn as an empty
one.

### D. Destructive, or unreported, writes that report as fine — 1 incident

**138 — A click meant to like a partner's video took our like off it.**
2026-12-08. TikTok's like button toggles, and an earlier session had already liked
the post. "One blind click took our like off a video" (`8e29900c`, #1488). Two
days earlier, text typed while the comment box was not focused went to the page
as shortcuts, "and L liked the video" (`f6c32937`, #1477).

**Cost:** trivial. The like was restored and read back. It is here for its shape:
the same click does or undoes the thing depending on a state nobody read.
**Anchor:** `f6c32937` (#1477); `8e29900c` (#1488). **Detection:** `HUMAN`, the
session reading the count after the click.

### E. Concurrency — several agents, one working tree — 2 incidents

**139 — A session drafted nine messages for approval, and eight had already been
sent or scheduled by other sessions.** 2026-12-09. A new process picks the next
outreach steps when a night needs more women. Its first run proposed nine, and the
operator approved all nine. On opening each thread to send, one night's five "were
already scheduled", and three creators on the other "were nudged 12-05 in their
11-23 threads" (`848d45b9`, #1542). The session that nudged them had not written it
to the registry the new process reads.

**Cost:** the operator reviewed eight messages that did not need him. Nothing was
sent twice. Only the habit of opening the thread stood between eight recipients and
a duplicate. **Anchor:** `848d45b9` (#1542). **Detection:** `HUMAN`. It is kin to
114: work done and recorded where the next reader does not look.

---

**140 — Two pull requests, each green, merged two seconds apart and left `main`
failing.** 2026-12-14, 20:11:53 and 20:11:55 ET. One made every short link exist
twice (`d9ea6685`, #1637). The other added 22 short links the old way (`dcfc6abc`,
#1638). Each had passed against a `main` without the other. Together they failed:
"304 twins for 326 redirects" (`4bcc46bd`, #1643). The suite stopped running on
`main` on 2026-10-15 to save CI minutes, for a reason written in the workflow file:
merges come "from a PR that already passed this suite, so the push run only repeated
it". This is the case where it does not. `main` itself reported nothing, and the
failure appeared as four red runs on three unrelated branches.

**Cost:** seven minutes of a broken `main` and four red runs on other sessions'
work. No live link broke. **Anchor:** `d9ea6685` (#1637); `dcfc6abc` (#1638);
`4bcc46bd` (#1643). **Detection:** `THREW`.

---

## DECISION — recurrences, what changed, what's still open

**Recurrences.** Each one names the countermeasure it defeated, where there was
one.

- **70, again.** At least 11 commits in the window name a guest in the message,
  most by first name. **Defeated:** the scrubs, which check files and never commit
  messages. Nothing enforces this on new writes.
- **108, for a second city.** When the first Harrisburg night went on sale on
  12-21, that city's page still said "coming soon" and `llms.txt` said there were
  no nights. It stayed that way until 12-27 (`f3a2b3b7`, #1831). **Defeated:**
  #1319, which made the Philadelphia page follow the event registry and left
  Harrisburg's as typed prose.
- **57.** "Most people do", on coming alone, was still live in the FAQ of all five
  Eventbrite listings, and like claims were on the blog, until 12-08 (`9b05d84c`,
  #1500). **Defeated:** the registry cut, which nobody carried to the listings.
- **101.** One listing site went on telling guests that nobody else sees their
  picks until 12-26 (`3581be20`, #1810), 29 days after the fix. It was on the due
  list throughout, so this one was known and slow, not hidden.
- **97.** A 12-06 sweep for a name that should not be public was called complete
  and had missed a listing site, found 12-09 (`12345988`, #1510).
- **11 and 114, together.** The daily publisher records its posts in a pull
  request. While those sat unmerged, the next run saw the same posts as not done.
  On 12-14 its log called one missed that was live, and corrected it a minute later.
- **110.** The Eventbrite fact check "failed 4 of 6 CI runs on 12-23 on listings
  that were right" (`2e8ad6aa`, #1776). **Defeated:** nothing; 110's fix was to
  another script.
- **71, 85 and 86.** A two-seat Eventbrite order was imported as one ticket
  (#1467), and put right the next day.

**Not numbered, by the standing ruling.** The five nights in the ledger. The
12-14 one deserves a note: the pull crashed, the analysis was skipped, and the log
ends "Run complete".

**One read-back that worked.** On 12-05 a form tool answered "Selected" for an
Eventbrite ticket setting and had changed nothing. The agent read the field back,
saw the old value, and set it another way (`f72ecd5c`, #1463). Nothing wrong was
published.

**Built in response, during the window.** As in every previous edition, each was
built after its failure.

- The host page keeps the night in memory when the phone cannot save, says so in
  coral, and reports its own errors to a log (#1471).
- Covers and ads render at twice the size, and the cover script refuses a photo
  enlarged past 1.2 times its own pixels (#1504, #1505).
- CI no longer supplies the secret, so a test that needs it must set it (#1495).
- The trend script exits with an error when every read is refused (#1626), and
  matches posts to their ids (#1630).
- The outreach process opens every thread before it drafts (#1542).
- Comments may not state a fact about a business that its post does not (#1761).
  That is an instruction to a model; nothing checks it.
- Tests cover the countdown and the landing page's first tap (#1820, #1821).
- This document's gate reads "a hundred and N", and fails on a count it cannot
  read (`f39e13dc`, #1455). That closes 115.

**Still open, as of `origin/main` on 2026-12-31:**

- **49** — the comment at `lib/ga4-mp.js:71` is unchanged.
- **70** — as above.
- **106** — `.claude/commands/review-ask.md:115-116` still says noon is when this
  audience reads and buys.
- **57** — the street address in `docs/EVENT_COVER_PROMPT.md:146` is unchanged.
- **140's shape** — the test suite still does not run on `main`.
- **Closed since the last edition:** 108's line on the account page (#1502), and
  the blog's "Most people arrive alone" (#1500).
- **87 and 94** were not re-checked.

---

## What I did not verify

- **Live systems.** No Meta, GA4, Stripe, Firestore, Eventbrite, Gmail, Meetup or
  TikTok call was made. I read git, PR bodies, the run logs, the reports and the
  memory files.
- **Every commit body after 12-10.** They were searched, not read end to end. An
  incident described in words the search did not expect would be missed.
- **What 131 and 134 cost in sales.** On 12-07 the nightly report noted that the
  landing page's ticket button had drawn no click in four pulls, and could not say
  why. Whether 134 is connected is not shown.
- **Whether 132 is what happened on 12-02.** The fault is real and reproduced. That
  it was this phone, that night, is inference.
- **Why one night's door count is blank** (135).
- **What prompted the checks that found 130 and 131.**
- **Whether the 11 commits under 70 are all of them.** I searched for names I
  already knew.
- **Incidents 01–48 and 76–140 have not had a claim-by-claim audit.**

Looked at and left out, so a later pass need not rediscover them:

- **A claim that a night started 47 minutes late,** read from a field that records
  when the host pressed the timer. Corrected, and recorded in memory only.
- **Phone alerts that were off from 12-19 to 12-28.** Recorded in memory only, with
  no trace in a log or a commit, and no cause.
- **Same-day record slips corrected before anyone acted on them.** These were a
  partner marked as missing an `#ad` line (#1603, #1607), a venue date logged as
  agreed (#1561, #1567), and a community group marked gone that had been renamed.
- **Copy the operator chose and later changed** (#1507), and a line calling a night
  the first in the wrong city (#1465).
- **A follower list that printed some people twice** (#1589).

Standing, carried forward and updated:

- **One project, one operator, seven months.** These incidents come from a single
  small business, not a survey. The frequencies are not a base rate for anything.
- **Selection bias runs in the obvious direction.** This catalogue holds the
  failures that were *noticed*. This pass's case for it is 134: the button worked
  well enough that nobody asked, and it was found because someone was rebuilding the
  screen it sits on. The count fell from 26 to 14 while the window shrank by a week
  and the sweep got thinner. That is not evidence of a better month.
- **This document's error rate against the live systems has been measured six
  times and was never zero** (40, 51, 75, 90, 91, 92). Nobody checked it against them
  this pass. Rereading the last edition still turned up the empty claim above.
- **"Cost" means what was lost or nearly lost.** Where an incident was caught
  before costing anything (130, 136, 139), that is stated rather than counted as a
  loss.
- **Names, account identifiers and customer records are omitted throughout.**
