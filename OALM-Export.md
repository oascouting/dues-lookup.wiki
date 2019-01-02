NOTE: (2019/01/01) LodgeMaster 4.2 changed the way BSA Membership Verification works in a way that breaks the logic used in this plugin.  There will be an update to the plugin soon to address this.  This very likely doesn't work at all currently.

## Initial Setup

1. Open the Member Manager
1. Click on the dropdown for "Dues Years To Include"
1. Scroll to the top and checkmark "Select All"
1. Click OK
1. Click "Get Members"
1. After it loads, click the "Column Chooser" button at the bottom left.
1. Drag columns from the header into the Column Chooser box to remove them, and from the Column Chooser box into the header to add them.  You want the following columns to be the only ones in your grid:
   `BSA ID`, `Max Dues Year`, `Dues Paid Date`, `Level`, `Reg. Audit Date`, `Reg. Audit Result`
1. Click the pencil icon at the bottom right
1. Click the green + icon
1. Click on the green "Bad Email" and change it to "BSA ID"
1. Click on the blue "equals" next to "BSA ID" and change it to "is not null"
1. Click "OK" at the bottom.
1. Click on "Save View" in the toolbar at the top
1. Give it a name you can remember (I called mine "Website Self-serve Export")
1. Change the "Include Dues Query" option to "Relative to current dues year"
1. Check-mark "Public Edit" if you want other users to be able to change it in the future.
1. Click the "Save" button.

## Creating the export file
1. Go to the Member Manager
1. In the Filters box in the left column, change the Views dropdown to the view name you chose above (example: "Website Self-serve Export")
1. After it loads, click on "Export" in the toolbar at the top.
1. Choose "Excel Workbook (*.xlsx)" for the Export Format. The setting for "separate tabs for each group" can be ignored since the view doesn't have any groups defined. Click "OK".
1. Name it whatever you want and save it.
1. Wait for the export to complete (The spinner should show up after a moment and then go away when it's done)

## Importing into the OA Dues Lookup plugin
1. Log into your Wordpress site
1. Go to Settings > OA Dues Lookup
1. In the "Import Data" section, click the "Browse" button
1. Choose the file you exported above
1. Click the "Upload" button

You'll want to repeat the export/import process on a regular schedule, probably not too long after you've entered new dues payment or run a ScoutNet audit.