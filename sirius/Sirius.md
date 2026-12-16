<!-- sparkle-sign-warning:
IMPORTANT: This file was signed by Sparkle. Any modifications to this file requires updating signatures in appcasts that reference this file! This will involve re-running generate_appcast or sign_update.
-->
# Sirius 0.1.8.45

## Keep working after a tool hiccup

Sirius can correct an ambiguous request before it runs and continue from the steps that already succeeded. If an action may have gone through, Sirius checks the outcome before trying it again. When the outcome is still uncertain, the chat says so, even after you reopen it.

This update also protects records that could otherwise merge when data moves between tools, the app and saved conversations.

## Select text and drag items more reliably

- Copying part of a reply is more precise while the reply is still arriving, after scrolling and when resizing the window. This includes the selection fixes in SiriusMarkdown 0.7.30.
- Switching between the transcript, browser and terminal is less likely to leave the app stuck tracking a mouse gesture.
- Sirius Browser can now complete a drag onto a drop target on pages that use native HTML drag and drop.

## Find events and files

- A timed-out Calendar lookup no longer requires a restart before the next read. Searches across all calendars allow more time for synced accounts to respond.
- Spotlight filename searches now match extensions and fragments inside a name. Both **TextEdit.app** and **xtEd** can find TextEdit.
