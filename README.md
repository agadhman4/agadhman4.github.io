# Aryan Gadhave's personal website

Minimal GitHub Pages website with Markdown essays, built using GitHub's native Jekyll support. No JavaScript or tracking.

## Publish on GitHub Pages

1. Create the public repository `agadhman4.github.io` in your GitHub account.
2. Upload the contents of this folder to the root of the repository (including `_layouts`, `_drafts` and `_config.yml`).
3. In Settings > Pages, choose **Deploy from a branch**, **main**, **/(root)** and Save.
4. GitHub will build and publish at `https://agadhman4.github.io`.

## Edit the site

- `index.html`: biography, paper, research and contact links.
- `projects.html`: project descriptions and download links.
- `courses.html`: current courses and independent study.
- `style.css`: shared styling and responsive layout.
- `downloads/`: the four original uploaded project archives, unmodified.

## Publish an essay

Copy `_drafts/essay-template.md` into `_posts/2026-12-01-your-title.md` (use the publication date). Replace the title and body with your writing, then commit. The Writing page automatically lists published posts, newest first. Drafts remain unpublished.

The site uses GitHub Pages' built-in Markdown support, so you can write directly in GitHub's editor. Do not add a `.nojekyll` file: that would disable essay rendering.

## Project notes

Project archives contain MATLAB scripts, LaTeX source and figures. They are original submissions, not standalone compiled report PDFs. No claims of a fresh numerical reproduction are made.
