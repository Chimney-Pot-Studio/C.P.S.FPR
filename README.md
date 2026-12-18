# C.P.S.FPR — binary releases only

This repository carries **prebuilt binaries**, never source. Every project
publishes under its own tag prefix so releases stay attributable and the
repository never turns into a junk drawer.

Nothing here names the repository a binary came from, whether that repository
is private, or which tag it was built from. That is deliberate: a release page
that says "source is in such-and-such private repo" is an invitation. The
binaries speak for themselves.

## Layout

```
.github/workflows/<project>-release.yml   one workflow per project
releases/<project>/<version>/...          (only if a project prefers files
                                          over Release assets)
```

## How a release is produced

1. The project's own repository is tagged (the tag is pushed there as usual).
2. The same tag is pushed to **this** repository, which starts the workflow
   here. GitHub only runs workflows for pushes to the repository that received
   them, so this second push is the trigger — over SSH, no token involved.
3. The workflow pulls the matching source tag, builds it, deletes the source,
   and publishes a GitHub Release named after the tag, with the binaries
   attached and a `SHA256SUMS` manifest.

Only the build output is ever published. The source tree is removed from the
workspace before the release step runs.

## Tag convention

```
<project>-v<semver>[-<stage>]
```

Examples:

| Tag | Meaning |
|-----|---------|
| `cpsos-v1.0`        | CPS.OS 1.0 release |
| `cpsos-v1.2-beta`   | CPS.OS 1.2 pre-release |
| `mygame-v0.3`       | an unrelated project can use this repo too |

Keeping the project in the tag (not just the version) is deliberate: it lets
several projects publish here without their releases colliding or drifting
into each other.

## Adding another project

Copy `.github/workflows/cpsos-release.yml`, change the tag prefix and the
artifact list, and push. Nothing else to configure: the workflow uses the
built-in `GITHUB_TOKEN`, so no secret has to be created.

If the source repository is private, add a secret named `SOURCE_PAT` holding a
token that can read it — the workflow reads that secret and nothing else, and
never prints it. The repository's name stays out of the notes.