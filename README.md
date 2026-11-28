# HSFL website

The website of the Hawaiʻi Space Flight Laboratory, built with [Jekyll](https://jekyllrb.com/).
The primary site is `https://www.hsfl.hawaii.edu/`. GitHub Pages hosts a mirror.

Most pages are still hand-written HTML. Jekyll copies them to the built site unchanged. Two parts
are generated from Markdown:

- **Team:** each person is one Markdown file in `_team/`. The About page builds its team sections
  from those files.
- **News:** each article is one Markdown file in `_posts/`. The News page builds its cards from
  those files.

## Layout

```
./                       source of the website
  index.html             home page
  about/                 About Us: vision, team grid, partners, contact, helpful links, media
                         (team profiles are published at /about/team/<name>/ from _team/)
  facilities/            ADCS, clean rooms, ground stations, TVAC, vibration table, ...
  services/  projects/  missions/  research/  education/
  assets/images/         images used across the site (logo, hero photos)
  assets/css/            shared stylesheets (see "Styles" below)
  assets/                fonts and scripts in fonts/, core/, themes/, and vendor/
  404.html               "page not found"; also sends old addresses to their new pages
  news.html              News page, published at /news/ (cards generated from _posts/)
  assets/news/<post>/    images for each news article, in a folder named like its post file
  assets/news/shared/    news images used by more than one article
  _posts/<year>/         one Markdown file per news article, grouped in a folder per year
  _team/                 one Markdown file per team member
  _team/assets/          team photos, named after each person (published at /about/team/assets/)
  _team/assets/originals/  full-size originals kept for future crops (not used by any page)
  _data/team_sections.yml  team page sections, their titles and order
  _layouts/profile.html  page template for team profiles
  _layouts/post.html     page template for news articles
  _includes/             team-grid.html and team-tile.html (team page);
                         news-index.html and news-card.html (News page)
  _config.yml  Gemfile   Jekyll settings
  _site/                 the built website (generated, not committed)
```

Each page is a folder with an `index.html`. Images used by only one page sit in that page's
`images/` folder (documents in `files/`). Images shared by several pages sit in their common
parent's `images/` folder, or in `assets/images/`.

## Team members

Each person is a file in `_team/`, named after their web address: `_team/piper-kline.md` becomes
`/about/team/piper-kline/`. The file has settings between the `---` lines, then the bio in
Markdown:

```markdown
---
name: "Piper Kline"
section: graduate-students        # which section of the team page (ids in _data/team_sections.yml)
order: 20                         # position within the section, lowest first
roles:                            # lines under the name on the profile page
  - "Ph.D. student; Neutron-2 Mission Lead; ADCS Engineer"
subtitle: "Ph.D. student; ADCS Engineer"   # optional: shorter title on the team page tile
photo: "piper-kline.jpg"          # a file in _team/assets/ (or a path from the site root, or https://...)
projects:                         # optional "Projects with HSFL" list
  - name: "Neutron-2"
    url: "../../../missions/neutron-2/"
    note: "Mission lead"
---

Piper received her B.S. in Mechanical Engineering from the University of Hawaiʻi at Mānoa...
```

- **Move someone to another section:** change `section:`, for example to `former-staff` or
  `alumni`. The team page and the label above their name on the profile both follow.
- **Reorder a section:** change the `order:` numbers. Use gaps (10, 20, 30) so you can slot
  people in between.
- **Add a person:** copy an existing file, rename it, and edit it. Put their photo in
  `_team/assets/`, named after them (e.g. `jane-doe.jpg`), and set `photo: "jane-doe.jpg"`.
- **Remove a person:** delete their file.
- **Optional settings:** `tile_photo` (a different picture on the team page; `false` for none),
  `tile_alt`, `photo_alt`, `now_heading` and `now` (a "Where they are now" section), `research`
  (a list of topics), `figures` (photos with `src` and `caption`), `papers` and `papers_heading`,
  and `row: 2` (start a second row, used in the Executive team).
- Links inside a bio are relative to the profile page, so missions are at `../../../missions/...`.

Section titles and their order are in `_data/team_sections.yml`.

## News

Each article is a file in `_posts/<year>/`, named `YYYY-MM-DD-title.md`. The name sets its address
(the year folder is only for organizing):
`_posts/2026/2026-11-11-lunar-hyti-ready-to-fly-on-altus-1.md` becomes
`/news/2026/11/11/lunar-hyti-ready-to-fly-on-altus-1/`. The newest article is featured at the top
of the News page.

```markdown
---
title: "Lunar HyTI Is Ready to Fly on Altus-1"
date: 2026-11-11
author: "Miguel Nunes"            # optional
categories: ["News", "HyTI"]      # shown under the title
topic: "Lunar HyTI"               # optional label on the News page card
summary: "One or two sentences for the News page card."
image: "assets/news/2026-11-11-lunar-hyti-ready-to-fly-on-altus-1/photo.jpg"   # card and header image (path from the site root, or https://...)
links:                            # optional list of related links after the article
  - text: "HyTI mission at HSFL"
    url: "../../../../../missions/hyti/"
---

The article text, in Markdown. Paragraphs are separated by a blank line; **bold**, *italic* and
[links](https://example.com) work as usual.
```

- **Add an article:** create a new file in the current year's folder (e.g. `_posts/2026/`) with
  today's date in the name. Put its images
  in a folder of the same name under `assets/news/`, e.g.
  `assets/news/2026-11-11-lunar-hyti-ready-to-fly-on-altus-1/`.
- **Images inside the article:** links in an article are relative to its page, so they start with
  `../../../../../` (the site root):
  `![Description](../../../../../assets/news/2026-11-11-lunar-hyti-ready-to-fly-on-altus-1/photo.jpg)`.
  Links to other site pages work the same way, e.g. `../../../../../missions/hyti/`.
- **Optional settings:** `date_label` (text shown instead of the date, e.g. "Summer 2025"),
  `featured_image` (a different header image, or `false` for none), `featured_alt`, `image_alt`,
  `card_style: light` (padded card image, for logos), `share: false` (hide the share buttons).
- Some older articles keep blocks of HTML (embedded videos, slideshows). Edit around them as they are.
- Two articles on the same day are ordered by the time in `date:` (e.g. `2026-11-11 12:00:00`).

The "Recent News" list in the sidebar is still hand-written in each page.

## Styles

Site-wide styles live in three stylesheets that every page links:

- `assets/css/hsfl-site.css`: the HSFL layout and components (team grid, profiles, hero, cards).
- `assets/css/theme-fonts.css`: theme fonts and colors.
- `assets/css/wp-global-styles.css`: WordPress block defaults.

Change styles in these files, not inside individual pages. The small `<style>` blocks left in some
pages hold rules for that page only.

## Other pages

- Change text by editing the page's `index.html` in any text editor.
- Add a picture: put it in the page's `images/` folder and reference it relatively, e.g.
  `<img src="images/photo.jpg" alt="...">`.
- New page: copy a similar page's folder, rename it and edit it, then link to it from the menu.
  The menu is still repeated in every hand-written page (search for `menu-primary-menu`), so a
  menu change means updating every page; a search-and-replace across the site does it.
- Keep links relative (`about/`, `../images/x.jpg`).
- The dropdown menu script (`assets/themes/agama/assets/js/plugins.js`) has an HSFL change so that
  mouse clicks on About Us and Facilities open the page on the first click. Keep it if the file is
  ever replaced.

## Preview

With Docker (nothing to install besides Docker Desktop):

```bash
docker run --rm -it -p 4000:4000 -v "$PWD":/srv/site -w /srv/site -e BUNDLE_PATH=vendor/bundle ruby:3.3 bash -lc "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

Or with Ruby 3 installed locally (for example `brew install ruby`):

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000. The site rebuilds when you save a file.

## Deploy

- **GitHub Pages mirror:** in **Settings → Pages**, set **Source** to **Deploy from a branch**, with
  branch `master` and folder `/ (root)`. GitHub builds the site with Jekyll on every push.
- **UH web server:** build the site (`bundle exec jekyll build`, or the Docker command above with
  `jekyll build` in place of `jekyll serve`), then upload the contents of `_site/`. Keep canonical
  URLs and the sitemap on `https://www.hsfl.hawaii.edu/`.

Old WordPress addresses are redirected by the table inside `404.html`. That works on GitHub Pages,
and on the UH server if it shows `404.html` for missing pages. `_redirects` and `_headers` hold the
same redirects and headers for Netlify or Cloudflare Pages, which the site doesn't currently use.

Still loaded from other sites: YouTube and Google Maps embeds, Google Fonts, and the HIGP, SOEST
and College of Engineering logos.
