# Page Query changelog

## v1.16.4

[Download v1.16.4 ZIP](Page-Query-v1.16.4.zip)

- Appearance and ChatGPT model menus now match the panel theme, mark the selected option and offer larger touch targets. Appearance includes color swatches, and long model names wrap in narrow panels.

## v1.16.3

[Download v1.16.3 ZIP](Page-Query-v1.16.3.zip)

- If a question is incomplete, the existing **Select area** button expands so you can find it immediately.
- Screenshot selection shows how many parts are saved, emphasizes the next capture, and removes a part only when you use its × button. Clearer error messages and keyboard guidance make it easier to retry.

## v1.16.2

[Download v1.16.2 ZIP](Page-Query-v1.16.2.zip)

- Online Answer now checks the full visible tab when the page layout suggests a question is clipped or a graph or passage might be in another column. Click and hover use the same capture area. The screenshot reader still skips questions with missing choices or figures.

## v1.16.1

[Download v1.16.1 ZIP](Page-Query-v1.16.1.zip)

- Online area selections now handle shared graphs and multiple questions together. Complete questions get separate cards, even when neighboring questions are cut off.
- Rapid screenshot requests are spaced out and automatically retried if Chrome temporarily limits captures.
- The local relay starts without waiting for a hostname lookup.

## v1.16.0

[Download v1.16.0 ZIP](Page-Query-v1.16.0.zip)

- Capture long questions in up to six parts with **Select area**. Scroll between captures, remove unwanted selections, and send the parts together as one image. The answer preview shows the combined screenshot.

## v1.15.0

[Download v1.15.0 ZIP](Page-Query-v1.15.0.zip)

- Press buttons for subtle feedback, slide between modes, and expand follow-ups, excerpts, and screenshots in place. Compact actions reveal labels on hover or keyboard focus and keep them visible on touchscreens.
- Practice cards slide with your navigation. Search and practice counts update smoothly. Quick reversals respond immediately, and the panel respects reduced motion.

## v1.14.0

[Download v1.14.0 ZIP](Page-Query-v1.14.0.zip)

- Search questions and answers in the open panel. Matching cards appear as you type with the search terms highlighted. Press Enter to jump to the first match or Escape to return to your previous spot.

## v1.13.1

[Download v1.13.1 ZIP](Page-Query-v1.13.1.zip)

- Press **Command + Shift + Y** on Mac or **Ctrl + Shift + Y** on Windows, Linux and ChromeOS to open Page Query. Press it again to close the panel in that window. The toolbar icon also toggles the panel.

## v1.13.0

[Download v1.13.0 ZIP](Page-Query-v1.13.0.zip)

- Preview the screenshot during the hover countdown. Move away to cancel or turn previews off in Settings.
- If detection misses a question, drag around it in the panel and confirm the crop. Only the selection is sent.
- Expand **Ask a follow-up** on an answer to continue that conversation. Settings now shows your current keyboard shortcut and opens Chrome’s shortcut editor.

## v1.12.0

[Download v1.12.0 ZIP](Page-Query-v1.12.0.zip)

- **Practice** turns saved answers into an interactive quiz. Pick a choice, see feedback and revisit missed cards. The round summary shows your first-try score and counts self-rated flashcards separately.
- Try a built-in three-question space quiz from the opening screen. Practice runs locally without new screenshots or relay requests.

## v1.11.3

[Download v1.11.3 ZIP](Page-Query-v1.11.3.zip)

- Removed the **Retry with screenshot** button from answer cards. Use **Answer** again to capture the current view.

## v1.11.2

[Download v1.11.2 ZIP](Page-Query-v1.11.2.zip)

- Fixed false incomplete-question warnings caused by hidden labels and crossed-out choice controls. Page Query can now verify AP Classroom questions in a screenshot when a clickable layer covers the text or the choice layout is unfamiliar.

## v1.11.1

[Download v1.11.1 ZIP](Page-Query-v1.11.1.zip)

- Open Page Query on the active tab with **Command + Shift + Y** on Mac or **Ctrl + Shift + Y** on Windows, Linux, and ChromeOS. Customize it at `chrome://extensions/shortcuts`.

## v1.11.0

[Download v1.11.0 ZIP](Page-Query-v1.11.0.zip)

- Assessment now turns answers into flashcards. Open **Review** to test yourself, repeat tricky cards, and track your progress. Cards stay in the open panel and use the answers and screenshots already there.

## v1.10.8

[Download v1.10.8 ZIP](Page-Query-v1.10.8.zip)

- The macOS relay launcher now starts the relay in the background and at login. Terminal can be closed after setup, and existing pairings and sign-ins are kept.

## v1.10.7

[Download v1.10.7 ZIP](Page-Query-v1.10.7.zip)

- Automatic appearance now follows the active page’s light or dark background and responds when a site switches themes. Canvas and AP Classroom remain available in Settings.

## v1.10.6

[Download v1.10.6 ZIP](Page-Query-v1.10.6.zip)

- Simplified the side panel with clearer mode controls, a compact page header, and a consistent Answer button. Empty panels now show how to get started.
- Grouped appearance, online answers, and on-device AI under Settings. The footer shows where Assessment answers come from.

## v1.10.5

[Download v1.10.5 ZIP](Page-Query-v1.10.5.zip)

- Added a blue AP Classroom theme and made the Page Query logo match the active theme.
- Added Automatic appearance, which switches between AP Classroom and Canvas based on the active tab and follows the system theme elsewhere. Manual choices are saved.

## v1.10.4

[Download v1.10.4 ZIP](Page-Query-v1.10.4.zip)

- Added a Canvas appearance theme with green buttons, blue links, and light backgrounds inspired by the Canvas interface.
- Choose Canvas under **Answer modes → Appearance**. Page Query saves the selection.

## v1.10.3

[Download v1.10.3 ZIP](Page-Query-v1.10.3.zip)

- Fixed a visibility check that could reject a Canvas-style graph question when its prompt and all choices were visible but the surrounding layout extended offscreen.
- Questions with a genuinely cut-off prompt, figure, or choice are still skipped.

## v1.10.2

[Download v1.10.2 ZIP](Page-Query-v1.10.2.zip)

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

Local ZIPs named v1.0 through v1.4 contain the same v1.5.0 build. A separate v1.10.0 archive was unavailable.
