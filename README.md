# Automated-Client-Workflow-Manager
Hybrid Agency OS &amp; Workflow Automator  A sophisticated, automation-driven Project Management system built on Google Sheets and Google Apps Script. Designed specifically for content agencies, this system manages complex, multi-step workflows while simultaneously tracking raw delivery output (quantities) across infinite client batches.
🚀 Key Features

Hybrid Tracking Model: 

Simultaneously manages a 14-step Master Process Tracker (SOP-based) and a 12-column Delivery Log (Quantity-based).
"Infinite Batch" Engine: Custom Google Apps Script (JavaScript) logic that automatically generates the next batch of tasks (e.g., Batch 2, 3...) when the previous cycle ends.
Simultaneous Workflow Triggers: Engineered onEdit triggers that detect specific "milestone" completions (like Shooting) to automatically spawn sub-batches (e.g., W3&4) so post-production can begin in parallel.
Smart Skip Logic (v26): Intelligent onboarding detection—automatically skips initial setup tasks (Questionnaires) for recurring batches while retaining critical recurring steps like "Marketing Plan & Insights."
Live KPI Dashboarding: Calculates real-time delays by comparing PlannedEndDate vs ActualEndDate using server-side date math to identify production bottlenecks.
Administrative Tooling: Custom-built HTML/CSS Sidebars for "one-click" project creation and "Hybrid Deletion" (clearing data from both trackers simultaneously to ensure dashboard integrity).

🛠️ Tech Stack
Platform: Google Sheets
Engine: Google Apps Script (JavaScript)
Frontend: HTML5, CSS3 (for Admin Sidebars)
Logic: Conditional Formatting, Data Validation, and Advanced Formula Integration.

📂 System Architecture
1. Master Tracker
Tracks the life-cycle of every asset. Includes columns for:
Client, Platform, Batch #, and Block (W12/W34).

Process Stage & Order.
Status (Not Started, In Progress, Done).
Precision Date Stamping (Planned vs. Actual).

2. Delivery Log
Aggregates quantities for client reporting:
Live Reels, Carousels, and Statics.
Total Live Stories.
Automated Last-Updated timestamps.

3. Process Template
The "SOP Brain" of the system. Allows for easy modification of the 14-step process, TAT (Turnaround Time) days, and automation triggers without touching the code.

⚙️ Setup Instructions
Spreadsheet Setup: Create a Google Sheet with the following tabs: Master Tracker, Delivery Log, Client Config, Process Template, and Dashboard.

Script Installation:
Open Extensions > Apps Script.
Copy the contents of Code.gs from this repository.
Create two HTML files named Sidebar.html and DeleteSidebar.html and paste the respective code.

Configuration: Add your client details in Client Config and your workflow steps in Process Template.

Initialize: Refresh the spreadsheet to see the 🚀 Agency Admin menu.

Developed to bridge the gap between flexible spreadsheet tracking and rigid project management software.
