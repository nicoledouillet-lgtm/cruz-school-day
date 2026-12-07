# Weekly homework refresh

The instructions Claude follows to update `week.json`. Kick it off with:

> Refresh Cruz's homework from the Diamond Team calendar. Follow REFRESH.md.

Nothing here touches `index.html`. If a refresh ever wants to change the
layout, the styling, or the packing list, that's a bug — stop and say so.

---

## 1. Find this week's deck

**Every week has its own separate Google Slides deck.** They're all listed in
the team's archive doc. Read it with the Google Drive connector:

- `read_file_content` on fileId `1smWbYjBZx9auMdju2WeKwZ0Fy4kii8adl2c0ox9x1L4`
- *"Diamond Homework Calendar Archive 2026-2027"*, owned by christine_zeiner@whps.org

It has rows like *"Diamond HW Calendar, Week of 9/14"*, each with a
presentation link. Work out the Monday of the week you need, pick the matching
row, then read that presentation.

**Never reuse a deck id from a previous run — it changes every week.**

If there is no row for that week, the archive hasn't been extended (it ran
through the week of 10/26 as of Sep 2026). Change nothing; say the archive
stops at the last week listed.

## 2. Also read the World Language calendar — it is a second source

**The Diamond deck does not carry Spanish homework.** Its weekday slides have
rows for ELA, Math, Science and Social Studies, then an "Off Team Classes"
link out to a different document. Read that one too, every week:

- `read_file_content` on fileId `1XyZsc2gaUmUgL7UebKo6ro7_ueerCvv1WsX8caqUhzQ`
- *"6th Grade World Language — DAILY HOMEWORK 2026-2027"*

It is one table per school day, with a column per teacher: Spanish-Luzusky,
French-Luzusky, **Spanish-Zeiner**, French-Gallagher, Chinese-Yao, Chinese-Li.

**Cruz has Profe Zeiner.** Use only the "Spanish - Zeiner" column — the same
discipline as taking only 6H from Ms. Rivera's rows. Luzusky's Spanish column
is a different section with different work, and it is easy to grab by mistake
because both mention flashcards and a 9/15 quiz.

Note the newest week is at the TOP of this document and older weeks follow
below, which is the opposite of the deck archive's ordering.

## 3. Read the family calendar for activities

After-school activities and family events come from the **family Google
Calendar (thedouzmans@gmail.com)**, via the Google Calendar connector — not
from either homework document.

Pull the published week plus the two weeks kept behind it. **Expand recurring
events into one dated entry each**; the page has no notion of recurrence, and
that keeps it working offline with no clock arithmetic.

Calendar: **`thedouzmans@gmail.com`**. (The "DG Extended Family Calendar" was
checked and carries nothing but a duplicate bin reminder — ignore it.)

Take only what Cruz would act on: **his** activities, and family events that
change his day. Confirmed by Nicole, leave out:

- anything of his sibling Luca's — field hockey, soccer, swim, school nights
- Nicole's and Liana's travel and appointments
- trash night; that's Nicole's
- "Girl Scouts" — not Cruz's
- "Sharks" anything (e.g. "Sharks pizza party") — Luca's swim team

Also his, confirmed by Nicole: "Kids Parkour Lvl. 3 & 4" (first seen Tue
12/8, 5–6pm, Manchester) is Cruz's. Title it "Parkour".

Some unprefixed events **are** his, confirmed by Nicole:

- "Piano" (Thursdays 5:00–6:00) is Cruz's piano lesson, even though the
  title has no "Cruz".
- Household disruptions that hit his afternoon belong on the page, e.g. "No
  water from 7a-5p" (Fri 10/2) means the water at home is shut off. Say so
  plainly and tell him what to do about it.

The page is served from a public URL, so when in doubt leave it out and
mention it in the report instead.

Drop the "Cruz" prefix from titles: the whole page is his.

"Cruz 6th Dimension" (Mon/Thu 3:00–4:00; first rehearsal Mon 9/28) is **6th Dimension, the
6th grade choir** he auditioned for on 9/22 and got into. Keep the title
"6th Dimension" and a short note saying it's choir.

Watch for the same thing under two names. The deck's "Open House" and the
calendar's "6th Grade Back to School Curriculum Night" were one 6pm evening,
and a moved occurrence can differ from its series — squash is normally 3:15
but was 4:00 the week of 9/14. Take each occurrence's own time, never the
series'.

Events are **not tasks.** No `id`, no `dueDate`, no checkbox, and they never
count toward "to do". An activity happens whether or not it gets ticked.

```jsonc
"events": [
  { "date":  "2026-09-14",
    "time":  "16:00",        // 24-hour HH:MM; omit entirely for an all-day event
    "until": "17:30",        // optional end time
    "text":  "Squash",
    "where": "optional",
    "adult": true,           // optional; flags 'needs a grown-up'
    "note":  "optional" }
]
```

Kit belongs in `gear`, keyed by the event's **exact** title. It appears on the
activity's own card under "Take with you", not in the school bag — Cruz comes
home before squash and pickleball and picks it up on the way back out, so it
never goes to school:

```jsonc
"gear": { "Squash": ["Squash racquet", "Goggles"], "Pickleball": ["Paddle"] }
```

Rename an activity and its kit silently stops reaching the bag, so
`validate.py` warns when a gear key matches no event in the window. Add new
activities here as they appear.

The section heading names itself: "After school" when everything is at 2pm or
later, "What's on" otherwise, so a morning field trip isn't mislabelled.

## 3b. The school timetable (PowerSchool — hand-maintained)

**No connector can reach PowerSchool.** The schedule block in week.json is
topped up by hand from Nicole's signed-in browser, at
`https://whps.powerschool.com/guardian/myschedule_bellsched.html` (the Weekly
Schedule view; `?startdate=MM/DD/YYYY&enddate=MM/DD/YYYY` steps through weeks).
Do not attempt it in a scheduled run — it needs her browser.

What the timetable actually says, as of October 2026:

- Periods 1–8 are fixed: Spanish (Zeiner, 6), Science (Vocke, 9), a rotating
  special, Math Honors (Rivera, 8), Social Studies (Fleming, 10), lunch,
  Language Arts (Metsack, 12), a second rotating special.
- **The cycle has six day-rows, not five.** The Matrix Schedule
  (`myschedule_matrixsched.html`) lists them as M, Tu, **AW**, Th, F, **ZW** —
  Wednesday appears twice. Periods 1-8 and Advisory are identical on AW and
  ZW; **only period 9 differs**:
  - **AW ("A week") Wednesday → Choir.** No trumpet.
  - **ZW ("Z week") Wednesday → Band.** Trumpet.

  This is what the course codes mean: `9(M,AW-Th)` is Choir on M, AW and Th;
  `9(Tu,F-ZW)` is Band on Tu, F and ZW. The `(M-ZW)` on every ordinary class
  is a range across all six cycle days, which is why a class that meets daily
  still shows it.

- **Which weeks are A and which are Z does not simply alternate.** Observed
  Z, A, A, Z, Z, A, Z, A across October and November — holidays and short
  weeks evidently shift the cycle. **Never infer a Wednesday from the one
  before it.** Read it off the PowerSchool weekly grid, which is the
  authority, and label the entry's note "A week" or "Z week" to match the
  language the school uses.
- Wednesday is a short day — everything runs earlier, period 9 is 1:00–1:30
  rather than 2:08–2:50.
- The two specials rotate by term. From 10/20 period 3 becomes Technology &
  Engineering and period 8 becomes Health.

**This is what decides the trumpet.** Where a date has a schedule entry it
overrides the packing list's configured days, so the Wednesday "some weeks"
never reaches Cruz as a guess. Where there's no entry the old configuration
applies, which is why `validate.py` warns when the data is within a week of
running out.

Only record days that depart from the ordinary — band days, short Wednesdays,
the week the specials change. A plain Monday gets no entry and the page shows
nothing.

```jsonc
"schedule": {
  "2026-10-07": { "music": "Band",  // or "Choir"; omit for a note-only day
                  "period": 9, "time": "13:00", "until": "13:30",
                  "note": "Short day — every class runs earlier than usual." }
}
```

**Band lessons are a different thing.** Mr. Edwards's small-group pull-outs
rotate through periods 1–3 on Thursday and Friday. Cruz plays trumpet, so only
the Friday rows matter — Thursday is flutes, clarinets and saxophones.

They are announced weekly, usually Wednesday morning, as a plain post in the
band Google Classroom (`classroom.google.com/u/3/c/MTU4MTU1NDgzNzY1`). There
is no document, no calendar entry, nothing Drive or any connector can reach,
and it needs **Cruz's student account** signed in — which expires often. So
this cannot be automated and must be read by hand from Nicole's browser.

**Do not try to predict it.** The Friday trumpet period has run 3, cancelled,
2, 3, 1, 2 on consecutive weeks. It is not a rotation, it is an announcement.

Record it as the `note` on that Friday's schedule entry, and say which class
he'll be missing — period 2 is Science with Mrs. Vocke, period 1 is Spanish
with Profe Zeiner, period 3 is whichever special is running that term. He has
to tell that teacher before going down to the band room.

## 4. What a date means

**Each weekday slide is the homework given that day, to do that night.** The
Wednesday slide's Science row says *"due Friday"*; the Thursday slide's says
*"due tomorrow"*. So `date` is **the night Cruz does the work**. Record the
deadline itself as an absolute `dueDate`, not as the deck's relative wording.

Getting this backwards is how the first version lost a whole night of math.
Read every weekday slide, and put each row on the day whose slide it came from.

## 5. Pull from the deck

- Homework per weekday, by class — **from both documents**. Spanish comes only
  from the World Language calendar; everything else from the deck.
  **Cruz is in 6H math.** Ms. Rivera's rows list 6S, 6H and 7H — only 6H is
  his. Ignore 6S and 7H everywhere, including on the assessment calendar (a
  "7H Quick Quiz" is not his).
- Stated due dates ("due Thursday", "due by Sunday pm").
- Items that run all week rather than sitting on one night → `running`.
- Anything needing a parent or caregiver → set `"adult": true`.
- The monthly assessment calendar and the "Important dates" note on slide 1.
- No-school days and holidays.

**Teachers fill the deck in day by day, so this needs running DAILY on school
days, not weekly.** A Monday read genuinely showed nothing for Tuesday to
Friday; by Wednesday those days had ELA, maths and reading on them. An empty
day in the deck means "not written yet", not "no homework" — the two are
indistinguishable at the time, which is exactly why the page now says when it
was last checked.

Re-read the current week's days as well as adding the new one: a day already
published can gain rows later.

Teachers: Ms. Metsack (ELA, P7), Ms. Rivera (math, P4), Mrs. Vocke (science,
P2), Mr. Fleming (social studies, P5), Profe Zeiner (Spanish, P1 — she also
owns the deck archive). **Not** Luzusky, Gallagher, Yao or Li: those are other
sections in the World Language calendar.

## 6. Re-read last week's deck — it will have changed

**Teachers back-fill the deck after the week has happened.** Re-reading the
week-of-9/7 deck on 9/14 turned up two 6H assignments Ms. Rivera had added
since 9/9. So this is not only an assessment cross-check:

1. **Homework.** Walk last week's weekday slides again and add anything that
   wasn't there before. Those rows are still live in the app — unfinished work
   sits in its own day column, and the back arrow reaches it.
2. **Assessments.** Each deck carries its own copy of the month's calendar and
   they drift. Where two decks disagree, keep the entry and add a `note` saying
   so. Never silently pick one.

Shapes and symbols drawn on a slide do not survive text extraction — an
assessment reading "Area of      and      " has drawings in the gaps. Open the
deck's `/preview` in a browser and read the slide to get them, rather than
guessing or publishing the blanks.

## 7. Harvest this week's slide links (optional but worth it)

Each card carries a **see the deck ↗** link that opens the teacher's own row
for that day — what Cruz taps when he remembers there was maths but not which
pages. It needs one slide id per weekday, and they aren't in the extracted
text.

Open `https://docs.google.com/presentation/d/<deck id>/preview` in the browser,
click past the three lead-in slides (title, Learning Lab, assessment calendar),
then read `location.search` at each of the five weekday slides. It rewrites
itself to `?slide=id.gXXXXX` as you go.

Put the full preview URL in `deckSlides`, keyed by date.

**Verify every one by loading it and reading the day off the slide.** Do not
trust click order: clicking faster than the page redraws silently skips
slides, and on 10/14 that put the whole week two slides out — the ids captured
as Monday and Tuesday were actually the Learning Lab and assessment-calendar
slides. Slide ids are also not in document order. A link to the wrong day is
worse than no link, because he has no way to tell. Keep last week's entries; those cards are still reachable.

If you skip this, nothing breaks — those cards just carry no link, and
`validate.py` says which days are missing.

## 8. Write week.json

Edit **only** `week.json`. Set `updated` to today and `weekOf` to the Monday of
the week being published.

```jsonc
{
  "updated": "2026-09-13",        // today, YYYY-MM-DD
  "weekOf":  "2026-09-14",        // Monday of the published week
  "deck":    "https://docs.google.com/presentation/d/<this week's deck>/edit",
  "archive": "https://docs.google.com/document/d/1smWbYjBZx9auMdju2WeKwZ0Fy4kii8adl2c0ox9x1L4/edit",

  "items": [                       // one entry per class, per night
    {
      "id":      "math6h-p20",     // stable slug; the SAME id on every day the
                                   // same assignment appears, so ticking it
                                   // once ticks it everywhere
      "date":    "2026-09-15",     // the night it belongs to
      "cls":     "Math 6H",
      "teacher": "Ms. Rivera",     // or null
      "period":  4,                // or null
      "text":    "Math book p.20 #1–6",
      "dueDate": "2026-09-17",     // optional; the real deadline, absolute
      "adult":   true,             // optional, flags 'needs a grown-up'
      "note":    "…",              // optional italic line
      "submit":  "https://…",      // optional; makes the title a link
      "link":    "https://…"       // optional; used if there's no submit
    }
  ],

  "quizzes":  [ { "date": "2026-09-16", "text": "Spanish — greetings quiz", "note": "optional" } ],
  "running":  [ { "id": "…", "cls": "…", "teacher": "…", "period": 7,
                  "text": "…", "due": "finish by Sunday night",  // free text: no single date
                  "weekOf": "2026-09-14" } ],   // must be a Monday
  "noSchool": { "2026-09-21": "Yom Kippur" },
  "deckSlides": {                  // date -> that weekday's slide, see step 6
    "2026-09-14": "https://docs.google.com/presentation/d/<deck>/preview?slide=id.gXXX"
  },
  "open":     [ ],                 // no deadline given; keep entries until done
  "sources":  [ ]                  // class links; rarely changes
}
```

Rules that matter:

- **Write deadlines as `dueDate`, never as words.** The page turns one date
  into "due Thu 9/17", "DUE TODAY" or "was due Thu 9/17" depending on when the
  card is read, so it stays right in every view. Writing `"due": "due
  tomorrow"` breaks the moment that card is seen on another day. Use the
  free-text `due` only where the deck gives no single date, like "finish by
  Sunday night". An item with neither is labelled with the night it was set —
  don't invent a deadline the deck doesn't state.
- **Reuse ids across days.** The same assignment on Mon/Tue/Wed is three
  entries sharing one `id` and one `dueDate`, differing only in `date`. That's how ticking
  it once marks it done everywhere and how overdue detection works.
- **Keep future weeks.** Don't delete entries for later weeks just because
  they're outside the current one — the "Later on" column reads them.
- **Keep the past two weeks too.** There is no overdue banner: unticked work
  stays in its own day column, reached with the `‹` button. Delete those rows
  and anything Cruz didn't finish silently disappears. Rows older than two
  weeks before the published week can go, so the file stays small.
- **Keep `open` entries** until they're actually done.
- Dates are `YYYY-MM-DD`. `running[].weekOf` and `weekOf` must be Mondays.
- **Walk every weekday slide and every class row before you finish.** Five
  slides x five classes. An empty row is fine; a row you never looked at is
  how homework goes missing. Science and Social Studies rows also carry
  starred "last call" notes and checks that are real homework.

## 9. Validate, then show the diff

```bash
python3 validate.py
git diff week.json
```

Fix anything the validator flags. Do **not** push without showing the diff
first.

## 10. Publish

```bash
git add week.json && git commit -m "Homework, week of <date>" && git push
```

GitHub Pages picks it up within a minute. Cruz's phone gets it the next time he
opens the app with any signal.

## 11. Report back

Short and scannable:

- homework night by night
- after-school activities and anything needing a grown-up
- assessments coming up
- anything needing a grown-up
- anything the decks disagreed about

---

**Background.** Cruz is a 6th grader on the Diamond Team at WHPS. These decks
are the real homework source — Google Classroom misses most of it and its class
pages are unreliable, so don't depend on them.
