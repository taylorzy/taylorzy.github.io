# blog

Please visit:
http://taylorzy.github.io/

## Development

Use Ruby 3.4 and Bundler, then run:

```sh
bundle install
bundle exec bundler-audit check --update
bundle exec jekyll build
bundle exec jekyll serve
```

The site uses Jekyll directly instead of the `github-pages` meta-gem so unused
plugins do not prevent security updates. CSS is already compiled in `css/`;
the source Sass remains in `_sass/`.

## Deployment

In Settings > Pages, set **Source** to **GitHub Actions** when merging this
migration. The build and deploy workflow audits dependencies and builds pull
requests without deploying them. Pushes to `master` build and deploy the site.
The legacy branch builder uses GitHub's fixed dependency set and does not
install this Gemfile.

Dependabot checks Ruby dependencies and GitHub Actions weekly. Commit both
`Gemfile` and `Gemfile.lock` when updating dependencies.
