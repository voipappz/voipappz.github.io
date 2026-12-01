# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Engineers evaluating the platform: a developer or telecom engineer at a telecom
operator, service provider, call center or software company who wants to test
real calls against it before choosing an edition. Confirmed by the owner on
2026-12-01 as the primary person filling in the sign-up page. The home page also
speaks to the people who buy; they are a secondary audience.

## Product Purpose

VoipAppz is VoIP infrastructure a company runs with its own carriers, its own
infrastructure and its own product on top: voice, messaging, contact center and
billing as a platform. This site is its public face: it explains the platform,
lists the editions, and turns a visitor into someone testing it.

## Positioning

No vendor lock-in. The customer brings the carriers, chooses where each part
runs, and (Enterprise) holds the full source code. Trusted since 2015.

## Operating Context

- The site is plain HTML and CSS on GitHub Pages: `index.html`, `style.css`,
  `legal.css` for sub-pages, `fonts/`, `images/`, `logos/`. No build step. A
  push to `main` is a release.
- The site holds no keys and runs no server code. Its content security policy
  allows scripts and requests only to itself and the console
  (`console.voipappz.com:9443`), which serves the chat widget.
- An evaluating engineer works in a terminal: the site shows the node install
  command and the `voipappz` CLI, and links the installer on GitHub.

## Capabilities and Constraints

- Editions, as the site states them: **Hosted Lite** (we run it, every
  feature, free while testing), **PRO** (voice nodes at the customer's site,
  managed from our hosted control system), **Enterprise** (everything
  self-hosted, with the source code).
- **Sign-up** (decided 2026-12-01): a Lite sign-up gives an account on the
  shared hosted control system; no server is created per sign-up. Access
  starts only after VoipAppz staff approve the request. PRO and Enterprise
  sign-ups are requests that staff follow up.
- The sign-up form is a section of the home page (`index.html#signup`); the
  edition buttons under Editions open it with that edition chosen.
- Not built yet: the sign-up backend (recording a request, the emailed code,
  staff approval). Until it exists, the form's last button opens the
  visitor's own email app with the request addressed to VoipAppz, and the
  page says the request is sent only when they send that email.
- Undecided: payment; whether approval ever becomes automatic.
- The installer repository linked from the home page is private today, so its
  `curl` commands do not work for a visitor outside the organization.

## Brand Commitments

The name VoipAppz and the existing identity of this site: its wordmark and
badge, its typefaces, its colours and its pill buttons, as `style.css`,
`legal.css` and `fonts/` define them.

## Evidence on Hand

- Customer names in the "Trusted by" strip of `index.html`.
- The install commands and CLI examples in `index.html`.
- No testimonials, benchmarks or prices beyond what `index.html` states; none
  may be invented.

## Product Principles

1. The customer keeps control: their carriers, their infrastructure, their product.
2. Say what happens next, exactly: who acts, and when.
3. Show the real command, not a description of it.
4. Nothing is promised that the platform does not do today.
