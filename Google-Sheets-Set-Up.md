Only if using Google Sheets for import or export

1. Go to https://console.developers.google.com/

1. Go to the Library tab

1. Search for "drive"

1. Click on the link for Google Drive API

1. Click on the Enable button

1. Click on Create credentials

1. Choose service account key

1. Fill out Service account name, and service account ID

1. Make sure Role is Project > Editor

1. Make sure key type is JSON

1. Move the json file to nuxeo_spreadsheet folder. Rename the automatically file to "client_secret.json"

1. Open the client_secret.json

1. In the file find the client_email line, copy the email address

1. In Google Drive, share the spreadsheet or folder you want to use with nuxeo_spreadsheets with the email address in step above.