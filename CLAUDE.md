# CLAUDE.md

The site is the YAML pages (`pages/`) and journal articles (`news/`), each of
which `scripts/build.js` draws into its own HTML file (`layout.html` around
the markdown) at its own address: `/` for home, `/<slug>/` for a page,
`/journal/` and `/journal/<slug>/`, and `/404.html`. What sits in a
`disabled/` folder isn't served, and its old address must forward somewhere:
`redirects.yml` maps each retired address to a live one (the build fails on a
disabled page without an entry; add one too when deleting a page or article).
The browser gets the page it asked for whole; then its one script
(`js/site.js`) fetches every other page in the background (`js/nav.js`) and
swaps them in place on a click, so moving around is instant.
`README.md` covers the layout and the make targets. After editing, build and
look with:

    make build      # or make run: http://localhost:3000, rebuilt on save

`make run` (`scripts/dev.js`) serves `public/` the way GitHub Pages does, builds
it again on every save in the sources, and reloads every open page over a
WebSocket (`/__dev`) whose script the dev server adds to the pages it answers;
it is never in `public/`, so never on the site. A failed build shows its error
over the page. `PORT=` changes the port.

`public/` (every page, `rss.xml`, `sitemap.xml`, `version.json`) is build
output: git ignores it, and CI builds and deploys it on every merge. marked,
js-yaml, esbuild and the font (`firacode`) come from npm (`package.json`,
pinned, with its lockfile); nothing is vendored. Link a page as `/<slug>/` and
an article as `/journal/<slug>/` (with the slash); `make check` fails on a
link that leads nowhere in `public/`, and on an old `/?slug=` address. Those
old addresses still work for visitors: Cloudflare 301s them
(`terraform/rulesets.tf`), and the home page sends on any it misses.
After a deploy that moves or retires anything, `make old-links` opens every
address the site has ever had (from the git history) in a real browser
(`~/.cloakbrowser`) against the live site; each must land on a live page.

Every file a page asks for carries a cache key, `?v=<number from its
content>`, stamped by the build (`scripts/build.js`); never write or bump one
by hand. In markup (`layout.html`, a page, an article) write the bare address
(`/images/x.webp`); the build keys every local `src=`/`href=` it draws.
`version.json` names the keys the pages load, and `js/version.js` offers an
open tab "Reload" when they've moved on. Each deploy purges Cloudflare's
copy of the site after GitHub Pages publishes. When checking the live site,
add a throwaway query (`?probe=$RANDOM`) and never fetch a fresh `?v=` address
during a deploy: it could cache the old file under the new key.

Every change reaches `master` through a pull request (`scripts/ship.sh`), and
the merge is the deploy: `.claude/rules/cicd.md` is the pipeline. The
repository's GitHub settings and the zone's Cloudflare configuration are
Terraform (`terraform/`, its README): change them there, never by hand; the
merge plans in CI and applies after the owner's review.

## Writing rules against slop and AI-isms

These rules bind every sentence written for this project: its docs and READMEs, site and UI copy, this file, commit messages and pull request bodies. The owner adopted them on 2026-12-16 from the house style of the owner's publishing work, where readers who spot one AI-ism stop trusting the rest. They apply to our own sentences only, never to what we quote, to code or to program output.

The journal articles in `news/` are the owner's own writing. These rules bind what an agent writes here, and never rewrite the owner's words unasked.

### The four tests

- **The deletion test:** Delete the sentence in your head. If every fact, step, command and needed transition survives, the sentence was ceremony. Cut it.
- **The room test:** Read it aloud to the people who use this project. Rewrite any sentence nobody would say to that room.
- **The deep tell:** The writing is smooth and empty. Every sentence is the safest one available, and the reader could have guessed it from the heading. The cure is the particular fact: the file, the flag, the command, the version, the date, the number that does not round off.
- **The absurdity test:** Ask what the opposite claim would be. If no serious project would claim the opposite ("untested", "badly designed", "insecure by design"), the claim is table stakes. Delete it.

### Cut first, never synonym-swap

When a phrase fails these rules, delete the whole sentence or lop off the clause. Nearly every time, that is the fix. Never trade the bad phrase for a thesaurus neighbour ("live and verified" for "fully operational", "seamless" for "frictionless"). That puts a new coat on the same disease. A sentence that adds no concrete fact about the project, its code or its users goes. Shorter beats padded. A reader can scroll to what they want, so do not summarize what sits a screen away. The owner's verdict on padded copy was "too much words", and "be more interesting, shorter and concise".

### Ceremonial AI-speak (twelve kinds)

Ceremonial language performs a virtue of good writing (fairness, rigor, depth, punch) instead of doing the work.
1. **Rating:** grading the thing before stating it ("a powerful feature", "an important note", "famous", "notable", "interesting", "significant").
2. **Performed credit:** "to its credit", "in fairness to the old design".
3. **Performed honesty:** "to be clear", "honestly", "to be candid", "we must admit".
4. **Reflex contrast:** "not X, but Y" where nobody claimed X, "Rather than X, we Y", "It is not merely X. It is Y.", or the same shape repeated nearby. State what the thing does first.
5. **Pointing:** "Note that", "Notice", "It is worth noting", "Keep in mind", "Importantly".
6. **Stingers:** a closing line that restates the paragraph or adds only cadence ("That is the whole point.", "No setup required."). A page's one closing tagline, where the project has one, is the only exception.
7. **Ventriloquism:** what an absent party (the author, an attacker, a reviewer, "most users") would think or do, with nothing behind it.
8. **Fake dialogue:** a question no real reader would ask, answered at once ("Why does this matter?", "What does this mean for you?").
9. **Stage directions:** "Let's look at", "Below we cover", "As we will see", "Next, we turn to".
10. **Metaphor on autopilot:** a figure extended after it stops adding meaning. Prose about the system uses the technical word.
11. **Authority garnish:** a quotation, standard or well-known name decorating a point already made.
12. **Doc-talk:** a sentence whose subject is the page, the section, the document or its plan ("This page explains", "The next section covers", "As described below"). Open a section with the fact, the case or the command. End it on the last fact, not a pointer. A cross-reference is a plain link on the words it is about.

### Machine fingerprints

1. **Signature words:** seamless, seamlessly, robust, comprehensive, meticulous, rigorous, pivotal, crucial, vital, indispensable, delve, tapestry, landscape, testament, underscore, showcase, leverage, utilize, facilitate, foster, bolster, paradigm, synergy, holistic, streamline, empower, supercharge, unlock, magic, revolutionize, game-changing, cutting-edge, battle-tested, production-grade, rock-solid, first-class, high-signal, out of the box, clean, modern, sleek, minimal (state the exact line or dependency count instead), premium, intricate, vibrant, multifaceted, nuanced, embark, garner, boasts, interplay, indelible, quietly, load-bearing, deeply rooted, realm of, resonate with, navigate the, valuable insights. One may be the exact word. A cluster is a fingerprint. Use the plain word.
2. **Empty intensifiers:** truly, genuinely, profoundly, remarkably, incredibly, notably, importantly, furthermore, moreover, additionally.
3. **"Serves as" for "is":** "serves as", "stands as", "acts as", "functions as", "marks a shift", "represents a turning point". Write "is", "was", "has" or "uses".
4. **Significance asserted, not shown:** "a key role", "a lasting impact", "sets the stage", "a broader movement", and the trailing clause that adds it (", ensuring...", ", enabling...", ", highlighting...", ", underscoring...", ", reflecting...", ", culminating in...", ", paving the way..."). Give the fact that shows it, or cut.
5. **Vague attribution:** "experts agree", "researchers note", "many users want". Name who, and where, or state the fact.
6. **Hedging disclaimers:** "should be read as ... rather than ...", "does not by itself", "details are limited". Say what is known, or leave it out. A qualification stays if it adds a distinction and goes if it only lowers the claim.
7. **Vague connection:** "associated with", "connected with", "integrates with", "works with", where the plain relation belongs (calls, reads, writes, stores, sends, runs).
8. **Elegant variation:** cycling names for one thing. Name the project the same way every time, never also "the tool", "the platform" and "our solution" in one page. A file, a command or a function is named by its exact name every time.
9. **The reflexive three:** three adjectives or three clauses as a habit of rhythm. Give two when there are two.
10. **"From X to Y" and "whether ... or":** breadth gestured at with nothing named between. Name the things.
11. **Formula openers and closers:** "In today's world", "At its core", "In summary", "In conclusion", "remains relevant", and the closing paragraph that restates and ends on uplift ("Together, these pieces form...").
12. **Stiff synonyms:** utilize, facilitate, commence, prior to, in order to, authored. Write use, help or let, begin, before, to, wrote.
13. **Uniform rhythm and symmetry:** every bullet the same length, every section the same size, every table cell a full sentence. Give the weight where the matter is. Use short lines for verdicts and turns, and longer sentences joined by commas or "and" for walking through an example. A run of short sentences all the way through reads as a drum.
14. **Project slop:**
    - **Feature stacking:** four or more products, flags, versions or figures crammed into one sentence with parenthetical asides. One claim per sentence. Version pins live in the lockfile, not in prose.
    - **Code font as decoration:** backticks mark only what a reader types or finds in code (commands, flags, paths, package names, identifiers, config keys). Never put numbers, ratios, percentages, years, slogans or plain product names in code font.
    - **Link and path stuffing:** a link sits on the words it is about, once per section. Never trail a claim with a parenthesis of links and paths.
    - **Defining the project by absence:** "zero dependencies, zero servers, zero config". Say what it runs on. "Zero" stays only for a measured fact a reader relies on, said once.
    - **Brand words as filler:** the project's slogan words repeated for cadence. A slogan appears once, where it belongs.
    - **Ceremonial headings:** "Founding doctrine", "Abstract (TL;DR)", "Manifesto", "Philosophy". A heading names what its section holds ("How installs work").
    - **Status narration:** "settled and implemented", "live and verified". A status appears once, where status is tracked, with the test or date that shows it.
15. **Boasting of table stakes:** never advertise competence every serious project already has ("fully tested", "carefully designed", "secure by design", "privacy-first", "production-ready", "well-documented", "blazing fast"). Announcing basic competence sounds like an amateur trying to prove legitimacy. Name what only this project has, or say nothing.
16. **Universal claims:** "every", "all", "always", "never" and "any" appear only with a count, a test or the code behind them.
17. **Say it once and stop:** no tail that restates what the sentence said (", so you stay in control", "in a fully automated way"). End the sentence on its fact.
18. **Name the actor:** write the program, the command, the user or the maintainer as the subject. Use "we" only for a decision the maintainers made, and never to praise the project.

**Never flagged:** a contrast that corrects something a real person or document actually claimed, a quotation that supplies the evidence, a short line that delivers a new claim, concrete plain writing with real objects in it, and a word used in its literal technical sense. Never flag anything only because it sounds like AI. Judge what the sentence does.

### Punctuation and sentence shape

- **No semicolon** in our sentences. Split the sentence or join it with a comma and "and".
- **No long dash,** em or en. Write ranges as "60 to 130".
- **Colons** only after a bold lead-in label, before a list, table or code block, and inside code, quotations, titles, times and references. Never mid-sentence to stage a punchline.
- **Straight quotes only,** never curly quotes.
- **Sentence case** in headings, "and" never "&", no trailing period on headings, labels, buttons or table headers.
- **No exclamation marks and no emoji** in prose, headings, badges, tables or UI labels. Use plain words (Yes, Caveat, No).
- **Plain, active sentences:** name the concrete actor and use a direct finite verb. Average 12 to 25 words. Split any sentence past 35 words. Keep paragraphs to 2 to 4 sentences.
- **No double negatives or murky abstractions:** write the plain positive ("runs on one machine"), never "no X is ever indispensable".
- **No ambiguous "it", "this" or "that".** Name the thing.
- **One sense per key term.** Introduce a technical term once, say it plainly, then use it without apology.
- **Quotations** keep their source's words and punctuation exactly, semicolons and dashes included.
- **The template check:** if a heading, summary or claim would still fit after swapping in another project's name, rewrite it with this project's own nouns and measured figures. Never invent a claim or a placeholder number.

### How writing is checked

For a new page or a rewrite, a fresh agent that did not draft the text audits it read-only and fixes nothing. Each finding gives its place, the exact quote, its kind, why it does no work (one line), the fix (cut it, or a rewrite using only facts already there) and a confidence (high, medium or low). The audit reads the first and last sentence of every section for doc-talk and stingers, and ends with the five most overused patterns. A separate pass applies the findings. The writer never grades its own work. When the owner bans a new phrase, add it to this section in the same change.
