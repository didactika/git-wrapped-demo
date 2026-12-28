# Didactika Wrapped

This repository is the Didactika instance of [git-wrapped](https://github.com/didactika/git-wrapped), a "Wrapped" style year in review for teams that use git. The published site is available at <https://didactika.github.io/git-wrapped-demo/>.

## What it shows

- A Wrapped for every person who contributed to the public repositories of the [didactika](https://github.com/didactika) organization: commits, rhythm, languages, collaboration, archetype and badges.
- Public contributions only. Private repositories are never read and their activity never appears.
- A fictional person, the demo user, so that anyone can see a complete story without using real data. It opens at `#/me/demo`.
- Spanish and English, selected from the language of the browser.

## How it is built

The workflow `.github/workflows/wrapped.yml` runs every Monday at 05:00 UTC, on demand and on every push to `main`. It calls the action `didactika/git-wrapped@main` with `config/wrapped.yml`, uploads the generated static site as a GitHub Pages artifact and deploys it.

The data are computed during the build from the GitHub API and published only as part of the Pages artifact. No data is stored in git: this repository contains the configuration and the workflow, nothing else.

The build reads many repositories, so the default `GITHUB_TOKEN` of the workflow can reach the rate limit of the API. When the secret `WRAPPED_TOKEN` exists (a fine-grained token with read-only access to public repositories), the workflow uses it instead.

## People who are not listed

Accounts of bots and applications are excluded in `config/wrapped.yml` with the `exclude` key. To remove any other account, add its login to that list and publish the change.

## Use it for another organization

1. Fork this repository, or create a new one and copy `config/wrapped.yml` and `.github/workflows/wrapped.yml`.
2. In `config/wrapped.yml`, change `title`, `timezone`, `languages` and the `org` of the source. Set `demo_user: false` if the fictional person is not wanted.
3. Create a read-only token and store it as the repository secret `WRAPPED_TOKEN`.
4. In Settings, Pages, choose "GitHub Actions" as the source, and run the workflow.
5. To use a custom domain, set `domain` in the configuration and the same name in Settings, Pages.

The complete list of options is in the [configuration guide](https://github.com/didactika/git-wrapped/blob/main/docs/en/configuration.md).

## Español

Este repositorio es la instancia de Didactika de [git-wrapped](https://github.com/didactika/git-wrapped), un resumen anual al estilo "Wrapped" para equipos que usan git. El sitio publicado está disponible en <https://didactika.github.io/git-wrapped-demo/>.

- Muestra únicamente las contribuciones públicas de la organización [didactika](https://github.com/didactika). Los repositorios privados no se leen.
- Incluye una persona ficticia, el usuario de demostración, que se abre en `#/me/demo`.
- El sitio se genera cada lunes a las 05:00 UTC mediante GitHub Actions y se publica en GitHub Pages. Los datos se calculan durante la generación y no se almacenan en git.
- Para usarlo con otra organización, copie `config/wrapped.yml` y `.github/workflows/wrapped.yml`, cambie la organización en la configuración, guarde un token de solo lectura como secreto `WRAPPED_TOKEN` y active GitHub Pages con la fuente "GitHub Actions".

## Licence

The configuration of this repository is published under the Apache License 2.0, as git-wrapped.
