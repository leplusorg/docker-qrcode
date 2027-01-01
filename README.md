# QR Code

Multi-platform Docker image and GitHub Action with utilities to generate QR codes (`qrencode`...).

Use it as a [GitHub Action](#use-as-a-github-action) or as a [Docker image](https://hub.docker.com/r/leplusorg/qrcode).

[![Dockerfile](https://img.shields.io/badge/GitHub-Dockerfile-blue)](qrcode/Dockerfile)
[![GitHub Marketplace](https://img.shields.io/badge/GitHub-Marketplace-blue)](https://github.com/marketplace/actions/qr-code-tools)
[![Docker Build](https://github.com/leplusorg/docker-qrcode/actions/workflows/docker-build-push.yml/badge.svg?branch=main)](https://github.com/leplusorg/docker-qrcode/actions?query=workflow:"Docker"+branch:main)
[![Action Test](https://github.com/leplusorg/docker-qrcode/actions/workflows/action-test.yml/badge.svg?branch=main)](https://github.com/leplusorg/docker-qrcode/actions?query=workflow:"Action%20Test"+branch:main)
[![Docker Stars](https://img.shields.io/docker/stars/leplusorg/qrcode)](https://hub.docker.com/r/leplusorg/qrcode)
[![Docker Pulls](https://img.shields.io/docker/pulls/leplusorg/qrcode)](https://hub.docker.com/r/leplusorg/qrcode)
[![Docker Version](https://img.shields.io/github/v/release/leplusorg/docker-qrcode?sort=semver)](https://hub.docker.com/r/leplusorg/qrcode)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/10071/badge)](https://www.bestpractices.dev/projects/10071)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/leplusorg/docker-qrcode/badge)](https://securityscorecards.dev/viewer/?uri=github.com/leplusorg/docker-qrcode)

## Example without using the filesystem

Let's say that you have a file `foo.txt` in your current working directory that you want to convert into a QR code image `foo.png`:

**Mac/Linux**

```bash
cat foo.txt | docker run --rm -i --net=none leplusorg/qrcode qrencode -o - > foo.png
```

**Windows**

```batch
type foo.txt | docker run --rm -i --net=none leplusorg/qrcode qrencode -o - > foo.png
```

## Example using the filesystem

Same thing, assuming that you have a file `foo.txt` in your current working directory that you want to convert into a QR code image `foo.png`:

**Mac/Linux**

```bash
docker run --rm -t --user="$(id -u):$(id -g)" --net=none -v "$(pwd):/tmp" leplusorg/qrcode qrencode -r /tmp/foo.txt -o /tmp/foo.png
```

**Windows**

In `cmd`:

```batch
docker run --rm -t --net=none -v "%cd%:/tmp" leplusorg/qrcode qrencode -r /tmp/foo.txt -o /tmp/foo.png
```

In PowerShell:

```pwsh
docker run --rm -t --net=none -v "${PWD}:/tmp" leplusorg/qrcode qrencode -r /tmp/foo.txt -o /tmp/foo.png
```

## Help

To know more command-line options of `qrencode`:

```bash
docker run --rm --net=none leplusorg/qrcode qrencode -h
```

## Use as a GitHub Action

This repository is also a GitHub Action, so you can run any of the tools
bundled in the image (`qrencode`...) directly in a workflow, without writing
your own `docker run` command.

```yaml
jobs:
  qrcode:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          # Don't leave the workflow token in .git/config, where the container
          # could read it from the mounted workspace.
          persist-credentials: false
      - name: Generate a QR code
        uses: leplusorg/docker-qrcode@0dadedd56b0ce432fb6e3ab3f541473c34c5f319 # v3.25.0
        with:
          args: qrencode -o output.png 'https://example.com'
```

The command runs against your checked-out repository (`$GITHUB_WORKSPACE`), as
the workflow's own user, so any files it produces are written back next to
your sources and owned by the runner user.

### Network access

By default the container runs with **no network access** (`network: none`).
This is enough for processing local files, and it means that even a
compromised image or a malicious input file could not send anything out of the
runner.

If your command needs the network, for example to download its input or upload
its output, enable it explicitly:

```yaml
- name: Generate a QR code
  uses: leplusorg/docker-qrcode@0dadedd56b0ce432fb6e3ab3f541473c34c5f319 # v3.25.0
  with:
    network: default
    args: qrencode -o output.png 'https://example.com'
```

When a command fails while the network is disabled, the action logs a notice
reminding you of this setting.

### Keeping the workflow token out of the container

The container only sees your workspace, not the workflow's environment or
secrets. However, `actions/checkout` stores the workflow's `GITHUB_TOKEN` in
`.git/config` by default, and that file is inside the mounted workspace. You
can keep the token out of reach in either of these ways:

- **Recommended:** set `persist-credentials: false` on `actions/checkout`, as
  in the examples above, unless a later step needs to push with that token.
- Keep the default `network: none`, so that even if the token can be read it
  cannot be sent anywhere.

### Choosing the version

The action runs the `leplusorg/qrcode` image matching the release you pin it
to: `leplusorg/docker-qrcode@v2027.1.0` runs image `leplusorg/qrcode:2027.1.0`.
The action reads the version from its own code (the [`VERSION`](VERSION) file,
which is also what names each release), so pinning to the release's full commit
SHA works the same way and is the safest option, since a SHA cannot be moved
like a tag can. That is the form the examples above use:

```yaml
- uses: leplusorg/docker-qrcode@0dadedd56b0ce432fb6e3ab3f541473c34c5f319 # v3.25.0
```

Because the image version, the GitHub release and the Git tag are always the
same value, pinning the action gives you a reproducible tool set without any
extra configuration, and Dependabot or Renovate can update the pin (using the
trailing `# v3.25.0` comment) with nothing else to keep in sync.

Versions are calendar versions, `YYYY.M.PATCH`: the image is released every
month with the package updates merged since the previous release, and the patch
number is only increased when a second release is needed in the same month.
Each release also moves the shorter `2027.1` and `2027` tags and `latest`,
which are convenient but not reproducible, so pin the full version.

A commit that is not a release (for example a branch, or `@main`) runs the
image named by its own `VERSION` file, which is normally the latest release
before it. If that version has not been released yet (for example on the pull
request that bumps `VERSION`), the action logs a warning and uses the `latest`
image instead. You can always select a specific tag explicitly with the
`version` input.

### Inputs

| Input     | Required | Default        | Description                                                                                                        |
| --------- | -------- | -------------- | ------------------------------------------------------------------------------------------------------------------ |
| `args`    | yes      |                | Command to run inside the container. Interpreted by `/bin/sh`, so pipes, redirects and multiple commands work.     |
| `version` | no       | pinned release | Tag of the `leplusorg/qrcode` image to run, e.g. `2027.1.0`.                                                       |
| `workdir` | no       | `.`            | Directory, relative to the workspace, in which to run the command.                                                 |
| `network` | no       | `none`         | Docker network mode. Set to `default` if the command needs network access (see [Network access](#network-access)). |

### Action security

This action is designed to minimise supply-chain risk for its users:

- It runs a **released, version-tagged** image of `leplusorg/qrcode`. A full
  version tag such as `2027.1.0` only ever points at the single build that was
  published for that release, so pinning the action to `@v2027.1.0` gives you a
  stable, reproducible image.
- The `args` input is passed to the container through an environment variable
  and is **never interpolated into the runner's shell**, so it cannot inject
  commands into the runner. Your command is only ever evaluated inside the
  sandboxed container.
- The container runs unprivileged (`--security-opt no-new-privileges`, mapped
  to the workflow user), and has **no network access by default**
  (`network: none`), so nothing can be sent out of the runner unless you opt
  in.

For the strongest guarantees, pin the action to the full commit SHA of a
release (see [Choosing the version](#choosing-the-version)) rather than to a
tag or to `@main`, and check out without persisting the workflow token (see
[Keeping the workflow token out of the
container](#keeping-the-workflow-token-out-of-the-container)).

Each `leplusorg/qrcode` image is published and signed with
[Sigstore](#sigstore) by this repository's own workflow, and the released
image is exactly the build that was tested (it is not rebuilt on release).

### Requirements

The action uses Docker and therefore requires a Linux runner (for example
`ubuntu-latest`) with Docker available, which is the case for GitHub-hosted
Linux runners.

## Release schedule

A new version is released automatically every month, on the third Tuesday. At
14:21 UTC that day, a workflow opens a pull request that bumps the
[`VERSION`](VERSION) file to `YYYY.M.0` for the current month, and the pull
request merges itself once the required checks pass. The build of the merge
commit then publishes the image as `YYYY.M.0`, moves the `YYYY.M`, `YYYY` and
`latest` tags to it, and creates the `vYYYY.M.0` GitHub release. So the
release normally comes out the same day, later only if a check fails and has
to be fixed first.

Additional releases in the same month (`YYYY.M.1` and so on) are only made by
hand, when a fix cannot wait for the next monthly release.

Between releases, the `main` tag is rebuilt on every change to the `main`
branch and every Sunday (scheduled at 00:21 UTC, although GitHub may start it
later), so that it picks up the latest package updates. The weekly rebuild is
also tagged `nightly`. Both are moving tags, not releases, so they are not
recommended for pinning.

## Software Bill of Materials (SBOM)

To get the SBOM for the latest image (in SPDX JSON format), use the
following command:

```bash
docker buildx imagetools inspect leplusorg/qrcode --format '{{ json (index .SBOM "linux/amd64").SPDX }}'
```

Replace `linux/amd64` by the desired platform (`linux/amd64`, `linux/arm64` etc.).

## Provenance

To get the provenance for the latest image (in JSON format), use the
following command:

```bash
docker buildx imagetools inspect leplusorg/qrcode --format '{{ json .Provenance }}'
```

## Sigstore

[Sigstore](https://docs.sigstore.dev) is trying to improve supply
chain security by allowing you to verify the origin of an
artifact. You can verify that the image that you use was actually
produced by this repository. This means that if you verify the
signature of the Docker image, you can trust the integrity of the
whole supply chain from code source, to CI/CD build, to distribution
on Maven Central or wherever you got the image from.

You can use the following command to verify the latest image using its
sigstore signature attestation:

```bash
cosign verify leplusorg/qrcode --certificate-identity-regexp 'https://github\.com/leplusorg/docker-qrcode/\.github/workflows/.+' --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
```

The output should look something like this:

```text
Verification for index.docker.io/leplusorg/qrcode:latest --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates

[{"critical":...
```

For instructions on how to install `cosign`, please read this [documentation](https://docs.sigstore.dev/cosign/system_config/installation/).

## Request new tool

Please use [this link](https://github.com/leplusorg/docker-qrcode/issues/new?assignees=thomasleplus&labels=enhancement&template=feature_request.md&title=%5BFEAT%5D) (GitHub account required) to request that a new tool be added to the image. I am always interested in adding new capabilities to these images.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## Security

Please read [SECURITY.md](SECURITY.md) for details on our security policy and how to report security vulnerabilities.

## Code of Conduct

Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for details on our code of conduct.

## License

This project is licensed under the terms of the [LICENSE](LICENSE) file.
