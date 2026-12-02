# Engineering Rules

**English** · [简体中文](rules.zh-CN.md)

These rules complement the [Engineering Standards](README.md). Apply technology-specific rules only where relevant. A project may document a justified exception to these conventions.

## General

1. **Language selection.** Prefer Go where it fits the project; otherwise prefer TypeScript or Rust. Avoid Python and C++ unless the requirements justify their use.
2. **Excluded languages.** Do not use PHP, Java, or their derivative languages.
3. **Runtime consistency.** Development and production must preserve the same intended business behavior and capabilities. Do not use implicit environment detection, environment labels, variables, or hidden switches to change business logic, permissions, or feature availability. Explicit configuration may distinguish deployment regions, service endpoints, and resources. Explicit publication eligibility for drafts and previews is separate from the behavior of published features.
4. **Early evolution.** Before a project's first production release, allow breaking changes to unreleased code and data structures without speculative compatibility layers. Preserve real consumers, compatibility commitments, and data that must be retained.

## Go Services

1. **Toolchain.** Use one of the latest two stable Go release series. Prefer standard-library capabilities available in the selected toolchain over unnecessary third-party dependencies.
2. **Runtime.** Manage GC and memory limits through `runtime/debug` and expose the relevant settings in YAML.
3. **Configuration.** Prefer explicit YAML configuration files over environment variables. Do not implicitly override configuration.
4. **Logging.** Keep log storage bounded and support rotation, preferably through the existing deployment environment.
5. **HTTP routing.** Use a dedicated Router layer and declare routes centrally in `url.go` so they remain easy to read, maintain, and audit.
6. **Lifecycle.** Follow the framework's lifecycle and hooks; handle graceful startup, shutdown, and resource release. Prefer officially maintained middleware, drivers, and plugins when suitable.
7. **Local development and tasks.** Prefer native execution and debugging. Use Docker for deployment and necessary isolated integration tests, not as a mandatory local runtime. Prefer Task over CMake and provide tasks for starting, stopping, building, testing, and updating dependencies.

## Production Builds and Deployment

1. **Go builds.** For self-managed production hosts, build Go services natively using the installed Go toolchain. Docker packages and runs the resulting artifacts rather than compiling them in a Go builder container.
2. **Frontend builds.** On self-managed production hosts, install frontend dependencies and build frontend artifacts in Docker, not directly with host-installed Node.js, npm, pnpm, or Vite. Local development is unaffected. Managed build platforms use their own supported build environments.
3. **Runtime artifacts.** Keep production images limited to necessary binaries, runtimes, and resources. For standalone Go web services that do not need SSR, prefer embedding frontend assets with `go:embed` into a single binary. Retain the required Node.js runtime for services that use SSR. Do not add unnecessary build stages or services.
4. **Persistent configuration and data.** Keep production configuration, secrets, and persistent data outside containers and provide them through explicit mounts. Rebuilds, updates, and restarts must not overwrite them.
5. **Operations.** Prefer simple, repeatable deployment scripts for building, migrating, and updating, with separate restart, status, and log operations. Avoid unnecessary release platforms or orchestration systems for ordinary single-host deployments.

## Configuration and Naming

1. **Meaningful names.** Configuration fields, code identifiers, and production modules must express their actual responsibilities. Do not use internal development-stage labels such as D4, R2, or A1 as production names.
2. **Test isolation.** Keep development-only and verification-only controls, configuration, fixtures, ledgers, and test data outside production schemas and normal runtime flows. Tests must not accidentally access real production resources.
3. **Separated responsibilities.** Runtime, migration, initialization, and administration tools use only the configuration and privileges they need. Routine services must not retain maintenance-only credentials.
4. **Configuration hygiene.** Expose settings only for actual needs. Remove obsolete fields and unnecessary switches; reject unknown fields explicitly rather than silently ignoring them.
5. **Existing local configuration.** Inspect and reuse existing local configuration and credentials before creating new ones. Do not arbitrarily recreate or overwrite them.

## Development and Verification

1. **Targeted checks.** Run the smallest relevant tests and builds for the change. Do not repeat successful checks that remain unaffected, run full test matrices for minor changes, or trigger unrelated builds for documentation and copy edits.
2. **Meaningful assurance.** Perform necessary targeted verification for high-risk changes, including authentication, authorization, secrets, data migration, concurrency, and core business correctness. Complete the relevant integration and release checks before production release.
3. **Proportional cost.** Reuse existing test tools and automation. Do not build elaborate fixtures, dedicated acceptance systems, isolated environments, or repeated proof processes for low-risk changes without a concrete need. Follow [Proportional Verification](README.md#10-proportional-verification): meaningful results matter more than test counts, coverage, or procedural completeness.
