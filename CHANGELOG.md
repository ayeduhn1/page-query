# Page Query changelog

## v1.13.0

- Preview the screenshot during the hover countdown. Move away to cancel or turn previews off in Settings.
- If detection misses a question, drag around it in the panel and confirm the crop. Only the selection is sent.
- Expand **Ask a follow-up** on an answer to continue that conversation. Settings now shows your current keyboard shortcut and opens Chrome’s shortcut editor.

## v1.12.0

- **Practice** turns saved answers into an interactive quiz. Pick a choice, see feedback and revisit missed cards. The round summary shows your first-try score and counts self-rated flashcards separately.
- Try a built-in three-question space quiz from the opening screen. Practice runs locally without new screenshots or relay requests.

## v1.11.3

- Removed the **Retry with screenshot** button from answer cards. Use **Answer** again to capture the current view.

## v1.11.2

- Fixed false incomplete-question warnings caused by hidden labels and crossed-out choice controls. Page Query can now verify AP Classroom questions in a screenshot when a clickable layer covers the text or the choice layout is unfamiliar.

## v1.11.1

- Open Page Query on the active tab with **Command + Shift + Y** on Mac or **Ctrl + Shift + Y** on Windows, Linux, and ChromeOS. Customize it at `chrome://extensions/shortcuts`.

## v1.11.0

- Assessment now turns answers into flashcards. Open **Review** to test yourself, repeat tricky cards, and track your progress. Cards stay in the open panel and use the answers and screenshots already there.

## v1.10.8

- The macOS relay launcher now starts the relay in the background and at login. Terminal can be closed after setup, and existing pairings and sign-ins are kept.

## v1.10.7

- Automatic appearance now follows the active page’s light or dark background and responds when a site switches themes. Canvas and AP Classroom remain available in Settings.

## v1.10.6

- Simplified the side panel with clearer mode controls, a compact page header, and a consistent Answer button. Empty panels now show how to get started.
- Grouped appearance, online answers, and on-device AI under Settings. The footer shows where Assessment answers come from.

## v1.10.5

- Added a blue AP Classroom theme and made the Page Query logo match the active theme.
- Added Automatic appearance, which switches between AP Classroom and Canvas based on the active tab and follows the system theme elsewhere. Manual choices are saved.

## v1.10.4

- Added a Canvas appearance theme with green buttons, blue links, and light backgrounds inspired by the Canvas interface.
- Choose Canvas under **Answer modes → Appearance**. Page Query saves the selection.

## v1.10.3

- Fixed a visibility check that could reject a Canvas-style graph question when its prompt and all choices were visible but the surrounding layout extended offscreen.
- Questions with a genuinely cut-off prompt, figure, or choice are still skipped.

## v1.10.2

- Added Light, Dark, and System appearance options in **Answer modes**. Page Query saves the selection and follows the device theme in System mode.
- This was the first version uploaded to this GitHub repository.

## Earlier versions

| Version | Changes | Archive |
| --- | --- | --- |
| v1.10.1 | Added separate answers for fully visible questions from one screenshot and skipped questions with cut-off choices. | [ZIP](Page-Query-v1.10.1.zip) |
| v1.9.4 | Fixed the Varsity Tutors crop so it includes the full prompt and choices. | [ZIP](Page-Query-v1.9.4.zip) |
| v1.9.3 | Added click-to-answer on both buttons and made screenshots the default with the relay connected. | [ZIP](Page-Query-v1.9.3.zip) |
| v1.9.2 | Added a preview of the exact screenshot sent and made the screenshot retry button full width. | [ZIP](Page-Query-v1.9.2.zip) |
| v1.9.1 | Improved detection of the full prompt and all choices, with a visible-tab screenshot if the crop cannot contain them. | [ZIP](Page-Query-v1.9.1.zip) |
| v1.9.0 | Added screenshot support for graph and diagram questions and a three-second screenshot retry. | [ZIP](Page-Query-v1.9.0.zip) |
| v1.8.4 | Added the installed version number to the bottom-right corner of the panel. | [ZIP](Page-Query-v1.8.4.zip) |
| v1.8.3 | Improved lettered answer-choice detection and displayed the selected choice’s exact wording. | [ZIP](Page-Query-v1.8.3.zip) |
| v1.8.2 | Fixed the relay error triggered by large model lists. | [ZIP](Page-Query-v1.8.2.zip) |
| v1.8.1 | Fixed macOS certificate verification for ChatGPT sign-in and removed the sign-in code from the result URL. | [ZIP](Page-Query-v1.8.1.zip) |
| v1.8.0 | Added a ChatGPT model picker and extended the on-device answer timeout. | [ZIP](Page-Query-v1.8.0.zip) |
| v1.7.0 | Added sign-in with an existing ChatGPT account for eligible automatic answers. | [ZIP](Page-Query-v1.7.0.zip) |
| v1.6.0 | Added an API-key relay for automatic OpenAI answers in the panel. | [ZIP](Page-Query-v1.6.0.zip) |
| v1.5.0 | Included Assessment as the default, hover-to-answer, answer history, AP Classroom and Canvas layouts, and manual handoff to ChatGPT. | [ZIP](Page-Query-v1.5.0.zip) |

For the first GitHub uploads, open the archived ZIP at the relevant commit
[v1.10.2](https://github.com/ayeduhn1/page-query/blob/90d733d9b2ea7c433dce5f0d9c7702003dbf7b19/Page-Query-current.zip),
[v1.10.3](https://github.com/ayeduhn1/page-query/blob/cf9c5ab1f7432b010e1ac803b17c7e61d248ef42/Page-Query-current.zip),
or [v1.10.4](https://github.com/ayeduhn1/page-query/blob/55225d92530a06132ad813f3083dc1fe24a1ea6a/Page-Query-current.zip).

Local ZIPs named v1.0 through v1.4 contain the same v1.5.0 build. A separate v1.10.0 archive was unavailable.
