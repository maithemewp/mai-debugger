# State
Updated: 2026-12-30 by Claude (Opus 5.6)

## Now

0.4.1 is released (tag `0.4.1`): on PHP older than 8.1 the plugin turns itself off with a Dashboard notice instead of a fatal, and Whoops is 2.19.5.

0.4.0 was released on 2026-12-09 (tag `0.4.0`): `MAI_DEBUGGER_KEY`, Whoops only for real fatals, the deactivate redirect fix, PUC 6.0, Whoops 2.19.4 and var-dumper 6.4.51, plus the fleet pass (platform pinned to 8.1, PHPStan level 5, fleet exclusion list). Smoke-tested before release: a deprecation leaves the page up and lands in debug.log, a fatal shows Whoops with no key, with a key only `?maidebugger=<key>` sees Whoops (others get the core critical-error page), and `?maidebugger=deactivate` deactivates and redirects without the arg.

## Next

- Seven sites ran 0.3.0 active on 2026-12-08 with no key, so a fatal shows Whoops (paths, source, cookies, $_SERVER, $_ENV) to every visitor. Each needs `MAI_DEBUGGER_KEY` in wp-config or the plugin deactivated. Per-site call for Mike.
- 36 more sites have it installed inactive, mostly 0.1.x.
- Open idea in TODO.md: answer blocked outbound requests in mai-local-isolate instead.

## Blocked / waiting on

Nothing.

## Verify

- `composer install && composer stan` reports no errors (run it in a throwaway copy).
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.
- Smoke: any local Herd site that symlinks the plugin and has it active. Homepage 200, no Whoops output.

## Gotchas

- symfony/var-dumper stays on 6.4 LTS. 7 needs PHP 8.2 and 8 needs 8.4, so the floor of 8.1 blocks both.
- `MAI_DEBUGGER_KEY` is defined by sites in `wp-config.php`, so PHPStan cannot see it. That is the one baselined error.
- `vendor/bin/var-dump-server` is tracked even though `.gitignore` ignores `vendor/bin/`. It never ships (`.distignore` and `.gitattributes` exclude `/vendor/bin/`).
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
