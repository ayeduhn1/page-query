# Page Query

Page Query opens in Chrome’s side panel so you can ask questions about the webpage you’re viewing.

## Install on another computer

1. Open [Page-Query-current.zip](./Page-Query-current.zip) on GitHub and click **Download raw file**.
2. Unzip the download. Keep the extracted `page-query` folder somewhere you plan to leave it.
3. In desktop Chrome, type `chrome://extensions` in the address bar and turn on **Developer mode**.
4. Click **Load unpacked** and select the extracted `page-query` folder that contains `manifest.json`.
5. Open a regular webpage, click Chrome’s **Extensions** (puzzle-piece) button, and choose **Page Query**. You can pin it for easy access.

## Use Page Query

For a regular webpage, switch to **Page Q&A**, then ask a question or select **Summarize this page**. Page matching works as soon as the extension is installed. If Chrome asks for access on a new tab, click the Page Query toolbar icon while that tab is active.

## Set up the relay on another computer

The local relay is optional. It enables automatic answers in Assessment mode through an eligible ChatGPT plan. Set it up on the same computer where you installed the extension.

1. **Start the relay.** It requires Python 3 and OpenSSL. On macOS, double-click `Start OpenAI Relay.command` in the extracted `page-query` folder. Once it confirms that the relay is running, you can close Terminal. On Windows or Linux, make sure the `openssl` command is available, open a terminal in the extracted folder, and run:
   - **Windows:** `py -3 -B relay/openai_relay.py`
   - **Linux:** `python3 -B relay/openai_relay.py`

   Leave that terminal running on Windows or Linux.
2. **Pair the extension.** In Page Query, open **Settings → Online answers**. Enter the pairing code printed by the relay on this computer and click **Connect relay**. If Chrome asks, allow Page Query to connect to `127.0.0.1`.
3. **Sign in.** Click **Continue with ChatGPT**, sign into your account, and approve **ChatGPT plan usage**. Then return to Page Query.
4. **Try it.** In **Assessment** mode, bring a full practice question into view and click **Answer**. The footer shows **Screenshot to ChatGPT** when the connection is active. Online answers send a screenshot of the question or the visible tab to ChatGPT.

If Page Query can’t connect, check that the relay is running and use the pairing code it prints. If you move or update the extension folder, start the relay again from that folder.

## Update an installed copy

Download and unzip the latest ZIP, replace the files in your existing `page-query` folder, then click **Reload** on the Page Query card at `chrome://extensions`.
