# Release Notes

## [Unreleased](https://github.com/knppy/laravel-units/compare/v0.1.0...master)

- `unit()` takes a `scale` and `UnitCast::using($fallbackSymbol, $scale)` casts decimal amounts. Requires `knppy/units` ^0.2.
- `UnitRule::decimals()` allows decimals in validated input (none by default).
- `laravel-units.cooking` config (`us` or `metric`) picks the spoons and cups of the `cooking` converter; `LaravelUnits::make()` takes a scale.
- **Breaking:** the package is renamed from `knppy/units-laravel` to `knppy/laravel-units`. The config file, publish tags and translation namespace are now `laravel-units`; the PHP namespace is unchanged. Rename a published `config/units-laravel.php` and `lang/vendor/units-laravel` to match.

## [0.1.0](https://github.com/knppy/laravel-units/compare/v0.1.0...0.1.0) - 2026-11-10

<!-- Release notes generated using configuration in .github/release.yml at master -->
**Full Changelog**: https://github.com/Knppy/laravel-units/commits/0.1.0
