![An archivist files an index card in a library card catalogue while a young man beside her talks about his day](docs/images/hero.jpg)

# Wiki memory skill

**A second brain that fills itself.** As you work, your AI helper remembers what matters about the people you know, your projects and the decisions you make. It files each thing on its own page, links the pages together and keeps them tidy. Later you ask it a question and it answers from your own notes, with links to show where each answer came from.

Made by [Remote Humans](https://www.remotehumans.ai/)

## Who's it for

- Business owners and consultants who keep the whole business in their head
- Small teams who lose what was agreed in last month's meeting
- Anyone tired of explaining the same background to their AI every time

## The big picture

![Two lanes, You and Your AI: you work as usual, your AI spots what matters and files it, you ask a question and your AI answers from your wiki](docs/images/the-big-picture.png)

## What you can say

| You say | You get |
|---|---|
| **Nothing.** You just work with your AI as usual | Decisions, people, lessons and promises filed as they come up |
| *"Add this to my wiki"* and paste meeting notes, an email or a document | The right pages updated, linked together, with the source noted |
| *"What does my wiki know about Acme?"* | An answer from your own notes, with links to the pages it used |
| *"Who do I need to follow up with?"* | The people due a follow-up, soonest first, with what you promised |
| *"Check my wiki"* | Duplicates merged, broken links fixed, and only real questions for you |
| *"What changed this week?"* | A short list of what your AI filed and changed |

## Three jobs, and that is all

![Three jobs: Add takes chats and documents and makes linked pages; Ask takes your question and gives an answer with links; Check takes the whole wiki and fixes it](docs/images/three-jobs.png)

The idea comes from Andrej Karpathy. Most notes apps hand you a pile of notes to sort. Here your AI keeps one tidy page for each person, project or decision. It updates that page every time something new comes up.

## What is in your wiki

![Fifteen folders, from People and Projects to Decisions, Lessons and Playbooks, each with an everyday example](docs/images/whats-inside.png)

Your wiki is a folder of plain text files, kept wherever you choose. Each page links to the others, and every fact says where it came from. You can open it in any notes app, like [Obsidian](https://obsidian.md/), or just read the files.

Every change is kept in a history, so if your AI ever files something wrong, you can go back. On GitHub that history comes from Git. On Google Drive, OneDrive, SharePoint or Dropbox it comes from the provider's version history.

## How it works under the hood

![Your sources flow into one page per thing and on to answers, guided by a rulebook, with an index, a name list, a diary, a questions folder and Git history underneath](docs/images/under-the-hood.png)

There are three layers, taken from Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) pattern:

1. **Your sources.** The notes, emails and documents you share. If the exact wording matters, your AI keeps a copy in `raw/` and never changes it.
2. **Your wiki.** One page for each person, project, decision or lesson. Your AI writes these pages and keeps them up to date.
3. **The rulebook.** `AGENTS.md` tells any AI how your wiki works: where things go, how to name them and how to check its work. `CLAUDE.md` points Claude to the same file, so Claude, Codex and other tools all follow one set of rules.

### What a new wiki looks like

```text
my-wiki/
├── START_HERE.md        A short guide for you
├── AGENTS.md            The rulebook every AI follows
├── CLAUDE.md            Points Claude to AGENTS.md
├── index.md             The main contents page, pointing to each folder's own contents page
├── entities.yaml        The list of names, so "Jane" and "Jane Doe" stay one page
├── log.md               A diary of what changed and when
├── people/              One page per person, with contact details and follow-up dates
├── organisations/       One page per company, client or supplier
├── projects/            ...and 13 more folders like these
├── raw/                 Original sources, kept as they came
├── _templates/          Starting points for new pages, like a person page
├── _views/              A follow-up table for Obsidian
├── _inbox/unresolved/   Only the things your AI is truly unsure about
└── tools/               The checks your AI runs after every change
```

### What a page looks like

Each page is a plain text file. A short header at the top says what kind of page it is. The body is in plain English, and the sources are listed at the end.

```markdown
---
type: person
title: Sam Patel
description: Our accountant at Patel & Co since 2024
timestamp: 2026-11-14T10:00:00Z
---

# Sam Patel

Sam runs the books for [Acme Ltd](/organisations/acme-ltd.md) and files our VAT
returns each quarter. Prefers email to calls. Suggested we move to
[Xero](/decisions/move-to-xero.md) in March.

# Citations

[1] Meeting notes, 14 November 2026
```

### What happens when you add something

1. Your AI reads the whole source.
2. It looks in the contents page and the list of names, to find pages that already exist.
3. It works out which pages the source changes. One meeting might update a person, a project and a decision.
4. It updates those pages, replacing anything out of date, rather than adding another note on top.
5. It adds links between the pages and notes where each fact came from.
6. It updates the contents page and the diary.
7. It runs a check to make sure every page and link is sound.
8. It saves the change with Git.

## Why it's built this way

- **One page per thing, not one note per meeting.** Most notes apps pile up notes. Your AI then has to search scraps and piece the answer together each time. Here the AI does that work once, when something new arrives, so every answer starts from a page that is already up to date. This is the core idea in [Karpathy's pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).
- **The AI does the filing.** Most second brains fail because people stop sorting their notes. Here nobody sorts. Your AI files as you go and only asks you when it is truly unsure.
- **Plain text files you own.** No app, database or account to lose. Any AI, any notes app and any computer can read them, today and in ten years.
- **History wherever you keep it.** Every change is saved and can be undone. GitHub is recommended because Git records each change and AI tools work well with it, but Google Drive, OneDrive, SharePoint and Dropbox keep their own version history too.
- **Starter folders.** The fifteen folders tell your AI where to put things and where to look first. A new folder is added only when a new kind of thing keeps coming up, so the structure grows with you.
- **A list of names.** People get called different things: "Jane", "Jane Doe", "JD". The name list keeps them on one page, so facts about one person never end up in three places.
- **Sources on every fact.** You can always check where something came from, and your AI can tell which version is newer when two sources disagree.
- **Contents pages, not a search engine.** Each folder has its own contents page, and the main one points to them, so your AI reads only what it needs. For hundreds of pages, good contents pages and plain search are enough. There is nothing extra to set up or pay for. You can add smarter search later if your wiki outgrows it.
- **One rulebook for every AI.** `AGENTS.md` holds the rules and `CLAUDE.md` points to it, so there is one copy to keep up to date and you can switch between Claude, Codex and other tools without the wiki changing shape.
- **A shared page format.** Pages follow Google's [Open Knowledge Format](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md), so other tools can read your wiki too.
- **A weekly check, not a daily chore.** Filing happens as you go. Once a week your AI looks for duplicates, broken links and out-of-date facts, then fixes them.

## What you need

![An open wooden toolbox holding a notebook, a pen and badges for Claude and ChatGPT](docs/images/toolbox.jpg)

- **An AI helper that can work with files on your computer**, like Claude desktop with Cowork, Claude Code, Codex or Cursor
- **Python 3.** It is free, and your AI helper can check for it and help you install it
- **Somewhere to keep it:** a private GitHub repository (recommended), Google Drive, OneDrive, SharePoint, Dropbox or just your computer. Git is needed only for GitHub
- **If you like:** Obsidian, to read and browse your wiki as linked pages

## How to start

### 1. Open your AI assistant on your computer

Use an assistant that can create files and run commands on your computer. If it can only chat, switch to a desktop tool listed above. Copy this into the chat.

```text
Set up my memory wiki using https://github.com/remotehumans/wiki-memory-setup
```

**If it gives you a list of folders to create**, paste this instead of making them by hand.

```text
Please do the setup for me. Check what you can access, ask one question at a time and create the folders and files yourself. If you need me to approve something, tell me what it does.
```

### 2. Choose a home for your second brain

Give it a name and a purpose, such as “My Brain, for clients and projects”. Ask the assistant to show you exactly where it will save the files.

- **Trying it out?** Choose a private folder on this computer. Skip to step 4.
- **Already use a cloud drive?** Choose a private, synced folder available offline. Skip to step 4.
- **Using GitHub?** Choose a private repository (your own project folder on GitHub). Continue to step 3.

### 3. Set up GitHub and connect your computer

GitHub keeps an online copy of your files and a history of changes. It calls a project folder a **repository**. Your assistant will create that folder for you.

**A. Create your free account**

1. Open [GitHub sign-up](https://github.com/signup). Already have an account? [Sign in](https://github.com/login) and skip to B.
2. Choose Google, Apple or email. Follow the prompts to choose your username and finish signing up.
3. If GitHub asks you to verify your email, open the email from GitHub and follow its instructions. Enter any verification code on GitHub only.
4. Check that you can see your profile picture or initials on GitHub. Leave that tab open and go back to your assistant.

**B. Let your assistant save files from your computer**

Tell it “I’m signed in. Please connect this computer to GitHub, create my private wiki and show me the link when it’s saved.”

1. If your computer needs connecting, your assistant will show you a one-time code. Open [GitHub device login](https://github.com/login/device).
2. Check the account, enter the code from the setup you just started and select **Continue**. Check the request is for **GitHub CLI**, the tool your assistant uses to save files. If the details match, select **Authorize**.
3. Return to your assistant and say “I’ve approved it. Please check the connection and finish saving my files.”
4. Open the link it gives you. Look for **Private** beside the folder name and a file called **START_HERE.md**. If either is missing, ask the assistant to check before you continue.

**If the code expires, sign-in fails or a terminal window won't accept typing**, return to the chat and paste this.

```text
Check whether GitHub is already connected. If it isn't, start a fresh device sign-in and show me the link and code here. Don't ask me to type in a terminal. After I approve, verify the account and show me the private repository where you saved my wiki.
```

Check that GitHub shows **Private** before adding personal information.

### 4. Check that a note survives a new chat

Try this fictional example.

```text
Add this to my wiki. Sam Example and I discussed a workshop at the winter meetup. I promised to send Sam a sample agenda. Show me the saved page and tell me whether it has synced.
```

Open a fresh chat with access to the same folder. Ask “What did I promise Sam Example? Show me the source.” Look for **a sample agenda** and open the linked page. If the answer is missing, check the folder and whether the file was saved. For GitHub, check the page online too. Your desktop copy can be out of date.

### 5. Connect another app or phone if you want to

**Using Claude with GitHub?** Your computer can now save files. Claude still needs permission to see them in a project.

1. Open or create a project in Claude. Next to **Project knowledge**, click **+**, then **GitHub**. Sign in if asked.
2. Paste the link to your private folder from step 3. If it appears, go to point 4.
3. **Signed in but the folder is missing?** Follow Claude’s GitHub app link or open [Claude on GitHub](https://github.com/apps/claude). Choose **Install** or **Configure**, choose your account, then **Only select repositories**. Select your wiki and save. If your company manages access, request approval. Return to Claude and try the link again.
4. Select the pages you want Claude to read, including Sam’s page. Check they appear in your project. Use **Sync** after changes to bring in the latest copy.

On your phone, open the same project and repeat the Sam question. Reading and saving are different. To test saving, ask the phone assistant to add “Sam prefers Tuesday” and check the actual file from your computer. If it hasn't changed, use the desktop assistant for updates until you have a working write connection.

### 6. Make it yours

Ask your assistant to remove the fictional test entry. Then try the [reverse interview](https://nodeunlock.notion.site/AI-101-with-Swiipr-19-November-2026-41d00db79f2281fab4ead3c50e07c452#41d00db79f2281049406de42e63c02e5) adapted for your first profile.

```text
I want you to do a reverse interview. Ask me one question at a time. Each question should build on the last one. Ask me up to 10 questions. The goal is to understand who I am, what I do, my business, my responsibilities and what I'm trying to achieve personally and professionally.
```

Ask for a summary, correct it and say “Save the agreed profile to my wiki and show me where it lives.” Ask about follow-up reminders if you want them. Once a week, say “Check my wiki”.

### Optional manual installation

If your helper cannot use the link, copy the skill into its skills folder yourself, then restart it:

```bash
git clone https://github.com/remotehumans/wiki-memory-setup.git ~/.claude/skills/wiki-memory-setup
```

For Codex, use `~/.codex/skills/wiki-memory-setup` in place of `~/.claude/skills/wiki-memory-setup`.

**Already have a wiki from an earlier version?** Say: *"Upgrade my memory wiki."* Your AI adds the person template, contents pages and follow-up rules without changing your pages.

## What it costs

- **Your AI helper:** the plan you already pay for
- **Everything else:** free. The wiki is plain files on your computer.
- **Your time:** about ten minutes to set up

## Why it works

![An oil painting of a quiet study lined with box files, a woman at the desk cut out as a silhouette of typewriter letters, writing in a ledger](docs/images/remembers.jpg)

Every new chat with an AI starts from nothing. You explain your business, your clients and what you decided last time, again and again. A wiki gives your AI a memory that lasts. It reads what it already knows before it answers, and it adds what it learns as you go. Every week the wiki knows a little more about your world, and you never had to sort a single note.

## What it will not do

- It will not save small talk. Only things worth knowing next month.
- It will not make things up. Every fact on a page says where it came from.
- It will not ask you to sort or approve every note. It asks only when it is truly unsure.
- It will not connect to your email or calendar unless you ask it to.
- It will not put your wiki in a public place. It stays where you choose: your computer, a private GitHub repository or your own cloud drive.

## Questions

**Do I need to know how to code?** No. Your AI helper runs the commands. You talk to it in plain English.

**Which AI helpers work?** Any that can read files and run commands: Claude desktop with Cowork, Claude Code, Codex, Cursor, Gemini CLI and others.

**Can I use it in ChatGPT or Claude.ai?** Yes, for questions. Connect the GitHub repository or cloud folder that holds your wiki, and those apps can answer from it. Most connectors only read, so new notes are filed by a helper that can write files.

**Can it remind me to follow up with people?** Yes, if you want it to. During setup your AI asks whether you want reminders, and whether you want just a list of names or draft messages too. It never sends anything for you.

**Is my data private?** Yes. Your wiki is a folder you control, on your computer, a private GitHub repository or your own cloud drive.

**Can my team share one wiki?** Yes. Put it in a private GitHub repository and give each person's AI helper a copy. Git keeps everyone's changes in step.

**What if the AI files something wrong?** Tell it, and it fixes the page. Every change is saved, so you can also go back to an earlier version.

**Does it work with Obsidian?** Yes. The wiki is a folder of Markdown files with links, which is what Obsidian reads.

## What is inside

| File or folder | What it holds |
|---|---|
| `SKILL.md` | The steps your AI helper follows to add, ask and check |
| `references/` | The method: Karpathy's pattern, the page format, the daily workflows, storage and connector choices, follow-up reminders and how to run it for a client |
| `scripts/init_llm_wiki.py` | Makes a new wiki with all its folders, or upgrades an older one |
| `scripts/validate_llm_wiki.py` | Checks every page is well formed and every link works |
| `scripts/wiki_status.py` | A quick health report: pages, open questions and last change |
| `docs/` | The pictures in this guide. `python3 docs/make_diagrams.py` rebuilds the diagrams |

## Licence

Free to use and adapt for your own business, with credit to [Remote Humans](https://www.remotehumans.ai/). You may not sell the skill or a version of it. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/); the full text is in `LICENSE`.
