# Repository Guidelines

## Project Structure

This FlightPHP 3 skeleton uses Twig for rendering and Bulma for styling. `web/index.php` is the entry point, and `web/` is the document root. Application classes live in `src/` under the `App\` namespace, with controllers in `src/Controller/`. Register routes in `config/routes.php`, wire dependencies in `config/services.php`, and put shared defaults in `config/settings.php`. Put templates in `views/` and Sass sources in `resources/sass/`. The generated stylesheet `web/css/app.css` is tracked.

## Local Development and Builds

- Run `composer install` and `npm ci` from the repository root to install locked dependencies. The locked PHPUnit version requires PHP 8.4.1 or later.
- On a fresh checkout, copy `.env.php.dist` to `.env.php`. Generate a session key with `php vendor/bin/generate-defuse-key` and set `session.encryption.key` in the local file. Keep keys and credentials in the ignored `.env.php`.
- Run `composer serve` and open `http://127.0.0.1:8080/`.
- Run `npm run sass-dev` for expanded styles during development or `npm run sass-watch` to rebuild on edits. Run `npm run sass-prod` to generate compressed styles without source maps. Include the rebuilt stylesheet with Sass changes.

## Coding Style

Use four spaces and `declare(strict_types=1)` in PHP files. Match class names and namespaces to their paths, as in `App\Controller\Home` in `src/Controller/Home.php`. Use camelCase method names and docblocks for new classes and methods. Follow nearby Twig and Sass formatting. Run `php -l path/to/file.php` on changed PHP files.

## Testing

PHPUnit 13 is a development dependency. The repository has no checked-in test suite or coverage threshold. Put new tests in `tests/`, use names such as `ValidatorTest.php` for a `ValidatorTest` class, and run them with `vendor/bin/phpunit --bootstrap vendor/autoload.php tests/`. For route or template changes, verify the affected page on the local server.

## Commits and Pull Requests

Use short, sentence-case commit subjects, following examples such as `Composer update`. In the pull request, describe the change and checks performed, link any related issue, and include screenshots for visible changes.
