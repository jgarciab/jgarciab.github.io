# jgarciab.github.io

Minimal Jekyll website for GitHub Pages.

## Pages
- About
- Research
- Teaching
- Apps
- CV
- Team

## Data Files
- `_data/research.yml`: research lines, one box each on the Research page (title, years, status, summary).
- `_data/grants.yml`: grants listed at the bottom of the Research page, and in the boxes named in `lines`.
- `_data/publications.yml`: publication metadata and per-project publication mapping.
  - `items`: one canonical record per publication.
  - `by_project`: ordered publication IDs shown in each research box. List each paper in one box.
- `_data/teaching_main.yml`, `_data/teaching_other.yml`: main courses (also shown on the CV) and other courses/workshops.
- `_data/apps.yml`: apps, shown in file order within each topic.
- `_data/people.yml`, `_data/other_master_students.yml`: team and supervision entries.
- `_data/cv.yml`: CV sections.

## Local build
```bash
bundle install
bundle exec jekyll serve
```

## Editing Notes
- Keep publication metadata only in `_data/publications.yml`.
- To change the publication order in a research box, edit `by_project.<slug>`.
- Research boxes render through `_includes/research_box.html`.
- Old `/projects/...` addresses redirect to `/research/` (`redirect_from` in `research.md`).
- Fonts are served from `assets/fonts/`.

## Data Validation
```bash
python3 scripts/validate_publications.py
```
