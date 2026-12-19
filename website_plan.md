# Website Plan

Roadmap for updating https://ethanmurray.com/ (Jekyll, Minimal Mistakes fork, hosted on GitHub Pages).

## Guiding decisions
- Stay on **GitHub Pages** for hosting. Revisit object storage (e.g. Cloudflare R2) only if files outgrow the repo.
- **Skip** interactive maps, iframes and server-side code for now. Return to them when a blog post needs one.
- Keep the blog on this site (not Substack/Medium). Revisit if the audience grows.
- Local preview before committing: `bundle exec jekyll serve --livereload`, then open http://localhost:4000

## 1. Landing page update (DONE)
See the "Done" list at the bottom for what was built. The bullets below are the original plan.
- Keep the left author sidebar for now.
- Add larger banner images in the middle of the page.
- Add a one or two sentence blurb about what I do beneath the images.
- Notes:
  - Options: `header: overlay_image` in `_pages/about.md` front matter (uses `_includes/page__hero.html`), or image markup in the page body.
  - Test `author_profile: true` vs `false` and `classes: wide` to see which layout feels right.
  - A fully custom landing page (the `splash` layout, deleted in cleanup but recoverable from git history) is a possible later experiment.
  - Put images in `images/` (and compress them; large files slow the site and bloat the repo).

## 2. Custom domain
Done: **ethanmurray.com**, registered with Cloudflare, DNS set to "DNS only" and pointing to GitHub Pages, HTTPS enforced. See the `CNAME` file.

## 3. Hosting
- Remain on GitHub Pages (soft limits: ~1 GB repo, 100 MB per file).
- Datasets and images are currently megabytes each, so no external storage is needed.
- Possible later: Cloudflare R2 for large files, Zenodo for citable datasets and manuscripts.

## 4. Blog and comments
- Add a `_posts/` folder (files named `YYYY-MM-DD-title.md`) with plain text, images and video.
- Replace the hand-written list in `_pages/blog.md` with an auto-generated post list.
- Comments: **Giscus** (free, uses GitHub Discussions).
  - Enable Discussions on the repo, install the giscus app, then configure it via the theme's custom comments provider.
- Audience: posting quietly to build forecasting and writing skills. Consider Substack or similar later if readership grows. The existing RSS feed (`jekyll-feed`) already supports subscriptions.

## Next up: content tasks
- [ ] **About tab:** expand the About text with more detail (affiliations, research background, interests). It currently has only the PhD/Vassar and current-research paragraphs.
- [ ] **Research tab:**
  - Make the one-slide and four-slide overview decks visible on the page itself (embedded viewer or inline images), not just download links. Note: originally written as "home page"; confirm whether that means the Research tab or the landing page.
  - Update both decks first. They are about two years old (`files/ethan-murray-research-one-slide.pdf`, `files/ethan-murray-research-four-slides.pdf`).
  - Brainstorm other additions to the tab (e.g. project summaries, key figures, datasets or code links, field campaign photos, current/ongoing work).
- [x] **Publications tab:** merged into the CV tab (below the resume viewer); `/publications/` redirects there. Add new papers by editing the Publications section of `_pages/cv.md` and the top of `_data/news.yml`.
  - Currently the page loops over an empty `publications` collection. Options: add one entry per paper under `_publications/`, or write a single list in the page. A single list is simpler for a short publication record.
- [ ] **CV tab:** layout done (Education first, PDFs embedded). Still to do: replace `files/ethan-murray-resume.pdf` and `files/ethan-murray-cv.pdf` with the latest versions and update the date labels in `_pages/cv.md`.
- [ ] **Blog:** start a new post on historic southwest Colorado flooding.
  - Needs the `_posts/` folder and an auto-generated post list on `_pages/blog.md` (see section 4). Giscus comments can follow.
- [x] **Navigation blurb:** add a short "navigating this website" blurb back at the bottom of the landing page. It was fine to leave off on desktop, but it will make the site more functional on mobile, where the nav is collapsed behind the menu button. Link to the main tabs (About, Current Research, Publications, CV, Blog Posts).

- [ ] **Research page text:** update the "graduate work" wording for the new U. Miami / NOAA AOML role (starting next).
- [ ] **Sidebar text clipping:** at some window widths the sidebar cuts off "U. Miami and NOAA AOML" and the email address. Check at a few widths and shorten or wrap the text.
- Decided: no PDFs hosted for papers, only DOI links (the publishers' policies were not confirmed).
- [ ] **Field Campaigns tab:** first draft written from the CV (MAGPIE 2023, TORUS 2022, current APHEX work). Add personal stories, more photos and any other campaigns or flights.
- [ ] **Research PDFs:** now embedded on the Research page; update both decks (about two years old) and replace the files in `files/`.
- [ ] **Live Data tab:** placeholder page exists at `/live-data/` ("coming soon"). Pick a final name (candidates: Weather Now, Live Weather, Storm Watch) and build the plots. To hide it until ready, comment out its entry in `_data/navigation.yml`.
- [ ] **Blog post: October-November 2026 Southwest Colorado floods** (two rain events, about Oct 21-23 and Oct 31-Nov 2; Pagosa Springs, Durango, San Juan River). Data plan:
  - Gauges: GHCN-Daily, SNOTEL, CoCoRaHS, USGS streamflow (`dataretrieval`).
  - Gridded precipitation: MRMS QPE, Stage IV, AORC, PRISM, IMERG.
  - Atmosphere: ERA5 (total column water vapor, IVT, winds, heights), HRRR/GFS analyses via `herbie`, Grand Junction soundings for observed PWAT.
  - Context: PWAT percentile versus a 1991-2020 ERA5 climatology, NOAA Atlas 14 return periods, comparison with the October 2025 Pagosa Springs flood.
  - Figures: event rainfall map with gauge dots, hydrographs, PWAT/IVT time series, synoptic map, PWAT percentile.
- [ ] **Re-enable the RSS feed** when the first real blog post exists: delete `atom_feed: hide: true` in `_config.yml` (the feed was hidden because it was empty).

## Later / deferred
- Live data portal on the landing page (tropical cyclone tracks, snowfall). Best started as a separate page or embedded viewer; see the hosting notes in section 3.
- Interactive viewers (JavaScript charts, or chunked data such as Zarr/Parquet read straight from storage with no server).
- Server-side or iframe-embedded apps, only if a post requires them.
- Remaining cleanup:
  - (none)

## Done
- Cleanup of demo content, dead automation and unused includes/layouts.
- `_config.yml` trimmed of empty keys and unused blocks (talks, staticman, analytics, etc.). Add keys back when needed, e.g. `comments: provider: "custom"` for Giscus.
- Research page title changed to "Research"; About-page typos fixed.
- Gemfile simplified to `github-pages` + `webrick`.
- Landing page: image mosaic, Playfair Display blurb, new headshot, updated sidebar (location, affiliation, email shown as text), gray page background, larger "Home" nav title with darker text and border.
- About text moved to its own About tab.
- Custom domain ethanmurray.com set up, with `url:` updated to match.
- Landing page "Explore the site" links added; dead Sitemap link and empty Feed link removed from the footer.
- Landing page: latest-news banner (edit `_data/news.yml`; the top entry shows), contact line with NOAA email, and cloud-photo tab icon plus link-preview image (`images/social-card.jpg`). The old icon files had been deleted, so the tab icon was previously missing.
- Footer: template credit removed (the LICENSE file stays in the repo).
- Photography tab removed (nav, landing link, config collection, `_photography/` and `images/sand-dunes/`; still recoverable from git history).
- CV page: Education moved to the top; resume and CV PDFs embedded in the page.
- Background lightened slightly to `#f1f3f4` as a test (set in `_sass/_variables.scss` and the `theme-color` in `_includes/head/custom.html`).
- Research slide decks embedded as viewers; Field Campaigns tab added and linked from the landing page.
- Nav reordered (About, Blog Posts, Live Data, CV, Current Research, Field Campaigns); landing-page list matches; Publications merged into CV.
