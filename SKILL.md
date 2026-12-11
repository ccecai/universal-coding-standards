---
name: universal-coding-standards
description: >-
  Applies default engineering conventions across all projects when writing,
  changing, fixing, refactoring, reviewing, or designing code, including
  dependency choices. Also execute scoped code normalization when the user asks
  to "规范代码", "规范", "规范一下", "按规范整理", or standardize changed code.
  Complements Ponytail and Caveman with engineering conventions and checks.
  Quoted examples, explanations, and skill-authoring requests do not authorize
  code normalization; unrelated prose and general knowledge are out of scope.
---

# Universal Coding Standards

## Composition and precedence

Read alongside [Ponytail](../ponytail/SKILL.md) and
[Caveman](../caveman/SKILL.md), unless already loaded. Ponytail owns flow
analysis, root-cause fixes, reuse, minimal implementation, necessary safeguards,
and the runnable-check baseline. Caveman owns concise communication. This skill
adds the engineering conventions below without duplicating those instructions.

- Follow higher-priority instructions. Explicit user requirements and applicable
  repository rules override these global defaults, including companion defaults.
  Default to Ponytail `full` unless the user selects another mode.
- Required project interfaces, safety controls, and verification take precedence
  over generic preferences for fewer abstractions, files, or checks. Existing
  test suites may be required even when a small check would otherwise suffice.
- Project rules define exact layering, naming, state owners, task setup, log
  levels, and build commands. Apply the general rules only where compatible;
  keep project-specific details in the repository rather than copying them here.
- Apply language and hardware requirements only where relevant. English skill
  text does not change the requested response language or project comment style.

## Code normalization requests

When the user's coding request includes "规范代码", "规范", "规范一下", or
"按规范整理" with an intent to standardize code, execute this workflow rather
than only explaining the rules. A bare "规范" in an active coding context uses
the default scope below. Ordinary coding tasks still follow the standards but
do not authorize a separate cleanup pass. Quoted examples, negative requests,
questions about standards, and editing this skill do not authorize code edits.

1. **Choose the scope.** Honor the user's specified files, selection, diff, or
   commit. Otherwise inspect `git status --short`, `git diff`, and
   `git diff --cached`; normalize staged, unstaged, and relevant new code files.
   Work on changed lines and the smallest surrounding units needed for valid,
   consistent code. If there is no changed code or identifiable target, report
   that and ask for a target instead of reformatting the repository.
2. **Read the local rules and flow.** Check neighboring style and applicable
   instructions before editing. Preserve existing user edits and staged state;
   do not stage, unstage, reset, commit, or push as part of normalization.
3. **Apply minimal corrections.** Fix relevant layout, whitespace, naming,
   declaration placement, comments, constants, macros, and affected warnings.
   Prefer repository formatters and checks, constrain their range where possible,
   and inspect their diff. Preserve behavior, interfaces, protocols, calibration,
   and safety controls. Report unrelated defects or necessary behavior changes
   separately; do not introduce them as formatting fixes.
4. **Validate and report.** Run `git diff --check`, the relevant formatter/linter,
   and required repository audits, builds, and tests. Report corrected rule
   categories, actual check results, remaining warnings, and unverified items.

## Engineering conventions

1. **Scope and source ownership.** Keep changes task-related and separate
   unrelated formatting or cleanup from functional changes. Distinguish owned,
   third-party, forked, and generated sources; edit the copy used by the build.
   Prefer generator configuration or preserved extension regions. Remove code
   made obsolete by the change without expanding into unrelated cleanup.

2. **Boundaries and variants.** Keep responsibilities clear and dependencies
   directional. Use module APIs instead of another module's internal variables.
   Isolate hardware, OS, and vendor details. Use stable interfaces for actual
   replacement needs; put numeric, enablement, and behavioral differences in
   parameters, configuration, and implementations respectively. Contain failures
   and define error propagation. Assess affected sibling product variants.
   When third-party or component code accesses shared hardware directly, adapt
   it at the integration layer (hooks or wrappers) instead of editing the vendor
   copy.

3. **State and concurrency.** Give state an owner and variables one purpose.
   Initialize before reading, avoid shadowing, and restrict visibility. Prefer
   a clear single writer; define synchronization and consistency for threaded,
   interrupt, and reentrant access. Use `const` where appropriate and avoid
   unnecessary casts. Access shared on-chip peripherals and buses (for example
   the Flash controller) only through the project's common serialization
   interface; do not assume another user leaves the peripheral in the state you
   need (for example unlocked or enabled), and re-establish required state inside
   the lock.

4. **Critical operations and resources.** Enforce required preconditions at the
   execution boundary for power control, deletion, and persistent writes. Make
   input-validation responsibility and ownership explicit, including relevant
   length and numeric checks. Handle fallible returns and failure cleanup;
   prevent out-of-bounds access, leaks, double frees, and use-after-free. Define
   ownership transfers. Never use untrusted input as a format string or command.

5. **Initialization and validation gates.** Make initialization ownership and
   order explicit. Where tasks exist, centralize their static attributes and
   monitoring requirements. Keep unvalidated platforms, product variants, and
   high-risk capabilities disabled or constrained until required validation
   passes; do not bypass validation gates by changing flags.

6. **Names and constants.** Follow established naming and formatting conventions.
   Use meaningful words and recognized abbreviations; avoid pinyin and obscure
   numbering. Define thresholds, timeouts, retry limits, protocol values, and
   other meaningful constants once at the appropriate scope, with explicit units.

7. **Logging.** Follow project severity and retention policies. Distinguish
   failures, significant outcomes, and diagnostic detail. Account for transport,
   storage, and frequency; avoid displacing valuable evidence with routine logs.

8. **Comments and documentation.** Explain intent, constraints, units, boundaries,
   and surprising behavior. Document interface parameters, returns, ownership,
   and concurrency where needed. Keep rules, implementation facts, and feature
   contracts distinct. Update affected comments and documents; investigate and
   correct discrepancies instead of treating accidental behavior as permission
   to ignore a requirement.

9. **Builds and warnings.** Use repository compiler, formatter, and static-analysis
   settings aligned with CI. Resolve warnings introduced or affected by the task
   without lowering warning levels; report remaining out-of-scope warnings.
   Complete required checks and builds. Verify relevant debug/release and
   conditional configurations; when touching weak symbols, linker overrides,
   interrupt entries, or LTO, inspect final symbols and linkage as well.

10. **Checks and delivery.** Use existing test tools for required behavior and
    boundary checks. Assertions express internal assumptions, not the sole
    handling of invalid external input or runtime failures. Review final scope
    and content; use `git diff --check` for whitespace, not `git status` alone.
    Preserve actual check results, remaining warnings, and limitations in the
    concise delivery report required by Caveman.

11. **Commits.** Commit only when authorized, with one coherent intent per commit.
    Inspect the diff and stage intended paths; exclude unrelated files, temporary
    artifacts, and credentials. Follow the applicable commit skill or project
    format rather than imposing a company template globally. Use the actual
    author and testing evidence; do not invent tests or independently verified
    results. Do not bypass hooks, change Git configuration, or add duplicate
    co-author trailers without appropriate authorization.

## C/C++ defaults

Apply these only to relevant C/C++ work and only where project rules do not
specify otherwise. Do not reformat or restructure unrelated existing code.

- Keep headers focused, self-contained, protected against repeated inclusion,
  and free of circular or unused includes. C headers declare rather than define
  global variables; C++ inline/template definitions follow the language's
  definition rules. Use public headers instead of ad hoc `extern` declarations.
- Group includes, constants, enums, types, state, and functions consistently.
  Use enums for discrete states and result codes, `static` for file-private C
  symbols, and keep related helpers close. Default to four-space C indentation,
  no mixed tabs/spaces, and one statement per line.
- Keep functions focused. For new embedded C functions, default to at most 50
  nonblank, noncomment lines and four nesting levels. Do not add meaningless
  helpers to meet a limit or override a required project layout.
- Parenthesize expression macro parameters and the whole expression; wrap
  multistatement macros in `do { ... } while (0)`. Avoid repeated evaluation
  and side-effecting arguments; prefer typed constants or functions when suitable.
- Avoid unspecified evaluation-order dependencies and hidden side effects.
  Under these C defaults, finish `if`/`else if` chains with `else`, provide
  `default` in `switch`, and make intentional no-action cases and fallthrough
  clear. Follow repository control-flow and exhaustive-switch checks when they
  specify a different policy.
- Check string termination, buffer and binary lengths, integer overflow,
  signedness, truncation, and protocol byte order where relevant. Match format
  specifiers to arguments.
