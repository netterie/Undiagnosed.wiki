# Workflow 

## For DEVELOPMENT (lots of iterative changes)

1. In package1.0, create and checkout a new branch and work on code

    `git checkout -b newbranchname`

2. If using WA data, load personal package _Rjkb_ (install it first if necessary)

    `install_github('netterie/Rjkb')`

    `library(Rjkb)`

3. Edit/add new functions in the appropriate package R files. Use devtools::load_all() to load the updates (call from the directory containing the HIVBackCalc folder)

    `load_all()`

4. Test them using unit tests in tests/testthat (see [testthat](http://r-pkgs.had.co.nz/tests.html)) 

    `test()`

     * NOTE: If more embedded data would be useful, don't skimp! Use [the use_data_raw() function](http://r-pkgs.had.co.nz/data.html) to support creating and embedding the dataset

5. For major developments, write a report discussing/demonstrating features of the new code

6. Log progress (and link to any reports) on the relevant [Issue (package GH page)](https://github.com/hivbackcalc/package1.0/issues)

## For POLISHING (ready to stabilize the dev work)

1. For each new/changed function: finish documentation in roxygen2 format, especially examples using KCsim data

2. In the package folder directory, update documentation. This includes adding the export tag _(#' @export)_ for functions to export. Requires roxygen2 package be installed.

    `devtools::document()`

    * Note: I think I've been exporting all functions automatically, so most functions don't have an export tag. Could change this in the NAMESPACE file if we come to a point where we do NOT want to export all functions

3. Check each of the new/edited help pages

4. Increment sub-version number in the DESCRIPTION file?

5. In folder containing the DESCRIPTION file, i.e. package1.0/HIVBackCalc, build package (I think this used to be the parent folder, but maybe devtools has changed)

    `devtools::build()`

6. In package1.0, push changes to remote GH repo (before this, git push only commits to a local branch. Could move this step up to create and commit to the remote branch earlier)

    `git push -u origin <branch>`

7. Install package from GitHub, the new branch

    `devtools::install_github('hivbackcalc/package1.0/HIVBackCalc', build_vignettes=TRUE, ref='newbranchname')`
		
8. Test functions using the examples in the help file or, for more complicated work, the report 

9. Push the polished branch to GitHub

10. If changes should be integrated into the main package, merge. In package1.0, 

    `git checkout master` 

    `git merge newbranchname` 
 
    `git push`

11. Test that the master branch replicates the work/report just like the new branch

12. Close the relevant [Issues](https://github.com/netterie/Undiagnosed/issues)

13. Delete the branch?

    `git branch -d newbranchname`

## For WRAPPING UP and ensuring future REPRODUCIBILITY 

1. Build binaries for Unix AND Windows (insert workflow here)

2. Upload to Zenodo or similar site and get DOI? Or just create a branch and store it there

3. Create a branch with a script that shows how to run the analysis using a call to MRAN or packrat to get the package dependencies as they were on the day the script worked, and then a call to the zipped package to load that one (insert clearer workflow here)