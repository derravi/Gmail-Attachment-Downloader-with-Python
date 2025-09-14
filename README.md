📂 Gmail Attachment Downloader with Python

A Python script using the ezgmail library to search Gmail for emails with attachments and download them automatically. Easily fetch files from your Gmail account based on search queries. The script downloads Gmail attachments in no time!

✅ Features

✔ Search Gmail using any query
✔ Filter emails with attachments
✔ Download attachments from single or multiple emails
✔ Simple command-line interface

⚙ Setup Instructions

This project uses the ezgmail module. To know more, visit https://pypi.org/project/EZGmail/
.

1️⃣ Install the library

Run the following command in your terminal or bash:

pip install EZGmail

2️⃣ Set up Gmail API access

Go to Gmail API Quickstart
.

Click the Enable the Gmail API button.

Select Desktop app as OAuth Client in the second step.

Download the credentials.json file and place it in the root directory of the project.

3️⃣ First time authentication

When you run the script for the first time, it will open a browser window asking you to log in to your Gmail account.

Allow the app access to your Gmail.

A token.json file will be created in the root directory, which the script will use to access your account in future runs.

🚀 Usage

Run the script using Python.

Enter a search query (e.g., invoice, report, etc.).

The script will find all emails with attachments matching the query.

Confirm if you want to download the attachments.

Attachments will be saved to the project’s root directory.

📦 Requirements

Python 3.x

ezgmail library

Gmail account with enabled Gmail API access

Developed By : Ravi Der
---
