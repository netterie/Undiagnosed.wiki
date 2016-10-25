# Workflow

## Initialize the results report

1. Create the folder "wa/undx20XX", replacing the X's with the appropriate year OF ESTIMATES (not year of analysis)

2. Start a new report in that folder based off of templates/undxAnalysis.Rmd). Use the convention "undxWA20XX.Rmd"

## Format the data

1. Decrypt data and save as .csv in the Undiagnosed/data folder (local to machine, not on Git)

2. Start a new formatting report in wa/undx20XX based off templates/formatWA.Rmd. Use the convention "formatWA20XX.Rmd"

3. Step through the code in wa/code/formatWA.R and update comments in formatWA20XX.Rmd if necessary (use editR real-time previewer!)

## Run the analysis

1. Run the undxWA20XX.Rmd report with the flag runEstimation = FALSE, and look at the descriptives

2. After everything checks out, re-run with runEstimation = TRUE and check the results