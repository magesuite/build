# creativestyle/magesuite-build

## Overview

- Package: `creativestyle/magesuite-build` (type `magento2-component`, not a Magento module: phing build files, phing tasks and PHPUnit configs)
- GitLab repo: `magesuite/build`
- Project: reusable MageSuite package
- Depends on:
  - `creativestyle/magesuite-build-composer-plugin`: writes `extra.phpunit-exclude` of the project into the integration `phpunit.xml` templates
  - `phing/phing` ^3 and `phpunit/phpunit` ^10.5 are only `require-dev` here; the project must require them itself
- Installation: `extra.map` `["*", "build"]` makes magento-composer-installer copy the whole package to `<project>/build`. Everything runs from that copy, not from `vendor/`
- Entry: the project's root `build.xml` imports `build/build.xml` and sets `project`, `themes` (ordered, comma-separated, without `theme-` prefix), optionally `testing_docker_image`/`testing_docker_tag`/`phpunitOptions` with `override="true"`

## Summary

Phing build automation for MageSuite projects: CI build (composer update, theme/Content Constructor/Hyvä builds, unit and integration tests in a Docker container) and the local test targets every developer and agent uses (`tests:integration`, `tests:unit`, `tests:cleanup`). Integration tests run in batches of separate PHPUnit processes, with a mail transport mock and an optional memory profiler injected into Magento's test framework. Also holds legacy Jenkins pipelines and Magento functional-test (MTF) targets.

## Features

### 1. Build entry points

- Entry: `build.xml` (imports `tests.xml`, `backend.xml`, `frontend.xml`, `smile-instant-search.xml`, `content-constructor.xml`, `hyva.xml`, `docker.xml`, `magento.xml`); properties from `build.properties`
- Config: `envname` (default `dev`, warning if unset; selects `build/<envname>/...` configs), `testsuite` default `creativestyle`, `hyva.enabled` default `false`, env var `SKIP_TESTS=true`
- Logic:
  - `ci-build` = `build` with `envname=ci`
  - `build`: `backend:build` → `hyva:build` if `hyva.enabled`, else `frontend:build` + `content-constructor:build` + `smile-instant-search:build` → `tests:all` unless `SKIP_TESTS`
  - `tests:all`: `docker:tests` when `envname=ci`, else `tests` (unit + integration on the current machine)
  - `backend:build`: `backend:decrypt-auth` (ansible-vault decrypts `auth.json.encrypted`, password file `raccoon_vault_password_path`) → deletes `vendor/creativestyle/magesuite-content-constructor-admin` (MGS-5057: local changes blocked composer update) → `composer update` (`composer_verbose` adds `-vvv`) → `backend:hacks:install`
  - `backend:hacks:install`: copies `vendor/creativestyle/performance/Hacks` and the project's `hacks/` over the project root
  - `frontend:build`: per theme in `themes`, `yarn --frozen-lockfile` and `yarn build` in `vendor/creativestyle/theme-<name>`
  - `hyva:build`: copies `vendor/creativestyle/theme-<name>/src` to `app/design/frontend/creativestyle/theme-<name>` and runs `npm ci` / `npm run build` in its `web/tailwind`
  - `smile-instant-search:build`: only if `vendor/smile/magento2-react` exists; yarn install/build in the project root with a temporary empty `app/etc/config.php`
- Gotchas:
  - `magento:build` and `smile-instant-search:build` move `app/etc/config.php` to `config_to_restore.php` and back (MOPS-329); an aborted build leaves the project without `config.php`
  - `frontend:build` builds themes in the order given in `themes`; parents first

### 2. Integration tests (`tests:integration`) (MGS-5646, MGS-5698, MGS-5739)

- Why: one PHPUnit process for the whole suite ran out of memory; batches of separate processes keep memory bounded
- Entry: `tests.xml` target `tests:integration` → phing task `isolated_test_runner` (`tasks/IsolatedTestRunnerTask.php`)
- Config: `-Dfolder=<path relative to project root>` (directory or single test file), `-Dfilter=`, `-Dtestsuite=`, `batchSize` (default 50 in `build.properties`), `batchIndex` (default 0 = all batches; 1-based index runs only that batch), `phpunitOptions`, `memory.profiler.enabled` (default 0)
- Logic:
  - `tests:integration:prepare` always runs first and overwrites the project's `dev/tests/integration/phpunit.xml`, `etc/install-config-mysql.php`, `etc/post-install-setup-command-config.php`, `etc/config-global.php` and the extensions in `framework/Magento/TestFramework/Event/` from `build/<envname>/...` and `build/shared/...`
  - Files to run: every `*Test.php` under `folder`; else the `<directory>`/`<file>` entries of the named test suite minus its `<exclude>` entries; split with `array_chunk` and run one `phpunit -c <xml> <files...>` per batch; failing batches are counted and fail the target at the end
  - `filter` is appended to `phpunitOptions` as `--filter=`
  - `TESTS_CLEANUP` is `disabled` in both phpunit.xml templates: the installed test DB and `generated/` are reused between runs
- Gotchas:
  - Local edits to `dev/tests/integration/phpunit.xml` and its `etc/` files are lost on every run; change the templates in this package (or use `extra.phpunit-exclude`, see `creativestyle/magesuite-build-composer-plugin`)
  - `-Dfilter=` without `-Dfolder=` fails ("Either folder or testsuite must be set"): that branch passes neither `folder` nor `testsuite` to the task
  - `phpunitOptions` is appended to the shell command unescaped
  - `dev/dev/tests/integration/etc/install-config-mysql.php` picks credentials by path: cwd under `/var/www/projects/` → raccoon Docker (`db`, `elasticsearch:9200`), otherwise legacy Vagrant values; `ci/` uses `127.0.0.1` inside the CI container
  - `ci/` and `dev/` trees differ only in relative source paths, the install config and `xdebug.max_nesting_level` (removed from `ci/` in RKL-1130: PHPUnit treats the unknown ini as a warning and fails the CI build); change both when editing one

### 3. Test framework extensions (IPET-3736, MGS-5646)

- Why: a module preference on `\Magento\Framework\Mail\Template\TransportBuilder` replaced Magento's test mock on every area load, so integration tests sent real e-mails over SMTP
- Entry: `<extensions>` in `{ci,dev}/dev/tests/integration/phpunit.xml`; classes in `shared/.../Event/MailTransportMock*.php` and `{ci,dev}/.../Event/MemoryUsage*.php` (namespace `Magento\TestFramework\Event`, copied into the project's test framework)
- Logic:
  - `MailTransportMockSubscriber` on every `PreparationStarted` registers `\Magento\TestFramework\Mail\Template\TransportBuilderMock` as shared instance for `TransportBuilder` and cleans it
  - Registered twice: `MailTransportMockBeforeFixtures` (empty subclass) before Magento's `Subscribers` extension, `MailTransportMock` after it, so the mock is in place both before data fixtures and after the area is loaded
  - `MemoryUsageMonitor` (only with `-Dmemory.profiler.enabled=1`, token-replaced into phpunit.xml) logs per-test memory to `<sys_temp_dir>/phpunit_memory_usage.log` and prints it at the end
- Gotchas:
  - The extension order in phpunit.xml is load-bearing (comment in the file); keep `MailTransportMockBeforeFixtures` before and `MailTransportMock` after `Subscribers`
  - Earlier approaches (SMTP disabled in test config, transport isolation) were reverted; do not reintroduce them without checking the history

### 4. `tests:cleanup`

- Entry: `tests.xml`; tasks `tasks/CleanDatabaseTask.php`, `tasks/CleanElasticsearchTask.php`
- Logic:
  - Deletes `dev/tests/integration/tmp/*` and `generated/*`, drops every table and view of the DB named in `install-config-mysql.php`, sends `DELETE http://<es-hosts>/magento2_*`
- Gotchas:
  - Needed after DI changes and when the reused test install is broken (see `TESTS_CLEANUP` above)
  - The Elasticsearch delete has no index prefix of its own: in the raccoon Docker setup `es-hosts` is the shared `elasticsearch:9200`, so indices of the dev shop named `magento2_*` are deleted too. Whether a project's shop uses another prefix is project-specific
  - No cURL timeouts in `CleanElasticsearchTask`

### 5. Unit tests (`tests:unit`)

- Entry: `tests.xml` → `tests:run` with `build/<envname>/dev/tests/unit/phpunit.xml` used in place (not copied)
- Logic:
  - Suite `creativestyle` = `vendor/creativestyle/*/Test/Unit`; `-Dfolder=`/`-Dtestsuite=`/`-Dfilter=` select what runs, in one PHPUnit process
- Gotchas:
  - Depends on `tests:integration:prepare` and bootstraps with the integration framework's `bootstrap.php`
  - The unit phpunit.xml also lists the Magento integration suites (copied from the integration config); their paths do not exist there

### 6. CI in Docker (`docker:tests`)

- Entry: `docker.xml`, `magento.xml`
- Config: `testing_docker_image`/`testing_docker_tag` (project `build.xml` overrides the private-registry default), `testing_docker_timeout` 2h, container name `magesuite-run-tests-<project><BUILD_NUMBER>`
- Logic:
  - Pulls and starts the image with tmpfs for MySQL, Elasticsearch, `generated`, `var`, test tmp; mounts the project at `/var/www/html`; waits for the health check
  - `magento:build`: `module:enable --all` and `setup:di:compile` inside the container with a temporary `config.php`
  - Runs `/usr/bin/mgs-run-tests <envname> <testsuite> <uid> <gid>` (script lives in the image, see `magesuite/docker-run-magento-tests` on GitHub); container is removed in `finally`

## Dead code

- `tasks/SlackNotificationTask.php` (+ `AbstractRestApiCallTask.php`): declared as `<taskdef name="slack">` in `build.xml`, used by no target. It would also fail under Phing 3 (unqualified `BuildException`/`Project`), sets `title` on the wrong array key and has no total cURL timeout
- `backend:repository:rename`: no caller found in this package or the project's `build.xml`
- Functional tests (`tests:functional*`, `shared/dev/tests/functional/*`): Magento's MTF framework, not shipped with current Magento 2.4; `symlink_tests.php` resolves its root to a non-existent `build/creativestyle/` directory
- `Jenkinsfile`, `Jenkinsfile.QA`: Jenkins artifact-build and QA-tag pipelines; nothing in the package references them, current use unknown

## Known inaccuracies

- `build.properties` contains a hard-coded Slack webhook URL (a secret in the repository); `slack.*` properties are not used by any target
- README example uses an outdated Docker image/tag; the current project `build.xml` sets them
- `docker.xml` declares `<project name="creativeshop-frontend">`, the same name as `frontend.xml`

## Tests

None for the build itself. Check changes by running `vendor/bin/phing tests:integration -Dfolder=<package>/Test/Integration/` and `vendor/bin/phing tests:cleanup` in a project (see the `mgs-cli` skill of `creativestyle/magesuite-ai-tools` for host vs sandbox commands).
