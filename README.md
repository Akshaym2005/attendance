Cloud Attendance Tracking System (Using Google Sheets)

This is a very simple cloud-based attendance system that uses:
1. HTML for the front-end
2.  Apps Script for the backend
3. Google Sheets as the cloud database
4. GitHub Pages for hosting
   
⭐ Features
✔ Mark attendance with a single click
✔ Automatically stores Name – Date – Time
✔ Data saved directly into a Google Sheet
✔ Works online using GitHub Pages
✔ Super easy setup — only one HTML file
✔ No  or complex setup needed
Project structure
cloud-attendance/
 ├── index.html     # Main attendance page
 └── README.md      # Project 
 
🚀 How It Works
User enters their name
Clicks “Submit”
The webpage sends the name to a Google Apps Script Web App
The Web App saves:
Name
Current date
Current time
into a Google Sheet
🛠️ Setup Instructions
Follow these steps to make the project work:
1️⃣ Create Google Sheet
Open Google Sheets
Create a new sheet
Add this in row 1:
| Name | Date | Time |
Name your sheet: AttendanceData
2️⃣ Add Google Apps Script

function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = JSON.parse(e.postData.contents);
  sheet.appendRow([
    data.name,
    new Date().toLocaleDateString(),
    new Date().toLocaleTimeString()
  ]);
  return ContentService
    .createTextOutput(JSON.stringify({status: "success"}))
    .setMimeType(ContentService.MimeType.JSON);
}
4. Click Deploy → New Deployment
Choose Web App
Set:
Execute as: Me
Who has access: Anyone
Click Deploy
Copy the Web App URL and update it
const WEB_APP_URL = "YOUR_WEB_APP_URL_HERE";
