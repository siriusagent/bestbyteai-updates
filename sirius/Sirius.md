<!-- sparkle-sign-warning:
IMPORTANT: This file was signed by Sparkle. Any modifications to this file requires updating signatures in appcasts that reference this file! This will involve re-running generate_appcast or sign_update.
-->
# Sirius 0.1.8.43

## Keep working in long chats

Sirius could stop a valid action with “The current request does not identify a verified destination” after shortening or reopening a chat. This could prevent a clarifying question, a Goal update, a browser action, or a shell command from running.

Chat summaries and optional task tracking now supply context only. They can no longer block tools, force a history search, or discard a reply. Your permission settings and each tool’s own checks still apply.

## Recover from browser and terminal errors

- A browser wait that runs out of time shows which condition was still pending and keeps the last available observation.
- When a control is missing or a reference has expired, Sirius gets more specific instructions for finding the right field or button.
- Sign-in supports ordinary forms with an unchecked optional checkbox. For two-step sign-ins, start on the account screen. Private steps stay in your hands.
- Terminal errors explain when a different version of `stat` on your Mac interpreted a format as a filename.

## Optional command-line tool

You can now install the standalone Sirius CLI from **Settings → Components**. It has its own release schedule.
