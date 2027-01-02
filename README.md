# C++ Engineering Skills

Portable agent skills for C++ architecture, modernization, CMake, dependencies, testing, and
hardening. Each package contains a `SKILL.md` and can be installed independently in compatible
coding agents.

Model porting lives in
[olibartfast/ai-engineering-skills](https://github.com/olibartfast/ai-engineering-skills):
install `port-model-to-cpp` there for parity-first model ports, then use the build, layout,
dependency, testing, and hardening skills in this repository alongside it. Performance work
lives in
[olibartfast/performance-engineering-skills](https://github.com/olibartfast/performance-engineering-skills).

## Install globally for Codex

Run this command from any directory to make every skill in this repository available
to Codex across your projects. You need Node.js and `npx`.

```bash
npx --yes skills@latest add olibartfast/cpp-engineering-skills --global --agent codex --skill '*' --yes
```

Open Codex in another project and type `$` to find the installed skills.
To install just one skill, replace `'*'` with its name. Omit `--global` only if you
want to install into the current project.

## Install with `npx`

Install every skill in this repository for every agent supported by the
[`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills@latest add olibartfast/cpp-engineering-skills --all
```

List the available skills without installing them:

```bash
npx skills@latest add olibartfast/cpp-engineering-skills --list
```

Install one skill for all supported agents:

```bash
npx skills@latest add olibartfast/cpp-engineering-skills \
  --skill modernize-cpp-design \
  --agent '*' \
  --yes
```

Install all skills for a specific agent:

```bash
npx skills@latest add olibartfast/cpp-engineering-skills \
  --skill '*' \
  --agent codex \
  --yes
```

Project installation is the default. Add `--global` to make the selected skills available to the
selected agents across all projects.

### Install all C++ engineering skills with the bundled script

```bash
./scripts/install-cpp-engineering-skills.sh
```

The script installs non-interactively into the current project without hardcoding an agent.
Pass additional supported `skills add` options after the script name; for example:

```bash
./scripts/install-cpp-engineering-skills.sh --global
./scripts/install-cpp-engineering-skills.sh --global --agent codex
./scripts/install-cpp-engineering-skills.sh --agent '*'
```

## Skill Catalog

### C++ Architecture and Design

| Skill | Purpose |
| --- | --- |
| [`modernize-cpp-design`](modernize-cpp-design/) | Select modern C++ design mechanisms and simplify legacy pattern implementations |
| [`modernize-cpp-boundaries`](modernize-cpp-boundaries/) | Isolate legacy code and external APIs behind safe modern C++ boundaries |
| [`modernize-cpp-project-layout`](modernize-cpp-project-layout/) | Organize C++ headers, sources, apps, tests, and CMake into a clear, behavior-preserving modern layout |
| [`compose-cpp-components`](compose-cpp-components/) | Build explicit dependency graphs, composition roots, factories, and plugin registries |
| [`engineer-cpp-dataflows`](engineer-cpp-dataflows/) | Design bounded, low-latency C++ pipelines with explicit ownership and backpressure |
| [`model-cpp-domain-services`](model-cpp-domain-services/) | Separate domain logic from persistence, transport, and deployment concerns |
| [`harden-cpp-services`](harden-cpp-services/) | Add deadlines, bounded retries, circuit breakers, bulkheads, and graceful degradation |

### Build, Dependencies, Testing, and Hardening

| Skill | Purpose |
| --- | --- |
| [`engineer-modern-cmake`](engineer-modern-cmake/) | Design maintainable target-based CMake builds and configuration matrices |
| [`manage-cpp-dependencies`](manage-cpp-dependencies/) | Resolve C++ dependencies reproducibly across package providers and offline environments |
| [`test-cpp-software`](test-cpp-software/) | Design risk-based unit, integration, property, concurrency, and benchmark tests |
| [`harden-cpp-software`](harden-cpp-software/) | Apply proportional warnings, analysis, sanitizer, fuzzing, and CI quality gates |

## Manual installation

If `npx` is unavailable, copy one complete skill directory into the skills directory recognized
by your agent:

```bash
cp -r modernize-cpp-design ~/.codex/skills/
```

Keep the complete package together, including `SKILL.md`, `agents/`, and any `references/`,
`scripts/`, or `assets/` directories.

## Sources

The general C++ build, dependency, testing, quality, boundary, component, and dataflow guidance
is informed by [`olibartfast/rfdetr_inference`](https://github.com/olibartfast/rfdetr_inference),
with project-specific names and commands removed so the practices apply across C++17/20/23
libraries and applications.

The C++ project-layout skill synthesizes physical-design conventions from the
[Pitchfork Layout](https://github.com/vector-of-bool/pitchfork),
[P1204R0 Canonical Project Structure](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1204r0.html),
and the [LLVM directory layout](https://llvm.org/docs/GettingStarted.html#directory-layout), combined with
target-based CMake usage requirements. It treats these as defaults and rationale rather than a
universal standard, supporting Pitchfork's separated or merged header placement per library,
noting that `apps/` is a local convention, and recording source caveats in
[modernize-cpp-project-layout/references/sources.md](modernize-cpp-project-layout/references/sources.md).

Additional structural references:

- <https://github.com/nvidia/skills>
- <https://github.com/NVIDIA-AI-IOT/jetson-device-skills>
- <https://github.com/NVIDIA-AI-IOT/DeepStream_Coding_Agent>
