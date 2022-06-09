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
(Add some notes regarding `scp` for client to server copy. Paste to a path accessible from "inside" the container.)
(Need to unzip as the script uses the two .CSV files as input files.)
1. direct the user to copy/paste them into the default location. (`app/budge/ynab/budget.csv`)

## Run the YNAB Import script
1. Within the container's cli, navigate to `cd /app/budge/ynab` and then run the script using `node import.js`
2. Answer prompts:
   1. `prompt: Budg-E URL (ex: https://budg-e.mydomain.com):` (This must include the port, even if the port is 80 or 443.)
   2. `prompt: Budg-E email:` Provide the e-mail associated with your BudgE login.
   3. `prompt: Budg-E password:` Provide the password associated with your BudgE login.
   4. `prompt: Budget CSV Location:` Provide the file path of your `Budget.csv` YNAB export file.
   5. `prompt: Register CSV Location:` Provide the file path of your `Register.csv` YNAB export file.
3. The script will now sequence through each account prompting the user to:
   1. First indicate if the account should be included in the import.  Type `yes` to include, `no` to exclude.  (`no` is the default answer if no response is provided.)
   2. For any account where the user responds `yes`, the script will prompt the user to categorize the account as follows:
      1. `0` = Bank account (Default action if left blank.)
      2. `1` = Credit card account
      3. `2` = Tracking account
   3. The script will prompt the user to "run transfers for the account."
      1. NOTE: The script currently does not detect and link duplicates, thus importing transfers between accounts will create duplicate transactions which will require manual clean up to ensure accounts reconcile to the respective bank statements accurately.
      2. Duplicate detection is on the roadmap for the future.