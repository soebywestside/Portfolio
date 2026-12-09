# Portfolio – Anders Kirkemann Søby

Personal job-search CV and portfolio, published with GitHub Pages at
https://soebywestside.github.io/Portfolio/

Static HTML only: no build step, no framework. Each page is one self-contained
`index.html` (inline CSS, inline JS where needed). Pushing to `main` deploys the site.

## Structure

```
index.html            Front page (Danish): hero with portrait and profile, CV (education, coaching
                      and volunteer work, jobs, skills), then project intro with key figures and
                      four project sections
img/                  Photos for the front page (portrait.jpg, headcoach-field.jpg)
uddannelse/           Education sub page (Danish): thesis, bachelor project, internships
                      (DVF, VK Kono), selected exam projects, courses, competence profile
om-mig/               About sub page (Danish): Anders's path into sport and how he coaches
                      and leads; linked from the front page hero ("Mere om mig")
badgers-film/         Case study: film tool for Odense Badgers (Danish)
cycling-ai/           Case study: AI_bike_analyst (Danish), screenshots in cycling-ai/img/
ref-clock/            Case study: Ref Clock Garmin referee app (Danish)
```

The front page links to each case study with a "Læs hele casen" button. Each case
study and the education page link back with "← Tilbage til portfolio" (`href="../"`)
at the top and bottom. The front page's Uddannelse section links to `uddannelse/`.

## Audience and purpose

Sent with job applications in Danish sport: specialforbund, DIF/DGI/Team Danmark,
municipal sport and health roles, and AI/digital roles in sport. The site is both a CV
and a portfolio: the CV comes first, then the projects showing how Anders uses Claude
and builds AI and digital tools in practice.

The education page is summarised from Anders's own reports in his study folders
(OneDrive Kopi\Idræt & Sundhed: Kandidat\Speciale\Speciale samlet.pdf,
Bachelorprojekt\Bacheloropgave.pdf, the DVF reflection report, the VK Kono evaluation
report and exam papers). No grades. Never publish anything from the diplomas or diploma
supplements (they contain his CPR number), interview recordings, participant data or
co-students' names; leave out internal conflicts described in the reports.

CV content comes from Anders's own CV (newest version: `Anders K Søby CV.pdf` in his
Jobsøgning folder, outside this repo). Only use facts from there or from Anders himself.

## Content rules

- **Accuracy first.** Never invent or inflate results, numbers or experience. Every
  figure on the front page must come from a case study or from Anders himself. If a
  tool is unfinished, say so (e.g. full-game snap detection still needs tuning;
  Ref Clock has not been tested in a real game yet).
- **Language:** the whole site is in Danish (case studies translated December 2026;
  the English versions are in git history). If a word or expression has no natural,
  everyday Danish equivalent, keep the English one rather than inventing a Danish
  word. This covers American football terms (snap, line of scrimmage, down, run/pass,
  play clock, chains, chain poles, down box, line to gain, fumbled punts) and
  technical terms (optical flow, similarity transform, homography, paint
  mask, shuffled labels, cross-validation, image features, pretrained, logistic
  regression). Never "kædepæl", "down-markør", "linjen til first down" and similar.
  Plain Danish words that the Danish IFAF rulebook also uses stay Danish
  (boldbesiddelse, spark, straf, serie). Anders keeps "chains" and "chain poles" in
  English even though the rulebook says "kæden". Use Danish decimal commas (0,5 yd). Screenshots show the tools' English UI;
  the captions say so. Back links read "← Tilbage til portfolio".
- **Wording:** "playbook", not "playbog".
- **Contact:** email only (anderssoeby@gmail.com). Do **not** put a phone number on
  the site.
- **Photo credit:** game photos by Linding Productions must keep the credit, both in
  the figure caption and in the footer.
- **Privacy:** no game footage or identifiable players from other clubs; no personal
  data such as body weight; GPS routes stay out.
- Danish style: concrete and plain, no buzzwords or AI-sounding phrases.

## Design

Matches the three case studies.

- CV sections: rows with the dates in a left column (stacked on phones under ~620 px);
  skills as cards. The CV bands use the ink colour as accent, not a project colour.
- Fonts: Barlow Condensed 700 for headings, Inter for body (Google Fonts).
- Portraits and the photos on om-mig/: rounded corners (8 px) and a soft shadow, no
  coloured border line (Anders found the green bottom line didn't fit). No captions under
  the om-mig photos.
- Dark title band (`--night: #14171c`) with portrait. A second dark band introduces the
  projects with a row of four key figures.
- One full-width band per project, alternating white and light grey, with a 6 px top
  border in the project's accent colour:
  - Odense Badgers: turf green `#1d6b3a`
  - AI_bike_analyst: power red `#d8311f`
  - Ref Clock: flag yellow `#f2c200` (use `#8a6d00` for yellow text on white)
  - Data analysis: blue `#2f62d8`
- Text beside image on desktop, stacked on phones (breakpoint around 820 px).
- Supports light and dark mode via `light-dark()`.

## Working conventions

- Keep images small: resize photos to at most ~1600 px wide and compress (JPEG
  quality ~82). Portrait is about 640 px wide.
- After changes, check pages at desktop (~1200 px) and phone (~390 px) widths before
  committing.
- Commit messages in English, short and descriptive.
