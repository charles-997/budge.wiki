*(This is a WIP)*

# YNAB Import Process

The YNAB import tool is currently a CLI tool.  It uses the YNAB export files and imports both transaction history and budget month history, thus preserving all YNAB data.
It is recommended to run this import process with a fresh install of BudgE.

## Export YNAB data to ZIP Archive
1. Login to YNAB
2. Click the drop down in the upper left of the webpage.
3. Click "Export Budget"
4. A pop-up will show explaining that the export will be in CSV format.  Click Export.
5. Done!

## Copy the ZIP into the container
(Add some notes regarding `scp`)

## Run the script
1. Within the container's cli, navigate to `cd /app/budge/ynab` and then run the script using `node import.js`
2. 