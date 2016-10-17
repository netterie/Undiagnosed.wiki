# Workflow 

## For DEVELOPMENT (lots of iterative changes)

1. In package1.0, create and checkout a new branch and work on code

    `git checkout -b newbranchname`

2. Load personal package _Rjkb_ (install it first if necessary)

    `install_github('netterie/Rjkb')
    `library(Rjkb)`

3. Create package1.0/HIVBackCalc/R/interim.R, a file that will house in-development functions. 

4. Copy in functions to edit, or write new ones. Include the assignInNameSpace line after each function, where _fxn_ indicates the function name

    `assignInNamespace('fxn', fxn, ns='HIVBackCalc')`

5. Create script for new/edited function. Use X as the template. Note that setup_hivbackcalc() will source interim.R after the package is loaded in order to reflect the new/edited functions, rather than the ones embedded in the current package branch.

_Note that the template sections and sub-sections are really valuable - thinking in terms of unit tests and vignettes should help guide the workflow to be logical, clean, focused._

6. Work on the code within the framework of unit tests

## For POLISHING (ready to stabilize the dev work)

1. For each new/changed function: create documentation in roxygen2 format, and comment out the assignInNameSpace lines

2. In the package folder directory, update documentation. This includes adding the export tag _(#' @export)_ for functions to export. Requires roxygen2 package be installed.

    `devtools::document()`

X. Increment sub-version number in the DESCRIPTION file

4. In folder containing the DESCRIPTION file, i.e. package1.0/HIVBackCalc, build package (I think this used to be the parent folder, but maybe devtools has changed)

    `devtools::build()`

3. In package1.0, push changes to remote GH repo

5. Install package from GitHub, the new branch

    `devtools::install_github('hivbackcalc/package1.0/HIVBackCalc', build_vignettes=TRUE, ref='newbranchname')`
		
6. Re-run files/code with setup_hivbackcalc() using the updated package only, with no reference to interim.R. 

X. Check each of the new/edited help pages

7. If need be, troubleshoot using the development workflow

8. Once things look good, copy functions from interim.R to their appropriate files in package1.0/HIVBackCalc/R. Leave out the assignInNameSpace line

9. Archive interim.R in the Undiagnosed repo "HIVBackCalc" folder with the date appended to the name, e.g. _interim_2016-10-05.R_. Add and commit to the Undiagnosed repo.

10. Delete interim.R from package1.0/HIVBackCalc/R 

`git rm interim.R`

11. Push the polished branch to GitHub

12. If changes should be integrated into the main package, merge. In package1.0, 

    `git checkout master` 
    `git merge newbranchname` 
    `git branch -d newbranchname`

# To Do

# Log/finished