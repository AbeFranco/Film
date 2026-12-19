---
type: site-update
date: 2026-12-19
source: Claude thread "Rebuild abrahamfranco.com as a full template", from the page map doc "abrahamfranco.com page map" (claude.ai, 2026-12-19) and Abraham's 2026-12-19 ask to rebuild the site as a full template
status: pending
branch: site-rebuild-dec-2026
---

# Site update: full rebuild from the December 2026 page map

The site grows from 3 pages to 8. Nothing here is on `main`. Every open item
is marked on the page itself with a yellow `[bracket]` so it can't be missed,
and every one has to be filled or removed before this merges.

Note: `wiki/marketing-claims-audit.md` is not in this repo. The gate below was
run against `inbox/applied/` and `inbox/2026-09-18-homepage-rebuild.md`
instead. Check it against the vault copy of the audit before merging.

## New and rebuilt pages

| File | Purpose | Nav |
|---|---|---|
| `index.html` | Home: who, where, three doors | brand link |
| `blessed-corner.html` | Case study, same address as before so old links work | footer, every page links to it |
| `customer-story-films.html` | Business Films, the main offer | yes |
| `nonprofit-school-films.html` | Nonprofits & Schools; today's Test Run, $25,000 campaign, Regional and the year structure moved here unchanged | yes |
| `story-vault.html` | Story Vault | yes |
| `stories.html` | One card per public film | yes |
| `about.html` | Person page | yes |
| `contact.html` | Phone, email and city in plain text, plus a short form | yes |
| `site.css` | Shared styles for the new pages | |
| `robots.txt`, `sitemap.xml`, `llms.txt` | Search and AI setup | |
| `assets/images/og-default.png` | Copy of `assets/logos/LOGO AbrahamFranco dot com.png`, used as the share image | |

`licensing.html`, `use.html` and `sponsorship.html` are untouched. They still
load `style.css` and are still publicly reachable. Licensing is linked from one
line on the case study, pending Abraham's call.

## The gate: claims carried onto the new pages

All of these were already live after the September truth pass, or come from
the film itself.

- Midland ISD post: 1,300+ reactions, 184 shares. VERIFIED (live, Sept audit).
- Fannin Elementary separate post: 181 shares. VERIFIED (live).
- Chick-fil-A Midland shared it. VERIFIED (live).
- Screened at the Ector Theatre, as a short before a feature. VERIFIED (live on licensing.html).
- Odessa American feature, linked. VERIFIED (live, link in place).
- May 12, 2025: Midland ISD and Fannin Elementary held a one-time Mr. Curtis Day celebration. VERIFIED (live). Worded as a one-time event, never as "inspired by the film".
- Film length 2:37. VERIFIED (Sept 18 player check).
- "About twenty years" on the corner. From Mr. Curtis in the film: "at least about 20 years, maybe longer." The old page said "over 20 years"; the new pages follow his own words.
- Test Run, $25,000 campaign, Regional, travel rate, year structure, bonus-film tease: copied word for word from the September homepage.
- Seven years at UT Permian Basin, most recently as digital officer. VERIFIED (live).

## Self-stated, filled from Abraham's resume (Dropbox, Dec 2025). Confirm before merge.

- KOSA-TV, CBS 7, Odessa: photojournalist, then creative director of Studio 7 and co-chief of photography. (About page, home strip, llms.txt.)
- B.A. in English, The University of Texas at Austin.
- Conversational Spanish.

## Held, not on any page

- TAPB and Headliners awards. Held under the Sept 18 file until Abraham checks the certificates. The resume lists Headliners 2010 and TAPB 2011 and 2012, which differs from the "three years running, 2010 through 2012" wording in the Sept 18 file.
- CBS7 coverage. The page map said "CBS7 covered the story"; nothing in the repo supports it, so it's left off.
- "Filled the Ector Theatre" (page map). Not verified, left off.
- Mary Kate Hamilton quote and the four public-comment testimonials. Consent still NOT ASKED.
- First Friday Odessa logo. What First Friday did with the film isn't recorded here.
- Any client film beyond The Blessed Corner, including Shellie's.

## Placeholders on the pages (yellow brackets)

1. Business Films starting price.
2. Business Films: film length, number of short cuts, photo count, weeks to delivery.
3. Story Audit price.
4. Do the Test Run, $25,000 and Regional prices still stand?
5. Mr. Curtis's full name, with his and Midland ISD's OK.
6. Links to the Midland ISD, Fannin and Chick-fil-A posts, and the Ector Theatre date.
7. "Why it worked" on the case study is a draft in Abraham's voice. Rewrite it.
8. Check the transcript against the final cut (the auto-captions heard "Fred"; the page says "friend").
9. Credits: anyone else who worked on the film.
10. Keep licensing as one line on the case study, or drop it?
11. Photos: Abraham on location (home and About), and The Blessed Corner poster saved as `assets/images/blessed-corner-poster.jpg` (the video data points to that path).
12. Vimeo, YouTube, Instagram and LinkedIn links.
13. Other organizations that can be named (Nonprofits & Schools, About).
14. Contact: reply time, a booking link if any, and a form service so the form sends from the page (today it opens the visitor's email app).
15. Kinds of businesses to name on Business Films.

## Behind the scenes

- Structured data on every new page: Person and ProfessionalService (Midland, Odessa, Permian Basin), a Service per offer, and a VideoObject for The Blessed Corner with Abraham as director and the full transcript.
- VideoObject `uploadDate` is set to 2025-04-28, the date on the master file in Dropbox. Swap in the real Vimeo upload date if it differs.
- `robots.txt` lets every crawler in and points to the sitemap.
- `sitemap.xml` lists the new pages plus licensing and use.
- `llms.txt` is a short plain summary of who Abraham is, the offers and the film.
- After launch: submit the sitemap in Google Search Console, set up the Google Business Profile, and run the five baseline AI questions again at 60 days.

## Do not touch

- `CNAME` (still `abrahamfranco.com`).
- `licensing.html`, `use.html`, `sponsorship.html`, `style.css`.
