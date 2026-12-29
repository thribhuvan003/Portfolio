# Portfolio decisions

## 2026-11-22

- Keep the existing desktop portfolio and Vercel project. Fix the folder and window interactions directly instead of changing frameworks or hosting.
- Use numeric window geometry and animate the inner panel. Dragging and resizing bypass easing; reduced motion disables transitions and automatic quote rotation.
- Give window loops stable keys and keep DOM order fixed. Z-index controls stacking so focusing windows preserves scroll and content.
- Use Geist for interface text, Newsreader for quotations, and the existing Grand Hotel wordmark. Increase small reading text and control sizes.
- Use four short, source-linked quotations from Oogway, Luffy, Sun Tzu and Alexander, as requested. Keep pause and next controls; avoid unsupported internet attributions and decorative quote clutter.
- The user superseded `Thribhuvan (2).pdf` with `Thribhuvan (3).pdf`. Use the exact latest PDF and generate its on-site preview. Match the displayed resume headline and Hyderabad location, with openness to Bengaluru, to the latest document. The degree result and current internship are unchanged.

## 2026-12-23

- Projects are one per row, each with a current 16:9 capture. TrustGrade replaced TabMind so every listed project is live. Order set by the user on 2026-12-29: GATE OS, Unhold, AquaVision, Tray, TrustGrade. No CGPA on the site.
- Say "pull requests merged", not "fixes": three of the 21 are docs or examples. Private employer repositories are not counted.
- The film in `assets/film` loads only when played. Since 2026-12-29 it is the user's own "Little fixes, real impact" (80 s, with sound), used unmodified.
- Resume is the general `Thribhuvan_P_Software_Engineer.pdf` (updated 2026-12-29, 21 merged PRs). Location is Bengaluru and the degree ends Sep 2026, to match it.

## 2026-12-29

- Every visit opens light. Dark is only the visitor’s tap and is not remembered.
- No welcome popup; the dock shows names instead. Background was folded into About Me.
- The homepage leads with merged PRs: logos link straight to the pull request (list in `HERO_OSS`).
- Open Source shows five one-line fixes, then "Show all". Projects are a picture, one line and links.
- Quotes are desktop and tablet only.
- Keep `assets/shots/aqua-before.jpg` and `aqua-after.jpg`: the film script outside this repository reads them.
- From 1181px wide, merged work is a card top-left that mirrors the quote. Check layouts at real browser heights (1366x641, 1536x790), not full-screen ones.
- Project covers live in `assets/covers`; `assets/shots` stays for the film.
- Vercel Web Analytics uses the two script tags in `index.html`, not `@vercel/analytics`: the site is plain HTML with no build, so the Next.js component cannot run here.
