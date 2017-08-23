# General

CardMaker supports reference data pulled from Google. You should be roughly familiar with [References Basic](user-references-basic) and [References Defines](user-references-defines) before continuing.

# Spreadsheet Setup

This section assumes you do not have an existing Google Spreadsheet. If you already do just skip the first step.

1. Create your Spreadsheet in Google. I'm not going to detail this process as I might be out of date...

2. Each sheet in your Google Spreadsheet can act like a single reference in the application. If you plan to use project-wide defines you should create a sheet and name it **defines** (case sensitive!). You can also setup defines per reference by creating a sheet named the same with **_defines** as the suffix (example sheets: **items** and **items_defines**).

3. Setup your data! Remember the first column of a reference is the card count column and defines always use the first two columns for the define name and value.

4. You should use your default browser to log into Google. If you do not CardMaker will attempt to prompt you for authorization in the default browser, potentially forcing you to log in again.

# CardMaker Setup

1. If you are using defines I highly recommend configuring the **Google Project define spreadsheet override** in the Project Settings dialog (found in by right-clicking **Layouts** in the **Project** window and selecting **Project Settings...**). This will configure the entire project to pull defines from the Spreadsheet you specify. If you do not do this the application will attempt to seek the **defines** sheet from a Google Spreadsheet matching the name of your project file (dropping the extension). I also recommend setting **Default Define Reference Type** to Google. This way if you make a layout without a reference you will still get the defines from your **defines** sheet.

2. Save your project. If you haven't already, please do so. The application wants you to have a project file!

3. On any layout you want to reference a Google sheet just right-click and select **Add Google Spreadsheet Reference...** The application will attempt to guide you through the authentication process. You will be prompted to browse to an authorization page. After the authorization is accepted you will need to manually copy the key from the web page into the application. The key is valid for an hour. This limitation and the copy/paste key are all due to the implementation of Google authentication.