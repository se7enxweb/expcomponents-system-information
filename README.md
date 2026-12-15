# expcomponents-system-information

Provides access to common system variables, such as CPU type and speed, and the available amount of memory.

This is the Exponential Components fork of [zetacomponents/SystemInformation](https://github.com/zetacomponents/SystemInformation),
maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else
who uses the Zeta Components SystemInformation component on current PHP versions. All credit for the
component goes to the Zeta Components authors listed in `composer.json` and `CREDITS`;
the upstream copyright notices (`NOTICE`) and the Apache License 2.0 (`LICENSE.txt`)
are kept unchanged.

## What is different from upstream

- The package is `se7enxweb/expcomponents-system-information` and replaces `zetacomponents/system-information`,
  so a project that requires the upstream package gets this one in its place.
- It requires the Exponential forks of the components it builds on (`se7enxweb/expcomponents-base`),
  which replace their upstream packages in the same way.
- The class names (`ezc*`) and the API are unchanged.
- Changes made in this fork are listed in `ChangeLog`.

## Installation

```bash
composer require se7enxweb/expcomponents-system-information
```

## Tests

```bash
composer update
vendor/bin/phpunit
```

The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4, 8.5 and 8.6.

## PHP 8.6 compatibility

Release 1.1.4 is tested on PHP 8.6.

### Why it runs on PHP 8.6

The test suite (13 tests) passes on PHP 8.6 and on PHP 8.5 with error reporting at
`-1` and every deprecation, notice and warning turned into a test error. Every file in
`src/` and `tests/` passes `php -l` on PHP 7.4, 8.0 and 8.6. The repository has no static
analysis configuration, so none was run.

### What changed

Nothing in `src/` needed to change: the run raised no deprecation from the component's
code. Only the CI matrix gained PHP 8.6.

### PHP 8.6 changes that matter here

The component reads `/proc` on Linux, reads `/var/run/dmesg.boot` on FreeBSD, calls `defaults` and
`system_profiler` on macOS and `reg query` on Windows through `shell_exec()`, and reports
PHP settings and the loaded accelerator extensions. It uses neither the backtick operator,
the non-canonical casts, `__sleep()`/`__wakeup()`, nor null as an array offset.

### Where problems could still come up

- Only the Linux reader runs in the tests. The FreeBSD, macOS and Windows readers have no
  automatic test on PHP 8.6 and depend on the output format of the system commands.
- `shell_exec()` may be disabled (`disable_functions`), and then those readers return
  nothing.
- Accelerator detection depends on which extensions (OPcache, APCu and others) are loaded
  and on their PHP 8.6 builds.
- The `se7enxweb/expcomponents-base` dependency is tested in its own repository.

### Finding a problem yourself

Run your application with every error reported and deprecations shown, for example
`error_reporting=E_ALL` and `display_errors=1` (or `log_errors=1`) in `php.ini`, then
watch for `Deprecated:` and `Warning:` lines coming from `src/`. To run the package's
own tests on your PHP version:

```bash
composer update
php -d error_reporting=-1 -d display_errors=1 vendor/bin/phpunit
```

### Reporting a problem

Open an issue at https://github.com/se7enxweb/expcomponents-system-information/issues with the PHP version
(`php -v`), the operating system, the loaded extensions (`php -m`) and the full message.

## License

Apache License 2.0, see `LICENSE.txt` and `NOTICE`.
