# Privacy Policy — New Tab Dashboard for Jira

_Last updated: 6 December 2026_

New Tab Dashboard for Jira ("the extension") replaces Chrome's new tab page with a dashboard of your bookmarks, your assigned Jira issues, your own shortcuts and a search box over your open tabs, bookmarks and Jira issues.

## What the extension does with your data

- **Bookmarks.** Read through Chrome's bookmarks API to show your folders and links. When you use "New folder" or "Add bookmark", the extension creates them in your Chrome bookmarks. Bookmarks never leave your browser.
- **Open tabs and recently closed tabs.** Titles and addresses of your open tabs (tabs permission) and recently closed tabs (sessions permission) are read in your browser to power the search box and the "Recently closed" list. They are never stored or sent anywhere.
- **Jira connection (optional).** If you connect Jira, the extension stores your Jira site URL, email address, API token, project key, JQL filter and result limit in `chrome.storage.local` — on your device only. They are not synced and not sent to the developer.
- **Jira requests.** Your email and API token are sent only to your own Jira Cloud site (`https://<your-site>.atlassian.net`), over HTTPS, to fetch your issues and, when you pick a new status on an issue, to change that issue's status. Chrome asks for your permission to contact that site when you save the settings.
- **Shortcuts.** Names, targets and icons of shortcuts you create are stored in `chrome.storage.local` on your device.
- **Site icons.** Tile icons come from Chrome's local favicon cache. No page URLs are sent to any third party.

## What the extension does not do

- It has no server and no analytics. The developer receives no data from you.
- It does not sell, share or transfer user data to third parties.
- It does not use remote code; all code ships inside the extension package.

## Your control

Use "Clear credentials" in the Jira settings to remove the saved email and token. Removing the extension deletes all of its stored data.

## Contact

Questions: open an issue at https://github.com/yashtejwani00/tools/issues
