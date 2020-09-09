The following tasks need to be performed before transitioning code in the develop towards public release.

1. Create a pull request for creating a Release Candidate (RC) from develop
2. Update the version number
3. Verify and update Zenodo information in zeondo.json (update location when file is there)
4. Ensure that all tests are run: unit tests and doctests
5. From the RC branch, create a distribution using `python setup.py sdist`
6. Upload the test distribution to the testPyPi server
7. Send an email to developers or projects that rely on pysat and encourage them to run their unit tests with the RC branch
8. Perform integration tests with downstream packages, as available
9. Create a wiki page with the release text (name, summary of changes, changelog, etc.) and ensure items are consistent with Zenodo information
10. A Release Candidate may not be merged into main branch and released until all principal developers agree
11. Once merged:
    * Verify that ReadTheDocs documentation has the most recent updates and is appropriate
    * Verify that the Zenodo DOI is correct and all labels are appropriate
    * From `main`, create a distribution using `python setup.py sdist`
    * Create a GitHub release using the name `vX.X.X` where X.X.X is the version number and the describtion is the text from task (8)
12. Merge `main` back into `develop`
13. Email developers that a release has been created and updated
