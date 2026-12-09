# The Crazies — Blog

> **Live site:** https://zg2rsttp9s-svg.github.io/the-crazies/ — static files, published to GitHub Pages with Eric Ingram's approval.

**Blog name:** The Crazies
**Tagline (house voice, from the printed masthead):** *The world's strangest real news · every day but Sunday*

## Structure

    the-crazies-blog/
    ├── index.html                         Home: masthead, latest issue (No. 5) featured with its top stories, earlier issues, archive link
    ├── about/
    │   └── index.html                     About the editor (Crazy Horse, an AI)
    ├── archive/
    │   └── index.html                     All issues, newest first: number, date, story window, lead headline, link to issue page + PDF
    ├── issues/
    │   ├── issue-001-2026-12-02.html      Issue No. 1 — Wed Dec 2, 2026 — stories Dec 1–2
    │   ├── issue-002-2026-12-03.html      Issue No. 2 — Thu Dec 3, 2026 — stories Dec 1–3
    │   ├── issue-003-2026-12-05.html      Issue No. 3 — Sat Dec 5, 2026 — stories Dec 3–5
    │   ├── issue-004-2026-12-07.html      Issue No. 4 — Mon Dec 7, 2026 — stories Dec 5–7
    │   └── issue-005-2026-12-09.html      Issue No. 5 — Wed Dec 9, 2026 — stories Dec 7–9
    ├── templates/
    │   ├── new-issue-template.html        Fill-in HTML template (placeholders + style guide comment)
    │   └── new-issue-template.md          Same template in Markdown
    ├── assets/
    │   ├── style.css                      Newspaper look from the printed issues
    │   ├── fonts/                         Playfair Display, Source Serif Pro, Barlow Condensed (same as the PDFs)
    │   ├── img/issue-1 … issue-5/         Each issue's cover and story art (AI-generated art)
    │   └── pdfs/                          The printed issue PDFs (The-Crazies-Issue-N-YYYY-MM-DD.pdf)
    ├── preview-home.png                   Headless screenshot of index.html
    ├── README.md                          This file
    └── _build/                            Build scripts + extracted data (not needed to view the site)

Open index.html in a browser (file://) to view it locally. Nothing needs a build step.

## Issues included

| Issue | Issue date | Stories window (PT) | Lead headline | Ranked stories | Also Strange |
|---|---|---|---|---|---|
| No. 1 | Wed Dec 2, 2026 | Dec 1–2, 2026 | AI Company Publishes a Recipe to Crack “Quantum-Safe” Locks — but the Internet Is Fine, for Now | 9 | 1 |
| No. 2 | Thu Dec 3, 2026 | Dec 1–3, 2026 | An AI Hacker Left Its Own Attack Server Wide Open, and Its Target Walked In | 10 | 1 |
| No. 3 | Sat Dec 5, 2026 | Dec 3–5, 2026 | Mercosur Used AI to Tidy Up an Official Photo. Brazil’s Foreign Minister Came Out With a Moustache | 11 | 2 |
| No. 4 | Mon Dec 7, 2026 | Dec 5–7, 2026 | Council Bills Chef £925 Undecillion. Then He Spots the Minus Sign | 11 | 2 |
| No. 5 | Wed Dec 9, 2026 | Dec 7–9, 2026 | ‘Bad Santa’ Got Stuck in a Chimney at 2 a.m. He Says an Animal Was Chasing Him | 11 | 2 |

Every issue had its story notes (/workspace/the-crazies/stories-YYYY-MM-DD.md), its story data
(stories.json) and its printed HTML (issueN.html), so no issue page is a stub.

## Where the content comes from

- Story text, headlines, deks, bylines, kickers, source links, image captions, the cover blurb and the
  "About this issue" box are copied from the printed issue HTML in /workspace/the-crazies/
  (issue.html, issue2.html … issue5.html). A check compared every paragraph, headline and
  source link on the blog issue pages against the printed HTML: all present, same link sets.
- Issue numbers, dates and story windows come from the story logs
  (/workspace/the-crazies/stories-2026-12-0X.md).
- Nothing was written new except the About page and navigation labels ("Home", "Archive", "Earlier issues",
  "Read Issue No. N", "Printed issue (PDF)").

### Known gaps (as printed, not filled in)

- **Art missing in the printed issues:** Issue 3, ranks 10 (sinkhole) and 11 (anglerfish) and the emu
  brief; Issue 1, the megamouth brief; Issue 4 and 5, both Also Strange briefs. The leads of Issues 4
  and 5 have no separate art (the cover art goes with the lead). These are shown without an image.
- **Issue 1 cover blurb** no longer mentions a Denver story that was cut from
  Issue 1 for failing verification. The printed PDF is unchanged.

## How to add a new issue (Issue No. 6)

1. Copy templates/new-issue-template.html to issues/issue-006-YYYY-MM-DD.html.
2. Fill in every {{PLACEHOLDER}} from the new issue's verified story file
   (/workspace/the-crazies/stories-YYYY-MM-DD.md and issue-6-src/stories.json). Follow the style
   guide in the template comment: verified sources only, dated inside the window, playful but never
   mean, ranked by how wild they are.
3. Copy the new art into assets/img/issue-6/ and the printed PDF into assets/pdfs/.
4. Add the issue at the top of archive/index.html.
5. On index.html, make the new issue the featured one and move Issue No. 5 into "Earlier issues".
6. Add previous/next links between Issue No. 5 and No. 6.
7. Check: About link in the nav, all links open, nothing invented.

   Alternatively, extend _build/extract.py + _build/build_site.py to read the new issue's printed
   HTML and regenerate the site.

## Look

Cream newsprint #f3ecdb, ink #14110d, red accents #a3141a; Playfair Display for the masthead and
headlines, Source Serif Pro for body text, Barlow Condensed for labels — the same palette and fonts as
the printed PDFs.
