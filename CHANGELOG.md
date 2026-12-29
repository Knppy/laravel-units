# Release Notes

## [Unreleased](https://github.com/knppy/laravel-units/compare/0.2.0...HEAD)

- `unit()` takes a `scale` and `UnitCast::using($fallbackSymbol, $scale)` casts decimal amounts. Requires `knppy/units` ^0.2.
- `UnitRule::decimals()` allows decimals in validated input (none by default).
- `laravel-units.cooking` config (`us` or `metric`) picks the spoons and cups of the `cooking` converter; `LaravelUnits::make()` takes a scale.
- **Breaking:** the package is renamed from `knppy/units-laravel` to `knppy/laravel-units`. The config file, publish tags and translation namespace are now `laravel-units`; the PHP namespace is unchanged. Rename a published `config/units-laravel.php` and `lang/vendor/units-laravel` to match.

## [0.1.0](https://github.com/knppy/laravel-units/compare/v0.1.0...0.1.0) - 2026-11-10

<!-- Release notes generated using configuration in .github/release.yml at master -->
**Full Changelog**: https://github.com/Knppy/laravel-units/commits/0.1.0

## [0.2.0](https://github.com/knppy/laravel-units/compare/v0.1.0...0.2.0) - 2026-11-11

<!-- Release notes generated using configuration in .github/release.yml at master -->
### What's Changed

#### Other Changes

* Scale for unit columns and casts, decimals in the rule, cooking kitchen setting by @michaelbeers in https://github.com/Knppy/laravel-units/pull/3

### New Contributors

* @michaelbeers made their first contribution in https://github.com/Knppy/laravel-units/pull/3

**Full Changelog**: https://github.com/Knppy/laravel-units/compare/0.1.0...0.2.0
