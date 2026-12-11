# Howl

**Howl is the installer and lifecycle manager for the Howl ecosystem.**

That's it. Howl installs the Howl ecosystem, keeps its components at
compatible versions, updates them safely, checks and repairs installation
health, rolls back a bad update, and uninstalls cleanly. It is not an AI
application, a control plane, an agent framework, or a general-purpose
DevOps tool — see [`docs/SCOPE.md`](docs/SCOPE.md) for the full boundary.

```bash
howl install
howl status
howl update --check
howl update
howl doctor
howl rollback
howl uninstall
```

A user on a clean, supported machine should be able to install the `howl`
binary, run `howl install`, and end up with a working Howl ecosystem —
without manually cloning repositories, picking compatible versions,
creating Python virtual environments, or figuring out install order.

---

## What Howl Installs

The default (`standard`) profile installs the current compatible Howl
ecosystem release:

| Component | Role |
| :--- | :--- |
| **HowlFrame** | Language, HFIR verification gate, capability-bounded VM |
| **HowlChangeOps** | Authority boundary and release controller |
| **HowlPlane** | AI engineering control plane |
| **HowlWriter** | Writing control and review system |

These are installed in dependency order (HowlFrame first; HowlWriter last),
resolved from a versioned **release manifest**, not "whatever is newest on
each repository right now." See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
for why that order is required and [`docs/MANIFEST.md`](docs/MANIFEST.md)
for the manifest schema.

## Ecosystem Hub & Architecture

The root `.howlproject` marker identifies the canonical Howl planning
records in the Howl workspace.

The [interoperability audit](audits/interop/README.md) tracks pinned baseline evidence, installed-tool findings, checkpoint compatibility, publication blockers and adoption milestones. Strict interop CI requires valid descriptors from every selected producer. The audit records the pinned compatibility and correlated pilot rehearsal evidence.

The Howl ecosystem is unified by an overarching architectural topology and interactive documentation hub hosted at [**howlcipher.github.io/howl**](https://howlcipher.github.io/howl/).

In addition to the core runtime components managed by the `howl` CLI installer, the broader ecosystem includes:

- [**HowlInstinct**](https://github.com/howlcipher/howlInstinct) ([Documentation Site](https://howlcipher.github.io/howlInstinct/)) — Fast semantic decision layer: typed judgments with explicit uncertainty and provenance. Confidence is not permission.

- [**HowlForge**](https://github.com/howlcipher/howlforge) ([Documentation Site](https://howlcipher.github.io/howlforge/)) — AI workforce definition and runtime selection for HowlFutureWorks: durable roles, replaceable runtimes, deterministic matching, and handoff validation.

- [**HowlFutureWorks**](https://github.com/howlcipher/HowlFutureWorks) ([Documentation Site](https://howlcipher.github.io/HowlFutureWorks/)) — Version-controlled organizational operating system for the Howl autonomous software organization: persistent positions, replaceable AI workers, policy, institutional memory, staffing lifecycle, and human-governed authority.

- [**HowlProof**](https://github.com/howlcipher/howlproof) ([Documentation Site](https://howlcipher.github.io/howlproof/)) — Independent red-team QA. Challenges an artifact, reproduces what it finds, and issues a verdict backed by an evidence bundle. It does not repair what it judges. Separately installed; not in the default profile.

- [**HowlDream**](https://github.com/howlcipher/howldream) ([Documentation Site](https://howlcipher.github.io/howldream/)) — Experimental controlled divergence, hallucination experiments, baseline comparisons, and scoped verification. Separately installed; not in the default profile.

- [**HowlCreate**](https://github.com/howlcipher/howlcreate) ([Documentation Site](https://howlcipher.github.io/howlcreate/)) — Computational creativity, exploratory ideation, lateral operators, reframing, and concept lineage.
- [**HowlRelay**](https://github.com/howlcipher/howlrelay) ([Documentation Site](https://howlcipher.github.io/howlrelay/)) — Persistent asynchronous work coordination, durable work journals, verified handoffs, and session resumption.
- [**HowlNotes**](https://github.com/howlcipher/howlnotes) ([Documentation Site](https://howlcipher.github.io/howlnotes/)) — Engineering knowledge notebook and full-stack dogfood consumer proving HowlFrame native storage.
- [**HowlBoard**](https://github.com/howlcipher/howlboard) ([Documentation Site](https://howlcipher.github.io/howlboard/)) — Flagship evaluation surface and deterministic task state machine telemetry console.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md#broader-ecosystem-repositories-independent--non-installer-profile) for how these projects interoperate.
Components call each other through command lines and JSON files under the
contract in [`docs/INTEROP.md`](docs/INTEROP.md); `howl doctor` checks those
edges between installed components.

The dedicated [Ecosystem page](https://howlcipher.github.io/howl/ecosystem.html)
explains component maturity, newcomer paths, experimental companions, and the
boundary between proposals, evidence, orchestration, and governed execution.
It links only available companion sites; HowlBot currently has a repository-only listing.

## Installation Profiles

- **`standard`** (default) — the full ecosystem, installed from versioned,
  checksummed release artifacts (a binary or wheel per component from
  each repository's own GitHub Releases). No Go toolchain, Git, or source
  checkout required. Python remains a runtime dependency for the two
  Python-based components (HowlPlane's engine, HowlWriter), each in its
  own Howl-managed virtualenv Howl creates and owns.
- **`local-ai`** — `standard`, plus detection of local-inference
  prerequisites (currently: Ollama). Missing optional capabilities are
  reported, not installed automatically, and never block the rest of the
  install.
- **`developer`** — `standard`, plus the toolchains needed to build and test
  the ecosystem's own repositories (Go, Python dev tooling).

```bash
howl install --profile local-ai
howl install --profile developer
```

## Dependency Handling

Howl divides dependencies into three categories and treats each
differently — see `docs/SCOPE.md` for the full policy:

1. **Howl-managed components** — the four repositories above. Howl owns
   their install, update, rollback, and removal completely.
2. **Howl-managed runtimes** — isolated Python virtual environments Howl
   creates per component under `~/.local/share/howl/runtimes/`. Howl never
   installs into or modifies your system Python.
3. **External/system dependencies** — Git, Go, Python 3, and (only under
   `local-ai`) Ollama. Howl detects these and reports what's missing; it
   does not silently modify your operating system or run `sudo`.

A missing **required** dependency stops installation with a clear,
actionable message. A missing **optional** dependency (Ollama) is reported
as an unavailable capability — the rest of the ecosystem still installs.

## Bazzite and Immutable/Atomic Linux

Bazzite is a first-class target. Howl detects it explicitly (rather than
treating it as generic Fedora) and never runs `rpm-ostree install`, layers
packages onto the base image, or otherwise modifies the immutable system.
Everything Howl does lives under your user-scoped `~/.local` and
`~/.config` directories. Howl also detects Distrobox/devbox-style
containerized dev environments and targets dependency checks at the
environment a component will actually run in, not blindly at the host OS.

## Commands

```bash
howl install [component] [--profile standard|local-ai|developer] [--yes]
howl status [--json]
howl update [--check] [--yes]
howl rollback [component] [--yes]
howl doctor [-v] [--json] [--strict] [--fix]
howl uninstall [component] [--purge] [--yes]
howl channel [stable|beta|dev]
howl version [--json] [--components|-c]
```

`howl install howlchangeops` includes HowlFrame and installs it first.
Selecting a component includes all of its transitive dependencies once,
using the requested profile and skipping versions already installed.
Unrelated components remain outside that scoped installation.

`howl install` and `howl update` always show a plan before touching your
machine and require `--yes` to run non-interactively. Running `howl
install` again after a successful install is a safe no-op for anything
already at the target version. `howl update` also checks for and, on
confirmation, applies an update to the `howl` binary itself, keeping the
previous binary as `howl.prev`.

### Doing work with the ecosystem

Three commands are thin forwards to HowlPlane, which owns what they do. Howl
passes arguments, streams, and exit status through unchanged (see the
[scope exception](docs/SCOPE.md#explicit-orchestration-entry-point-exception)):

```bash
howl agents doctor [--live] [--repo PATH]         # which AI agent CLIs are ready
howl factory prepare --repo PATH --yes            # authorize a Git repository for unattended work
howl orchestrate "Goal" --repo PATH               # plan, implement, audit, and accept a goal
howl orchestrate inspect|resume|discard --repo PATH
```

A first run, from an existing Git repository:

```bash
howl agents doctor --repo .
howl factory prepare --repo . --yes
howl orchestrate "Add a --version flag" --repo . --verify "python3 -m unittest"
```

Quote a verification command that has its own options; unquoted, its flags
are read as `orchestrate` options (DOG-035).

`orchestrate` prints its progress, ends with a report, and exits 0 only when the
session is `COMPLETE`. If it stops at `HANDOFF REQUIRED`, the report says why and
`howl orchestrate resume --repo .` continues it. Options, session states, and
recovery are documented by HowlPlane in `howlplane/documentation/ORCHESTRATE.md`
and `howl orchestrate --help`.

## Filesystem Layout

Howl is entirely user-scoped and XDG-compliant (respects `XDG_DATA_HOME`,
`XDG_CONFIG_HOME`, `XDG_CACHE_HOME`). Full layout in
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md#filesystem-layout).

## Security Model

- Every downloaded artifact is SHA-256 verified before use; a mismatch
  fails closed and nothing is extracted or executed.
- Archive extraction rejects path traversal, absolute paths, and symlink
  escapes, and only ever writes into Howl's own staging directories.
- No installer operation shells out through `sh -c`; external commands run
  with explicit argument lists.
- Howl never requests elevated privileges by default; nothing in the
  current dependency set requires root.

## Developer Workflow

```bash
go build -o bin/howl ./cmd/howl
go test ./...
gofmt -l .
go vet ./...
```

See [`CONTRIBUTING.md`](CONTRIBUTING.md) before proposing new
functionality — Howl's scope is intentionally narrow.

## Support Matrix

| Platform | Status | Verified |
| :--- | :--- | :--- |
| Bazzite (host) | Supported | Runtime-verified: platform/Distrobox detection, full ecosystem install/update/rollback/doctor/uninstall dogfooded live on a Bazzite host |
| Ubuntu (Distrobox container on Bazzite) | Supported | Same live dogfood run above ran *inside* this environment |
| Debian/Ubuntu (native, no container) | Experimental | Detection logic covered by unit tests against real `/etc/os-release` fixtures; not run on a native (non-container) install |
| Generic Linux | Experimental | Falls back to generic platform handling; not runtime-verified |
| macOS (amd64/arm64) | Compile-only | Cross-compiles via the release workflow; no runtime verification performed |
| Windows (amd64) | Compile-only | Cross-compiles via the release workflow; no runtime verification performed |

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md#known-v1-limitations) for
what's behind each status and why.

## License

MIT License. See [LICENSE](LICENSE) for details.

Developer source installations of HowlChangeOps include the compiled policy
sidecar beside the adapter. Custom Go source manifests can declare required
`sidecar_files`; see [manifest reference](docs/MANIFEST.md). Installation fails
before activation when a declared artifact is missing or unsafe.

Mission007 tightens descriptor process/output bounds, prerelease comparison and executable override consistency. Strict interoperability CI covers its explicit nine-descriptor scope (Forge checkpoint runtime validation is separate) and executes public Howl-to-Plane behavior checks. See docs/INTEROP.md.
