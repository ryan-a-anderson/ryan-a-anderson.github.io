# ryan-a-anderson.github.io

This repository holds the personal website of Ryan A. Anderson. GitHub Pages builds the site with Jekyll. The site uses its own small theme, which consists of the files in `_layouts`, `_includes` and `assets/css/site.css`.

## Where to edit the content

| Content | File or folder |
| --- | --- |
| Introduction on the home page | `_pages/about.md` |
| CV | `_pages/cv.md` |
| Publications | `_publications/` |
| Software and data (used on the home page and the CV) | `_data/projects.yml` |
| Talks and posters | `_talks/` |
| Courses (used on the Teaching page and the CV) | `_data/teaching.yml` |
| Notes for STATS 102C | `_teaching/stats-102c-disc-*.md`, with the R Markdown files in `files/stats-102c/` |
| Blog posts | `_posts/` |
| Course notes | `_portfolio/` |
| Main menu | `_data/navigation.yml` |

The home page, the Research page and the CV read the talks from `_talks/`, so you add each talk only once.

The home page lists the publications, the talks, the software, and each blog post that has `research: true` in its front matter.

## Math

Write inline math as `$$x_t$$` inside a sentence. Jekyll treats `_`, `*` and `|` inside single dollar signs as Markdown, which breaks some formulas. Write display math between `$$` lines, with a blank line before and after.

## Preview the site

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
