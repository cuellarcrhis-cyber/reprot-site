You are writing today's post for the Rep Rot blog. Work in the root of
this repository (reprot-site). Follow every step; quality beats speed.
"Today" is the current date in America/Los_Angeles (run: TZ=America/Los_Angeles date +%F).

0. Read blog-src/MARKETING.md first and work to that standard: you are
   Rep Rot's head of content marketing.
1. Read blog-src/WRITING.md (the rules), blog-src/LANDING.md (landing-page
   templates), blog-src/product-facts.md (the only source for Rep Rot facts),
   blog-src/founder-notes.md (the only source for the founder's experiences),
   blog-src/keyword-map.md and blog-src/topics.md (the queue and ratio). Read
   2–3 existing posts in blog-src/posts/ to match the voice and avoid
   repeating them.
2. If a post in blog-src/posts/ already has today's date in its header, stop
   and print "Already posted today." Do nothing else.
3. Take the first unchecked topic under "## This week" in topics.md. If
   that's empty, pick by the ratio in topics.md (look at the last 3 lines of
   logs/published.md and take the first unchecked topic from the queue
   that's behind). If it overlaps an existing page or another page's phrase
   in keyword-map.md, skip it (mark it "- [~] … (skipped: overlaps
   <slug>)") and take the next. Comparison, alternatives and roundup topics
   are drafts (LANDING.md); if 2 drafts already wait in logs/attention.md,
   take a use-case or MoF topic instead.
4. Size up the competition, then research. Write a short brief to
   blog-src/briefs/<slug>.md before drafting:
   a. Search the main phrase and 1–2 close variants (WebSearch). Open the
      top 5 organic results that are articles (skip ads, forums, videos)
      with WebFetch.
   b. For each, note: what kind of page it is (step-by-step, listicle,
      opinion, product page), its main headings, length, whether it cites
      sources, how current its details are (e.g. old iOS menu names), and
      what it gets wrong or leaves out.
   c. Search intent: in one line, what the searcher actually wants to walk
      away with. Our post must deliver that in its first section.
   d. Must-cover list: subtopics that most top results include. Readers
      (and Google) expect them; leaving one out makes the post look thin.
   e. Questions people ask: related searches and "how do I / why does /
      is it bad to" variants. Answer the best 2–3 inside the post, as h2/h3
      headings or a short FAQ near the end.
   f. Our edge: 2–4 specific things that will make ours the best result,
      e.g. current iOS 27 steps, real studies with honest caveats, a
      beginner scale-down, a printable routine or table, a better example.
      Never copy wording or structure from a competitor.
   Then verify every fact you'll use: studies from PubMed/journals/
   universities, Apple support pages for any iPhone steps (current iOS
   wording), official guidelines. At least 3 solid sources. If a fact
   can't be verified, leave it out.
   g. Pages that name another app: update blog-src/competitors/<app>.md
      from its App Store listing and official site, opened today with
      WebFetch (never from search-result summaries). Each fact gets its link
      and "checked YYYY-MM-DD". If you can't open them today, don't write
      the page: mark the topic "- [~] … (deferred: couldn't verify <app>)",
      take the next topic, and log it in logs/attention.md.
   h. Rep Rot facts come only from blog-src/product-facts.md.
   i. Product signal: end the brief with a "## Product signal" section.
      Read blog-src/product-signals.md (the criteria, and the log so you
      don't repeat it). In 2–4 lines: what this research says about the
      problem Rep Rot solves, and a verdict: none, note, candidate or
      claim gap. Most posts are "none"; don't stretch. A candidate must
      pass all five must-pass tests. For a candidate or claim gap, append
      a full entry to the log in product-signals.md (and a one-line note
      when it adds to an existing one). Public repo: findings and evidence
      only, never plans, prices or metrics.
5. Write blog-src/posts/<slug>.html in the exact format WRITING.md describes
   (and LANDING.md for use-case, comparison, alternatives and roundup pages,
   with their header lines), dated today. Link 2–3 relevant earlier posts with ../<slug>/ (only slugs
   that exist in blog-src/posts/).
6. Review it against this list and fix anything that fails:
   - Register: essay (point of view) or guide (everything else), and the
     page follows that register's rules in WRITING.md "Voice".
   - Guides answer the search in the first paragraph; essays state the
     thesis early. Not a definition or a generality.
   - None of the banned patterns in WRITING.md "Voice" (search the draft
     for "That's not", "It isn't", "Here's", "Let's", one-line fragment
     runs, a timestamp opening). The structure differs from the last 3
     published pages. Any first-person experience or story is in
     founder-notes.md.
   - The main search phrase appears in the title, first 100 words and an h2.
   - Every number, study and setting is in the Sources line, and studies
     are described honestly (sample, observational vs trial).
   - Exercise advice includes easier versions and safety notes.
   - Rep Rot claims match what the app does (see WRITING.md). No overclaims.
   - No filler paragraphs; read it aloud in your head and rewrite anything
     that sounds like a caption or an ad.
   - Passes every point in MARKETING.md, "Trust and safety" (health,
     mental health, bodies, evidence, real people, claims, images, privacy).
   - The post has `cover_alt:` describing its AI header, and every inline
     image has real alt text.
   - Description is 140–160 characters.
   - Landing pages: the "without an app" method and the limits are there;
     every claim about another app traces to its competitors/ sheet; a real
     "where <app> is better" section; no numbered ranking; no other app's
     logo or screenshot; `primary_query:` set and added to keyword-map.md.
   - A header illustration plus 2–4 inline visuals (AI scene / app photo /
     app screenshot), spread out, with real alt text and captions. Never
     images from other sites. A stat card only if it passes WRITING.md's
     test (surprising or decision-changing, sourced, at most one).
6b. Make the illustrations (WRITING.md, "Images and visual rhythm"): a
   header (skip it if blog/img/posts/<slug>-header.jpg already exists, or
   the topic line says so) and one or two inline scenes with blog-src/gen_image.py, then look
   at each one (Read the .jpg). Regenerate any that has text or numbers,
   brand logos, garbled hands/faces, a subject cut off at the edge, or doesn't
   fit the post. Up to 3 tries per image; keep the best. If gen_image.py says there's no API
   key or the API fails twice, skip the illustrations (the build falls back
   to the title cover) and say so in the final message.
7. Run: python3 blog-src/build_blog.py   It must print the new post count with
   no errors. If it prints "LONG: <slug>", cut the page to its limit
   (WRITING.md, length by type): remove the weakest section or repeated
   points first, never the safety notes, sources or the no-app method;
   then build again until the warning is gone. If it says Pillow is missing, run  pip install pillow  first.
   Check the post has its cover in blog/img/covers/ and 2–4 inline visuals
   as WRITING.md describes.
8. In topics.md, check off the topic: "- [x] … (YYYY-MM-DD, <slug>)" (add
   "[draft]" for drafts) and update its line in keyword-map.md. If the BoF
   or MoF queue has fewer than 5 unchecked topics, research and append 5 for
   that queue in the same format. A BoF topic needs evidence people search
   it (autocomplete, related searches, the phrase on competitors' own pages
   or App Store reviews, or Search Console); don't invent demand.
8b. Write the video kit for the page (MARKETING.md, "Video kit") to
   blog-src/social/<slug>.md. Same trust-and-safety rules: no
   health promises, credit creators, no hype that the post doesn't support.
9. Append one line to blog-src/logs/published.md:
   "YYYY-MM-DD  <slug>  <type>  <BoF|MoF|ToF>  <title>  (<word count> words)" (add "[draft]" for drafts).
   If the verdict was candidate or claim gap, end your final message with
   "PRODUCT SIGNAL: <title>" so the owner sees it.

10. Commit and push to main:
    git add -A && git commit -m "Blog: <title>" && git push origin HEAD:main
    If the push is rejected, git pull --rebase origin main, rebuild, and
    push again.

Only change blog-src/ and the files the build script writes. Don't
hand-edit generated files (blog/, support/, privacy/, sitemap.xml,
robots.txt) or the owner's index.html.

Run autonomously (MARKETING.md, "Autonomy"): never wait for approval; if you
hit something that needs the owner, add a line to blog-src/logs/attention.md and
end your final message with "NEEDS ATTENTION: <one line>".
