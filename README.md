# devnest-php-builds

PHP for Linux and macOS, built with [StaticPHP](https://static-php.dev) for Devnest.

**No builds are published yet.** This repository holds the build instructions.

| | Linux (x86_64) | macOS (Apple silicon) |
| --- | --- | --- |
| Command line and FPM | yes | yes |
| MySQL, PostgreSQL and SQLite | yes | yes |
| Xdebug | yes | not yet: the built extension does not load |
| Needs | glibc 2.28 or newer | macOS 12 or newer |

The extensions are listed in [.circleci/config.yml](.circleci/config.yml). A build that lacks one of
them fails.

## Building

The builds run on CircleCI, and each waits for an approval. The pipeline parameter `php` picks the
PHP line (default `8.4`). The finished archive and its SHA-256 are the job's artifacts.

## Licences

The build scripts here are under MIT OR Apache-2.0. PHP and the libraries built into it keep their
own licences, which every archive carries in `licenses/`. This project is not endorsed by the PHP
Group or StaticPHP.
