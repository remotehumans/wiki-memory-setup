# Storage and Connectors

## Choosing storage

Offer these and let the user choose. Recommend GitHub when they are comfortable with it, but never require it.

| Storage | History | Best for | Setup flag |
|---|---|---|---|
| GitHub (private repository) | Git: every change, undoable | Version control, backups, cloud agents and several computers | `--storage github` |
| This computer only | Git on this computer | Trying it out; add GitHub later | `--storage local` |
| Google Drive | Drive version history | Google Workspace users | `--storage google-drive` |
| OneDrive or SharePoint | Microsoft version history | Microsoft 365 users, or where IT has not approved GitHub | `--storage onedrive` or `--storage sharepoint` |
| Dropbox | Dropbox version history | Existing Dropbox users | `--storage dropbox` |
| iCloud Drive | iCloud history | Apple-only users | `--storage icloud` |
| Something else | Whatever it offers | Other setups | `--storage other` |

Rules:

- For a sync folder (Drive, OneDrive, SharePoint, Dropbox, iCloud), create the wiki inside the user's synced folder and do not use Git there. A `.git` folder inside a sync folder can be corrupted by the sync client.
- Typical synced folder locations on a Mac: Google Drive `~/Library/CloudStorage/GoogleDrive-<email>/My Drive`, OneDrive and SharePoint `~/Library/CloudStorage/OneDrive-<name>`, Dropbox `~/Dropbox` or `~/Library/CloudStorage/Dropbox`, iCloud `~/Library/Mobile Documents/com~apple~CloudDocs`. On Windows they are usually under `C:\Users\<name>\` (`OneDrive`, `Dropbox`) or the `G:` drive for Google Drive. Look for the real folder rather than guessing.
- Make sure the folder is set to stay on the device ("Available offline" or "Always keep on this device"), so the agent reads real files, not placeholders.
- If a conflict copy appears (a file with a computer or user name added), merge it into the real page and delete the copy.

### GitHub walkthrough

Go one step at a time and wait for the user at each step.

1. Ask whether the user has a GitHub account. Explain that GitHub keeps an online copy and a history of changes. For a new user, open https://github.com/signup and guide them one screen at a time through Google, Apple or email signup, username selection and email verification. Existing users can sign in at https://github.com/login. Wait for confirmation. Never ask for passwords or email codes in chat.
2. Check `git` is installed (`git --version`). If not, install it yourself (on a Mac, `xcode-select --install` or Homebrew).
3. Install the GitHub CLI (`gh`) yourself if it is missing, then sign in without asking the user to type in a terminal:
   - Run `gh auth login --hostname github.com --git-protocol https --web` in the background and read its output.
   - Show the user the one-time code and the link (https://github.com/login/device) in the chat, in plain words.
   - Wait while they open the link, sign in, paste the code and click **Authorize**. Then check with `gh auth status`.
   - Many agent apps show terminal panes that cannot take typed input, so never ask the user to answer a prompt such as "Y/n" there.
4. Create a **private** repository with `gh repo create <name> --private`, create the wiki with `--storage github --remote <repo URL>`, then push. Do the work yourself; only send the user to github.com if `gh` cannot be used.
5. Verify the correct owner, private visibility and START_HERE.md on GitHub. Give the user the private link. Stop if verification fails. Explain that desktop access does not connect other AI apps. For Claude, guide them through Project knowledge → + → GitHub, paste the link, select the test page and sync. If missing, check the app installation below. Verify retrieval in a fresh chat before claiming read access. Verify an independent saved change before claiming write access.

## Connecting the wiki as context

Once the wiki exists, offer to connect it to the other AI apps the user uses, so those apps can answer from it.

- **GitHub:** Claude.ai and ChatGPT both offer GitHub connectors. Connect the private repository.
  - **Claude:** connecting GitHub in Claude only signs in (it appears under GitHub Settings, Applications, **Authorized GitHub Apps**). Claude cannot see repositories until the Claude GitHub app is also **installed**: open https://github.com/apps/claude, click **Configure** or **Install**, pick the user's account, choose **Only select repositories** and select just the wiki and save. It then appears under **Installed GitHub Apps**.
  - **Claude Projects:** then open the project's settings and add the repository to the project's context, so chats in that project (including on the phone) can read the wiki while the computer is off.
- **Google Drive:** Claude.ai and ChatGPT both offer Google Drive connectors. Point them at the wiki folder.
- **OneDrive or SharePoint:** use the Microsoft 365 or SharePoint connector where the app offers one.
- **Dropbox:** use the Dropbox connector where offered.
- **Claude.ai Projects or ChatGPT Projects:** add the connected wiki, or its key pages, as project knowledge.

Most connectors only read. Connected apps can answer questions from the wiki, but new knowledge should be filed by an agent that can write to the folder (Claude desktop with Cowork, Claude Code, Codex, Cursor or similar). Tell the user this in one plain sentence.

Some cloud-drive connectors read only Google Docs or Office files, not plain `.md` files. After connecting, ask the app one question about a known person. If it cannot see the pages, connect the GitHub repository instead, or use an app that can open the folder.

Connector names and availability change. Check what the user's app offers rather than promising a specific one.
