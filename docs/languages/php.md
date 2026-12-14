# PHP

## Tools

- **Coverage:** [phpunit-coverage-check](https://github.com/richardregeer/phpunit-coverage-check)
- **Dependency Management:** [Composer](https://github.com/composer/composer)
- **Docs:** [phpDocumentor](https://github.com/phpDocumentor/phpDocumentor)
- **Linter:** [PHP_CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer)
  - Config file found in this repo: `phpcs.xml`
- **Security:** [Roave Security Advisories](https://github.com/Roave/SecurityAdvisories)
- **Static Analysis:** [PHPStan](https://github.com/phpstan/phpstan)
- **Tests:** [PHPUnit](https://github.com/sebastianbergmann/phpunit)
- **VCR:** [PHP VCR](https://github.com/php-vcr/php-vcr)

## Styles

- Run PHPStan at level 8 over both source and tests as part of `lint`
- Check for known vulnerable dependencies with `composer update --dry-run roave/security-advisories`
- Mark repo-only files and folders (tests, CI config, tooling config, examples) `export-ignore` in `.gitattributes` so Composer `prefer-dist` installs ship only the library
