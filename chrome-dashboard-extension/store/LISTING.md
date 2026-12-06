# Chrome Web Store listing

**Name:** New Tab Dashboard for Jira
**Category:** Productivity
**Language:** English

## Summary (max 132 chars)
A fast new tab page with your bookmarks, assigned Jira issues and custom shortcuts. Everything stays in your browser.

## Description
Turn every new tab into a calm, useful dashboard.

• Favorites — browse your whole bookmarks tree (bookmarks bar and other bookmarks) with folders, breadcrumbs and real site icons. Add bookmarks and folders without leaving the page.
• Jira issues — see the issues assigned to you (or any JQL filter you choose), sorted by status, with one click to open them and a menu to change an issue's status. Works with Jira Cloud using your email and an API token.
• Search palette — press / to search your open tabs, bookmarks, Jira issues and shortcuts, or jump straight to a ticket (type ABC-123).
• Recently closed — restore a closed tab or window in one click.
• Shortcuts — add your own tiles: websites, Chrome pages, searches or bookmarks.
• Dark, keyboard-friendly design.

Privacy first: no servers, no tracking, no analytics. Your Jira credentials are stored only on your device and sent only to your own Jira site. Jira is optional; the dashboard works without it.

Not affiliated with or endorsed by Atlassian. Jira is a trademark of Atlassian.

## Single purpose
Replace the new tab page with a dashboard of the user's bookmarks, Jira issues and shortcuts.

## Permission justifications
- bookmarks: read the user's bookmarks to display them and create bookmarks/folders when the user asks.
- favicon: show site icons from Chrome's local cache next to bookmarks.
- tabs: list the user's open tabs in the search palette (titles and addresses stay in the browser) and switch to or close them.
- sessions: show and restore recently closed tabs and windows.
- storage: save the user's Jira settings and shortcuts locally.
- Optional host permission https://*.atlassian.net/*: requested at runtime only for the single Jira Cloud site the user enters, to fetch their issues.
- Remote code: No.

## Data usage disclosures
Collects: Authentication information (Jira email and API token, stored locally, sent only to the user's own Jira site), Web history (open and recently closed tabs, shown only to the user), Website content (Jira issue titles; bookmarks). Not sold, not used for unrelated purposes, not used for creditworthiness/lending.

## Privacy policy URL
https://github.com/yashtejwani00/tools/blob/main/chrome-dashboard-extension/PRIVACY.md
