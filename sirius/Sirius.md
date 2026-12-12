<!-- sparkle-sign-warning:
IMPORTANT: This file was signed by Sparkle. Any modifications to this file requires updating signatures in appcasts that reference this file! This will involve re-running generate_appcast or sign_update.
-->
# Sirius 0.1.8.39

## Chats and projects

- Read saved chats while Sirius starts up. Switching quickly between conversations keeps the most recent selection.
- Click the sliders beside **Chats** or **Projects** to preview which chats would be archived after 7, 30 or 90 days. Both rules start off. Open chats, drafts and unread replies stay visible. Turning a rule off brings back the chats it archived. Nothing is deleted.
- Right-click a folder and choose **Project options** to set its own schedule. Each project keeps its five newest chats visible. You can also archive a whole project and restore it from **Archived projects**.
- Use the arrow beside a project to show or hide its chats without changing workspaces. Fixed hangs when expanding folders or applying archive settings.

## Browser

- Reopen a recently closed tab with **Shift-Command-T** or **History → Reopen Closed Tab**, even after closing the last tab. Back and Forward can revisit eligible pages.
- Type a local server address with a port directly in the browser or Workspace Start. Choose Google, DuckDuckGo, Bing, Brave Search, or a custom search URL in Settings → Tools → Browser.
- Open HTML, XHTML, PDF, PNG and SVG files from Finder. A file selection opens as tabs in one detached browser window.
- Manage bookmark folders, import bookmarks from discovered profiles or supported files, and export the collection as HTML. Import previews show the destination, new and already imported bookmarks, and skipped entries.
- Recognize saved sites by their icons, search all folders, and undo a deletion in Manage Bookmarks. Folder pickers show the full path.
- Private tabs stay out of saved workspaces. Reopen Closed Tab and Handoff skip more links containing credentials.
- Automate regular browser windows, tabs, and bookmarks with AppleScript. Continue eligible web pages between Sirius and a nearby Apple device using Handoff.

## Models and reliability

- Refresh the model list in **Network & Providers** to choose GPT-6.3 Astra when your OpenAI or ChatGPT account offers it.
- Browser and memory tools reconnect when a session worker restarts. Failed startup attempts now clean up their workers.
- Reopening an image preview in chat checks whether the local file changed or was removed.
