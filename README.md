# objectthink.com — redesign

A dark, terminal-styled single-page developer portfolio for **stephen eshelman**.
No frameworks, no build step, no JS dependencies — one HTML file per page, system fonts only.

## What changed

| Area | Before | After |
| --- | --- | --- |
| Structure | 5 pages (Beautiful Jekyll blog theme) | One page, six anchored sections + `/privacy` page |
| Look | Serif blog chrome, centered layout | GitHub-dark terminal aesthetic, monospace headings |
| Avatar | `SNE-XRAY.JPG` (96 px) | LinkedIn profile photo (`/assets/img/avatar.jpg`, 119 px) |
| Privacy | `/privacy` page existed but was **not linked anywhere** | Linked in the hero-era nav, in a first-class Resources card, and twice in the footer |
| Resume | Nav link only | First-class Resources card (highlighted) + nav button + hero CTA + footer |
| Skills | None on the site | Dedicated Stack & Tools section (from the resume) |
| Resources | A nav dropdown with 2 links | A proper section: resume, privacy policy, Beautiful Jekyll, Learn markdown |
| Old URLs | `/aboutme`, `/mywork`, `/myworkspace`, `/myphilosophy` | Redirect stubs jump to the matching anchors — nothing breaks |

Every resource and link from the old site is preserved:

- email `stephen.n.eshelman@objectthink.com`
- github.com/objectthink · twitter.com/objectthink · linkedin.com/in/objectthink
- resume → resumonk.com/objectthink
- resources → beautifuljekyll.com · markdowntutorial.com
- `/privacy` (i swear on a stack of)
- all 11 workspace photos (same `/assets/workspace/` paths, same weserv thumbnails)
- employer links (sigmadefense.com, cognizantsoftvision.com, tainstruments.com, hologic.com)

## Files

```
index.html                  the whole site
privacy/index.html          /privacy — privacy policy (same text as before)
aboutme/index.html          redirect stub → /#aboutme
mywork/index.html           redirect stub → /#mywork
myworkspace/index.html      redirect stub → /#myworkspace
myphilosophy/index.html     redirect stub → /#myphilosophy
_redirects                  301 rules (Netlify / Cloudflare Pages)
CNAME                       objectthink.com
assets/img/avatar.jpg       LinkedIn profile photo (119×119)
```

## Deploy

Keep the existing `assets/` folder from the current site (workspace photos, SNE-XRAY.JPG) —
the new pages reference those paths. Then publish this directory as the site root.

- **GitHub Pages**: push the folder as `main` (or `gh-pages`). The CNAME and the
  `*/index.html` redirect stubs work out of the box.
- **Netlify / Cloudflare Pages**: drop in `_redirects` for true 301s instead of the
  stub files (the stubs can be deleted in that case).

## Notes / TODO

- **Bigger avatar**: the photo available on LinkedIn's public CDN is only 119×119
  (the original upload). Download the full-size photo from LinkedIn
  (Settings → Public profile → profile photo → download) and replace `assets/img/avatar.jpg`
  for a crisper hero and Open Graph card.
- The coffee line in the hero is clickable — it cycles through a few flavors.
  Delete the last `<script>` block in `index.html` if you want a site with zero JS.
- Twitter handle is kept as `twitter.com/objectthink` from the old site; swap for
  `x.com` links if preferred.
