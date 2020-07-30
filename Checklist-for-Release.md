The following tasks need to be performed before transitioning code in the develop towards public release.

- Create a pull request for creating a Release Candidate (RC) from develop
- Once merged, verify that ReadTheDocs documentation has the most recent updates and is appropriate
- Verify and update Zenodo information in zeondo.json (update location when file is there)
- Ensure that all tests are run: unit tests and doctests
- From the RC branch, create a distribution using `python setup.py sdist`
- Upload the test distribution to the testPyPi server
- Send an email to developers or projects that rely on pysat and encourage them to run their unit tests with the RC branch
- Perform integration tests with downstream packages, as available
- Create a wiki page with the release text (name, summary of changes, changelog, etc.) and ensure items are consistent with zenodo information
- A Release Candidate may not be merged into main branch and released until all principal developers agree
