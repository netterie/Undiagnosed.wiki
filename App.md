# START HERE
Update and test this workflow out the next time I work on the app. Right now, this is just copied over from OneNote

# Workflow for app 
(Integrate package-updating into here)

## LATEST BRANCH: ?

## My folder structure
	• HIV_WA = netterie/Undiagnosed
	• HIV_WA/HIVBackCalc_App = netterie/HIVBackCalc_App
	• HIV_WA/public/package1.0 = hivbackcalc/package1.0
	• HIV_WA/public/app = hivbackcalc/app

## Shinyapps.io
	• Login is with my netterie GitHub -> linked to hivbackcalc.shinyapps.io
	• HIV_WA/HIVBackcalc_App = hivbackcalc.shinyapps.io/HIVBackCalc_App
	• HIV_WA/public/app = hivbackcalc.shinyapps.io/main
	• Can I have apps that do not start with hivbackcalc? How? 

## Basics
	• (Dev version) folder is "HIVBackCalc_App" - can run "git status" within there
	• New folder is "public/app"
	• In parent folder, e.g. HIV_WA, run app with: 
		○ library(shiny) -> runApp("my_app", launch.browser=TRUE)
	• In app folder, e.g. HIVBackCalc_App, run app with:
		○ library(shiny) -> runApp(, launch.browser=TRUE)
	• Files are server.R for code and ui.R for layout, development/other.R for functions not included in the package yet
	• I haven't pushed the code making the sim dataset up to the repo since it points to the private data

## App cloning
	• Need to vimdiff server.R, ui.R, development/data_KC_sim.csv, and development/other.R and then copy over as needed
	
	
## Development
	• Checkout a new branch! git checkout -b newbranch
		○ THE GOAL IS TO DEVELOP ONE ITEM AT A TIME, CHECK IT WITH MARTINA, AND THEN MERGE IT IN. So sequential development, rather than haphazard.
	• Launch server.R, ui.R and a temp.R script and paste and run development/edit_app.R (contains this code):
	
		setwd('~/Dropbox/School/PhD/HIV_WA/HIVBackCalc_App')
		dataf <- read.csv('development/data_KC_sim.csv', header=TRUE, stringsAsFactors=FALSE)
		library(shiny)
		
	• Add new functions to development/other.R
	• Edit server.R and ui.R 
		○ Work incrementally - add text, simple stuff first and launch the app to make sure there aren't missing commas, etc
	• Launch app 
		○ Just need runApp() in the R terminal, since launch.browser=TRUE by default
	• Update package to include the functions in other.R, and delete them from other.R?
	• Push edits to GitHub and test runGitHub 
		○ git add, commit to the branch; git checkout master; git merge newbranch
		○ runGitHub('netterie/HIVBackCalc_App', launch.browser=TRUE)
		○ runGitHub('hivbackcalc/app')
	• Push edits to Shiny IO (totally forget how to do this) http://shiny.rstudio.com/articles/shinyapps.html 
		○ Log into shinyapps.io with GitHub account (the netterie one - why?) www.shinyapps.io
		○ Have packages installed locally
		○ To deploy your application, use the deployApp command from the shinyapps packages. An app name must be at least 4 characters.

library(shinyapps)
deployApp()    ---> OR deployApp(appName='main') for the "app" folder
		
		
## Debugging code, not using app UI
	• Base code is in HIVBackCalc_App/development/debug_run.R
		○ Model code is pasted in here from server.R - so as of 9/10/15, it has the current app code, which doesn't use the updated package
	• The idea is to put edited functions in HIVBackCalc_App/development/debug_fxns.R. The code in _run.R file will overwrite all functions with the ones in debug_fxns.R.

## Debugging using app UI
	• Add the sourcing of debug_fxns.R to the top of server.R
	• Incrementally change ui.R and server.R to separate out the different potential problem pieces into separate reactive() statements with their own output
Show results on the Debug tab, which has a sub-tab for each step