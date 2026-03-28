# Contributing

Contributions are welcome. This page covers everything you need to submit changes.

## Before You Start

1. Read the [[Development Guide]] to set up your environment
2. Read the **[[Developer Guide]]** to understand the codebase structure
3. Read the [Code of Conduct](https://github.com/Sandler73/Socat-Network-Operations-Manager/blob/main/CODE_OF_CONDUCT.md)
4. Check [existing issues](https://github.com/Sandler73/Socat-Network-Operations-Manager/issues) to avoid duplicate work

## Quick Checklist

Before submitting a pull request:

- [ ] `make lint` passes (ShellCheck, no warnings)
- [ ] `make test` passes (all 220 BATS tests)
- [ ] No existing tests broken
- [ ] No existing functionality removed or degraded
- [ ] New CLI flags added to parser, builder, help, README, USAGE_GUIDE, CHANGELOG, and tests
- [ ] Function documentation headers present (Description, Parameters, Returns)
- [ ] Inline comments explain non-obvious logic
- [ ] CHANGELOG.md updated under `[Unreleased]`
- [ ] Interactive menu updated if adding new modes or flags

## Workflow

### 1. Fork and Branch

```bash
git clone https://github.com/<your-fork>/Socat-Network-Operations-Manager.git
cd Socat-Network-Operations-Manager
git checkout -b feature/your-feature-name
```

### 2. Make Changes

Follow the coding standards in the [[Developer Guide]].

### 3. Test

```bash
make test    # Must pass — all 220 tests
```

### 4. Commit

Use conventional commit format:

```
Add: --rate-limit flag for listen and forward modes

Implements per-port connection rate limiting using socat's
max-children option. Updates help text and adds 4 BATS tests.

Closes #42
```

Prefixes: `Add:`, `Fix:`, `Change:`, `Remove:`, `Docs:`, `Test:`, `Refactor:`

### 5. Push and Open PR

```bash
git push origin feature/your-feature-name
```

Open a PR on GitHub. The [PR template](https://github.com/Sandler73/Socat-Network-Operations-Manager/blob/main/.github/PULL_REQUEST_TEMPLATE.md) will pre-populate a checklist.

## Branch Naming

| Prefix | Use |
|--------|-----|
| `feature/` | New functionality |
| `fix/` | Bug fixes |
| `docs/` | Documentation updates |
| `test/` | Test improvements |
| `refactor/` | Code reorganization |

## Coding Standards

### Input Validation

All user-supplied inputs must pass through `validate_*` functions before use. Never interpolate raw input into command strings or file paths.

### Error Handling

- `((count++)) || true` — required under `set -e`
- Never use `$()` for functions that launch background processes
- Use `return`, not `exit`, inside library functions

### CLI Flag Checklist

When adding a flag that applies to multiple modes:

```
Flag: --my-flag
  [ ] listen parser    [ ] listen builder    [ ] listen help
  [ ] batch parser     [ ] batch builder     [ ] batch help
  [ ] forward parser   [ ] forward builder   [ ] forward help
  [ ] tunnel parser    [ ] tunnel builder    [ ] tunnel help
  [ ] redirect parser  [ ] redirect builder  [ ] redirect help
  [ ] Main help
  [ ] README tables
  [ ] USAGE_GUIDE
  [ ] Wiki pages
  [ ] CHANGELOG
  [ ] Tests (at least one per mode)
```

## Reporting Bugs

Use the [Bug Report](https://github.com/Sandler73/Socat-Network-Operations-Manager/issues/new?template=bug_report.md) template. Include version, OS, bash version, steps to reproduce, and log output.

## Security Vulnerabilities

**Do not open a public issue.** See **[[Security Policy]]** for private reporting.
