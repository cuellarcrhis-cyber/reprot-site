# Rep Rot blog: how we write

Three pages a week on reprotapp.com/blog: posts, use-case pages and
comparison pages. The goal is search traffic from people who have the
problem Rep Rot solves, weighted toward people already looking for an app to
fix it (the "App seekers" pillar, LANDING.md). Every page has to be the best
answer on the page for its search. Thin, generic, padded pages hurt the whole
site: if a page wouldn't be worth reading without the Rep Rot plug, don't
publish it.

## Who we write for

People who scroll more than they want to, can't get out of bed, or keep
meaning to "start working out." Mostly 18–35, iPhone users, not gym people.
They want something they can do today, not a lecture.

## Voice: a person who knows the subject, not a template

Owner's direction (2026-12-22): posts read as AI because every one has the
same shape and tics, and nobody is in them. The model is Stratechery
(stratechery.com): one person thinking out loud, an argument built
paragraph by paragraph, sources quoted and reacted to, opinions stated and
qualified. We write in two registers depending on the page.

**1. Essays (point-of-view pages).** Written as the founder, Crhistian.
- First person where it's honest: "I think", "I was wrong about", "what
  surprised me". Opinions and analysis are fine. Experiences, anecdotes,
  tester stories and numbers from building Rep Rot come only from
  blog-src/founder-notes.md, never invented. If the notes have nothing for
  the topic, write the analysis without personal stories.
- One argument per essay. Say the thesis early, then earn it: each
  paragraph moves the argument forward and connects to the last ("because",
  "which means", "the catch is").
- Paragraphs of 3–6 sentences are normal. Vary sentence length naturally;
  no strings of short dramatic fragments.
- Quote a source at length when it matters, then respond to it: agree,
  push back, add what it misses. Don't reduce studies to stat cards.
- Few headings (2–4), only where the argument turns. No TL;DR.
- Admit uncertainty and change of mind. It builds more trust than polish.
- 900–1,400 words (engagement drops after about a 7-minute read). End when
  the argument is made.

**2. Guides (how-to, use-case and comparison pages).** Still written by a
person, but the reader came for an answer, so make it easy to find.
- Answer the search in the first paragraph, plainly. No scene setup first.
- Headings where a reader would scan for them, not a fixed count.
- Steps, tables and settings paths are welcome; prose between them sounds
  like someone who has done it, with judgment ("skip this one", "this is
  the setting that matters").
- Length by type (readers scan about 20% of a page, mostly on phones;
  Google doesn't reward length): use case 600–900 words; how-to 700–1,100;
  comparison / alternatives / roundup 900–1,300. These are hard limits: the
  build warns when a page is over, and an over-long page gets cut before
  publishing, not padded or excused.

**Both registers**
- Plain words, specific details: real settings paths, real numbers, real
  examples. Warm, direct, never preachy or shame-y.
- Talk with the reader, not at them: "you" where it's natural, not in every
  sentence.
- Vary openings across posts. A scene is one option; so are a claim, a
  question someone asked, a number, a source, or straight to the answer.
- Banned (they read as machine-written):
  - "That's not X. It's Y." / "It isn't X, it's Y." / "not because X, but
    because Y" as a rhetorical move
  - "Here's what / Here's how / Here's the thing" and "Let's…"
  - Timestamp openings ("6:10 a.m. The alarm goes off.")
  - Runs of one-line paragraphs or 1–4 word fragments for effect ("Again."
    "It doesn't.")
  - Triplets for rhythm ("fast, cheap and easy") unless they're real items
  - "The honest catch:", "The truth is", "The good news:" reveals
  - Ending every post with the tagline; use "Don't rot. Rep instead." at most
    once a month across the blog
  - Also: "in today's fast-paced world", "let's dive in", "game-changer",
    "unlock your potential", emoji
- Before finishing, read the page aloud in your head. If a sentence sounds
  like a caption or an ad, rewrite it as you'd say it to a friend.

- Page types (topics.md names one per topic):
  1. **How-to** ("How to …"): a precise, step-by-step answer to a search.
     Exact iPhone settings paths, what each option does, what goes wrong.
  2. **Point of view** (a claim as the title, e.g. "Willpower Isn't the
     Problem. Your Phone Is Designed That Way."): an argument with a
     practical takeaway.
  3. **Use case** ("Block Instagram Until You Work Out"): someone wants to
     do one specific thing today; show it with Rep Rot and without it.
  4. **Comparison**, 5. **Alternatives**, 6. **Roundup**: pages that name
     other apps; always drafts for the owner.
  Types 3–6 follow LANDING.md (templates, criteria, fairness rules).
- Funnel: every topic is BoF (looking for an app: types 3–6), MoF (trying to
  fix it with settings or habits: screen-time how-tos) or ToF (general
  habits, mornings, training). topics.md sets the ratio.

## Structure

- Title: under ~65 characters, contains the main search phrase naturally.
- Description (meta): 140–160 characters, says what the reader gets.
- Length by register (above). Never pad to a number.
- Headings: plain and specific (sentence case), only where they help; no
  fixed count. `<h3>` only if needed.
- Guides: at least one list, table or numbered routine the reader can use.
  Essays: only if the argument needs one.
- TL;DR: optional, guides only, and only when the page is long enough that a
  summary genuinely helps (over ~1,200 words). Never on essays. When used,
  `<h2>TL;DR</h2>` with 3–5 bullets; the build moves it to the top.
- Don't give every page the same shape. Check the last 3 published pages
  and make this one's structure different where the content allows.
- Close with a short section that ties the advice to Rep Rot, naturally and
  honestly; in essays, a paragraph at most and only if it follows from the
  argument (what the app actually does: app limits that lock until you do a
  set, an alarm that stops only after reps, camera rep counting on the phone,
  push-ups / sit-ups / squats / pull-ups / plank, free plan + 7-day Pro
  trial). One mention mid-post is fine if it genuinely fits. The page adds a
  "Get early access" card after the post automatically (an email to
  help@reprotapp.com while the app is in testing); don't add another button.
  Until launch, a closing line may invite readers to email
  help@reprotapp.com for early access. Never link to the App Store yet.
- Link 2–3 earlier posts where they genuinely help: `<a href="../slug/">`.
- End with `<p class="sources">Sources: …</p>` listing every study or
  official page cited, as links.

## Accuracy and safety (non-negotiable)

Also follow MARKETING.md, "Trust and safety". The build adds the author
(Crhistian C), a health note and an author box to every post; the About
page (blog/about/) explains how posts are made.


- Research before writing (WebSearch / WebFetch). Every number, study and
  setting must be verified from a primary or reputable source and linked in
  Sources. If you can't verify it, leave it out.
- Describe studies honestly: sample size, observational vs. trial, "linked
  to" not "causes". No invented quotes, stats, users or testimonials.
- iPhone instructions must match current iOS. Check Apple's support pages.
- Fitness: safe, conservative advice for beginners; scale-downs for every
  exercise; no medical claims; suggest a doctor for pain, injury, pregnancy
  or heart conditions where relevant.
- Don't overclaim Rep Rot. It can't see which apps you block or your usage
  (Screen Time privacy), it doesn't record video, and Screen Time limits can
  be bypassed by someone determined. Say so when relevant; honesty sells.
- Other apps: name them only on use-case, comparison, alternatives and
  roundup pages (LANDING.md), or in one neutral factual line in a post
  (e.g. "Brick uses a physical tag"). Never disparage them. Every claim about
  another app comes from blog-src/competitors/<app>.md (a source link opened
  that day and a checked date); if it isn't in the sheet, it isn't on the
  page. No logos, screenshots or UI of other apps; no invented ratings;
  nothing about their internals, users or plans.
- Rep Rot facts come only from blog-src/product-facts.md. Never describe a
  feature that isn't listed there.
- On use-case and comparison pages Rep Rot is the subject, not a closing
  plug: describe it in the body with the same honesty. Don't add another
  button; the build adds the card.

## SEO checklist

- One clear search intent per page, and one page per search: check
  blog-src/keyword-map.md (and `posts/`) before targeting a phrase. A page
  that already ranks for a phrase keeps it; link to it instead of competing.
  Put the phrase in the header as `primary_query:`; the build fails if two
  live pages share one.
- Main phrase in the title, the first 100 words and one `<h2>`; variants
  elsewhere, never stuffed.
- Answer the question early (first section), then go deeper.
- Tags: 1–3 from: Screen Time, Habits, Focus, Sleep & Mornings,
  Bodyweight Training, Push-Ups, Squats, Plank, Pull-Ups, Sit-Ups,
  Beginners, iPhone Tips, Motivation, App Blockers, Use Cases, Comparisons.

## File format

`blog-src/posts/<slug>.html`, slug = lowercase-hyphenated title keywords (it
becomes the URL /blog/<slug>/). Body fragment only, starting with:

```
<!--
title: How to Stop Doomscrolling on iPhone (Without Deleting Your Apps)
description: 140–160 characters.
date: YYYY-MM-DD
tags: Screen Time, iPhone Tips
-->
```

Landing-page header lines (LANDING.md): `type:` (how-to, point of view, use
case, comparison, alternatives, roundup), `primary_query:`, `status: draft`
(the build skips the page), `competitors:` (comma-separated app names; the
build adds the disclosure and trademark lines) and `checked: YYYY-MM-DD`
(when the competitor facts were verified).

Header line `cover_alt:` is required whenever the post has an AI header
(blog/img/posts/<slug>-header.jpg): one sentence describing the picture
(what's in it, not the title). Title covers get alt text automatically.

Optional header line `cover: <exercise>` (squat, pushup, plank, pullup,
crunch) puts that exercise's photo behind the post's cover. Without it,
exercise tags (Squats, Push-Ups, Plank, Pull-Ups, Sit-Ups) pick their photo;
every other post gets a tally-mark cover. Covers are generated; don't add one.

Allowed markup: p, h2, h3, ul, ol, li, strong, em, a, blockquote, hr,
table/thead/tbody/tr/th/td, figure/img/figcaption, div class="stat",
p class="sources". No inline styles, no scripts, no images from other sites.

## Images and visual rhythm

Like liinks.co/blog, every post gets illustrations made for it with an AI
image model, in one shared Rep Rot style (dark, charcoal, one orange accent,
no text). Make them with:

    python3 blog-src/gen_image.py <slug>-header "<scene>"
    python3 blog-src/gen_image.py <slug>-1 "<scene>"

- **Header** (`<slug>-header`, required): a scene that captures the post's
  idea at a glance. It becomes the cover on the card, the top of the post and
  the social preview. Don't add it to the body; the build does that.
- **Inline** (`<slug>-1`, `<slug>-2`, one or two): a scene that explains a
  specific section. Put it after that section's first paragraphs:
  `<figure><img src="../img/posts/<slug>-1.jpg" alt="…" loading="lazy" width="1200" height="675"><figcaption>…</figcaption></figure>`

Describe the scene only (gen_image.py adds the style): concrete objects and
people, one clear idea, e.g. "a phone lying face-down on a nightstand next to
an old alarm clock, a person in the background doing a squat in morning
light". Never ask for text, numbers, logos or UI labels; models garble them.
Write real alt text describing what's in the picture.

Also available for variety (use 0–2 per post):

1. **The app's exercise photos** (darkened, blurred), wide:
   `<figure><img src="../img/lib/squat.jpg" alt="…" loading="lazy" width="960" height="540"><figcaption>…</figcaption></figure>`
   squat, pushup, plank, pullup, crunch (a sit-up/crunch).
2. **App screenshot** (narrow phone, only where Rep Rot comes up):
   `<figure class="phone"><img src="../img/lib/app-one-set.jpg" alt="…" loading="lazy" width="360" height="633"><figcaption>…</figcaption></figure>`
   - app-dont-rot: "Rep Rot, Don't rot. Rep instead." splash
   - app-home: home screen, weekly streak, today's push-ups plan
   - app-triggers: alarms and app limits list
   - app-wake-rep: new-rule screen, "Wake me at 7:00 AM on every day. It
     rings until I do 20 push-ups." (the Wake & Rep alarm; current app)
   - app-new-limit: new-rule screen, "Lock these apps after 30 min a day,
     until I do 20 push-ups." (a time limit; current app)
   - app-one-set: "20 push-ups. Done." the set that unlocks apps
   - app-rots-prevented: Instagram blocked, "Do 10 push-ups to unlock"
3. **Stat card**: a callout pulls the reader's eye, so it has to earn it.
   At most one per page, and zero is fine. Use one only if the number is
   surprising or changes what the reader will do, and say who was studied:
   `<div class="stat"><strong>~19 hours/week</strong><span>Average gap between people's guess and their iPhone's Screen Time log (Sewall et al., 2020, 325 iPhone users).</span></div>`
   Keep the `<strong>` under about 16 characters. Never a slogan ("No last
   page"), a tip ("Passcode first"), a setting, a guideline everyone knows
   ("7+ hours" of sleep) or a repeat of the paragraph next to it. If you
   can't find a number that passes, leave it out.

Alt text describes the image; the caption adds a point, it doesn't repeat
the paragraph. Look at an existing post for the pattern.

Then run `python3 blog-src/build_blog.py` and check it prints the new count.
