# Landing pages: use cases, comparisons, alternatives, roundups

Pages for people already looking for an app (BoF, the "App seekers" pillar).
They live in blog-src/posts/ like any post and publish at /blog/<slug>/.
The header line `type:` picks the template; the build adds what the routine
must never forget (the disclosure box and the trademark line).

## Shared rules

- Rep Rot facts come only from blog-src/product-facts.md. Facts about any
  other app come only from blog-src/competitors/<app>.md (each with a source
  link opened that day and a checked date). Not in a sheet → not on the page.
- Fixed comparison criteria (also the table rows):
  1. What makes you stop / unlock (time limit, a pause, a physical tag,
     exercise)
  2. How the unlock is checked (honor system, camera rep counting, NFC tap,
     timer, GPS)
  3. Exercises or tasks
  4. Wake-up alarm
  5. How hard to bypass (honest: anything built on Screen Time can be
     bypassed by a determined person, Rep Rot included)
  6. Platforms
  7. Account required
  8. Data collection (the App Store privacy label category, linked)
  9. Pricing model and free tier (linked; an exact price only "as of <date>")
- Not allowed: numbered rankings with Rep Rot first, invented stars or
  scores, "X is bad / a scam", screenshots or logos of other apps, review
  quotes without a link, claims about another app's internals, users or
  plans, features Rep Rot hasn't shipped, hands-on testing the founder
  didn't do.
- Length: as long as the answer needs (a comparison is usually 900–1,500
  words). No padding.

## Use case (`type: use case`, publishes normally if it names no other app)

Example: "Block Instagram Until You Work Out".
1. Scene opening (house voice), then the answer in one line.
2. `<h2>How to do it with Rep Rot</h2>`: numbered steps (screenshots only
   from blog/img/lib/; if a step has none, describe it and log it in
   logs/attention.md), a realistic starting set (e.g. 10 squats) with an
   easier version and the usual safety note.
3. `<h2>How to do it without an app</h2>`: Screen Time / Time Allowances
   steps (Apple support link, current iOS wording) and an honor-system
   version. This section is what makes the page useful, not an ad.
4. `<h2>What it can't do</h2>`: bypass honesty, the browser loophole where
   it applies, Rep Rot can't see which apps you block, the camera stays on
   the phone.
5. `<h2>Make it stick</h2>`: 3–5 tips linking the relevant posts.
6. FAQ (2–4 questions people search), then Sources.
Doorway guard: an app-specific variant (TikTok, YouTube, Snapchat) exists
only if at least 40% of it is specific to that app (its settings, its web
loophole, how people use it). Otherwise it's a section of the general page.
At most 4 app variants until Search Console shows demand for more.

## Comparison (`type: comparison`, always `status: draft`)

`title: Rep Rot vs <App>: …` · `competitors: <App>` · `checked: YYYY-MM-DD`
1. Short answer, no heading: "Pick <App> if …; pick Rep Rot if …; you can
   also use both." It must give <App> a real win.
2. `<h2>At a glance</h2>`: the criteria table, [Rep Rot (ours) | <App>].
3. `<h2>How <App> works</h2>`: neutral, sourced.
4. `<h2>How Rep Rot works</h2>`: from product-facts.md, including what it
   can't do.
5. `<h2>Where <App> is the better pick</h2>`: at least 2 real points.
6. `<h2>Where Rep Rot is the better pick</h2>`: no more than one more point
   than section 5.
7. `<h2>Can you use both?</h2>`
8. `<h2>Privacy and pricing</h2>`: labels and models, linked, dated.
9. FAQ, Sources (every competitor fact's link).

## Alternatives (`type: alternatives`, always `status: draft`)

1. Why people look past <App> (patterns from its public App Store reviews or
   its own FAQ, summarized, no unlinked quotes), and the honest point that
   it's a good choice for many people.
2. `<h2>How to choose</h2>`: the criteria in plain words.
3. `<h2>The alternatives</h2>`: one `<h3>` per option, 4–7 options grouped
   by "best for" (not by preference). Always include Apple Screen Time (free,
   built in); label Rep Rot "(ours)". Each: best for · how it works ·
   pricing model · platforms · trade-off.
4. `<h2>Side by side</h2>`: the criteria table.
5. `<h2>Or keep <App> and add …</h2>` when combining is real.
6. FAQ, Sources.

## Roundup (`type: roundup`, always `status: draft`)

E.g. "Apps That Make You Exercise to Unlock Your Phone". Every real direct
option (each with a sheet), a "best for" label per app, no numbers, the
criteria table, and "How we checked": listings and sites checked on <date>;
we didn't use every app for weeks; where we haven't used an app ourselves we
say so.

## Drafts and the owner's review

Comparisons, alternatives and roundups are written with `status: draft`
(the build skips drafts) and committed; add one line to logs/attention.md:
"Draft for review: <slug>". At most 2 unreviewed drafts at once; if 2 are
waiting, write a use-case or MoF topic instead. The owner publishes by
deleting the status line. Owner checklist: the disclosure box shows; every
claim's link opens and says that; "where <app> is better" is real; nothing
about Rep Rot beyond product-facts.md; no logos or screenshots of others.

## Staleness

The build prints `STALE: <slug> checked <date>` when a page naming another
app has a `checked:` date over 90 days old. The weekly review re-verifies
those (and any whose competitor sheet changed) before anything new.
