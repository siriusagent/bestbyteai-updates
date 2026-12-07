<!-- sparkle-sign-warning:
IMPORTANT: This file was signed by Sparkle. Any modifications to this file requires updating signatures in appcasts that reference this file! This will involve re-running generate_appcast or sign_update.
-->
# Sirius 0.1.8.38

- Live Voice reconnects automatically when transcription falls behind. Your spoken reply keeps playing.
- Live Voice reads bold and italic text naturally and speaks table values with their column names. Read Aloud also handles formatting inside table cells.
- Project chats keep their history and quoted replies when an idle worker restarts. Context usage, file review, goals and background tasks can reopen the same chat.
- ChatGPT sign-in uses the current saved credentials first and explains how to recover if Keychain is temporarily unavailable. Returning from provider sign-in opens the originating Sirius window.
- Gemini accepts tool definitions that require a fixed value, including tools for observing an app window.
