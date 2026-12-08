# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

The latest tag is 0.3.0. The header already says 0.4.0, which is unreleased: `develop` carries the `MAI_DEBUGGER_KEY` and Whoops changes from CHANGES.md, PUC 6.0, and the fleet "current and consistent" pass. That pass updated filp/whoops to 2.19.4 and symfony/var-dumper to 6.4.51, pinned `config.platform.php` to `Requires PHP` 8.1, added PHPStan at level 5 with a day-one baseline (1 error), and copied the fleet exclusion list into `.distignore` and `.gitattributes`.

## Next

- Release 0.4.0 when Mike approves it (Group B walk in `~/Plugins/.agents/2026-12-07-fleet-current-plan.md`).
- Open idea in TODO.md: answer blocked outbound requests in mai-local-isolate instead.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-debugger` prints only the plugin name.
- `composer install && composer stan` reports no errors (run it in a throwaway copy).
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.
- Smoke: any local Herd site that symlinks the plugin and has it active. Homepage 200, no Whoops output.

## Gotchas

- symfony/var-dumper stays on 6.4 LTS. 7 needs PHP 8.2 and 8 needs 8.4, so the floor of 8.1 blocks both.
- `MAI_DEBUGGER_KEY` is defined by sites in `wp-config.php`, so PHPStan cannot see it. That is the one baselined error.
- `vendor/bin/var-dump-server` is tracked even though `.gitignore` ignores `vendor/bin/`. It never ships (`.distignore` and `.gitattributes` exclude `/vendor/bin/`).
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
