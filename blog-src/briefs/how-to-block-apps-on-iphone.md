# Brief: how-to-block-apps-on-iphone

- **Post:** How to Block Apps on iPhone (With and Without an App) (how-to)
- **Main phrase:** how to block apps on iphone
- **Variants:** block apps on iPhone iOS 27; block an app on iPhone for yourself; lock apps iPhone
- **Pillar / funnel:** Screen Time, MoF. Links the BoF page block-instagram-until-you-work-out, plus how-to-set-app-limits-on-iphone and turn-off-notifications-iphone.
- **Date:** 2027-01-01
- **Overlap check:** keyword-map.md gives "iphone app limits" to how-to-set-app-limits-on-iphone (setting a daily limit and making it stick with a passcode). This page owns the broader "block" search: which of the iPhone's blocking tools fits which goal (a daily amount, certain hours, a lock for privacy, hiding), with a decision table. It links to the app-limits page for the passcode details instead of repeating them. "How to Lock Apps on iPhone" (MoF queue) is a Face ID page; this page gives Face ID one short section and says what it doesn't do, so that topic can still go deeper later.

## What ranks (searched 2027-01-01: "how to block apps on iphone", "how to block apps on iphone iOS 27 time allowances screen time")

| Result | Type | Headings / content | Length | Sources | Current? | Gaps |
|---|---|---|---|---|---|---|
| Norton blog, "5 simple methods" | listicle | (403 to WebFetch; not read) | — | — | — | — |
| one-sec.app blog | promotional step-by-step with screenshots | temporary blocks (Focus, App Limits, Downtime, after waking), permanent blocks (built-in apps, age rating, downloads, notifications, "100%") | ~1,900 words | none | Jan 2025; uses App Limits / Downtime, no Time Allowances | "100% permanent" overclaims; no iOS version; no Face ID lock |
| freedom.to blog | promotional how-to | Apple restriction settings, adult content, App Store purchases, the vendor's app | ~2,300 words | none | 2023–24, iOS 15 era | mislabels Downtime as limits; no passcode setup; VPN privacy not discussed |
| aura.com learn | parent-focused vendor comparison | Screen Time + four parental-control apps | ~2,500 words | some (Pew, Apple) | 2024; "iOS 9" error | for parents, not adults blocking their own apps |
| androidauthority.com | how-to | (403 to WebFetch; not read) | — | — | — | — |

Takeaway: the top pages are vendor blogs written before iOS 27. None use the current names (Time Allowances, Screen Time Schedule), most mix parental controls with self-control, and none help the reader pick a method by goal.

## Search intent

"Stop myself (or the phone) from opening a specific app, with the settings that work on my iPhone today."

## Must-cover

- Screen Time daily limit (now Time Allowances in iOS 27)
- Blocking by time of day (Downtime → Screen Time Schedule)
- A Screen Time passcode so the block holds
- Always Allowed for essentials
- Locking / hiding an app with Face ID
- Older iOS wording
- Third-party blockers (in general terms)

## Questions people ask

- Can you block one app, not a whole category? → Apple's iOS 27 page describes allowances by category; honest answer plus options.
- Does locking with Face ID stop you using it? → No: it's a privacy lock (Apple personal safety guide).
- Can you block an app completely/permanently? → Delete it; nothing built on Screen Time is bypass-proof.

## Our edge

1. Current iOS 27 steps verified on Apple's own pages today (Time Allowances, Screen Time Schedule, Always Allowed, passcode), with iOS 26 names.
2. A "pick by goal" table: what each tool blocks, what it doesn't, how easy to get around.
3. Honest note that Face ID lock is privacy, not self-control, and which apps can't be locked.
4. Grüning et al. 2023 (PNAS) read in full: a block with an easy exit still cut opening attempts, with the self-selection and no-control-group caveats.

## Facts used (verified 2027-01-01)

- Apple, Set Screen Time Schedules and Time Allowances (iPhone guide): requires iOS 27 (and 27 on all devices); Settings → Screen Time → Time Allowances; Match Screen Time Schedule; slider for daily total; tap a category to adjust; Manage Categories; Screen Time Schedule → turn on Schedule → Add Schedule → days → Time Window; Always Allowed → Add People / Add Apps. Allowances are by category; the page doesn't describe single-app limits. https://support.apple.com/guide/iphone/set-schedules-and-time-allowances-iphb0c7313c9/ios (WebFetch)
- Apple, How to create a Screen Time passcode (126533): iOS 27 steps: Settings → Screen Time → Passcode & Management → Lock Screen Time Settings, four digits, Screen Time Passcode Recovery with Apple Account. Separate from the unlock passcode. https://support.apple.com/126533 (WebFetch)
- Apple Personal Safety guide: touch and hold app → Require Face ID (or Touch ID/Passcode); Hide and Require Face ID → Hide App → Hidden folder at bottom of App Library; can't lock Calculator, Camera, Clock, Contacts, Find My, Maps, Shortcuts, Settings; apps that come with iOS can't be hidden. https://support.apple.com/guide/personal-safety/ipsd0be4c185/web (WebFetch)
- Apple parental controls (HT201304, Dec 2026): "Block App" under Family → Apps & Websites is for a child's account; a blocked app is dimmed. Not used as self-blocking steps. https://support.apple.com/ht201304
- Grüning, Riedel & Lorenz-Spreen, PNAS 2023: field study, 280 iOS users over 6 weeks (no control group, self-selected; coauthor made the app); 36% of opening attempts dismissed; attempts fell 37% (166 → 105 per user); controlled experiment (500 people): option to dismiss mattered most, message alone nothing. https://pmc.ncbi.nlm.nih.gov/articles/PMC9974409/
- Older wording (iOS 26): Settings → Screen Time → App Limits → Add Limit; Downtime; Block at End of Limit (from how-to-set-app-limits-on-iphone sources).

Left out (couldn't verify for iOS 27 on your own device): the current "Allowed Apps" path under Content & Privacy Restrictions, and whether an adult's own Time Allowance can be set to zero or shows "ignore limit".

## Product signal

Searchers split into two goals that the top pages blur: "lock it for privacy" and "stop me from using it." Rep Rot is squarely the second and the page says so. product-facts.md already covers per-app or category picking and the browser gap (logged 2026-12-25). Verdict: **none**.
