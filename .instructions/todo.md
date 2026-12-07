# To-do

Found during the repository review of 2026-12-07. Tick items when done and add new ones as they
come up. Paths are from the repository root.

## Small fixes

Quick edits that can ship any time.

- [ ] **SelvaBox project page** (`_codeanddata/05_selvabox.md`)
  - [ ] Remove the sentence about FoMo-Bench copied from another page.
  - [ ] Fix the geodataset link: its URL is the text "Benchmark, inference, and training".
  - [ ] Use the same CanopyRS repository URL as the Publications page (`CanopyRS/CanopyRS`
        on this page, `hugobaudchon/CanopyRS` there).
- [x] **Etienne Laliberté link in About me** had a stray `}` at the end of its URL
      (`_pages/about.md`). Fixed 2026-12-07.
- [x] **"where I lead the webinar team"** → "led" (`_pages/about.md`). Fixed 2026-12-07.
- [x] **"postdoctoral researcher fellow"** → "postdoctoral research fellow" (`_pages/about.md`).
      Fixed 2026-12-07.
- [ ] **"Resercher Fellow"** typo in the site description (`_config.yml`, `description`).
- [ ] **OpenForest year**: "Environmental Data Science 2024" on Publications, "2025" on its
      project page (`_codeanddata/03_openforest.md`).
- [ ] **Favicons**: 14 icon files requested in `_includes/head/custom.html` do not exist in
      `images/`, so browsers show no icon and every page gets 404 errors.
- [ ] **Analytics**: the tracking ID `UA-167143551-1` (`_config.yml`) is Universal Analytics,
      shut down by Google in July 2023, so nothing is recorded. Move to GA4 or remove it.
- [x] **Hide repository docs from the website**: `CLAUDE.md` and `MODERNIZATION_SUMMARY.md`
      were published at `/CLAUDE/` and `/MODERNIZATION_SUMMARY/`. Added both to `exclude:` in
      `_config.yml`. Done 2026-12-07.
- [ ] **Align the research one-liner** with About me ("multimodal representation learning for
      biodiversity monitoring", see `content.md`): the intro of `_pages/publications.md` still
      uses the older wording. (CV page bios done 2026-12-07.)
- [ ] **Old long CV file**: the Long CV button was removed from the CV page (2026-12-07), but
      `files/cv_ouaknine.pdf` is still published and listed in the sitemap. Delete it if no
      longer wanted.
- [ ] **Ignore local Claude settings**: add `.claude/settings.local.json` to `.gitignore` so
      it is never committed.
- [ ] **January 2027, when the CNRS/Inria position starts**: update the sidebar bio and site
      description (`_config.yml`: `author.bio`, `description`), the About me text
      (`_pages/about.md`) and the English and French bios on the CV page (`_pages/cv.md`).

## Global refactoring backlog

Larger work for the refactoring. Goals and decisions go in [refactoring.md](refactoring.md).

### Template leftovers still on the live site
Published and listed in the sitemap, so search engines index them.
- [ ] Fake talks in `_talks/` ("Talk 1 on Relevant Topic in Your Field", "UC San Francisco,
      Department of Testing"...). The Talks page does not use this collection.
- [ ] Placeholder portfolio: `_portfolio/`, `/portfolio/`.
- [ ] Theme demo pages in `_pages/`: `markdown.md`, `terms.md`, `non-menu-page.md`,
      `archive-layout-with-content.md`, `collection-archive.html`, `page-archive.html`,
      `talkmap.html`, `sitemap.md`.
- [ ] `/markdown_generator/` and `talkmap/` are published as well.
- [ ] `_drafts/post-draft.md` (lorem ipsum).

### Performance
- [ ] Homepage photo `images/quebec_forest.JPG` is 16 MB (6240×4160 px).
- [ ] Code and Data cards load full-size teasers: `fomobench_teaser.png` (11 MB, 8192 px wide),
      `selvabox_teaser.png` (5 MB), `openforest_teaser.png` (2 MB).
- [ ] About 19 unused template images in `images/` (`foo-bar-identity*`, `image-alignment-*`,
      `bio-photo*`, `paragraph-*indent.png`, `profile_past.jpg`...).
- [ ] MathJax is loaded on every page (`_includes/head/custom.html`) though no page uses math.
- [ ] jQuery 1.12.4 and old theme plugins (`assets/js/`).

### Duplication and consistency
- [ ] The same paper is described in up to three places: Publications, its Code and Data page
      and the news. Consider one data file (e.g. `_data/publications.yml`) rendered everywhere.
- [ ] Code and Data pages write author links by hand instead of using
      `{% include authors.html %}`; their links already differ from `_data/coauthors.yml`
      (Julien Rebut, Teja Kattenborn, Etienne Laliberté).
- [ ] Etienne Laliberté's link points to three different URLs across the site.
- [ ] FoMo-Bench page still cites the 2023 arXiv BibTeX; the paper is now at AAAI 2025.
- [ ] Many inline `style="..."` attributes in `_pages/about.md` and `_pages/cv.md`; move them to
      classes in `_sass/_cards.scss`.
- [ ] The homepage news list holds 20+ items back to 2020: shorten it, or collapse older ones.

### Dead code
- [ ] `_pages/publications.md` loops over `site.publications`, which has no entries.
- [ ] `_includes/publication-card.html` is unused.
- [ ] The 404 page calls a Google "linkhelp" script that no longer exists.
- [ ] Comments are enabled for collections but no provider is set.

### Repository hygiene
- [ ] Committed `.DS_Store` files (root, `files/`, `images/`) and `*.md~` backups in `_posts/`.
- [ ] `README.md`, `CHANGELOG.md` and `CONTRIBUTING.md` are the template's own.
- [ ] `Gemfile` includes `hawkins` (an old live-reload plugin).
- [ ] `timezone: America/Los_Angeles` in `_config.yml`.
- [ ] No social preview image (`og_image` empty in `_config.yml`).
