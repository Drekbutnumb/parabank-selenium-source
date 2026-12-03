<div align="center">

# ParaBank Selenium Tests

### Browser automation for a demo banking application.

**Python · Selenium WebDriver · Chrome · Jenkins**

[Scope](#scope) · [Run locally](#run-locally) · [Reports](#reports-and-ci) · [Limitations](#current-status-and-limitations)

</div>

## Overview

This project exercises the ParaBank demo banking website through browser-based scenarios. It covers account registration and sign-in as well as common customer workflows, input validation, navigation, and selected negative cases. Scripts collect screenshots and per-suite results for review.

It is a test-automation project, not a banking backend or a claim of security certification.

## Scope

The repository contains **16 scenario modules**:

| Area | Modules |
| :--- | :--- |
| Accounts and access | Registration, login, accounts overview, account opening, logout, forgotten-login flows |
| Transactions | Transfers, bill pay, transaction search, loan requests |
| Customer workflows | Contact details, customer care, account activity, account statements, navigation |
| Administration | Demo administration page scenarios |

The classes use Selenium directly and expose `run_all_tests()` methods. They are custom runners rather than a unified pytest suite. Test credentials and registration inputs are fixtures for the ParaBank demonstration site; never substitute real banking credentials.

## Stack and structure

- Python 3, Selenium WebDriver, Google Chrome, and ChromeDriver.
- Standard-library result aggregation and HTML generation.
- A Jenkins declarative pipeline using Windows `bat` steps and HTML Publisher.
- No application database, backend service, or `.env` configuration is required by the checked-in runners.

```text
test_selenium1.py ... test_selenium7.py   Original seven suites
test_*.py                              Nine additional scenario suites
run_all_tests (2).py                     Runner for all sixteen suites
run_all_tests (1).py                     Runner for the nine additional suites
generate_report.py                      HTML report runner for the original seven
Jenkinsfile                             Windows CI configuration
screenshots (4).tar                      Historical screenshot evidence
ParaBank_Enhanced_Final_Report (2).pdf    Existing project report
```

## Run locally

Install Python 3 with venv support and Google Chrome. Use a desktop session; headless options are commented out in several modules.

```bash
git clone https://github.com/Drekbutnumb/parabank-selenium-source.git
cd parabank-selenium-source
python3 -m venv .venv
source .venv/bin/activate
python -m pip install selenium webdriver-manager
python 'run_all_tests (2).py'
```

The code uses `webdriver.Chrome()` directly. Selenium Manager normally resolves the matching driver when Chrome is available; a compatible ChromeDriver on `PATH` is another option. Initial driver resolution requires network access. `webdriver-manager` is installed by the existing Jenkins setup, but the inspected scripts do not call its API.

The runners target `https://parabank.parasoft.com`. Their behavior depends on that shared demo application's availability and data. Review the scenarios before running them: registration, transfers, account updates, and administration cases can change demo state.

For only the original seven suites with an HTML report:

```bash
python generate_report.py
```

For the nine additional suites:

```bash
python 'run_all_tests (1).py'
```

## Reports and CI

Fresh runs write screenshots below `screenshots/`. `generate_report.py` writes `test_report.html` and includes seven original suites, not all sixteen. The other runner prints the combined sixteen-suite summary.

The Jenkins pipeline installs dependencies, runs `generate_report.py`, archives screenshots and HTML, and uses the HTML Publisher plugin. Its `bat` commands require a Windows agent. An Ubuntu agent would need an explicitly adapted pipeline and browser environment.

The checked-in PDF and screenshot archive are historical project evidence. They are not results from a new run of this checkout.

## Current status and limitations

The scenario code, runners, reporting, CI file, and historical evidence are present. This documentation update does not claim a fresh live-browser pass rate.

- Shared demo accounts, fixed inputs, page changes, and data resets can affect repeatability.
- Browser setup is repeated across modules, and the dependency versions are not pinned.
- Several cases use fixed waits and broad exception handling.
- Runner summaries can record failures without returning a failing process exit code; Jenkins completion alone is not proof that scenarios passed.
- The report generator and full-suite runner cover different sets of tests.
- Negative-input scenarios exercise application behavior; they do not establish comprehensive vulnerability coverage.

Next work should consolidate browser setup, separate fixture data, replace fixed waits with explicit conditions, make failures produce a nonzero exit status, and unify reporting across all sixteen suites.
