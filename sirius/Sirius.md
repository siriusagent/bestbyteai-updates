<!-- sparkle-sign-warning:
IMPORTANT: This file was signed by Sparkle. Any modifications to this file requires updating signatures in appcasts that reference this file! This will involve re-running generate_appcast or sign_update.
-->
# Sirius 0.1.8.44

## Keep the sidebar tidy without losing chats

- **Chats** and **Projects** have separate auto-archive settings. Choose 7, 30 or 90 days for each, with exceptions for individual projects.
- Open chats, unread replies and chats marked **Draft** stay visible. Empty drafts and mode changes alone no longer prevent archiving.
- The interval now applies even to a project’s five newest chats. When the last chat is archived, the folder moves to **Archived projects**. Start or restore a chat to bring it back. New folders stay visible.

Archiving keeps your history and files. In **Chat options → Archived**, right-click a chat and choose **Unarchive** to keep it visible for another full interval. Turning auto-archive **Off** restores only automatically archived chats.

## Generate strong passwords in Sirius Browser

Choose **Use Strong Password** in a new password field or from the toolbar key. Sirius fills the new password and confirmation fields with an Apple-generated password and leaves your current password untouched. If the site rejects it, choose **Generate Another**.

Once the site accepts it, choose **Save in Sirius…** or **Copy & Open Apple Passwords…**. In Apple Passwords, paste it into the matching login and save before closing the tab.

## Faster Markdown and more accurate links

SiriusMarkdown 0.7.29 speeds up parsing for long multilingual passages, documents with many short paragraphs and text with lots of links or formatting. When a reply streams in, punctuation after a web address stays visible. You can select and copy it separately from the link.

The academic paper writer’s diagram instructions now use SiriusMarkdown Browser 0.2.21 and point to the correct folder after extraction.

## Safer data conversion

SwiftPython 0.7.1 prevents silent data loss when distinct dictionary keys or set entries become identical during conversion. Sirius now gets an explicit error and can keep using a healthy worker for the next request.
