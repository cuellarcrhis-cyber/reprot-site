# Product signals from blog research

The daily research (briefs/) studies what people search for, what they
struggle with and what the evidence says. Most of it only shapes the post.
When a finding should change the Rep Rot app, it's logged here. The owner
decides what reaches the app's roadmap (it lives in the private app repo);
the routines never edit it.

This repo is public: write research findings with their evidence, never
unreleased plans, prices, metrics or user data.

## Verdicts

Every brief ends with a "Product signal" section and one of these verdicts:

- **none**: nothing for the app. The usual answer; most posts end here.
- **note**: interesting, but it fails a must-pass test below. Log one line
  here only if it adds to an existing signal or is likely to recur.
- **candidate**: passes every must-pass test. Log a full entry.
- **claim gap**: the post wanted to say Rep Rot does something it doesn't,
  or the app says something the evidence contradicts. Always log it; these
  keep marketing honest and often point at the cheapest fixes.

## Must-pass tests for a candidate (all five)

1. **Core loop.** It makes "move to unlock your apps / stop your alarm"
   work better for real users. A new product, a new audience or a
   nice-to-have extra is out.
2. **Evidence.** A primary source verified in the brief (trial,
   meta-analysis, large study, Apple documentation), or the same user pain
   showing up in at least 3 of the top results and the questions people
   ask. One blogger's opinion, or facts known only from search summaries,
   make it a note until checked.
3. **Moves something that matters now:** activation (first set done),
   retention (streaks kept), trust (the block holds, counts are fair),
   safety, or rep-count accuracy.
4. **Small and specific.** It names the screen, setting, default or copy
   to change, and one developer could ship it in about a week, or it's a
   test case or detail for an item already planned.
5. **New.** Not already built, planned or logged. If it sharpens an
   existing item, say which one instead of proposing a new one.

Safety findings (a default that could hurt someone) skip tests 3 and 4.

## Entry format

    ### YYYY-MM-DD · <short title> · candidate | claim gap | note
    - **From:** <post slug> (brief: briefs/<slug>.md)
    - **Finding:** one or two sentences, with the number.
    - **Evidence:** source(s), type and size, and caveats.
    - **For Rep Rot:** the specific change, or the existing item it sharpens.
    - **Tests:** which tests pass (1–5); for a note, the one that failed.

Mark an entry `→ roadmap YYYY-MM-DD` or `→ declined YYYY-MM-DD (<reason>)`
once the owner decides.

---

## Log

### 2026-11-05 · Beginners scale push-ups down; count those variants · candidate
- **From:** how-to-do-your-first-push-up, how-many-push-ups-a-day
- **Finding:** People who can't do a floor push-up start on a wall, counter
  or knees, and every top result tells them to. Hands on a ~61 cm box take
  about 41% of body mass vs about 64% for a floor push-up; on the knees,
  about 49%.
- **Evidence:** Ebben et al. 2011 (force plate, 23 recreationally fit
  people), Suprak et al. 2011; scale-downs are in all top-5 results.
- **For Rep Rot:** sharpens the planned camera-accuracy work. Include
  incline and knee push-ups in the accuracy test set and in what the
  counter is checked against, so a beginner who follows our posts isn't
  locked out by a counter that only knows the floor version.
- **Tests:** 1, 2, 3 (activation, accuracy), 4 (test cases for an existing
  item), 5. → roadmap 2026-11-05 (folded into camera-accuracy feedback)
- 2026-11-06 note (how-long-to-hold-a-plank): same pattern for planks; every top
  result starts beginners on knees or an incline. Add a knee plank to the
  camera test set alongside incline and knee push-ups.
- 2026-11-10 note (how-to-do-your-first-pull-up): pull-ups are the Rep Rot
  exercise most beginners can't do even once; every top result starts with
  hangs, negatives and assisted reps. The post steers beginners to another
  unlock exercise for now. Add chin-ups (underhand grip) to the camera test
  set alongside pull-ups.
- 2026-11-14 note (sit-ups-vs-crunches): same pattern for sit-ups; every top
  result and the EMG work steer beginners and anyone with a touchy back to the
  crunch or a partial curl-up. The post doesn't claim a crunch counts as a
  sit-up. Add crunches and partial sit-ups (feet free) to the camera test set.
- 2026-11-16 note (5-minute-morning-workout): the morning version of the same
  pattern. Beginners squat to the edge of the bed and do incline push-ups on
  the bed frame, often in a dim room right after the alarm. Add sit-to-stand
  squats, bed-frame incline push-ups and low-light bedrooms to the camera test set.
- 2026-11-20 note (bodyweight-strength-training-at-home): the same pattern from
  the top of the ladder. Every top result's answer to "how do I keep getting
  stronger without weights" is a harder variation, so people who progress will
  do feet-raised push-ups and split squats. Add those to the camera test set.
- 2026-11-21 note (plank-variations-for-beginners): once a front plank is steady,
  every top result moves beginners to side planks (often from the knees) and
  shoulder taps. Add knee and full side planks to the camera test set, or show
  a clear "use a front plank" message if they aren't supported.
- 2026-11-24 note (no-equipment-leg-workout): the three moves every top result
  uses for legs are squats, lunges/split squats and wall sits. The post sends
  readers to squats for the unlock. Add reverse lunges to the camera test set
  next to split squats; a timed wall sit would be a hold like the plank.
- 2026-11-27 note (push-ups-wrist-pain): every top result's fix for sore wrists
  is changing the hand: fist (knuckle) push-ups, handles or hex dumbbells, often
  on an incline. The post doesn't claim these are counted and suggests squats or
  a plank as the unlock set meanwhile. Add fist and handle push-ups to the camera test set.
- 2026-12-12 note (wall-push-ups): every top result and the Kirk 2025 trial (22 sedentary
  adults, all started on the wall) begin with standing wall push-ups, then one-arm wall,
  table and knee versions. The post doesn't claim wall push-ups are counted and suggests
  squats or a plank as the unlock set meanwhile. Add standing wall push-ups (side view,
  phone on a counter) to the camera test set.

### 2026-11-05 · Set size: about half your max, never to failure · note
- **From:** how-many-push-ups-a-day, grease-the-groove
- **Finding:** Practice sets at roughly half of an honest max, stopped well
  short of failure, build strength about as well as sets to failure, and
  are easy to repeat through the day.
- **Evidence:** Grgic et al. 2022 meta-analysis (15 studies, failure vs
  non-failure: no significant strength difference; mostly young adults);
  Grgic et al. 2018 (frequency); top results agree on 40–80% of max.
- **For Rep Rot:** an optional "test your max" step that suggests the daily
  goal (about half), instead of a fixed number for everyone.
- **Tests:** 1, 2, 4, 5 pass; 3 unproven until there's data on whether goal
  size drives drop-off. → roadmap 2026-11-05 (Later)

### 2026-11-05 · An easy way out makes friction work · note
- **From:** how-to-set-app-limits-on-iphone
- **Finding:** In a field study of an app that adds a pause before social
  apps open, 36% of opens were abandoned and attempts were 37% lower by
  week 6; the option to back out was what mattered most.
- **Evidence:** 2023 PNAS friction study, as summarized in the brief
  (verified from search summaries only).
- **For Rep Rot:** the block screen deliberately has no button, and iOS
  always lets people leave it, so no change. Revisit if the block screen
  is redesigned.
- **Tests:** 5 fails (current behavior already covers it).

### 2026-11-07 · In-bed use is the moment that matters · note
- **From:** your-phone-before-bed (brief: briefs/your-phone-before-bed.md)
- **Finding:** Phone use once in bed, not evening screen use in general, is
  most clearly linked to less sleep (each extra 10 min of interactive in-bed
  use ≈ 9 min less sleep in 11–14-year-olds; in-bed use linked to longer
  sleep latency in 75 adults, use outside bed not).
- **Evidence:** Brosnan et al. 2024 JAMA Pediatrics (79 analysed, cameras +
  actigraphy, observational); Kheirinejad et al. (75 adults, app logs + ring);
  Exelmans & Van den Bulck 2016 (844 adults, survey). Checked via search
  summaries only.
- **For Rep Rot:** limits are daily budgets, so the post couldn't promise a
  bedtime lock and didn't. A time-of-day trigger would fit the core loop.
- **Tests:** 1, 2, 5 pass; 4 fails (a new trigger type, not a week's change)
- 2026-12-13 note (revenge-bedtime-procrastination): a 2025 randomized trial (Sezer et al., 297 UK
  adults, week-long diary) found a 5-minute if-then plan made fresh each evening for that night's
  bedtime cut self-reported bedtime delay more than a one-off plan; Kamphorst 2018 (218 adults) links
  delay to end-of-day depletion. Same gap: the moment is a set time each night, not a daily budget.
  and 3 is unproven. Likely to recur with the Downtime and phone-in-bed topics.
- 2026-11-08 note (iphone-downtime-and-sleep-focus): recurred. Searchers for
  "iPhone downtime" want the phone to change at a set time; every top result
  answers with a schedule. Still fails test 4; the post pairs Rep Rot with
  iOS's Screen Time Schedule instead of claiming a bedtime lock.
- 2026-11-16 note (weekly review; from dopamine-detox, 2026-11-11): third
  recurrence. Scheduled "fast/feast" windows are the same ask as a bedtime
  lock: change the phone at a set time. Still a note (fails test 4), but it
  now recurs across three posts and two pillars; flagged for the owner's look
  in the 2026-11-16 memo.
- 2026-11-18 note (stop-checking-phone-in-morning): fourth recurrence, from the
  morning side. After the alarm set, the phone is in hand and unlocked; the post
  pairs Rep Rot's alarm with iOS Scheduled Summary and a scheduled Focus for the
  first 30 minutes instead of claiming a morning lock. Still fails test 4.
- 2026-12-10 note (waking-up-in-the-middle-of-the-night): fifth recurrence, the
  3 a.m. version. AASM's advice and every top result say to leave the phone alone
  after a night waking; limits are a daily budget, so the post points to Sleep
  Focus and a phone off the nightstand instead of claiming a night lock. Still fails test 4.
- 2026-12-11 note (grayscale-iphone): sixth recurrence. "Grayscale at night" is
  the same set-time ask, and Dekker & Baumgartner 2024 (84 people) found grayscale
  cut screen time ~20 min/day while unlocks didn't change. The post pairs a
  scheduled grayscale with Rep Rot's daily limit and doesn't claim it stops pickups.
  Still fails test 4.

### 2026-11-12 · A rep total counted across sets · claim gap
- **From:** 100-rep-method (brief: briefs/100-rep-method.md)
- **Finding:** The 100-rep method (and the queued 100-push-ups-a-day topic)
  is one target split into as many sets as it takes, with rests. The topic
  note suggested "set a 100-rep goal and let the camera count across sets";
  WRITING.md only documents a set that unlocks apps or stops an alarm, so
  the post didn't claim a running total and tells readers to keep it on paper.
- **Evidence:** every top result for "100 rep workout" / "centurion method"
  splits 100 reps into sets with rest; sets that end close to failure drive
  growth (Schoenfeld 2017 meta-analysis, 21 studies; Robinson 2024
  meta-regressions).
- **For Rep Rot:** confirm whether a session total across sets already
  exists. If it does, add it to WRITING.md's list of what the app does so
  posts can say so; if not, a running total that persists across sets
  within a session is the smallest version.
- **Tests:** 1 (a set still unlocks), 2, 3 (activation, accuracy of the
  count), 5 unknown until the owner confirms; logged as a claim gap.
- 2026-11-28 (100-push-ups-a-day): every top result for "100 push-ups a
  day" splits the 100 into sets across the day; the post again keeps the
  daily total on paper and describes each unlock as one set.

### 2026-11-25 · A rest day the lock knows about · candidate
- **From:** rest-days-bodyweight-training (brief: briefs/rest-days-bodyweight-training.md)
- **Finding:** Every top result for rest days tells people to take 1–3 a
  week and to leave about 48 hours between hard sessions for the same
  muscle. Rep Rot's app limits ask for a set each time they're hit, every
  day, so on a planned rest day the user either reps the sore muscle again
  or switches the limit off (and may not switch it back).
- **Evidence:** ACSM position stand 2026 (umbrella review, 137 systematic
  reviews, >30,000 participants): each major muscle group at least 2 days a
  week, training to failure not needed; Morán-Navarro et al. 2017 (10 trained
  men): hard sets slowed recovery for 24–48 h; 1–3 rest days a week in all
  top-5 results. Lab studies used lifting, not bodyweight.
- **For Rep Rot:** a "rest day" option on the trigger: on chosen weekdays
  the unlock asks for a light default (a short plank or a few easy reps of a
  different exercise) instead of the usual set. Small, keeps the lock on,
  and lets posts say the app fits a weekly plan.
- **Tests:** 1 (keeps the lock working on rest days), 2 (ACSM + all top
  results), 3 (safety: no forced reps on a sore muscle; retention: limit
  stays on), 4 (one setting and a default on an existing screen), 5 (not
  logged; owner to confirm it isn't already planned). → declined 2026-11-25 (owner rejected)

### 2026-12-23 · Does the push-up alarm ring on Silent and in a Focus? · claim gap
- **From:** alarm-that-makes-you-do-push-ups (brief: briefs/alarm-that-makes-you-do-push-ups.md)
- **Finding:** The first thing a reader asks of any third-party alarm is
  whether it rings with Silent mode or a sleep Focus on; none of the top
  results (all app listings plus one feature article) answers it.
  product-facts.md doesn't say how Wake & Rep behaves on Silent/Focus,
  whether it has a snooze, or what happens when the camera can't see you
  (dark room), so the page tells readers to test once and claims nothing.
- **Evidence:** Apple iPhone User Guide (iOS 27): the Clock alarm sounds with
  Silent mode and any Focus on. Apple WWDC25 AlarmKit session: iOS 26 apps
  can schedule alarms that break through Silent mode and Focus, after the
  person authorizes the app. SERP review 2026-12-23.
- **For Rep Rot:** add a line to product-facts.md stating the alarm's
  behaviour on Silent/Focus, snooze, and low light. If it doesn't already
  break through Silent and Focus, that is the gap to close; if it does,
  posts and the App Store text can say so plainly.
- **Tests:** claim gap (trust: "the alarm will ring"); logged for the owner
  to confirm.

### 2026-12-25 · Does a time limit on Instagram also stop instagram.com? · claim gap
- **From:** block-instagram-until-you-work-out (brief: briefs/block-instagram-until-you-work-out.md)
- **Finding:** The bypass every ranking page circles is the same: Instagram
  in a browser. product-facts.md says Rep Rot locks "apps or categories" and
  says nothing about websites, so the page can't tell readers whether
  instagram.com in Safari stays open during a block; it tells them to test it.
- **Evidence:** Apple iPhone User Guide (iOS 27), Time Allowances: "If an app
  has an associated website it declares, the Time Allowance applies to both."
  SERP review 2026-12-25 (vendor pages discuss bypasses; none answers the
  web question for their own app with a source).
- **For Rep Rot:** add a line to product-facts.md saying whether a Rep Rot
  time limit covers an app's website (or lets you add web domains). If it
  doesn't, covering the declared website of a picked app is the gap to look
  at; if it does, pages can say so plainly.
- **Tests:** claim gap (trust: "the block holds"); logged for the owner to
  confirm.

### 2026-12-28 · What counts as a run for Lock In? · claim gap
- **From:** lock-apps-until-you-run (brief: briefs/lock-apps-until-you-run.md)
- **Finding:** The searches for "app that locks apps until you run" return
  only App Store listings, and most of them count steps or Health activity
  rather than a run; the two GPS-distance listings that ranked first
  returned 404 today. product-facts.md says Lock In tracks a set distance
  "with GPS and motion" but not whether a treadmill or indoor run counts,
  whether walking the distance counts, whether a run recorded on an Apple
  Watch counts, or which Location Services access it needs. The page tells
  readers to plan outdoor runs and claims nothing on these.
- **Evidence:** SERP review 2026-12-28 (App Store listings opened with
  WebFetch); Apple Location Services support page (per-app access and
  Precise Location). No primary study; this is a product-truth gap.
- **For Rep Rot:** add lines to product-facts.md on treadmill/indoor runs,
  walking pace, Apple Watch and the location permission Lock In asks for.
  If a rainy day or a treadmill can't count, a short in-app note at setup
  saying so would stop the first missed-day surprise.
- **Tests:** claim gap (trust: "my run will count"); logged for the owner
  to confirm.

### 2026-12-30 · What does the Lock In gym timer do if you leave? · claim gap
- **From:** lock-apps-until-gym (brief: briefs/lock-apps-until-gym.md)
- **Finding:** The searches for "app that locks apps until gym" return only
  App Store listings; the gym ones check arrival (a geofence, a GPS check-in
  or a photo of equipment) and none says what happens if you leave early.
  product-facts.md says Lock In's gym timer "starts when you arrive at your
  gym, or anywhere" but not how arrival is detected, whether stepping out
  pauses or cancels the timer, or which location access it needs. The page
  tells readers to stay until the timer is done and claims nothing else.
- **Evidence:** SERP review 2026-12-30 (three gym-lock listings opened with
  WebFetch). Product-truth gap, no primary study. Sharpens the 2026-12-28
  "What counts as a run for Lock In?" entry (same location-permission
  question).
- **For Rep Rot:** add lines to product-facts.md on gym arrival detection,
  leaving mid-session and the location permission. If leaving pauses the
  timer, saying so on the Lock In setup screen would answer the first
  question a new user asks.
- **Tests:** claim gap (trust: "my session will count"); logged for the
  owner to confirm.
