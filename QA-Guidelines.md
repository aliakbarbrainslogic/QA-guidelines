# Miami Bikes QA Automation

Python Playwright smoke and regression tests with pytest, Allure evidence, lifecycle cleanup, quality gates, process-resource monitoring and S3 report storage. Use the approved staging environment and dedicated QA accounts; never production.

Both suites live on the `Miamibikes-212` branch and reach `main` through a pull request. The smoke and regression suites run only manually, never on a push or a schedule (see [CI and quality gates](docs/guides/ci.md)).

## Local setup

Keep your private `.env` outside Git. From this project folder, activate your virtual environment and run:

```powershell
python -m pip install -r requirements.txt -r requirements-quality.txt
python -m playwright install chromium
```

## Normal use

```powershell
python -m pytest tests --headed --tb=short
```

The local pytest hook runs Black, Flake8, contracts and offline framework checks before smoke tests. Fingerprint approval remains manual after review. To view the Allure report locally, run `allure generate allure-results --clean -o allure-report` and then `allure open allure-report`.

```powershell
# Run one feature:
python -m pytest tests/smoke/store_owner/commerce/test_cart.py --headed --tb=short

# Run one regression role or folder:
python -m pytest tests/regression/mechanic/tickets --headed --tb=short

# Run offline framework checks directly:
python -m pytest checks -q --reruns 0 -o addopts="" --skip-quality-checks

# Review changed tests/contracts before refreshing fingerprints:
python scripts/check_test_contracts.py --refresh-hashes
```

## Layout

| Directory | Responsibility |
|---|---|
| `tests/smoke/` | Smoke tests grouped by role and feature (160 cases) |
| `tests/regression/` | Regression tests grouped by role (621 cases); shared helpers in `helpers/` |
| `tests/shared/` | Code used by both suites (login and tokens, fresh users, order and ticket steps, mailbox, toasts) |
| `fixtures/` | Accounts, configuration, seed data, browser lifecycle, contract preflight and resource monitoring |
| `plugins/` | Local quality checks and failure-reporting hooks |
| `checks/` | Offline framework regressions in `*_checks.py` files |
| `contracts/` | Reviewed lifecycle policies and source fingerprints |
| `pages/` | Browser page objects |
| `utils/` | Shared API, cleanup, reporting, contract and resource helpers |
| `scripts/` | Validation and report-generation commands |
| `docs/` | Current guides, coverage references and historical change notes |
| `.github/workflows/` | CI validation, staging suite and PR merge compatibility |

The root `conftest.py` loads configuration and registers fixtures/plugins. Default collection searches `tests/` (smoke and regression); select one suite by its folder; explicitly selecting `checks/` collects offline checks. The filename prefixes `test_` and `TEST_` are confined to files under `tests/`. Offline check **function names** still begin `test_` for pytest discovery.

## Documentation

- [Project structure](docs/guides/project-structure.md)
- [CI and quality gates](docs/guides/ci.md)
- [Lifecycle and contracts](docs/guides/lifecycle.md)
- [Resource monitoring](docs/guides/resource-monitoring.md)
- [S3 report storage and archive](docs/guides/s3-media.md)
- [Allure quality summary](docs/guides/quality-summary.md)
- [PDF coverage](docs/coverage/pdf-coverage.md)
- [Cleanup policies and limitations](docs/coverage/lifecycle-audit.md)

BEM-02 remains pending data. Resource monitoring observes usage; a memory limit stops a run that uses too much memory (Node by default) and the shard recovers, a hung worker is stopped, and sustained high CPU only adds a warning (see [Resource monitoring](docs/guides/resource-monitoring.md)). GitHub integration and branch-protection enforcement must be verified in your repository.
