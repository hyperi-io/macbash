<!--
  Project:   macbash
  File:      docs/release.md
  Purpose:   How a commit becomes published binaries and packages
  Language:  Markdown

  License:   Apache-2.0
  Copyright: (c) 2025-2026 HYPERI PTY LIMITED
-->

# Release pipeline

Releases are fully automated and nobody dispatches a workflow by hand. One
`Publish: true` trailer on a version-bumping commit runs the whole chain:
version, tag, linux binaries, darwin and windows binaries, then every
downstream package format.

## The chain

Three workflows, each triggered by the previous one completing. There is no
shared orchestrator -- `workflow_run` is the join.

```mermaid
---
config:
  theme: base
  look: neo
  fontFamily: Inter, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif
  flowchart:
    curve: linear
    nodeSpacing: 40
    rankSpacing: 64
    padding: 18
    wrappingWidth: 280
    htmlLabels: true
  elk:
    preset: modelOrder
    nodePlacementStrategy: BRANDES_KOEPF
    nodePlacementAlignment: BALANCED
  themeVariables:
    fontSize: 15px
    lineColor: "#64748B"
    primaryTextColor: "#0F172A"
    nodeBorder: "#334155"
    clusterBorder: "#0072B2"
    edgeLabelBackground: "#FFFFFF"
  themeCSS: >-
    p{margin:0}
    .node[data-look] rect,.node[data-look] path,.node[data-look] polygon,.node[data-look] .outer-path{filter:drop-shadow(0 1px 2px rgba(15,23,42,.10)) drop-shadow(0 6px 14px rgba(15,23,42,.10))}
    .node rect{rx:10px;ry:10px}
    .cluster rect{rx:16px;ry:16px}
    .node .label div{min-width:150px}
    .node.decision .label div{min-width:0}
    .cluster[data-look] rect{filter:none}
    .nodeLabel{line-height:1.35}
    .nodeLabel b{font-weight:600;font-size:15px;letter-spacing:-0.01em}
    .nodeLabel span{font-size:12.5px;font-weight:400;color:#334155}
    .cluster-label span.nodeLabel{display:inline-block;background:#FFFFFF;color:#0B2A3F;border:1.5px solid #0072B2;border-radius:999px;padding:2px 12px;font-size:11.5px;font-weight:700;letter-spacing:.09em;text-transform:uppercase}
    .flowchart-link{stroke-width:1.75px}
    .labelBkg{background:transparent!important}
    span.edgeLabel{display:inline-block;background:#FFFFFF!important;color:#1E293B;border:1px solid #94A3B8;border-radius:999px;padding:2px 10px;font-size:12px;font-weight:500}
    span.edgeLabel p{background:transparent!important}
    span.edgeLabel:empty{display:none}
    .label-icon{width:20px;height:20px;vertical-align:-4px;margin-right:6px}
    .icon-shape path[stroke-width="0"][fill="none"]{fill:#FFFFFF;stroke:#FFFFFF;stroke-width:12px;stroke-linejoin:round}
    .icon-shape p{background:transparent!important;color:#0F172A}
    .ingest .label-icon{color:#0E8A7D}
    .xform .label-icon{color:#7B4FB0}
    .load .label-icon{color:#0072B2}
    .bus .label-icon{color:#A8517F}
    .store .label-icon{color:#00785A}
    .ui .label-icon{color:#D9480F}
    .ext .label-icon{color:#64748B}
---
flowchart LR
  accTitle: L2 Services -- macbash release chain
  accDescr: A publish push starts CI, whose completion starts Cross-build, whose completion starts Package. CI uploads the linux binaries, Cross-build the darwin and windows binaries, and Package the tarballs, packages and installers to R2, plus the Homebrew formula and Scoop manifest to their repos.
  dev(["<b>hyperi-ci push --publish</b>"])
  r2[("<b>R2: downloads.hyperi.io</b>")]
  taps[("<b>homebrew-tap</b><br/><span>scoop-bucket</span>")]
  subgraph gh["GitHub Actions"]
    ci("<b>CI</b><br/><span>ci.yml</span>")
    cross("<b>Cross-build</b><br/><span>cross-build.yml</span>")
    pkg("<b>Package</b><br/><span>package.yml</span>")
  end
  dev --> ci
  ci -->|"workflow_run"| cross
  cross -->|"workflow_run"| pkg
  ci -->|"linux binaries"| r2
  cross -->|"darwin + windows binaries"| r2
  pkg -->|"tarballs, deb, rpm, installers"| r2
  pkg -->|"formula, manifest"| taps
  class r2,taps store
  class dev ext
  class ci,cross,pkg part
  classDef ingest fill:#FFFFFF,stroke:#0E8A7D,stroke-width:3px,color:#0F172A
  classDef xform fill:#FFFFFF,stroke:#7B4FB0,stroke-width:3px,color:#0F172A
  classDef load fill:#FFFFFF,stroke:#0072B2,stroke-width:3px,color:#0F172A
  classDef bus fill:#FFFFFF,stroke:#A8517F,stroke-width:3px,color:#0F172A
  classDef store fill:#FFFFFF,stroke:#00785A,stroke-width:3px,color:#0F172A
  classDef ui fill:#FFFFFF,stroke:#D9480F,stroke-width:3px,color:#0F172A
  classDef ext fill:#F4F6F8,stroke:#94A3B8,stroke-width:1.5px,stroke-dasharray:5 4,color:#0F172A
  classDef decision fill:#FFFFFF,stroke:#9A6700,stroke-width:3px,color:#0F172A
  classDef error fill:#FFFFFF,stroke:#C2410C,stroke-width:3px,color:#0F172A
  classDef control fill:#FFFFFF,stroke:#334155,stroke-width:3px,color:#0F172A
  classDef part fill:#FFFFFF,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
  style gh fill:none,stroke:#0072B2,stroke-width:1.5px,stroke-dasharray:6 4
```

*Figure 1. L2 Services -- macbash release chain.* Up: top of macbash.

## What each stage does

**CI** ([.github/workflows/ci.yml](../.github/workflows/ci.yml)) delegates
entirely to `hyperi-io/hyperi-ci/.github/workflows/rust-ci.yml`. It runs
quality, test and build, and -- only when HEAD carries the `Publish: true`
trailer -- derives the next version with semantic-release, tags it, and
uploads the linux binaries to R2.

**Cross-build**
([.github/workflows/cross-build.yml](../.github/workflows/cross-build.yml))
builds the darwin and windows targets that fall outside hyperi-ci's linux
matrix, and writes them to the same R2 path layout. Windows is EXPERIMENTAL
and not in the formal test path.

**Package** ([.github/workflows/package.yml](../.github/workflows/package.yml))
turns raw binaries into distributable artefacts: linux tarballs with
checksums, `.deb` and `.rpm` via nfpm, the rendered Homebrew formula and
Scoop manifest pushed into the sibling tap and bucket repos, and the static
install scripts.

## Why Cross-build has two triggers

A release starts Cross-build twice. hyperi-ci tags the released commit, which
carries no `[skip ci]`, so the tag push starts a `push` run. It then commits
`VERSION` and `CHANGELOG.md` back as an untagged
`chore(release)` commit marked `[skip ci]`, and that mark only stops the commit
starting another CI run. The completion of the CI run starts the `workflow_run`
build, which derives the tag by reading the most recent `v*` tag.

Both land in the same `resolve-tag` job. Builds are queued per tag and platform,
so the second one finds the first one's upload and writes nothing. Package
follows only the `workflow_run` build, so a release packages once. A tag pushed
outside hyperi-ci (manual tagging, a foreign release tool) starts the `push`
run alone.

Because Package runs off Cross-build's completion rather than a shared
artefact handoff, its linux tarball jobs POLL R2 for the raw binary before
proceeding. That tolerates hyperi-ci's publish step being slower than the
cross-build.

## What may start a publish

A `workflow_run` job holds the R2 and GitHub App secrets whatever started the upstream run, and CI also runs on pull requests from forks. So both `workflow_run` triggers filter on `branches: [main]`, and each `resolve-tag` job also requires the upstream run to have succeeded in this repository, from a push or a dispatch. A fork can name its branch `main`, which is why the repository check is there as well.

A Cross-build that refuses a run concludes `skipped`, and Package only follows a `success`, so the refusal stops the whole chain.

## Versioned paths are write-once

The Homebrew formula and `install.sh` pin the bytes at `/<tag>/` by SHA-256, so nothing overwrites them. Each upload checks R2 for a file only it writes, uploaded last, and when that exists it writes nothing, `latest/` included. That file is the `.sha256` for the darwin, windows and package uploads, the tarball for the linux tarballs (hyperi-ci writes the linux `.sha256` first), and `<tag>/install.sh` for the manifests. The root `install.sh` is the exception: it is re-rendered from the default branch on every Package run. A re-run, or a CI run that published nothing new, therefore leaves the release alone. Replacing a published artefact means deleting it from R2 by hand first.

The binaries carry no build clock either: `build.rs` stamps `SOURCE_DATE_EPOCH` when it is set, else the commit time of HEAD.

## Versioning

semantic-release owns the version, on its default conventional-commit rules:
`feat` minor, `fix`/`perf` patch, everything else no release. hyperi-ci stamps
the version into `VERSION`, `Cargo.toml` and `Cargo.lock` before the build, and
those files plus `CHANGELOG.md` are committed back.

Never hand-edit `CHANGELOG.md` or bump a version manually -- both are
generated.

## Packaging templates

The install scripts and package manifests are rendered from templates rather
than hand-maintained per release. `packaging/render.sh` produces the static
installers once; `packaging/render-release.sh <version>` re-renders the
per-version manifests with the release's SHA-256 values baked in.

The framework is reusable across Rust CLI projects and is documented on its
own: [packaging/README.md](../packaging/README.md).

## Verifying a release landed

```console
$ curl -fsI https://downloads.hyperi.io/macbash/latest/macbash-linux-amd64 | head -1
HTTP/2 200
```

Then check the installer path end to end:

```sh
curl -fsSL https://downloads.hyperi.io/macbash/install.sh | sh -s -- --user
macbash --version
```
