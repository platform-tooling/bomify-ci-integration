# bomify CI integration

A demonstration of [bomify](https://github.com/platform-tooling/bomify)'s
[Renovate integration](https://platform-tooling.github.io/bomify/how-to/updating-a-composition-with-renovate/)
on GitHub. Each week, Renovate opens one pull request per package here.
Each PR bumps what the package pins and recomposes its SBOM, so a review
shows what the package will contain.

The Renovate integration is experimental: the preset and image may
change in any bomify release.

## The packages

| Package | What it holds |
| --- | --- |
| [`llm-serving`](packages/llm-serving) | vLLM's [production stack](https://github.com/vllm-project/production-stack): its Helm chart, the engine and router images the chart renders, and the [SmolLM2-135M](https://huggingface.co/HuggingFaceTB/SmolLM2-135M) model. |
| [`gitlab`](packages/gitlab) | GitLab's [cloud-native Helm chart](https://docs.gitlab.com/charts/) and the 16 images it renders. |

Each directory holds:
- a [composition file](https://platform-tooling.github.io/bomify/how-to/composing-a-multi-medium-package/), `bomify.yaml`;
- the values files it renders its charts with;
- the SBOM it composes to, `<package>.cdx.json`, which `bomify build` builds the package from.

The versions are deliberately behind, so Renovate has updates to propose.

## What Renovate updates

[`renovate.json`](renovate.json) extends bomify's preset once per package.
Renovate then updates, in that package's PR:
- its chart versions and model commit, in `bomify.yaml`;
- the image tags in its values files;
- its SBOM, recomposed by `bomify sbom compose`.

vLLM's chart takes its images as a `repository` and `tag` outside an
`image:` key, which Renovate doesn't read on its own, so `renovate.json`
adds a manager for them. Its updates join the package's PR like any
other.

A chart bump is where the recomposed SBOM matters most. Moving GitLab's
chart from 10.5.11 to 10.6.3 changes one line of `bomify.yaml`, and 16
images in the SBOM, none of which the rest of the PR shows.

Renovate also moves bomify's own version across the workflows, as one
"bomify" update.

Until a bomify release includes the preset's three-argument form
([platform-tooling/bomify#148](https://github.com/platform-tooling/bomify/pull/148)),
`renovate.json` pins the preset to that pull request's commit rather than
to a release.

## Workflows

| Workflow | Runs | What it does |
| --- | --- | --- |
| [Renovate](.github/workflows/renovate.yml) | Mondays, or by hand | Runs Renovate from bomify's Renovate image. |
| [Validate](.github/workflows/validate.yml) | On every PR and push to `main` | Recomposes each package and fails if its committed SBOM is stale. |
| [Build](.github/workflows/build.yml) | By hand, one package at a time | Builds a package and pushes it to `ghcr.io/platform-tooling/bomify-ci-integration/<package>:<version>`, with each component tagged beside it. |

## Setup

Renovate runs as a GitHub App, so that its PRs trigger Validate, which PRs
opened with the workflow's own token wouldn't.

1. Create a GitHub App with these repository permissions, read and write:
   contents, issues, pull requests, and workflows. Install it on this
   repository.
2. Add the App's ID as the repository variable `RENOVATE_APP_ID`, and a
   private key of it as the secret `RENOVATE_APP_PRIVATE_KEY`.
3. Run the Renovate workflow.

## Composing locally

Recompose a package with bomify's image, from the repository root:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" -w /work \
  ghcr.io/platform-tooling/bomify:1.1.0 \
  sbom compose packages/gitlab/bomify.yaml -o packages/gitlab/gitlab.cdx.json
```
