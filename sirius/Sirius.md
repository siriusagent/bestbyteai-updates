<!-- sparkle-sign-warning:
IMPORTANT: This file was signed by Sparkle. Any modifications to this file requires updating signatures in appcasts that reference this file! This will involve re-running generate_appcast or sign_update.
-->
# Sirius 0.1.8.29 · Build 272

Live Voice lets you talk with Sirius hands-free from the chat composer, hear replies and progress as work happens, and redirect a task mid-turn. This release also expands OpenAI speech playback, improves local oMLX setup, and fixes a visual glitch on the workspace Start page.

## Live Voice in the composer

- Click the waveform beside Dictation to start or stop Live Voice. The composer shows when Sirius is listening, when you’re speaking, when Sirius is speaking, and when both are speaking. The indicator stays visible with Reduce Motion enabled.
- In **Settings → Voice**, choose OpenAI or ElevenLabs for **Dictation** and **Read Aloud**. You can mix providers. Live Voice uses cloud speech for both directions. Whisper dictation and Qwen Read Aloud remain available as individual features on your Mac.
- Pause naturally mid-sentence. Sirius checks for unfinished thoughts before sending them and can send a short, complete command promptly.
- Speak over a reply to correct it or redirect a running task. Say “stop speaking” to quiet the reply or “stop the task” to cancel the work. “Say that again” repeats the last spoken line, and “are you still working?” checks whether the current request is still running. Closing the mic leaves the task running.
- Sirius groups spoken tool progress by stage so a burst of tool calls is easier to follow. The transcript still shows individual calls. Spoken replies read link labels or site names and skip fenced code, while the full links and code stay in the transcript.

## Background voices and privacy

- **Focus on your voice** is on by default. Sirius uses on-device speaker recognition and macOS voice processing to help distinguish your speech from nearby people, music, and playback. If you haven’t enrolled, Sirius can learn your voice for the current listening session.
- You can enroll, replace, or remove a voice profile in **Settings → Voice → Dictation**. Enrollment saves a numeric voiceprint on your Mac and discards the recording.
- Live Voice streams microphone audio to your selected Dictation provider and sends the text it will speak to your selected Read Aloud provider. When another voice has been heard nearby and an OpenAI key is available, Sirius may also send the transcribed phrase and a short excerpt of its latest spoken reply to OpenAI to help identify side conversation.

## OpenAI speech playback

- OpenAI Read Aloud and Live Voice now stream audio through GPT-Realtime-2.1 mini. Choose from ten voices in **Settings → Voice → Read Aloud**. Marin is the default, and Cedar, Coral, Alloy, Ash, Ballad, Echo, Sage, Shimmer, and Verse are also available.

## Local models and reliability

- oMLX shows when a server is reachable but its administration is locked. Model counts appear after the server has returned its administration data.
- **Set up local key** can create and save the first key for a verified local oMLX app. **Save & reconnect** accepts an existing key. After an interrupted setup, retry checks the saved key before trying to create one again.
- oMLX launches with its own Python environment. Sirius’s bundled Python settings could previously prevent some oMLX installations from starting, including on Macs with the Documents OCR component installed.
- Follow-ups sent while Sirius is working can take effect sooner. Sirius can reuse completed tool work when the follow-up only changes how you want the answer presented.
- Fixed a ghost panel that could appear when the workspace Start page focused its address field.
- Updated the user guide and privacy policy for Live Voice, Google sign-in credential handling, and the difference between provider request timeouts and the turn’s idle limit.

Requires macOS 26 or later on Apple silicon.
