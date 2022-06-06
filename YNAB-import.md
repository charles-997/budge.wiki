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
2. Answer prompts:
   1. `prompt: Budg-E URL (ex: https://budg-e.mydomain.com):` (This must include the port, even if the port is 80 or 443)
   2. `prompt: Budg-E email:` 
   3. `prompt: Budg-E password:`
   4. `prompt: Budget CSV Location:`
   5. `prompt: Register CSV Location:`
3. The script will now run through your accounts giving you the ability to exclude any from import.  Each account should be catagorized as follows:
   1. `0` = bank/normal (Default)
   2. `1` = Credit card account
   3. `2` = tracking account
4. `Updating categories` - 