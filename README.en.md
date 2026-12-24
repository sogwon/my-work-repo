# Personal Work Repository Guide

[한국어](README.md) | English

* Last updated: 2026-12-25

This guide lets you keep your work journal, to-dos, meeting notes, and project material in one folder just by talking to an AI agent. You don't need to be a developer.

An AI agent is an AI program that can read and write files on your computer. The steps below use Codex, which is part of the ChatGPT desktop app. If you use Claude, see also [Using Claude](#using-claude).

Paste an email or a chat conversation, and the AI agent shows you a draft journal entry. Once you approve it, the agent records it by date and collects your to-dos in a separate list. Later you can ask things like "What were the terms of that contract?"

You can start without a GitHub account, but connecting one has these benefits. GitHub is a service that stores your files and their change history online, and a free account is enough.

* **Automatic backup:** The AI agent backs up whenever it finishes a task, so your records survive if your computer breaks.
* **Undo:** The history shows what changed and when, so you can bring back something you changed or deleted by mistake.
* **Several computers:** You can continue with the same records at work and at home.

You can connect it at the start or at any time later. Tell the AI agent `I want to back up to GitHub`, and it will help you set it up. Always use a private repository so that your work records are not public.

## What you need

* A paid AI agent plan: [ChatGPT](https://chatgpt.com/pricing) Plus or higher, or [Claude](https://claude.com/pricing) Pro or higher
* A free [GitHub](https://github.com/signup) account

## Get started

1. **Install the app.** Install the [ChatGPT desktop app](https://chatgpt.com/download/) and sign in.
2. **Create a folder.** Create a new folder inside your Documents folder. Any name is fine, for example `My Work`.
3. **Connect the folder in the app.** Choose **Codex** in the app's product selector. In **Projects**, create a new project and add the folder from step 2. To add the folder later, open the project's menu and select **Edit project** → **Add folder**. Then start a new chat in that project.
4. **Copy and send the sentence below.** The AI agent downloads the guide and does the work.

   ```
   Download https://raw.githubusercontent.com/sogwon/my-work-repo/main/GUIDE.en.md into this folder as GUIDE.md, exactly as it is, and set up my work repository by following that guide.
   ```

The AI agent asks for a repository name, your name, your company, and your role. Once you answer, it creates all the files you need. If a window asks whether it may download or create files, check what it says and allow it.

<!-- Screenshot placeholder: step 3 (choosing Codex and adding the folder) -->

## Try this on the first day

In the same project, try saying:

* `Start today's journal`
* Paste an email you received today and add `Draft a journal entry`
* `What is left to do?`

## Write the journal from Gmail and Google Calendar

Instead of pasting text, you can have the AI agent read your mail and calendar and draft the journal. This is optional.

1. **Connect.** In the app's **Plugins** tab, find Gmail and Google Calendar, install them with the **+** button, and sign in with your Google account. You only do this once. Start a new chat after installing.
2. **Send `Write my journal`.** The agent reads the mail and events since your last journal entry, up to 7 days.
3. **Check the drafts.** Answer with something like `Leave out number 2 and add the rest`. Nothing is written to the journal until you approve it.

The agent is instructed not to send or delete mail and not to change your calendar. Your company's administrator may have blocked this connection, so check first whether you may connect your work account.

## If you don't like the result

Say something like "You don't need to record things like this." The AI agent writes it down as a rule and follows it from then on.

## FAQ

**What do I do the next day?**
Choose **Codex** in the app, start a new chat in the same project, and talk to it. You don't need to download the guide again. Don't delete the `GUIDE.md` file in your folder, because the AI agent reads it again later.

**Where is my information stored?**
In the folder on your computer. To answer you, though, the AI agent sends what you type and the content of the files it reads to the company that runs the AI service: OpenAI for Codex, Anthropic for Claude. Check your company's rules on using AI before you add company material.

**How do I back up?**
Copy the whole folder to an external drive or a cloud drive once a week. If you connected GitHub, the AI agent backs up for you and you don't need to copy anything.

**What are the company guideline links?**
The guide includes one company's public guidelines as an example of document writing rules and collaboration guidelines. The originals are in Korean. The AI agent asks whether you want to use them when they become relevant, and you can use your own company's guidelines or none at all.

## Using Claude

The sentences you type and the way you use it are the same. Only the app screens differ.

* **Install the app:** Install the [Claude desktop app](https://claude.com/download) and sign in.
* **Connect the folder:** Click the **Code** tab. In the environment menu near the message box, select the first entry under **Local**. Then click the folder button beside it, select **Open folder…**, and choose your folder.
* **Connect Gmail and Google Calendar:** Click the **+** button next to the message box, select **Add connectors** or **Connectors** → **Browse connectors**, and connect Gmail and Google Calendar.
* **The next day:** Open the same folder in the **Code** tab and talk to it.

## Using another AI agent

Any AI agent that can read and write files in a folder, such as Codex CLI or Claude Code CLI, works too. Start it in a new folder and send the same sentence. It does not work in an ordinary chat window that can't edit files.

## License

[MIT](LICENSE)
