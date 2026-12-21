# typo3-security

Security checks for TYPO3 extensions, in one command and one reusable GitHub workflow:

- `composer audit` – known vulnerabilities of the dependencies
- **Psalm taint analysis** – request data into SQL, HTML, redirects, outgoing requests, files, shell. The sinks of
  TYPO3 and Doctrine that Psalm does not know are declared in [`psalm/typo3.phpstub`](psalm/typo3.phpstub)
  (e.g. `ExpressionBuilder::eq()` inserts the value literally, `QueryBuilder::orderBy()` the direction).
- **PHPStan** with `saschaegerer/phpstan-typo3`
- **Semgrep**: `p/php`, `p/owasp-top-ten`, `p/secrets`, `p/github-actions` and an own rule for raw SQL in TYPO3 and
  Doctrine queries ([`semgrep/typo3-sql.yml`](semgrep/typo3-sql.yml)). It covers what Psalm cannot follow – values
  of an Extbase demand object glued into an ordering such as `FIELD(uid …)`, raw predicates, comparison values of the
  expression builder, Doctrine's own query builder. Test cases: [`semgrep/typo3-sql.php`](semgrep/typo3-sql.php).

The rules come from real findings (the ORDER BY injection in `wapplersystems/address`, fixed in 12.0.9) and are
tested against the vulnerable code and its fix.

## Use in an extension

```bash
composer config repositories.typo3-security vcs https://github.com/WapplerSystems/typo3-security
composer config allow-plugins.phpstan/extension-installer true
composer require --dev wapplersystems/typo3-security:dev-main
composer config scripts.security typo3-security
.Build/bin/typo3-security init       # adds .github/workflows/security.yml and SECURITY.md if missing
.Build/bin/typo3-security baseline   # first run: accept the existing findings – after reviewing each one!
.Build/bin/typo3-security            # all checks
```

Without a `config.vendor-dir` the binary is in `vendor/bin/`. Semgrep runs locally if it is installed, otherwise
in the pinned Docker image.

| Command | |
|---|---|
| `typo3-security` / `all` | all checks; fails if one of them finds something new |
| `audit`, `psalm`, `phpstan`, `semgrep` | one check |
| `baseline` | write `Build/psalm/baseline.xml` and `Build/phpstan/baseline.neon` |
| `init` | add the CI workflow and `SECURITY.md` from [`templates/`](templates) |

Per extension (all optional): `Build/psalm/psalm.xml` and `Build/phpstan/phpstan.neon` replace the generated
configuration, `Build/semgrep/*.yml` adds rules (with test cases as `*.php` next to them).
`TYPO3_SECURITY_PATHS` (default `Classes`) and `TYPO3_SECURITY_PHPSTAN_LEVEL` (default 5) change the analysed
directories and the PHPStan level.

## CI

[`templates/security.yml`](templates/security.yml) calls the reusable workflow
[`.github/workflows/typo3-extension.yml`](.github/workflows/typo3-extension.yml) on push, pull request and weekly.
Inputs: `php-version`, `php-extensions`, `checks`, `paths`.

## Baselines

A new finding fails the build. It goes into a baseline only after review: when the source is shown not to be user
input or the value is escaped on the way. Otherwise it is fixed. A taint finding is a vulnerability until shown
otherwise. Neither tool replaces a review: Psalm does not follow Extbase action arguments (the property mapper), and
the Semgrep rule sees one function at a time.

## Reporting a vulnerability in an extension

See [`templates/SECURITY.md`](templates/SECURITY.md): fix it privately and contact the TYPO3 Security Team
(security@typo3.org) **before** a fixed version is published.
