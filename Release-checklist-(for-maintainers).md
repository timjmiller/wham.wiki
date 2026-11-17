See `inst/contribute/` for helpful scripts to run, test, and debug wham locally.

In the following, I use the release of v1.0.4 as an example.

1. Confirm you are on the devel branch and it is up-to-date
```r
git status
git pull origin devel
```
2. If any of the examples were modified, update
  * example script code (`inst/example_scripts/`)
  * vignette code (`.Rmd` files in `vignettes/articles`)
  * plot and data files used by vignettes (`vignettes/articles/exY_files/`)
  * creation of plot and data files used by vignettes and tests (`inst/contribute/copy_exY.R`)
  * test code should be consistent with example scripts (`tests/testthat/`)
  * static test results (`tests/testthat/fixtures/XXXX_test_results.RDS`)
3. Check that new features are documented. Confirm that the documentation can be built.
```r
devtools::document()
```
4. Confirm that there are no CRAN errors or warnings using rcmdcheck. The only note may be the large size of the "lib" directory which contains the DLL. Note `rcmdcheck::rcmdcheck` performs tests like `devtools::test` and many other checks.
```r
rcmdcheck::rcmdcheck() # if opened from wham source dir
```
5. Commit changes and note the commit hashes e.g., with `git log`
6. Update `NEWS.md` with changes here as they accumulate. Add links to issues and commits (ideally).
7. Confirm that the website can be built, and fix any issues. To appear on the website dropdown nav bar, new vignettes and functions must be added to `/wham/pkgdown/_pkgdown.yml`. `/wham/pkgdown/index.md` is the home page on the website: https://timjmiller.github.io/wham/. `/wham/README.md` is the home page on Github: https://github.com/timjmiller/wham. These are basically the same except index.md allows you to embed the youtube video, which looks kind of nice. If you have added a vignette and associated files which are sourced in the Rmd file for the vignette, you may need to install wham from your local version of the repo.
```r
pkgdown::build_site()
```
8. Great, you are ready to release! Increment the version number in `DESCRIPTION`, e.g. `Version: 1.0.3.9000` becomes `Version: 1.0.4`
9. Increment and date version number in `NEWS.md`, e.g. at the top,
```r
wham 1.0.3.9000
=========================
```
becomes
```r
wham 1.0.4 (2021-05-03)
=========================
```
10. Re-build the documentation and website. You should see the new release # on the main page. Do a final check.
```r
devtools::document()
pkgdown::build_site()
```
11. Commit and push to github, using a message like:
```r
git add -A
git commit -m "version 1.0.4, update docs and site"
git push origin devel
```
12. Checkout master, merge in the changes from devel, and push
```r
git checkout master
git merge devel
git push origin master
```
13. The website should now be updated, about 30 seconds after you push to master. Check that it has all your updates: https://timjmiller.github.io/wham/.
14. Create a new release on github (Releases > Draft a new release). For the tag version and release title, put the new version number, e.g. v1.0.4. For the description, copy and paste the notes since the last release from `NEWS.md`. Publish!
15. Checkout devel
```r
git checkout devel
```
16. Increment the version number by `.9000` to indicate this is under development, it's like `v1.0.4+`. In `DESCRIPTION`, change `Version: 1.0.4` to `Version: 1.0.4.9000`. In `NEWS.md`, add a new header and a couple empty lines:
```r
wham 1.0.4.9000
=========================



wham 1.0.4 (2021-05-03)
=========================
```
17. Commit and push devel
```r
git add -A
git commit -m "increment devel version"
git push origin devel
```
18. Note there is a code coverage check run with github actions.
