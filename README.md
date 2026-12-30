# git-wrapped demo

The public demonstration of [git-wrapped](https://github.com/didactika/git-wrapped), a "Wrapped" style year in review for teams that use git.

**Open it: <https://didactika.github.io/git-wrapped-demo/>**

No account is needed. Choose **Explore as a person** to open the Wrapped, the home and the journey of an example person, or **Explore as admin** to walk through the administration.

## What it shows

- An example person with five years of activity, 2022 to 2026. Each year has its own look and its own story: archetype, badges and rhythm.
- A small team for the administration and the comparisons.
- English and Spanish, light and dark, installable as an app.

Everything is invented: the people, the repositories and the activity. The accounts point to `git.example.com`, a reserved name. What you change in the administration stays in your browser and is never sent to any service.

## Documentation

The documentation of the product is published at <https://docs.didactika.org/en/services/git-wrapped/> (also [in Spanish](https://docs.didactika.org/es/services/git-wrapped/)), and its source is in the [`docs` folder](https://github.com/didactika/git-wrapped/tree/main/docs) of the engine.

## How it is built

The workflow `.github/workflows/wrapped.yml` runs every Monday at 05:00 UTC, on demand and on every push to `main`. It calls the action `didactika/git-wrapped@main` with `config/wrapped.yml` and publishes the result with GitHub Pages. It reads no repository and needs no token or secret.

`config/wrapped.yml` sets `demo: true` and declares no `sources`, so the engine creates the fictional data during the build. Activity dated after the moment of the build is left out, so the current year grows with each run.

## Use git-wrapped with your own team

Start from the [quick start](https://github.com/didactika/git-wrapped#readme). The options are listed in the [configuration reference](https://github.com/didactika/git-wrapped/blob/main/docs/en/reference/configuration.md).
