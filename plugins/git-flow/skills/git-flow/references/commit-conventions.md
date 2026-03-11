# Conventional Commits Reference

## Format

```
<type>(<scope>): <short description>

[optional body]

[optional footer(s)]
```

## Types

| Type | Purpose | Example |
|---|---|---|
| `feat` | New functionality | `feat(auth): add OAuth2 login` |
| `fix` | Bug fix | `fix(cart): resolve null total on empty cart` |
| `refactor` | Code restructuring, no behavior change | `refactor(api): simplify error handling` |
| `docs` | Documentation only | `docs(readme): update setup instructions` |
| `test` | Adding or updating tests | `test(users): add service unit tests` |
| `chore` | Maintenance, deps, tooling | `chore(deps): upgrade Django to 5.1` |
| `perf` | Performance improvement | `perf(queries): add index on user_email` |
| `ci` | CI/CD pipeline changes | `ci: add staging deploy pipeline` |
| `build` | Build system or external deps | `build: update Docker base image` |
| `style` | Formatting, whitespace, no logic change | `style: apply black formatting` |

## Type-to-Branch Mapping

| Branch type | Primary commit types |
|---|---|
| `feature/*` | `feat`, `refactor`, `test`, `docs` |
| `bugfix/*` | `fix`, `test` |
| `hotfix/*` | `fix`, `test` |
| `release/*` | `chore`, `fix`, `docs` |

## Scope

Use the module, component, or ticket ID as scope:

```
feat(PROJ-123): add user authentication
fix(payments): handle currency rounding
chore(release): bump version to 2.1.0
```

## Breaking Changes

Add `!` after type/scope, and `BREAKING CHANGE:` footer:

```
feat(api)!: change authentication endpoint

BREAKING CHANGE: /auth/login now requires email instead of username
```

## Examples

**Feature commit:**
```
feat(PROJ-45): add password reset flow

Implement email-based password reset with token expiration.
Tokens expire after 24 hours.
```

**Bug fix commit:**
```
fix(PROJ-78): prevent duplicate order submissions

Add idempotency key check before processing payment.
```

**Release bump:**
```
chore(release): bump version to 1.3.0
```

**Hotfix commit:**
```
fix(PROJ-92): patch critical auth bypass

Validate JWT signature before extracting claims.
```
