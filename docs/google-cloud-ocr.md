# Cấu hình Google Cloud cho OCR

1. Go to https://console.cloud.google.com/welcome/new
2. Ctrl + O (Open project picker/ Select a Project).
3. Select an existing project or Create new project (recommended)
4. Project name (eg. `colab-ocr`). Edit Project-ID if you want (eg. `colab-ocr-500612`).
5. Create
6. / (Search)
7. **"Google Drive API"** --> **Enable**
8. Credentials (Create Credentials)
9. Choose **"User data"** (Data belonging to a Google user, like their email address or age. User consent required. This will create an OAuth client.)
10. App information: App name (eg. my-ocr-tool)
11. Scopes: Next
12. **OAuth Client ID (Required):** Desktop app
13. Name: (anything, eg. `my-ocr-tool-desktop-app`) --> Create
14. **Download your credentials** and save as `credentials.json`.
15. Done.
16. OAuth consent screen --> Audience --> **Publish app**
17. Now done!
16. Upload your `credentials.json` file to the `AutoVSF/autovsf-colab/` folder on Google Drive (or you can upload directly on the cell below)
17. If this is the first time you run the tool, it will ask you to authenticate via a link.
