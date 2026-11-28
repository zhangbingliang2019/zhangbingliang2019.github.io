# Website maintenance

The public site is [zhangbingliang2019.github.io](https://zhangbingliang2019.github.io/). The Jekyll/al-folio source lives on `jekyll`. A GitHub Actions workflow builds and publishes that branch. `site` holds the last branch-based release for rollback. `main` holds a legacy version. Its old Pages workflow is disabled in GitHub Actions.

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

On Ubuntu, CI uses a newer RubyGems release so Bundler resolves the `sass-embedded` Linux packages with their `-gnu` platform suffix.

Use a standard sRGB JPEG for the homepage portrait and check its generated WebPs. Ubuntu's converter produced a color cast when the old portrait contained JPEG 2000 data under a `.jpg` filename.

```bash
bundle check
bundle exec jekyll serve --destination /tmp/bingliang-website-preview
JEKYLL_ENV=production bundle exec jekyll build --destination /tmp/bingliang-website-release
```

Use a fresh destination for a release. A full build can take several minutes while rendering the blog and related-post index. Check the homepage, Publications, News, and CV at desktop and phone widths, in both themes. Verify the selected paper order, publication and PDF links, and generated canonical URLs and sitemap against the production domain. The output should exclude `AGENTS.md`, `_gpt_memory/`, and any nested `_site/` copy.

Push the reviewed source changes to `jekyll`. The [Publish website workflow](../.github/workflows/publish-pages.yml) runs Bundler and ImageMagick on Ubuntu, checks the generated site, then uploads and deploys only the generated artifact. The `github-pages` deployment environment allows the `jekyll` branch. Check the [Actions run](https://github.com/zhangbingliang2019/zhangbingliang2019.github.io/actions) and the public site after pushing.

For a content rollback, revert the source commit on `jekyll` and push. If the publishing workflow itself needs to be bypassed, set the Pages source to **Deploy from a branch** and select `site` and `/`. The workflow continues to build on pushes while branch publishing is selected, and it only deploys when Pages is set to **GitHub Actions**.

Keep only public information in this directory. Jekyll excludes it from the generated website, and the source branch is public.
