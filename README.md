Updated. Here's the full manual for you to copy:

SAVE — User Support Manual
Savings Analysis & Visualisation of Expenses
Version 1.0

Table of Contents
Getting Started
Main Dashboard Overview
Step 1 — Upload Your Transactions
3.1 Upload CSV
3.2 Column Mapping
3.3 Combining Multiple Bank Files
3.4 Connect Bank (Open Banking)
Step 2 — Analyse Your Spending
4.1 Executive Analysis
4.2 Vendor Analysis
4.3 Search Transactions
4.4 Category Analysis
Step 3 — Visualise Your Finances
5.1 Expense GeoMap
5.2 Spending Patterns
5.3 Cash Flow Timeline
Step 4 — Generate PDF Report
View History
How to? (Help Video)
Tips & Best Practices
Troubleshooting & FAQ
Additional Support
1. Getting Started
SAVE is a smart expense tracking app that helps you analyse bank transaction data. Upload CSV files from any bank, and SAVE will use AI to automatically categorise your transactions, identify vendors, detect spending anomalies, and generate beautiful visualisations and reports.

What You'll Need
A CSV file exported from your bank (containing at minimum: Date, Description, and Amount columns)
The SAVE app installed on your device
First Time Setup
No account creation is required. Simply open the app and you'll see the main dashboard ready to go.

2. Main Dashboard Overview
The main dashboard is organised into 4 clear steps that guide you through the complete expense analysis workflow:

Step	Name	Purpose
Step 1	Upload	Import your bank transaction data
Step 2	Analyse	Explore AI-powered insights into your spending
Step 3	Visualise	Interactive charts, maps, and timelines
Step 4	Report	Download a comprehensive PDF report
How to? Button — Located in the top-right corner of the dashboard, this button plays a tutorial video walking you through all the key features.

Note: Steps 2, 3, and 4 will become active once you have uploaded and analysed your first CSV file.

3. Step 1 — Upload Your Transactions
3.1 Upload CSV
Tap the "Upload CSV" tile on the dashboard (green tile, right side)
Your device's file picker will open — select a CSV file from your bank
SAVE will scan the file and automatically detect the column structure
The app will show you a preview with the number of rows and detected columns
Supported CSV Formats:

Single amount column (positive/negative values)
Dual column format (separate Debit and Credit columns)
Any delimiter (comma, semicolon, tab)
3.2 Column Mapping
After uploading, SAVE attempts to automatically map your CSV columns:

Date Column — Which column contains the transaction date
Description Column — Which column has the transaction description/narrative
Amount Column — Which column contains the transaction amount (or Debit/Credit columns)
If auto-mapping is correct: The analysis will proceed automatically.

If you need to adjust:

Tap "Edit Mapping" to manually override the detected columns
Use the dropdown selectors to choose the correct column for each field
For dual-column formats (separate Debit and Credit), toggle the amount mode
Tap "Confirm & Analyse" when your mapping is correct
Tip: The app shows sample values for each column to help you identify the correct mapping.

3.3 Combining Multiple Bank Files
If you have accounts across multiple banks, you can combine them into a single analysis:

Upload your first CSV file as normal
When uploading a second file, select "Combine with existing" instead of "New Analysis"
Choose which existing analysis to combine with
The transactions will be merged, and the analysis will update with data from all banks
Each transaction retains a source file tag so you can always identify which bank it came from
3.4 Connect Bank (Open Banking)
Status: Under Construction

This feature will allow you to connect directly to your bank via Open Banking (Basiq integration) to automatically pull in transaction data without needing to download CSV files.

4. Step 2 — Analyse Your Spending
Once your CSV is uploaded and processed, Step 2 becomes active with four analysis tools.

4.1 Executive Analysis
The Executive Analysis is your main analysis dashboard. Tap the "Executive Analysis" card to access it.

What you'll see:

Spending Summary — Total spent, total income, and net balance displayed prominently at the top
Category Breakdown — Your transactions automatically categorised by AI (e.g., Groceries, Transport, Utilities, Entertainment, etc.)
Tab Navigation — Switch between different analysis views using the tabs at the top
Key Metrics Displayed:

Total Spent (in red)
Total Income (in green)
Net Balance (green if positive, red if negative)
Number of transactions analysed
Number of categories detected
Number of vendors identified
Number of anomalies flagged
4.2 Vendor Analysis
Tap the "Vendor" tile to see a breakdown of all vendors identified in your transactions.

Features:

Quick Summary Table — Shows all vendors sorted by total amount, with columns for:
Vendor name
Average transaction amount (Avg)
Number of transactions (#)
Total amount spent
Sortable — Tap any column header to sort ascending/descending
Searchable — Use the search bar at the top to filter vendors by name
Drill-Down — Tap any vendor row to see the full detail:
All individual transactions for that vendor
Transaction dates and amounts
Source file each transaction came from
Tip: Vendors appearing more than once are automatically flagged as recurring expenses.

4.3 Search Transactions
Tap the "Search" tile for a powerful transaction search tool.

How to Search:

Type a keyword in the search bar (e.g., "Coles")
Results appear dynamically as you type
Multi-word search: Separate multiple search terms with commas (e.g., "Coles, Aldi, Woolworths") to search for transactions matching ANY of the terms
Each result shows the date, description, amount, category, and source file
Search Results Include:

Transaction date
Full description
Amount (formatted as $X,XXX)
Category assigned by AI
Source bank file
4.4 Category Analysis
Tap the "Category" tile to explore spending by category.

Features:

List of all AI-detected categories with total amounts
Tap any category to drill down and see:
All transactions in that category
Individual transaction details
Source file information
5. Step 3 — Visualise Your Finances
Step 3 provides three powerful visual tools to understand your spending patterns.

5.1 Expense GeoMap
Tap "Expense GeoMap" to see a geographic heatmap of where you spend money.

How it Works:

SAVE extracts location names from your transaction descriptions (e.g., suburb names, city names)
These locations are plotted on an interactive map
Larger/brighter markers indicate higher spending in that area
Map Features:

Pinch to zoom in/out
Tap a location marker to see:
Suburb/city name
Total amount spent there
Number of transactions
Top spending categories for that location
Note: The first time you load the GeoMap, it may take a moment to geocode all locations. Subsequent loads will be faster as locations are cached.

5.2 Spending Patterns
Tap "Spending Patterns" to see bar chart visualisations of your spending over time.

Views Available:

Weekly — Spending distribution by day of the week (Mon–Sun)
The peak spending day is highlighted in green with a star
Tap any bar to see detailed transactions for that day
Monthly — Spending trend across months
See which months had the highest/lowest spending
Tap any bar to drill down into that month's transactions
Chart Features:

Dollar amounts displayed above each bar (formatted as $X,XXX — no decimals)
Running summary total shown at the top
Drill-down views show individual transaction details including source file
Filters:

Filter by category, vendor, or view all transactions
Use the filter controls at the top of the chart
5.3 Cash Flow Timeline
Tap "Cash Flow Timeline" for an animated visualisation of your cash flow over time.

The Train Track Design:

Transactions are displayed as spikes on a horizontal "train track"
Red spikes (pointing up) = Expenses
Green spikes (pointing up) = Income
The timeline scrolls horizontally — swipe left/right to navigate
Animation Controls:

Play/Pause — Tap the play button to watch transactions animate in chronological order
Speed — Default is 0.5x speed; adjust using the speed control
Progress Bar — Shows how far through the timeline you are
Timeline Views:

Daily — Individual transactions by date, with day of the week shown on the x-axis
Weekly — Aggregated spending per week (tap a week to see its transactions)
Monthly — Aggregated spending per month (tap a month to see its transactions)
Cash Flow Pulse Search:

Tap the search icon within the timeline
Enter keywords to highlight specific transactions
Supports comma-separated multi-word search (e.g., "rent, mortgage, loan")
Matching transactions are highlighted on the timeline
6. Step 4 — Generate PDF Report
Tap "Download PDF Report" to generate a comprehensive, professionally formatted PDF report.

Report Contents:

Section	Description
Cover Page	Report title, date period, generation timestamp
Executive Summary	Total spent, income, net balance, key metrics, and insights
Spending Patterns	Weekly and monthly bar charts with breakdown tables
Categories	Pie chart and detailed table of all spending categories
Vendor Analysis	Horizontal bar chart of top vendors + complete vendor table (all vendors, sorted highest to lowest)
Anomalies	Table of unusual transactions flagged by the AI
Report Features:

All dollar amounts in consistent format ($X,XXX — no decimals, no abbreviations)
Professional colour scheme with branded headers and footers
Page numbers on every page
Tables with alternating row colours for readability
Text wrapping for long vendor names and descriptions
How to Download:

Tap the "Download PDF Report" card
The PDF will be generated and opened in your device's PDF viewer
From there you can save, share, or print the report
7. View History
Tap the "View History" card on the main dashboard to see all your past uploads and analyses.

What's Shown:

File name of each uploaded CSV
Number of transactions in each analysis
Date of upload
Whether analysis is complete
Actions:

Tap any past analysis to open its full Executive Analysis dashboard
Delete old analyses you no longer need
8. How to? (Help Video)
Tap the "How to?" button (question mark icon) in the top-right corner of the main dashboard.

What it Does:

Opens a full-screen video player
Plays a walkthrough video demonstrating all key features of the SAVE app
Includes native video controls (play, pause, seek, volume, fullscreen)
Tap the X button to close and return to the dashboard
9. Tips & Best Practices
Getting the Best Results
Use complete CSV exports — The more transaction data you provide, the better the AI categorisation and pattern detection
Combine multiple banks — For a complete financial picture, upload files from all your bank accounts into a single analysis
Check column mapping — If the auto-detected mapping looks incorrect, use "Edit Mapping" to fix it before analysis
Search with commas — Use comma-separated terms to search for multiple vendors at once (e.g., "Coles, Woolworths, Aldi" to find all grocery spending)
Understanding the Dollar Format
Throughout the entire app, dollar amounts are displayed in a consistent, easy-to-read format:

$3,300 (not $3,300.00 or $3.3k)
Thousands separated by commas
No decimal places
No abbreviations (k, M, etc.)
Source File Tracking
When you combine transactions from multiple banks, every transaction retains a source file label showing which CSV file it came from. This appears in:

Search results
Vendor drill-down views
Category drill-down views
Weekly/Monthly spending drill-downs
10. Troubleshooting & FAQ
Common Issues
Q: My CSV file won't upload

Ensure the file is in .csv format (not .xlsx or .pdf)
Check that the file contains at least Date, Description, and Amount columns
Try re-exporting the file from your bank
Q: The column mapping looks wrong

Tap "Edit Mapping" to manually select the correct columns
Review the sample values shown for each column to verify
Q: Categories don't seem accurate

AI categorisation works best with clear transaction descriptions
Bank-specific codes or abbreviated descriptions may result in less accurate categorisation
Combining more data (multiple months) helps improve pattern detection
Q: The GeoMap shows "No location data available"

This means location names couldn't be extracted from your transaction descriptions
Some banks include suburb/city names in descriptions (e.g., "COLES ROCHEDALE QLD") while others don't
The feature works best with Australian bank transaction formats that include location details
Q: A chart or section shows a loading spinner that won't stop

Check your internet connection
Close and reopen the app
The app automatically retries failed requests up to 2 times
Q: The PDF report won't download

Ensure you have a PDF viewer installed on your device
Check that you have an active internet connection
Try again — the app will retry automatically if the first attempt fails
Getting Help
Tap the "How to?" button on the main dashboard for a video tutorial
For technical support, contact the app developer
11. Additional Support
If you need further assistance, have feature requests, or want to report an issue, please don't hesitate to reach out.

Email Support: rls4four@gmail.com

When contacting support, please include:

A brief description of the issue or request
The device and operating system you're using (e.g., iPhone 15, iOS 18)
Screenshots if applicable
The bank/CSV file format you're using (if related to an upload issue)
We aim to respond to all enquiries within 24–48 hours.

SAVE — Making sense of your money, one transaction at a time.

May 1, 12:51 PM

Rollback

Agent is waiting...
