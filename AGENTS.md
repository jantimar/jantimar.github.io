# AGENTS.md

## Purpose

This repository is a GitHub Pages site built with Jekyll and `minima`. Agents should treat it as a content-first static site and prefer small, local changes over refactors.

## Working Rules

- Preserve the Jekyll structure already in use.
- Prefer editing existing pages, layouts, includes, Sass, and YAML data files.
- Keep solutions compatible with GitHub Pages unless the user explicitly asks for a custom build pipeline.
- Use front matter on top-level Markdown pages.
- Keep links and asset paths compatible with `baseurl` and `relative_url`.
- Do not introduce React, Node build tooling, or unrelated dependencies for simple site changes.

## Repository Map

- `_config.yml`: site-wide configuration
- `_layouts/`: shared page templates
- `_includes/`: reusable partials
- `_data/`: navigation, services, and project data
- `_posts/`: blog posts
- `_projects/`: present in the repo, but not currently configured as a collection
- `_sass/` and `assets/css/`: styles
- `assets/`: static images and media
- `index.md`, `about.md`, `blog.md`, `projects.md`, `services.md`: top-level pages

## Content Conventions

- Use `_data/navigation.yml` for the header navigation items.
- Use `_data/projects.yml` for the current projects listing unless the repo is explicitly migrated to a proper Jekyll collection.
- Use `_data/services.yml` for service content.
- Use `_posts/` for dated blog content.
- If adding a new page that should be discoverable, update navigation as part of the same change.

## Current Project Facts

- Repository name `jantimar.github.io` indicates a GitHub Pages user site.
- `baseurl` is empty, which is appropriate for a user site served from the domain root.
- `url` in `_config.yml` is still empty and should be reviewed if SEO or feed correctness matters.
- `theme: minima` and `jekyll-feed` are currently configured.
- Local Jekyll validation is presently blocked in this environment because `Gemfile.lock` expects `bundler 2.1.2`.

## Known Issues To Keep In Mind

- `_includes/header.html` has broken navigation logic. It loops over `site.data.navigation` but reassigns `item` using an undefined `path` variable.
- `_data/navigation.yml` currently contains duplicate `Blog` entries and a `Support` link without a corresponding page.
- `blog.md` and `services.md` currently use `layout: post` even though they behave like listing pages.
- `_projects/` is not active as a collection because `_config.yml` does not declare `collections.projects`.

## Preferred Edit Strategy

- Make the smallest coherent change that fixes the problem.
- Preserve user-authored copy unless rewriting is explicitly requested.
- When changing navigation, keep `_data/navigation.yml` and `_includes/header.html` in sync.
- When changing page structure, prefer `layout: default` or `layout: page` for non-post pages.
- Before using `_projects/` as a source of truth, add collection support in `_config.yml` or leave the current `_data/projects.yml` approach in place.

## Validation

Primary validation command:

```sh
bundle exec jekyll build
```

If the build cannot run because of local toolchain issues, validate by checking:

- front matter correctness
- Liquid template correctness
- referenced file existence
- navigation/page consistency

## Avoid

- Do not remove handwritten content just to simplify templates.
- Do not assume `_projects/` is live content without configuring collections.
- Do not add dead navigation links.
- Do not convert the site to another static-site system unless explicitly asked.
