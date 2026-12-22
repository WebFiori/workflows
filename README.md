# WebFiori Workflows

Reusable GitHub Actions workflows shared by the WebFiori repositories. A repository calls them from its own workflow with `uses:` and pins a tag of this repository.

```yaml
jobs:
  test:
    uses: WebFiori/workflows/.github/workflows/test-php.yaml@v1.2.8
    with:
      php-version: '8.5'
      phpunit-config: 'tests/phpunit.xml'
```

## Workflows

| Workflow | What it does | Inputs | Secrets |
|----------|--------------|--------|---------|
| `test-php.yaml` | Installs PHP and PHPUnit, runs the tests with coverage, and uploads the coverage report as the artifact `code-coverage`. | `php-version` (required), `phpunit-config` (default `tests/phpunit.xml`), `enable-mysql`, `enable-mssql`, `enable-redis` (default `false`) | See [Services and secrets](#services-and-secrets) |
| `coverage-codecov.yaml` | Downloads the `code-coverage` artifact and uploads it to Codecov, flagged with the PHP version. | `php-version`, `coverage-file` (both required) | `CODECOV_TOKEN` |
| `quality-sonarcloud.yaml` | Runs a SonarCloud scan. The repository needs a `sonar-project.properties`. | None | `SONAR_TOKEN` |
| `release-php.yaml` | Runs Release Please for a PHP repository: opens and updates the release pull request, and publishes the release when it is merged. | `branch` (required), `config` (default `release-please-config.json`) | None. Uses `GITHUB_TOKEN` with `contents` and `pull-requests` write |
| `verify-config.yaml` | Checks that secrets and variables exist, with an optional environment. See [Verifying secrets and variables](#verifying-secrets-and-variables). | `environment`, `required-secrets`, `optional-secrets`, `required-vars`, `optional-vars` (all default to empty) | The caller passes `secrets: inherit` |
| `setup-mysql.yaml`, `setup-sql-server.yaml` | Start a database service (MySQL 8.0, SQL Server 2019) and install its client tools, in a job of their own. The service is not available to the other jobs of the caller, so tests use the `enable-*` inputs of `test-php.yaml` instead. | None | `MYSQL_ROOT_PASSWORD` (MySQL) and `SA_SQL_SERVER_PASSWORD` (SQL Server), through `secrets: inherit` |

A typical pipeline calls `test-php.yaml`, then `coverage-codecov.yaml` and `quality-sonarcloud.yaml` with `needs: test`, and `release-php.yaml` on the main branch:

```yaml
jobs:
  test:
    uses: WebFiori/workflows/.github/workflows/test-php.yaml@v1.2.8
    with:
      php-version: '8.5'

  code-coverage:
    needs: test
    uses: WebFiori/workflows/.github/workflows/coverage-codecov.yaml@v1.2.8
    with:
      php-version: '8.5'
      coverage-file: 'php-8.5-coverage.xml'   # php-<php-version>-coverage.xml
    secrets:
      CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}

  code-quality:
    needs: test
    uses: WebFiori/workflows/.github/workflows/quality-sonarcloud.yaml@v1.2.8
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}

  release:
    if: ${{ github.event_name == 'push' && github.ref == 'refs/heads/main' }}
    needs: [code-coverage, code-quality]
    uses: WebFiori/workflows/.github/workflows/release-php.yaml@v1.2.8
    with:
      branch: 'main'
```

Only one PHP version of a repository should call `quality-sonarcloud.yaml` and `release-php.yaml`, or they run once per version.

## Verifying secrets and variables

`verify-config.yaml` fails early, with a clear message, when a workflow is missing something it needs, instead of failing later in an obscure step.

```yaml
jobs:
  verify:
    uses: WebFiori/workflows/.github/workflows/verify-config.yaml@v1.2.8
    secrets: inherit
    with:
      environment: production        # optional
      required-secrets: |
        CODECOV_TOKEN
        SONAR_TOKEN
      optional-secrets: SLACK_WEBHOOK
      required-vars: REGION
      optional-vars: LOG_LEVEL

  deploy:
    needs: verify
    # ...
```

- Names are separated by commas or new lines. Each of the four inputs can be empty.
- A missing **required** name fails the job and lists every missing name. A missing **optional** name adds a warning annotation and the job passes.
- A name counts as missing when it is not set or its value is empty. Names are case-insensitive, as they are in GitHub. A name that is not a valid identifier is an error. A name in both the required and the optional list of the same kind counts as required.
- The job outputs `ok` (`true` when nothing required is missing), `missing-required` and `missing-optional`, as comma-separated names such as `secrets.SONAR_TOKEN,vars.REGION`. They are set even when the job fails, so a later job with `if: always()` can use them, for example to skip a step when an optional secret is absent:
  ```yaml
  sonar:
    needs: verify
    if: always() && !contains(needs.verify.outputs.missing-optional, 'secrets.SONAR_TOKEN')
  ```
- Values are never printed, and the run summary shows a table of the names and their status.

Things to know:
- **`secrets: inherit` is required** for secrets. The workflow looks names up dynamically, so it cannot declare them, and a caller that passes none sees every secret as missing. The failure says so.
- **`environment`** makes the job read that environment's secrets and variables, together with those of the repository and the organization. The job then follows the protection rules of the environment, so a required reviewer has to approve it. Without `environment`, no environment is used.
- **Pull requests from forks** get no secrets, so required secrets fail there, with a hint. Guard the job when forks are expected: `if: github.event.pull_request.head.repo.fork != true`.
- The inherited secrets are placed in the environment of one step of this workflow, which only reads their names. Pin a tag, as for every workflow here.

## PHP and PHPUnit versions

`test-php.yaml` installs the PHPUnit version that matches the PHP version. A PHP version that is not in this table fails with `Unsupported PHP version`.

| PHP | PHPUnit |
|-----|---------|
| 8.1, 8.2, 8.3 | 10.5.48 |
| 8.4 | 11.5.27 |
| 8.5, 8.6 | 12.5.4 |

Coverage is collected with Xdebug, and the dependencies are installed with `composer install --prefer-source`.

## Services and secrets

`enable-mysql`, `enable-mssql` and `enable-redis` start the matching service container (`mysql:8.0`, SQL Server 2022, `redis:7`) next to the tests. Redis also installs `ext-redis`. The MSSQL option installs the ODBC driver and creates the database `testing_db`.

`test-php.yaml` reads these secrets, and **does not declare them**: they reach the job only when the calling job passes `secrets: inherit`. Without it they are empty strings, which is fine for plain tests but breaks the services that need a password.

`MYSQL_ROOT_PASSWORD`, `SA_SQL_SERVER_PASSWORD`, `MS_CLIENT_ID`, `MS_CLIENT_SECRET`, `MS_TENANT_ID`, `MS_RFR_TOKEN`, `GH_CLIENT_ID`, `GH_CLIENT_SECRET`, `GH_RFR_TOKEN`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `OTHER_SMTP_USERNAME_1`, `OTHER_SMTP_PASSWORD_1`, `OUTLOOK_TOKEN`, `GMAIL_TOKEN`.

## Versions of this repository

Callers pin a tag (`@v1.2.8`), so a change on `main` reaches no repository until it is tagged and the caller moves to the new tag. The actions these workflows use are pinned by major version, and Dependabot proposes updates weekly.

To check a change before tagging, point a branch of a consumer at `@main` and open a pull request, then read the job logs: the log lists the version of every action that ran.

## Runner image

Every workflow runs on `ubuntu-26.04`, the current Ubuntu LTS, instead of `ubuntu-latest`, so a change of the runner image cannot break a build without a change in this repository. GitHub does not move pinned labels: when a new LTS arrives, or GitHub retires the image, update `runs-on` in every workflow and test a consumer on a branch, as described above. Dependabot does not update runner labels.

The SQL Server steps (`enable-mssql`, `setup-sql-server.yaml`) still install the ODBC driver from the Ubuntu 22.04 package list. They have not been checked on 26.04.

## Adding a PHP version

1. Add the version to the PHPUnit table in `test-php.yaml`. Use the newest PHPUnit that supports it, and check that the suite of a consumer passes on that PHP and PHPUnit.
2. Test a consumer on a branch that calls `@main` (see above).
3. Tag a new version, and bump the consumers.

## License

MIT. See [LICENSE](LICENSE).
