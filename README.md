# Secarik Celotehan

Celotehan dari seorang mahasiswa bajigur

## Build and preview

Use Ruby 2.6 with Bundler 2.0.2 for the versions in `Gemfile.lock`.

```sh
gem install bundler -v 2.0.2
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000/blog/>. Run `JEKYLL_ENV=production bundle exec jekyll build` to generate `_site/` with production canonical URLs. The configured `/blog` base path matches the GitHub Pages project site. The UTC build timezone keeps historical post URLs consistent across machines.

## Write a post

Add a Markdown file named `YYYY-MM-DD-slug.markdown` in `_posts/`. Follow an existing post's front matter with `layout: post`, a title, and a publication date with its timezone. Categories are optional. Once a post is published, keep its URL stable when editing its date, categories, or slug.

Use fenced code blocks with a language for highlighting and descriptive alt text for images. For animated GIFs, a `<picture>` element can serve a still image by default and load the animation only when `prefers-reduced-motion: no-preference` matches. To add a table of contents, put these two lines where it should appear in the Markdown body.

```markdown
- TOC
  {:toc}
```

## Maintain the theme

Edit the local templates in `_layouts/`, shared markup in `_includes/`, and styles in `assets/main.scss`. Jekyll compiles the stylesheet to `/blog/assets/main.css`. The home page and archive both use Jekyll's post collection. Jekyll Feed generates `/blog/feed.xml`. Use the `relative_url` filter for links and assets inside the blog.

## Deploy

This repository's GitHub Pages publishing source is the root of `master`. Review changes on a feature branch and merge only after owner approval. GitHub Pages builds the site after the merge. Check the Pages build status, then open the [blog](https://adzkar.github.io/blog/), the archive, and the feed to verify the deployment.
