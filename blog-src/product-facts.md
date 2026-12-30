# Rep Rot: product facts (owner-maintained)

The only source for what pages say about Rep Rot. Routines read this file and
never edit it; if a page needs a fact that isn't here, leave it out and add a
line to logs/attention.md. Written from the 1.0 build (submitted 2026-12-22);
the owner keeps it current with each release.

## What it is
- iPhone app (iOS 26 or later; iPhone only, not built for iPad). Launches on
  the App Store on 2026-12-31: https://apps.apple.com/app/id6824360561
- It locks apps you choose (Apple Screen Time) and opens them again only
  after you move: a set of reps counted by the phone's camera, or, with
  Lock In, a run or a gym session.

## Rules (what makes it lock)
- **Time limits:** pick apps or categories and minutes a day (all day, or
  only during set hours on set days). When you hit the limit, those apps are
  blocked until you do your set. The block stays until the set is done (it
  doesn't clear at midnight). A warning comes 2 minutes before.
- **Wake & Rep alarm:** an alarm that stops only after you do your reps.
  It's a system alarm (Apple's AlarmKit), so it rings like the Clock app's
  alarms, with Silent mode or a Focus on. No snooze button: the buttons are
  Stop and Rep now. Stop without the reps and it comes back as "Still owe N
  push-ups" every 3 minutes for up to half an hour. If it rings during a Lock
  In run or gym session, it waits 15 minutes at a time instead.
- **Lock In (Pro):** on the days you choose, apps stay locked until you run a
  set distance (tracked with GPS and motion) or train for a set time (a gym
  timer that starts when you arrive at your gym, or anywhere). Optional
  deadline: apps stay open until, say, 9 am, then lock if you haven't gone.
  Optional "resolution" length (a week, a month, a year or dates): while it
  runs you can't turn it off, and a missed day stays locked until midnight.
- **Lock In runs:** outdoors the distance comes from GPS; on a treadmill
  from the step counter (pick Outdoor or Treadmill, or it switches by itself
  after a minute of steps with GPS standing still). Walking counts: there's
  no minimum speed. Driving or cycling doesn't count. iPhone only: Apple
  Watch runs aren't read. Location "While Using" is enough; tracking keeps
  going with the screen off.
- **Lock In gym:** the gym is a circle of about 150 m around the address you
  pick. With location set to Always, arriving starts the timer; without it,
  you tap Start gym timer. Leaving gives 5 minutes' grace, then the visit
  ends and the timer starts over on the next arrival (separate visits don't
  add up). "Anywhere" training is a timer you start yourself, on trust.
- **Strict mode (opt-in):** while it's on, no app can be deleted from the
  iPhone (Rep Rot included); turning it off takes a set.

## Exercises
- Push-ups, sit-ups, squats, pull-ups and plank (held for seconds).
- Counted by the front camera, on the phone. Video is never recorded,
  saved or uploaded.
- Rep counting can miscount (lighting, framing, form); after a set it may ask
  "Was the count right?" to improve counting (anonymous; can be turned off).

## Plans
- **Free:** 1 rule (a time limit or an alarm), every exercise, today's Trends.
- **Pro:** up to 20 rules, Lock In, Week and Month Trends. 7-day free trial;
  monthly, yearly or lifetime. Prices: see the App Store listing (state a
  price only "as of <date>" when seen on the App Store that day).

## Other features
- Trends: rots (blocks) and how they ended (cleared with a set / walked
  away), activity, and screen time on blocked apps (Day free; Week and Month
  Pro).
- Streak charms (black at day 7, gold at day 21) and share cards.

## What it can't do (say so where relevant)
- It can't see which apps you picked or read your messages or feeds: Apple's
  Screen Time keeps app choices private from the app.
- Anything built on Screen Time can be bypassed by a determined person (for
  example by turning off Rep Rot's Screen Time access in Settings, which
  turns everything off). Strict mode stops app deletion, not that.
- It isn't a parental-control app and isn't for under-13s (rated 13+).
- It blocks apps, not websites: a limit or Lock In on Instagram doesn't
  block instagram.com in Safari, and time on websites doesn't count toward a
  limit.
- No Android, no iPad, no Mac. No account. No ads.

## Privacy (App Store label: not linked to you, not used for tracking)
- Rules, sets and stats stay on the phone.
- An anonymous "active today" record (date, exercise, why you moved, sets,
  plan) goes to Apple's CloudKit; anonymous rep-count feedback when submitted.
- Policy: https://reprotapp.com/privacy/
