# LibreCosta Engineering Standards

**English** · [简体中文](README.zh-CN.md)

> Simple by design. Grounded in reality. Built for people.

These standards describe how we design, build, and maintain software at LibreCosta. They apply to human developers and coding agents alike, across languages, frameworks, and project types.

They guide engineering judgment rather than prescribe a universal architecture or a mandatory checklist. Individual projects define their own technical conventions and delivery workflows.

For concrete technology, development, and deployment conventions, see [Engineering Rules](rules.md).

## Engineering Principles

### 1. Avoid Defensive Overengineering

Add validation, error handling, and resilience where real trust boundaries, technical constraints, and failure modes justify them. Avoid speculative safeguards, redundant validation, unnecessary fallback paths, and layers of defensive code that obscure the intended behavior.

Keep failures understandable and preserve necessary guarantees for security, correctness, and data integrity.

### 2. YAGNI — You Aren't Gonna Need It

Implement capabilities when they are needed, not merely because they might become useful someday. Plan for known requirements and meaningful architectural boundaries without building hypothetical features, consumers, or infrastructure in advance.

### 3. KISS — Keep It Simple

Prefer the simplest coherent implementation that satisfies the actual requirements. Make code and architecture easy to understand, change, and maintain.

Introduce layers, abstractions, and patterns when they solve a concrete problem. Necessary complexity is acceptable; invented complexity is not.

### 4. DRY — Don't Repeat Yourself

Share implementations that represent the same capability or knowledge. Consolidate duplication that creates inconsistent behavior or repeated maintenance.

Do not abstract unrelated concepts merely because their code looks similar. Preserve meaningful differences between features.

### 5. Single Source of Truth

Give each important fact, decision, and shared capability a clear authoritative source. Prefer actual schemas, types, configuration, and implementation for concrete engineering facts; use documentation for intent, semantics, and reasoning.

Reference existing knowledge instead of maintaining parallel copies that can drift apart.

### 6. Clean Evolution

Allow software to evolve through coherent refactoring, replacement, and removal of obsolete implementations. Match the scope of a change to its intended outcome rather than preserving legacy structures at all costs.

Honor real compatibility commitments, existing consumers, and production data. Do not maintain speculative compatibility layers for retired or unreleased internal structures.

### 7. Prefer Reuse over Reinvention

Consider existing project foundations, platform capabilities, and suitable mature libraries before introducing new implementations. Reuse independently maintained components and algorithms through clear interfaces when that improves quality or reduces maintenance.

Build original solutions when the actual requirements, product differentiation, research, or performance justify them.

### 8. User Experience over Internal Constraints

Keep internal complexity away from users. Allow valid inputs and reasonable workflows unless real technical, security, or correctness requirements dictate otherwise.

Avoid arbitrary restrictions and expose only meaningful limitations. Provide useful guidance, feedback, and recovery when a genuine constraint affects the user. Do not sacrifice product quality merely to satisfy an internal convention or metric.

### 9. Evidence-driven Engineering

Ground engineering decisions in actual behavior, requirements, and evidence. Measure real bottlenecks before optimizing, and compare results under comparable conditions.

Evaluate the benefits and costs of a change without treating fashionable technology, theoretical improvements, or isolated metrics as proof of better software.

### 10. Proportional Verification

Verify what matters, at a depth proportional to the change and its actual risk. Prefer lightweight, targeted checks during routine development, and reserve comprehensive tests and builds for integration, release preparation, and changes that warrant them.

Keep useful checks; simplify or remove obsolete ones. Do not treat test counts, coverage, or gate counts as goals in themselves. Report what was actually verified and any meaningful limitations.

## Development Practices

### Human–Agent Collaboration

Use agents to extend engineering capabilities, not to replace engineering judgment. Developers remain responsible for understanding, reviewing, and maintaining the changes they deliver, regardless of how those changes were produced.

Provide clear goals and relevant repository context. Prefer discoverable, maintained knowledge and reusable skills over repetitive prompts and growing collections of defensive instructions. See [Agent Engineering Foundation](https://github.com/librecosta/agent-engineering-template) for a practical repository collaboration model.

### Code Review

Review changes for correctness, simplicity, maintainability, consistency, and actual user impact. Consider architectural boundaries, resource ownership, security, and performance where relevant.

Keep reviews proportional to the significance of the change. Explain substantive concerns and avoid imposing patterns, unrelated refactors, or procedural requirements without a concrete benefit.

### Dependency Management

Introduce dependencies for concrete benefits. Consider their suitability, maintenance, delivery cost, and licensing; neither dependency count nor avoiding dependencies is an end in itself.

Use reproducible dependency resolution where appropriate, and manage toolchain and runtime versions according to real compatibility and security needs. Respect supported hosting environments, and preserve the licenses, attribution, and relevant source or rebuild information of upstream work.

### Documentation

Maintain documentation as concise, current engineering knowledge. Record actual architecture, design intent, stable contracts, useful workflows, and significant decisions or research.

Consolidate repeated information and retire obsolete material after preserving what still has value. Do not turn routine implementation notes, temporary reports, or historical prompts into permanent maintenance obligations.

### Version Control and Collaboration

Follow each project's established development and release workflow. Keep commits and pull requests meaningful, explain relevant changes and verification, and respect maintainer ownership of production releases.

Use versioning and release notes that suit the project. When a changelog adds value, summarize notable changes from Git history and relevant diffs at release preparation rather than recording every routine development step.

### Security and Privacy

Protect real trust boundaries, credentials, production data, and user privacy. Collect and retain only what serves a legitimate product or operational need.

Apply safeguards proportionate to actual exposure and consequences. Simplicity is not a reason to omit necessary protections, and security is not a justification for unrelated complexity.

## License

These standards are available under the [MIT License](LICENSE).
