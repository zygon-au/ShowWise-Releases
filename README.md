# ShowWise for Mac

[Download the latest release](https://github.com/zygon-au/ShowWise-Releases/releases/latest)

ShowWise runs on Apple silicon Macs with macOS 13 or later. It includes its Python runtime. Install Transmission separately and open it once if you plan to manage downloads. Only acquire media you are authorised to use.

## Install or update

1. Download the **ShowWise Apple silicon ZIP** from the release assets. GitHub’s source archives contain only this distribution page.
2. If you have ShowWise open, save any changes and choose **Shut Down ShowWise**. Wait for any file verification to finish.
3. Unzip the app and move it into Applications. For an update, replace the existing copy in its current Applications folder.
4. Open ShowWise. Existing settings and history stay on your Mac. A new installation opens the setup wizard.

This build is locally signed and has not been notarized by Apple. macOS may block it. Verify the download and its published SHA-256 checksum before opening. Never copy settings, credentials or machine identity files from another Mac.

## Updates and privacy

Starting with 1.16.0, opening the Mac window checks GitHub for a newer stable release. You can also use **ShowWise → Check for Updates…**. Versions up to and including 1.16.1 need one manual replacement using the steps above.

From 1.17.0, save any edits and choose **Install & Relaunch**. ShowWise verifies the ZIP’s checksum and digital signature, pauses its services and reopens the updated app. If macOS blocks installation, use **Save ZIP…** and follow the manual steps above. The app uses the `.sig` file automatically.

GitHub receives the update request and your network address. The update check does not send shows, history, credentials, or machine identity. No GitHub account is needed for public downloads.

Crafted by Tony Burn · Zygon Continuum
