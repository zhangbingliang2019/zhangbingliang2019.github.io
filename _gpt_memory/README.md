# Website maintenance

The public site is [zhangbingliang2019.github.io](https://zhangbingliang2019.github.io/). The Jekyll/al-folio source lives on `jekyll`. GitHub Pages deployment records identify `site` as the generated branch. `main` holds a legacy version. GitHub Pages settings and recent deployments are authoritative if the release process changes.

| Change | Source |
| --- | --- |
| Homepage biography and profile | `_pages/about.md`, `_layouts/about.liquid` |
| Publications and author links | `_bibliography/papers.bib`, `_data/coauthors.yml`, `_layouts/bib.liquid` |
| Homepage selection and order | `_includes/selected_papers.liquid` |
| Navigation, shared layout, and styles | `_includes/header.liquid`, `_layouts/default.liquid`, `assets/css/main.scss`, `_sass/` |
| News | `_news/`, `_pages/news.md` |
| CV page and public PDF | `_pages/cv.md`, `_data/cv.yml`, `assets/pdf/CV_BingliangZhang.pdf` |

The standalone CV is in the sibling `CV_BingliangZhang/` directory. Work from its LaTeX source and compile there or in a local copy. For a publication update, apply the same verified title, author order, contribution marks, venue, and status to the site and CV. Copy the verified PDF to `assets/pdf/CV_BingliangZhang.pdf` before building the site.

## Preview and release

Use the checked-in Gemfile and lockfile with Bundler. The site was verified locally with Ruby 3.1.2 and ImageMagick.

```bash
bundle check
bundle exec jekyll serve --destination /tmp/bingliang-website-preview
JEKYLL_ENV=production bundle exec jekyll build --destination /tmp/bingliang-website-release
```

Use a fresh destination for a release. A full build can take several minutes while rendering the blog and related-post index. Check the homepage, Publications, News, and CV at desktop and phone widths, in both themes. Verify the selected paper order, publication and PDF links, and generated canonical URLs and sitemap against the production domain. The output should exclude `AGENTS.md`, `_gpt_memory/`, and any nested `_site/` copy.

Review the generated diff in a separate checkout of the current Pages branch and use a normal fast-forward push. The legacy `bin/deploy` script uses destructive branch replacement and force-pushes. Verify the GitHub Pages deployment and its public output after the push.

Keep only public information in this directory. Jekyll excludes it from the generated website, and the source branch is public.
