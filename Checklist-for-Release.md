# Checklist for Release

The following tasks need to be performed before transitioning code in the develop towards public release.

1. Create a Release Candidate (RC) branch from develop
2. Update the version number
3. Verify and update Zenodo information in `.zenodo.json`: https://jsonlint.com/
4. Ensure that all tests are run: unit tests and doctests
5. Ensure that all tests pass when using the minimum supported versions for dependencies
6. Add an RC number to your local branch (e.g., version = "X.X.Xrc0")
7. From the RC branch, create a distribution using `python -m build --sdist`
8. Check the build using `twine check dist/PACKAGENAME-X.X.Xrc0.tar.gz`
9. Upload the test distribution to the testPyPi server (e.g., `twine upload --repository testpypi dist/PACKAGENAME-X.X.Xrc0.tar.gz`)
10. Send an email to developers or projects that rely on pysat and encourage them to run their unit tests with the RC branch
11. Perform integration tests with downstream packages, as available.  These can be run locally, or through GitHub Actions ([see instructions below](https://github.com/pysat/pysat/wiki/Checklist-for-Release#testing-downstream-packages)).
12. Create a wiki page with the release text (name, summary of changes, changelog, etc.) and ensure items are consistent with Zenodo information. Include information that will also be used for community announcements (project location, pypi release status).
13. A Release Candidate may not be merged into main branch and released until all principal developers agree
14. Once merged:
    * Verify that ReadTheDocs documentation has the most recent updates and is appropriate
    * Verify that the Zenodo DOI is correct and all labels are appropriate
    * From `main`, remove your current `dist` directory (if present) and create a distribution using `python -m build --sdist`
    * Upload the distribution to PyPi using twine: `python -m twine upload dist/*`
    * Create a GitHub release using the name `vX.X.X` where X.X.X is the version number and the description is the text from task (8)
15. Merge the release candidate branch (not `main`) back into `develop`
16. Email developers that a release has been created and updated

For RC Pull Request, replace `- [ ] Make sure you are merging into the ``develop`` (not ``main``) branch` in PR checklist with:

```
- [ ] Update the version number
- [ ] Verify and update Zenodo information in .zenodo.json
- [ ] doc tests pass locally
- [ ] activate this branch on readthedocs (include link here)
- [ ] Upload the test distribution to the testPyPi server
- [ ] Contacted developers and users about the future release
- [ ] Performed integration tests with downstream packages (include list of these packages)
- [ ] Create a wiki page with the release text (put link here)
- [ ] After approval, confirm all changes from the RC pull are listed in the wiki release text.
```


# Testing downstream packages
To test with downstream packages, go directly to the github actions page of the desired project.  If tests are available online, you will see a "Test with pysat ecosystem RCs" option under the list of actions on the left.  Click on this, then look for the "Run workflow" button on the right hand side near the top of the "workflow run" list.  Note that this option will only be available once the ecosystem workflow has been fully merged into the `main` branch.