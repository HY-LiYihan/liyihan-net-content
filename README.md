# liyihan-net-content

This repository stores the long-lived content for `liyihan.net`.

The paired site repository is:

```text
HY-LiYihan/liyihan-net-site
```

## Layout

```text
blog/             Blog posts and notes in Markdown / MDX
projects/         Project pages
publications/     Publication pages
pages/            Standalone page content such as CV or About
assets/           Images, PDFs, videos, and other static files
bibliography/     BibTeX or citation data
site.config.json  Site name, logo, homepage imagery, and theme variables
```

The site repository reads this repository through `LIYIHAN_CONTENT_DIR`:

```bash
LIYIHAN_CONTENT_DIR=../liyihan-net-content npm run dev
LIYIHAN_CONTENT_DIR=../liyihan-net-content npm run build
```

In production, this repository is mounted into the site container at `/content`.
After updating content on the server, use the site admin page or refresh API to
rebuild the static HTML without rebuilding the Docker image.

## Site Settings

Edit `site.config.json` to change site-wide settings without touching the site
implementation repository.

Supported settings include:

- `locales.en` / `locales.zh`: site title, brand name, subtitle, description,
  footer text, hero copy, and CTA labels.
- `images.logo`: logo shown in the header.
- `images.avatar`: profile image layered over the home hero image.
- `images.hero`: main homepage visual.
- `theme.variables`: CSS custom properties such as `--bg`, `--accent`,
  `--highlight`, `--surface`, and `--text`.

Image paths should normally point into `/assets/...`, because the site container
publishes this repository's `assets/` directory at that URL prefix.

## MDX Components

MDX files should import site components through stable aliases:

```mdx
import VideoEmbed from "@components/VideoEmbed.astro";
import ResearchCounter from "@components/ResearchCounter";
```

Avoid relative imports such as `../../components/...`; the content repository can
be mounted in different locations.

## Assets

Files under `assets/` are published at `/assets/` by the site refresh script.
Prefer versioned or hashed asset filenames when replacing files, because browsers
and CDNs may cache old URLs.
