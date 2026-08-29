# Magento PHP QA

A reusable GitHub composite action for Magento 2 module repositories: installs Composer
dependencies (with Magento Marketplace authentication) and runs PHPStan, PHP-CS-Fixer, or
PHPUnit.

## Why

Magento 2 modules need `repo.magento.com` credentials to resolve `magento/framework` and
friends, on top of the usual PHPStan / PHP-CS-Fixer / PHPUnit setup. Copy-pasting that
workflow into every module repository means every fix has to be repeated everywhere. This
action centralizes it.

## Usage

Each check runs in its own job, in whatever container image your module needs (PHP version,
Magento version, etc.) — the action doesn't manage the container itself.

```yaml
name: Code style and static analysis

on:
  pull_request:
  push:
    branches: [master]

permissions:
  contents: read

jobs:
  phpstan:
    name: PHPStan
    runs-on: ubuntu-latest
    container:
      image: your-org/your-magento-image:php8.2
    steps:
      - uses: actions/checkout@v4
      - uses: mohaelmrabet/magento-php-qa-action@v1
        with:
          command: phpstan
          composer-auth: ${{ secrets.COMPOSER_AUTH }}

  php-cs-fixer:
    name: PHP-CS-Fixer
    runs-on: ubuntu-latest
    container:
      image: your-org/your-magento-image:php8.2
    steps:
      - uses: actions/checkout@v4
      - uses: mohaelmrabet/magento-php-qa-action@v1
        with:
          command: cs-fixer
          composer-auth: ${{ secrets.COMPOSER_AUTH }}

  unit-tests:
    name: PHPUnit
    runs-on: ubuntu-latest
    container:
      image: your-org/your-magento-image:php8.2
    steps:
      - uses: actions/checkout@v4
      - uses: mohaelmrabet/magento-php-qa-action@v1
        with:
          command: phpunit
          composer-auth: ${{ secrets.COMPOSER_AUTH }}
          phpunit-path: ./src/Test/Unit
```

Each job runs its own `composer install` rather than sharing a `vendor/` artifact between
jobs — sharing it via `actions/upload-artifact`/`download-artifact` was found to silently
strip the executable bit off `vendor/bin/*` proxy scripts once re-extracted in a different
job's container, breaking every check with a `not found` error despite the artifact
downloading successfully. Re-installing per job is slower by a few seconds but avoids that
whole class of failure.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `command` | yes | — | `phpstan`, `cs-fixer`, or `phpunit` |
| `composer-auth` | no | `''` | JSON value for the `COMPOSER_AUTH` env var — pass `secrets.COMPOSER_AUTH` from the caller. Required whenever the module depends on `repo.magento.com` packages. |
| `working-directory` | no | `.` | Directory containing `composer.json` |
| `phpunit-path` | no | `./src/Test/Unit` | Path passed to `phpunit` when `command: phpunit` |
| `composer-install-args` | no | `''` | Extra arguments appended to `composer install` |

## Prerequisites in the consuming module

- `phpstan/phpstan` and a `phpstan.neon`/`phpstan.neon.dist` with at least a `paths:` entry — running `phpstan analyse` with neither will fail immediately with a usage error, not silently pass.
- `friendsofphp/php-cs-fixer` declared in `require-dev`, and a `.php-cs-fixer.php`/`.php-cs-fixer.dist.php` config.
- `phpunit/phpunit` declared in `require-dev`.
- A `COMPOSER_AUTH`-shaped secret (`{"http-basic":{"repo.magento.com":{"username":"...","password":"..."}}}`) named `COMPOSER_AUTH` in the repository or organization secrets, if the module requires `repo.magento.com` packages.

## License

MIT
