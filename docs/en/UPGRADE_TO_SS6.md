# Upgrading to Silverstripe CMS 6

## Requirements

⚠️ **BREAKING CHANGE:** Dependency constraints changed in `composer.json`:

| Package | From | To |
|---|---|---|
| `silverstripe/framework` | `^5.0` | `^6.0` |
| `silverstripe/admin` | `^2.0` | `^3.0` |

- Update your project to Silverstripe CMS 6 before requiring this version. It no longer installs on CMS 5.

### Dev dependencies

- `sunnysideup/sswebpack_engine_only`: `5.x-dev` is replaced with `dev-main`.

**🚨 CRITICAL REVIEW REQUIRED / RISKY: `sunnysideup/sswebpack_engine_only` now tracks the unstable `dev-main` branch. Pin it to a tagged release once one is available, or builds may change unexpectedly.**

- `phpunit/phpunit` (`^9.6`) is removed from `require-dev`. Silverstripe 6 uses a newer PHPUnit, which is supplied through the framework.

**🚨 CRITICAL REVIEW REQUIRED / RISKY: No PHPUnit version is declared any more. If this module has tests, confirm they run and are compatible with the PHPUnit version that Silverstripe 6 provides.**

## Code fixes

⚠️ **BREAKING CHANGE:** In `src/ExampleClass.php`, the namespace was `Sunnysideup/Surveyjs` (forward slash, a PHP syntax error and a PSR-4 mismatch). It is now `Sunnysideup\Surveyjs`.

- Update any references to this class to the `Sunnysideup\Surveyjs\ExampleClass` form.

## Tooling

- `.editorconfig`: `composer.json` indent size changed from 4 to 2 spaces.
- `.gitignore`: `.agents/` is now ignored.
- `docs/en/FINAL_REVIEW.md` was added to record the post-upgrade review.

## Follow-up checklist

**🚨 CRITICAL REVIEW REQUIRED / RISKY: The upgrade changes only dependency constraints and one namespace. No CMS 6 API migrations (e.g. removed or renamed classes, config, or templates) appear in the diff. Manually check the module's code against the Silverstripe 6 upgrade guide, then run the project's tests and `composer install` in a CMS 6 project.**
