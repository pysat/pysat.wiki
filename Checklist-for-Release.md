The following tasks need to be performed before transitioning code in the develop towards public release.

1. Create a pull request for creating a Release Candidate (RC) from develop
2. Verify and update Zenodo information in zeondo.json (update location when file is there)
3. Ensure that all tests are run: unit tests and doctests
4. From the RC branch, create a distribution using `python setup.py sdist`
5. Upload the test distribution to the testPyPi server
6. Send an email to developers or projects that rely on pysat and encourage them to run their unit tests with the RC branch
7. Perform integration tests with downstream packages, as available
8. Create a wiki page with the release text (name, summary of changes, changelog, etc.) and ensure items are consistent with Aenodo information
9. A Release Candidate may not be merged into main branch and released until all principal developers agree
10. Once merged:
  A. Verify that ReadTheDocs documentation has the most recent updates and is appropriate
  B. Verify that the Zenodo DOI is correct and all labels are appropriate
