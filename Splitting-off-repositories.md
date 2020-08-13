Making notes for myself.  Somehow lost the reference to the instructions I had before (used a different method from that linked in the wiki).  `git filter-branch` is fairly finicky and wants everything in a single directory.  Having a hard time selecting single files with it, so using `git filter-repo` here.

**Current method (as of pysatMadrigal):**

1. Clone a fresh repo to a temporary directory
```
git clone https://www.github.com/pysat/pysat
```
2. go into new directory
```
mv pysat pyclone
cd pyclone
```
3. make sure I have the most recent version
```
git checkout develop-3
```
4. **Prevent accidental pushing to the main branch!**
```
git remote rm origin
```
5. Select files to filter out.  Note that --path must precede each file (must be a simpler way...).  Use `--force` since lack of remote will throw an error message.
```
git filter-repo --path README.md --path guides/ --path tools/releases --force
```
6. Adjust local branches (delete main, rename newest branch as main, delete everything else)
```
git branch -D main
git checkout -b main
git branch | grep -ve " main$" | xargs git branch -D
```
7. Create new repository on github
8. Link to new repo and push
```
git remote add origin https://etc
git push --
```
9. Add basic structure for packaging, copy test_instruments.py
10. Remove files from branch of pysat and test.
11. Make sure to update the apps!
- Travis CI
- Coveralls
- Zenodo
12. Version at 0.0.1
