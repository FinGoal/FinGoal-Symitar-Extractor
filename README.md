# Installation Steps
1. Unzip the contents of the file provided by FinGoal.

2. Navigate to PC Transfer, this is in Navigate -> Information Technology -> PC Transfer.

[Screenshot: Top menu bar with PC Transfer option highlighted]

3. Select the `Text Mode` button above the left-side panel.

[Screenshot: Radio buttons with Text Mode selected]

4. On the left panel, double click to navigate to the location of the extracted FinGoal folder, and then into the `PowerOn` folder.

[Screenshot: Left panel within the FinGoal folder, showing the PowerOn folder]

5. Drag and drop the contents of the left-side panel into the `Repgen Specs` folder on the right-side panel.
6. Select the `../` option on the left-side panel to move back to the FinGoal folder.

If you are updating, you may skip the following steps.

7. Open the `Letter` folder on the left-side panel.
8. Move the `FG.TYPES` file into the `Letter Files` folder on the right-side panel.

# Configuration
All configuration is done from the `FG.TYPES` file, which also contains some internal explanations as well.

1. Navigate to Letter File Control, this is in Navigate -> Information Technology -> Letter File Control.

[Screenshot: Top menu bar with Letter File Control option highlighted]

2. Click the `Open File` icon on the top left.

[Screenshot: Open File button highlighted]

3. Select in the `File Name` dialog and type, all caps, `FG.TYPES`

4. Ensure you set the typeLength field to the correct number of digits in your Share and Loan types.

If all Share/Loan types are between 0-99, you may leave the default number, 2.

If all Share/Loan types are between 0-9999, you **must** change the 2 to 4. Otherwise, the extract will not retrieve your Shares & Loans with types above 99.

***The following paragraphs are for optional configuration, unless there are problems automatically categorizing your type information.*** It is recommended to leave the defaults if they work for your institution, as this will allow the program to react automatically to changes in your share types without manual intervention.

Follow the documentation in the letter file, but note that all lines starting with a # (pound/hashtag) symbol will be ignored. The PowerOn will try to automatically categorize your Shares and Loans, and what it uses to do so is explained in the letter file. 

If you want to customize what information is included, or how they are categorized, remove the single # symbols from the start of the lines - DO NOT REMOVE ANY ## SYMBOLS, these are documentation lines in the configuration file. The single # symbol lines are pre-filled with the default options for each line. It is not necessary to set every option away from the defaults, the program will take customized lines at a higher priority than the default settings, but default settings will still continue to work for categories not manually set. 

The available categories are:
- `checking` / `savings` — If not defined, uses `SHARE:SHARECODE` to determine automatically.
- `creditCard` / `loan` — If not defined, uses `LOAN:LOANCODE` to determine automatically.
- `investments` — Can **only** be set manually. Investment types are never auto-categorized.
- `businessChecking` / `businessSavings` / `businessCreditCard` / `businessLoan` — Business categories are determined by `ACCOUNT:COMMERCIALCODE`. If the account is commercial and a type overlaps with a personal and business category, the business category takes priority.

Share and Loans in this configuration file are in a standard list format used in Parameter manager, with numbers separated by commas, dashes to indicate ranges of numbers, and ALL to include all type numbers in that category (used to automatically place types, does not force all types into the given category,) and NONE to effectively disable a category. For example 

To categorize Share types 05, 06, 07, and 10 as the 'checking' category, you may use the following
```
checking: 5-7,10 
```

To categorize NO Loan types in the 'businessLoan' category, you may use the following format
```
businessLoan: NONE
```

# Running the Extract
The PowerOn script is named `FINGOAL.EXTRACT`. It can be run manually through Report Generation, or scheduled through your institution's batch processing workflow.

On its first run, the extract will pull up to 2 years of historical transaction data. Subsequent runs are incremental — only transactions since the last run will be included, based on the date and sequence number stored in the `FG.LAST` file.

# Rerunning Initial Load
Resetting the program to pull a new initial data load is very simple. Most likely you'll want to do this only if FinGoal requests you to do so. 

1. Navigate to Letter File Control, this is in Navigate -> Information Technology -> Letter File Control.

[Screenshot: Top menu bar with Letter File Control option highlighted]

2. Click the `Delete File` icon on the top left.

[Screenshot: Delete File button highlighted]

3. Select in the `File Name` dialog and type, all caps, `FG.LAST`

4. Select `Yes` to confirm deletion of the file.

# Program Output
This program primarily outputs into letter files. 

- `FG.TYPES` - The configuration file to categorize share and loan types.
- `FG.LAST` - Details about the last run of the file. Contains the date and sequence number of the last transaction it saw. This prevents duplicates or missed data. If desired, you can reset to a given date by opening the file, changing the date, and setting the sequence number to 0.
- `FG.OUT` - The extract data for FinGoal.
- `FG.ERROR` - Error log for the program. If there is an issue, this will help troubleshoot.
