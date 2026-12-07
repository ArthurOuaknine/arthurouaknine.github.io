# Workflow

## Preview locally

From the repository root:

```bash
LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 bundle exec jekyll serve
```

Then open http://localhost:4000. Pages rebuild on save; restart the command after editing
`_config.yml`. The UTF-8 variables are needed because the local Sass build otherwise fails on
accented characters.

If `bundle exec` fails after a Ruby or gem update, run `bundle install` first.

## Checks before deploying
<!-- TODO: complete this checklist. -->

- The build output shows no errors or warnings.
- Every page that was changed looks right, on desktop and on a narrow window.
- New links open the right page.

## Deploy

Pushing to `master` publishes the live site through GitHub Pages. Only commit or push when the
owner asks.
<!-- TODO: How to check the GitHub Pages build after a push. -->

## Gotchas
<!-- TODO: add problems met while working on the site. -->
