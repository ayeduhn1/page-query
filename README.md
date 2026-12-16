# Page Query

Page Query opens in Chrome’s side panel so you can ask questions about the webpage you’re viewing.

## Install on another computer

1. Open [Page-Query-current.zip](./Page-Query-current.zip) on GitHub and click **Download raw file**.
2. Unzip the download. Keep the extracted `page-query` folder somewhere you plan to leave it.
3. In desktop Chrome, type `chrome://extensions` in the address bar and turn on **Developer mode**.
4. Click **Load unpacked** and select the extracted `page-query` folder that contains `manifest.json`.
5. Open a regular webpage, click Chrome’s **Extensions** (puzzle-piece) button, and choose **Page Query**. You can pin it for easy access.

For optional ChatGPT-powered answers, [install Python 3 and OpenSSL](#install-python-3-and-openssl) and then [start and pair the relay](#start-and-pair-the-relay).

## Use Page Query

For a regular webpage, switch to **Page Q&A**, then ask a question or select **Summarize this page**. Page matching works as soon as the extension is installed. If Chrome asks for access on a new tab, click the Page Query toolbar icon while that tab is active.

## Set up the relay on another computer

The local relay is optional. It enables automatic answers in Assessment mode through an eligible ChatGPT plan. Set it up on the same computer where you installed the extension.

### Install Python 3 and OpenSSL

Install these on the computer that will run the relay. Page matching works without the relay.

**macOS**

1. In Terminal, run `python3 --version`. If it’s missing, download a stable Python 3 macOS installer, open the `.pkg` file, and follow the prompts. Open a new Terminal window and run `python3 --version` again. [Python downloads for macOS](https://www.python.org/downloads/macos/)
2. Run `/usr/bin/openssl version`. If it prints a version, including `LibreSSL`, the built-in command is ready to use. If the command is missing, install Homebrew if needed, then run `brew install openssl@3` and `export PATH="$(brew --prefix openssl@3)/bin:$PATH"`. Check with `openssl version` and start the relay from that Terminal window with `python3 -B relay/openai_relay.py` from the extracted `page-query` folder. [Homebrew](https://brew.sh/) · [OpenSSL formula](https://formulae.brew.sh/formula/openssl@3)

**Windows**

1. Download and run the **Python Install Manager**. Open PowerShell, run `py install default`, then check with `py -3 --version`. If `py -3 --version` already reports Python 3, you can skip the install. [Python downloads for Windows](https://www.python.org/downloads/windows/) · [Python Install Manager guide](https://docs.python.org/3/using/windows.html)
2. In PowerShell, run `winget install --id ShiningLight.OpenSSL.Light --exact --source winget`. Close and reopen PowerShell, then run `openssl version`. [WinGet package](https://github.com/microsoft/winget-pkgs/tree/master/manifests/s/ShiningLight/OpenSSL/Light)
3. If PowerShell can’t find `openssl`, search Start for **Edit environment variables for your account**. Edit **Path** under **User variables**, then add the folder containing `openssl.exe`, usually `C:\Program Files\OpenSSL-Win64\bin`. Reopen PowerShell and run `openssl version` again.

**Linux**

- On Ubuntu or Debian, run `sudo apt update` and then `sudo apt install python3 openssl`. [Python 3 package](https://packages.debian.org/stable/python3) · [OpenSSL package](https://packages.debian.org/stable/openssl)
- On Fedora, run `sudo dnf install python3 openssl`. [Python 3 package](https://packages.fedoraproject.org/pkgs/python3.14/python3/) · [OpenSSL package](https://packages.fedoraproject.org/pkgs/openssl/openssl/)
- Check that both commands work with `python3 --version` and `openssl version`.

### Start and pair the relay

1. **Start the relay.** On macOS, double-click `Start OpenAI Relay.command` in the extracted `page-query` folder. Once it confirms that the relay is running, you can close Terminal. On Windows or Linux, make sure the `openssl` command is available, open a terminal in the extracted folder, and run:
   - **Windows:** `py -3 -B relay/openai_relay.py`
   - **Linux:** `python3 -B relay/openai_relay.py`

   Leave that terminal running on Windows or Linux.
2. **Pair the extension.** In Page Query, open **Settings → Online answers**. Enter the pairing code printed by the relay on this computer and click **Connect relay**. If Chrome asks, allow Page Query to connect to `127.0.0.1`.
3. **Sign in.** Click **Continue with ChatGPT**, sign into your account, and approve **ChatGPT plan usage**. Then return to Page Query.
4. **Try it.** In **Assessment** mode, bring a full practice question into view and click **Answer**. The footer shows **Screenshot to ChatGPT** when the connection is active. Online answers send a screenshot of the question or the visible tab to ChatGPT.

If Page Query can’t connect, check that the relay is running and use the pairing code it prints. If you move or update the extension folder, start the relay again from that folder.


### If ChatGPT asks you to upgrade

Page Query uses OpenAI’s sign-in flow for locally hosted apps. OpenAI’s developer guide lists eligible Plus and Pro accounts for this flow. ChatGPT Business can share plan usage with participating apps, subject to workspace permissions, and Business access for the Page Query relay has not been verified. [OpenAI developer quickstart](https://developers.openai.com/siwc/quickstart) · [OpenAI Business plan usage guide](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites#use-your-chatgpt-business-plan-in-other-apps)

If you have a Business workspace, check which account and workspace the sign-in page selected. If it offers your Business workspace but still asks for an upgrade, ask your administrator whether Page Query appears under **Admin Console → Tenant settings → External access** and whether **Use ChatGPT plan** is allowed for it. You can use Page matching or supported on-device AI while checking relay access.

## Update an installed copy

Download and unzip the latest ZIP, replace the files in your existing `page-query` folder, then click **Reload** on the Page Query card at `chrome://extensions`.
