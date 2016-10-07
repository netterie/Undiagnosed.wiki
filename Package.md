# Workflow 

## For DEVELOPMENT (lots of iterative changes)

1. In package1.0, create and checkout a new branch and work on code

    `git checkout -b newbranchname`

## For POLISHING (ready to stabilize the dev work)

1. For each new/changed function: move from interim.R to the appropriate R file and create documentation in roxygen2 format.

2. Delete interim.R 

3. In folder containing HIVBackCalc, i.e. package1.0, update documentation. Requires roxygen2 package

    `devtools::document()`

4. Push changes to remote GH repo

5. In folder containing the DESCRIPTION file, i.e. package1.0/HIVBackCalc, build package (I think this used to be the parent folder, but maybe devtools has changed)

    `devtools::build()`

6. Install package from GH, the new branch

    `devtools::install_github('hivbackcalc/package1.0/HIVBackCalc', build_vignettes=TRUE, ref='newbranchname')`
		
7. Re-run files/code with setup_hivbackcalc using the updated package only, with no reference to interim code

# To Do

# Log/finished