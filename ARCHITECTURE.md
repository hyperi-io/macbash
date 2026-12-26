<!--
  Project:   macbash
  File:      ARCHITECTURE.md
  Purpose:   Code map -- components, data flow, and the invariants you cannot
             infer by reading a single file
  Language:  Markdown

  License:   Apache-2.0
  Copyright: (c) 2025-2026 HYPERI PTY LIMITED
-->

# Architecture

macbash is a line-based linter, not a bash parser. It compiles a corpus of
regex rules once, walks each input file line by line, and reports or rewrites
the lines that match. That single decision explains most of the design: there
is no AST, no shell grammar, and no cross-line analysis beyond a here-doc
skipper and a shebang gate.

The problem it solves: a bash script written on GNU/Linux silently misbehaves
on macOS, because macOS ships BSD userland and bash 3.2. The failures are
per-line and per-flag (`sed -i`, `grep -P`, `declare -A`), which is exactly
the shape a regex corpus handles well.

## Entry points

Start here when you are looking for something:

| You want | Read |
|---|---|
| Flags, validation, exit codes | [src/cli.rs](src/cli.rs) |
| How a line becomes a finding | [src/scanner.rs](src/scanner.rs) |
| What the tool knows about | [src/rules/builtin/](src/rules/builtin/) |
| Rule schema and loading | [src/rules/types.rs](src/rules/types.rs), [src/rules/loader.rs](src/rules/loader.rs) |
| How `-w` rewrites a script | [src/fixer.rs](src/fixer.rs) |
| Text and JSON rendering | [src/output.rs](src/output.rs) |
| The consumer-facing GitHub Action | [action.yml](action.yml) |

## Components

The binary is a thin shell over a library crate: `src/main.rs` calls
`cli::run()` and nothing else, so every behaviour is reachable from tests and
from downstream Rust consumers.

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
  accTitle: L3 Components -- macbash
  accDescr: The binary parses and validates arguments, then calls the library. The rules loader merges the built-in corpus with optional custom YAML. The scanner matches script lines, and the fixer and output formatters turn its findings into rewrites or reports.
  user(["<b>User / CI</b>"])
  scripts[("<b>Bash scripts</b>")]
  custom[("<b>Custom rules YAML</b>")]
  builtin[("<b>Built-in rule corpus</b><br/><span>embedded at compile time</span>")]
  subgraph binary["macbash binary"]
    main("<b>main.rs</b><br/><span>process entry</span>")
    cli("<b>cli.rs</b><br/><span>parse, validate, dispatch</span>")
  end
  subgraph lib["macbash library"]
    loader("<b>rules::loader</b><br/><span>parse + validate YAML</span>")
    scanner("<b>scanner.rs</b><br/><span>compile regex, match lines</span>")
    fixer("<b>fixer.rs</b><br/><span>apply fixes, guard syntax</span>")
    output("<b>output.rs</b><br/><span>text + JSON formatters</span>")
  end
  user --> main
  main --> cli
  scripts --> scanner
  custom --> loader
  builtin --> loader
  cli --> loader
  loader --> scanner
  cli --> scanner
  scanner --> fixer
  scanner --> output
  fixer --> output
  class scripts,custom,builtin store
  class user ext
  class main,cli,loader,scanner,fixer,output part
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
  style binary fill:none,stroke:#0072B2,stroke-width:1.5px,stroke-dasharray:6 4
  style lib fill:none,stroke:#0072B2,stroke-width:1.5px,stroke-dasharray:6 4
```

*Figure 1. L3 Components -- macbash.* Up: top of macbash.

`build.rs` is outside that graph. It shells out to `git rev-parse HEAD` and
stamps a build timestamp, both exposed as env vars that `--version` prints.
It is the only build-time code in the project.

## The scan pipeline

Every invocation runs the same first three stages; only the tail differs
between check mode and fix mode.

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
flowchart TB
  accTitle: L4 Detail -- macbash scan pipeline
  accDescr: Every run loads and compiles the rules, scans lines and filters by severity. Without -w or -o it formats the findings. With either flag it applies fixes, checks the result with bash -n, and writes it.
  subgraph stage_1["Stage 1"]
    direction LR
    load("<b>load rules</b><br/><span>builtin + optional custom</span>")
    compile("<b>compile regexes</b><br/><span>one Regex per pattern</span>")
    scan("<b>scan lines</b><br/><span>per file</span>")
    filter("<b>filter by severity</b>")
  end
  subgraph stage_2["Stage 2"]
    direction LR
    mode{"<b>-w or -o?</b>"}
    format("<b>format</b><br/><span>text or JSON</span>")
    fix("<b>apply fixes</b>")
    syntax("<b>validate bash syntax</b>")
    write("<b>write output</b>")
  end
  load --> compile
  compile --> scan
  scan --> filter
  mode -->|"no"| format
  mode -->|"yes"| fix
  fix --> syntax
  syntax --> write
  stage_1 --> stage_2
  class mode decision
  class load,compile,scan,filter,format,fix,syntax,write part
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
  style stage_1 fill:none,stroke:#0072B2,stroke-width:1.5px,stroke-dasharray:6 4
  style stage_2 fill:none,stroke:#0072B2,stroke-width:1.5px,stroke-dasharray:6 4
```

*Figure 2. L4 Detail -- macbash scan pipeline.* Up: L3 Components -- macbash.

Rule loading merges by id, later wins: a `--config` rule with the same id as a
built-in REPLACES it rather than adding a second rule. That is what makes
`--config` a genuine override mechanism and not just an append.

Regex compilation happens once per run, up front, and a bad pattern is a hard
error before any file is read. A rule pack that cannot compile never
half-scans.

## What the scanner does per line

The matcher is deliberately small, but four behaviours are load-bearing and
easy to break:

- **Here-doc bodies are skipped, but only when the here-doc is real.**
  `detect_heredoc` picks up the delimiter and the scanner suppresses every line
  until it reappears -- otherwise every embedded Linux snippet in a deploy
  script fires findings. Detection is a regex over one line, so `scan_text`
  additionally requires the delimiter to ACTUALLY appear further down before
  entering here-doc mode. That cap matters: a false positive (a `<<<`
  here-string, a `$((1 << 3))` shift) used to swallow the rest of the file, so
  macbash printed "No issues found." and exited 0 on a broken script.
- **Comment lines are skipped** unless the rule's own pattern starts with
  `^#`. That carve-out exists so shebang rules can still see line 1.
- **`shebang_match` gates a rule to a shebang.** POSIX-only rules (`[[`,
  `local`) apply to `#!/bin/sh` scripts and must not fire on `#!/bin/bash`.
- **`negative_pattern` suppresses the whole LINE for that rule.** It is a veto,
  not a per-match exclusion -- see [docs/rules.md](docs/rules.md) for the
  consequence.

Severity filtering happens AFTER scanning, not during, so `--severity error`
and `--severity info` walk exactly the same lines and differ only in what
survives.

## Fix mode is guarded, not trusted

`-w` and `-o` are marked experimental in the CLI banner for a reason: a
regex-driven rewrite can produce text that is no longer valid bash. The fixer
therefore runs `validate_bash_syntax` on the result and, if it fails, SKIPS
the write for that file and leaves the original untouched. A fix that would
corrupt a script is reported, never applied.

That guard is `bash -n` on a subprocess, and it fails OPEN: when `bash` is not
on PATH the check silently passes and the write proceeds. On a platform
without bash -- Windows, a minimal container -- `-w` has no syntax net.

Only `fix_type: replace` and a narrow `fix_type: transform` path (PCRE `grep
-P` to ERE `grep -E`) rewrite anything. `suggest` and `function` print advice
and count as unfixable, which is why a `-w` run can exit 1 with zero changes
written.

Which rules get to rewrite is a doctrine, not a convenience: **a rule only
auto-fixes when the result works on GNU and BSD alike.** Where no portable form
exists -- `date -d @EPOCH`, `xargs -r` -- the rule stays `suggest`, because
rewriting would turn a working Linux script into a macOS-only one without
saying so. `bash -n` cannot catch that class; it is a runtime difference, not a
syntax error.

## Invariants

Break these and the tests will tell you, but they are worth knowing first:

- **The rule corpus is the source of truth for behaviour.** Adding a check
  means adding YAML, not Rust. `load_builtin_returns_seventy_three_rules`
  pins the count against the upstream Go binary this project replaced; update
  it deliberately, never reflexively.
- **Every rule carries both `should_match` and `should_not_match` cases.** Two
  corpus-wide tests in `src/scanner.rs` run every example against the real
  scanner, so a rule cannot ship untested.
- **Every rewriting rule turns its `examples.bad` into its `examples.good`.**
  `every_rewriting_rule_turns_its_bad_example_into_its_good_example` in
  `src/fixer.rs` proves it against the real fixer. Matching correctly and
  rewriting correctly are separate properties, and only the first used to be
  tested.
- **The JSON output schema is the stable public contract.** Field names match
  the Go implementation one for one, pinned by
  `json_schema_field_names_match_go_oracle`. Text output is not a contract.
- **The `regex` crate has no backreferences and no lookaround.** Patterns that
  need "match X but not when followed by Y" use `negative_pattern`, not
  inline assertions. See
  [docs/decisions/0003-regex-crate-without-backreferences.md](docs/decisions/0003-regex-crate-without-backreferences.md).
- **No `unsafe`.** The crate has none and should acquire none.

## Where the rest lives

- Rule authoring, the full YAML schema, and the false-positive playbook:
  [docs/rules.md](docs/rules.md)
- Release, cross-build and packaging pipeline:
  [docs/release.md](docs/release.md)
- Recorded decisions and their trade-offs:
  [docs/decisions/](docs/decisions/)
