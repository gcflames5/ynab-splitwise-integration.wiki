# Step by Step tutorial for using this integration

## Step 1: Ensure that you have Java Installed
You can check if you have Java installed by typing the following command into your command line or terminal: `java -version`, if a version number is not displayed, then Java is most likely not installed on your system. You can install Java for various operating systems [at this link](https://www.java.com/en/)

## Step 2: Register an Application with Splitwise
Log into Splitwise with your browser of choice, and then click on [this link](https://secure.splitwise.com/apps) to register an application with Splitwise. This will allow the integration to communicate with the Splitwise API. Click "register your application," fill in the information it asks for, what you put there is not important. If you're experiencing issues with the homepage field, make sure you have included "http://" before the URL. Once you're done, copy down the "Consumer Key" and "Consumer Secret" for later.

## Step 3: Obtain a YNAB Access Token
Next, we'll need a way to access the YNAB API. Log into YNAB, and go to account > developer settings to generate a new access token. Once you request a new token, it will appear at the top of the screen, copy this somewhere else as it will only appear once. If you can't find it, [click here](https://app.youneedabudget.com/settings/developer) to go straight to it.

## Step 4: Add a Splitwise Account In YNAB
While you're logged into Splitwise, create a new untracked account called "Splitwise." We will use this account to import transactions.

## Step 5: Download the Automatic Importer
Download the executable .jar file from [here](https://github.com/gcflames5/ynab-splitwise-integration/releases). Place this .jar file in its own directory.

## Step 6: Create a configuration file
Create a file config.yml file in the same directory as the .jar file and paste the following contents into it:
```yaml
splitwise:
  consumer_key: <consumer_key> # Splitwise Consumer Key
  consumer_secret: <consumer_secret> # Splitwise Consumer Secret
  oauth_token_file: splitwise_token.oauth # File to store oauth token after authorization
  last_transaction_date: never # Automatically updated by the program, last splitwie transaction parsed
ynab:
  access_token: <personal_access_token> # Personal Access Token for YNAB
  budget_name: My Budget # Name of the YNAB Budget
  account_name: Splitwise # Name of the account where Splitwise transactions will be added
```
Replace <consumer_key> and <consumer_secret> with the two values you obtained from Splitwise. Replace <personal_access_token> with the token you obtained from YNAB.

Ensure that budget_name matches the name of your budget in YNAB and account_name matches the name of the YNAB account that Splitwise transactions will be added to. The budget and account must already exist.

## Step 7: Running the Application For the First Time
Run the application with the following command:
```
java -jar ynab-splitwise.jar
```
The first time you run the application, it will ask you to click a splitwise link. Splitwise will ask you to authorize the app. The next page will have a link saying "show out of band information." Click it and copy the oath verifier. Paste this value into your command line or terminal when prompted by the app and press enter. Syncing will then begin. Subsequent times you run the application, it will just start syncing and you will not need to redo any of these steps.

You can manually run the app whenever you want to copy over Splitwise transactions, or you can use cron (or something similar) to automatically run the application at set intervals, so that your transactions are periodically copied to YNAB without any further intervention on your part.






