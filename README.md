# Bulk URL Checker
![tests](https://github.com/RahilSahu/bulk-url-checker/actions/workflows/tests.yml/badge.svg)

A small, zero-dependency Python tool that checks a whole list of URLs
in one run and writes a clean CSV report: final URL after redirects,
status code, redirect count, response time, content type, and server
header for every entry, plus the error for anything that failed.

Built for the repetitive parts of assessment and site maintenance
work: checking that a migration did not break old links, confirming a
list of in-scope URLs is alive before testing, or watching a set of
pages after a deployment.

## Installation

There is nothing to install. Clone the repository and run the script
with Python 3.9 or newer:

```bash
git clone https://github.com/RahilSahu/bulk-url-checker.git
cd bulk-url-checker
```

The tool uses only the Python standard library, so there are no
third-party packages to add and no virtual environment to manage.

## Usage

Create a text file with one URL per line (blank lines and lines
starting with # are ignored), or a CSV with a "url" column:

```text
# production pages
https://example.com/
https://example.com/old-page
https://example.com/api/health
```

Then run:

```bash
python3 bulk_url_check.py urls.txt
python3 bulk_url_check.py urls.csv --output results.csv --workers 20 --timeout 15
python3 bulk_url_check.py urls.txt --json
python3 bulk_url_check.py urls.txt --fail-on-error
```

Example output:

```text
Report written to report.csv
Checked 3 URLs: 2 2xx, 0 3xx (after redirects the final status is recorded), 1 4xx, 0 5xx, 0 errors
```

The CSV report has one row per input URL, in input order, with the
columns: url, final_url, status_code, redirects, response_ms,
content_type, server, error.

With `--fail-on-error` the tool exits with status 1 when any URL
errors or returns a 4xx or 5xx status, and 0 otherwise, so it can
gate a CI job or deploy script on a list of pages staying healthy:
check the production URLs after a release and let the pipeline go
red if one of them broke. Without the flag it always exits 0 after
a completed run, which suits exploratory checks.

Concurrency is bounded (default 10 workers, maximum 50) and each
request has a timeout, so a long list does not hammer a server or
hang forever on a dead host.

## Requirements

Python 3.9 or newer. No packages to install.

## Tests

The tests run a local test server on 127.0.0.1 and check a 200 page,
a redirect, and a 404, so they work fully offline:

```bash
python3 -m unittest discover -s tests
```

## Responsible use

Only check URLs for systems you own or are authorised to test, and
respect rate limits. Keep the worker count modest against other
people's servers.

## Output

The main output is the CSV report described above, plus a one-line
summary on the console with the counts per status class. With
`--json`, the records are printed to the console as JSON instead of
writing the CSV file.

## Project structure

```text
bulk_url_check.py            the tool itself, one self-contained file
tests/test_bulk_url_check.py offline unit tests, run in CI on every push
CONTRIBUTING.md              how to propose a change
SECURITY.md                  how to report a security issue in this tool
LICENSE                      MIT license
```

## Development

The ground rules live in CONTRIBUTING.md: Python 3.9 or newer,
standard library only (pull requests must not add dependencies), all
tests passing, and new behaviour covered by new tests. The same test
command runs in GitHub Actions on every push and pull request through
`.github/workflows/tests.yml`, on Python 3.12. To report a security
issue in the tool itself, follow SECURITY.md instead of opening a
public issue.

## Author

Rahil Sahu, Penetration Tester and Application Security Engineer.

- GitHub: [@RahilSahu](https://github.com/RahilSahu)
- Portfolio: https://rahilsahu-portfolio.netlify.app

## License

MIT, see LICENSE.
