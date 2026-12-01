---
version: 1
slug: "signup-html"
primary_target: "signup.html"
related_targets: []
---

# signup.html

Scope: the public sign-up page of voipappz.com. Mode: Operate (the visitor completes a task). Built code-first; no image generation exists in this session.

Audience and job: an engineer evaluating the platform asks for a test account in four short steps and leaves knowing exactly what happens next. Content: the three editions as the home page words them, the node install command from the home page. Constraints: plain HTML/CSS/JS, no build step, the site's content security policy, no keys in the page. Access is approved by staff; nothing is created by the page.

Unresolved: the sign-up backend does not exist. Until `SIGNUP_ENDPOINT` is set the page runs as a preview, says so, sends nothing, and is not indexed or linked.

## Direction contract

THESIS: The page is the form. The first thing an engineer meets is the first question, with the whole path visible; it refuses the category default of a marketing hero and three benefit cards stacked above a form.

OWN-WORLD: the site's incumbent world, unchanged: cream ground, peach sticky header, black 2.5px outlines, white panels with a hard black offset shadow, black pill buttons that lift onto a teal shadow, yellow for the chosen option and for code; Bricolage Grotesque headings, Poppins text, monospace only for the code and the commands.

STORY: the visitor understands it is four steps and that a person approves the request; believes nothing is hidden, because each step says what happens next; sends the request and, for Lite and PRO, leaves with the real node install command.

FIRST VIEWPORT: header; a left-aligned heading "Get a VoipAppz test account" and one sentence in the 46rem column; the four named steps in a row; the outlined form panel with step one's three fields. The primary action, the black "Continue" pill, sits at the panel's bottom right, above the fold at 1280x800.

FORM: one column, one stepped form, a persistent named step list. seed: none (pinned) "Four steps: 1 You (name, company, work email), 2 What you need (edition Lite/PRO/Enterprise, users, region), 3 Verify (emailed code), 4 Result" and "matching the site's existing style". Signature interaction: the edition is chosen from three full-width rows that each say who runs what, and the result panel is written for the edition chosen. Motion: a step change is one 180ms move; nothing else animates.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
