### Staging

Commits pushed to the `main` branch trigger a GitHub Actions workflow that builds the site from `main` into the jekyll-stage.legumeinfo.org branch (hosted via GitHub pages at https://jekyll-stage.legumeinfo.org).

### Production

Production deployments (https://www.legumeinfo.org) occur via GitHub Actions workflow when a tag is pushed to this repository.

The agreed-upon convention for naming tags (see [issue#4](https://github.com/legumeinfo/jekyll-legumeinfo/issues/4)) is `YYYY-MM-DD.RELEASE`, where `RELEASE` starts from 1 on a given date and is incremented for subsequent releases occurring on the same day.

An example workflow using `git`, where the current working directory is assumed to be in a local legumeinfo/jekyll-legumeinfo repository:

```
git checkout main             # ...if the local git isn't already on the main branch
git pull origin main          # ensure latest & greatest (or at least latest)
git tag 2022-04-06.1          # create a (local) tag
git push origin 2022-04-06.1  # push (only) that tag
```

The static site resulting from the build is deployed into the [legumeinfo/legumeinfo.org@www.legumeinfo.org](https://github.com/legumeinfo/legumeinfo.org/tree/www.legumeinfo.org) repo/branch, and hosted via GitHub Pages.