## Initial Setup

1. Open the Member Manager
1. In the toolbar, select "Advanced Filtering"
1. Under "Include Years", choose "Select All"
1. Click the "OK" button
1. In the Custom Filter Editor, click the green "+" icon, and select "Add Condition"
1. Click the blue "Award Date" item and change it to "BSA ID"
1. Click the green "Equals" and change it to "Is not blank"
1. Click the "Apply" button at the bottom
1. After the view refreshes, from the toolbar, select "Show/Hide Column Chooser"
1. Drag columns from the header into the Column Chooser box to remove them, and from the Column Chooser box into the header to add them.  You want the following columns to be the only ones in your grid:
   `BSA ID`, `Max Dues Year`, `Dues Paid Date`, `Level`, `BSA Active Registration`, `BSA Active Registration Overridden`, `BSA Last Verification Date`, `BSA Last Verification Status`
1. On the left navigation, under Custom Views, click the green [+] icon
1. In the next dialog, enter the "View Name": Website Self-serve Export (or other name if you prefer)
1. Change the value of "Dues Years to Include" to "Relative To Current Dues Year"
1. Click the "Save" button

## Creating the export file
1. Go to the Member Manager
1. On the left navigation, under Custom Views, choose the view name you chose above (example: "Website Self-serve Export")
1. After it loads, click on "Export" in the toolbar at the top.
1. Choose "Excel Workbook (*.xlsx)" for the Export Format. The setting for "Separate Tabs Per Group" can be ignored since the view doesn't have any groups defined. The setting for "Export All Columns" leave as "No". Click the "Create File" button.
1. Wait for the export to complete (The spinner should show up after a moment and then go away when it's done)

## Importing into the OA Dues Lookup plugin
1. Log into your Wordpress site
1. Go to Settings > OA Dues Lookup
1. In the "Import Data" section, click the "Browse" button
1. Choose the file you exported above
1. Click the "Upload" button

You'll want to repeat the export/import process on a regular schedule, probably not too long after you've entered new dues payment or run a ScoutNet audit.