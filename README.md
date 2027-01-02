English · [简体中文](README.zh-CN.md)

[![MindCraft · Switch AI tools. Keep the context. Bring selected chat history, files and next steps to a new AI or a teammate.](docs/cover-en.png)](https://jerrycuz.github.io/MindCraft-Mac/)

**Move your chat history to another AI without starting over.** Pick a whole imported conversation or just the messages that matter, including the one where the plan changed. Add your files and a short note about what to do next. MindCraft makes one ZIP on your Mac.

A teammate can unzip it and open `READ_ME.html` in a browser. A local AI agent with access to MindCraft can verify the ZIP first, then follow `FOR_AGENT/HANDOFF.md`. Both can check the same messages and files.

**[Watch Claude → Codex in 44 seconds](https://jerrycuz.github.io/MindCraft-Mac/#handoff)** · [Read the three messages from the demo](https://jerrycuz.github.io/MindCraft-Mac/month-en/READ_ME.html) · [Move your own chat](#move-your-own-chat)

**[Download MindCraft for Mac](https://github.com/JerryCuZ/MindCraft-Mac/releases/download/v0.1-preview.2/MindCraft-macOS-arm64.zip)** · Free · Apple silicon only · 0.1 preview (253) · 15.4 MB · No sign-in

**Your Mac may block the first launch.** This preview has no Apple Developer ID signature or notarization. Gatekeeper blocked the download by default on our test Mac.

Planning a trip instead? [Watch the 40-second demo](https://jerrycuz.github.io/MindCraft-Mac/#watch) or [open the travel handoff](https://jerrycuz.github.io/MindCraft-Mac/trip-en/READ_ME.html).

Prefer to explore offline? [Download the gallery and bookmark examples](https://github.com/JerryCuZ/MindCraft-Mac/raw/refs/heads/main/MindCraft-examples.zip), unzip them and open `START.html`. This collection is for browsing. No app needed.

**Just received a handoff?** No installation needed. If you trust the sender, extract the entire ZIP and open `READ_ME.html` in your browser.

## Install on a Mac

Already have MindCraft? Keep your current copy. If you update, save your work and quit the old version first. Run only one copy at a time. macOS may ask you to confirm permissions again.

1. Choose **Download MindCraft for Mac** above. In Downloads, double-click `MindCraft-macOS-arm64.zip` to unzip it. The green **Code** button downloads repository files.
2. Drag **MindCraft** into **Applications** and double-click it there. If it opens, you’re ready for your first handoff.

If the only warning says **Apple could not verify “MindCraft” is free of malware**, click **Done**. Stop if macOS reports damage, says the app will harm your Mac or detects malware.

Only consider [an exception for MindCraft](https://support.apple.com/en-us/102445) if you trust this build and have verified that your download from `JerryCuZ/MindCraft-Mac` is intact. In **System Settings → Privacy & Security → Security**, choose **Open Anyway** next to MindCraft. Check that the second prompt still names MindCraft before you confirm. Your Mac may ask you to authenticate.

**Can’t find Open Anyway?** [The button appears for about an hour](https://support.apple.com/guide/mac-help/mh40617/mac). If you’ve waited longer, double-click the same app again and return to Settings. If the button is still missing or you’re unsure, stop here and try the offline examples.

<details>
<summary>Check the download and macOS version</summary>

[Download the checksum](https://github.com/JerryCuZ/MindCraft-Mac/releases/download/v0.1-preview.2/SHA256SUMS.txt) · `MindCraft-macOS-arm64.zip`

SHA-256 `080eae02629113c628f156d2b404f724a80ace2be4067af46bb8a294095407ad`

To compare the file, type `shasum -a 256` and a space in Terminal, drag in the original ZIP and press Return. Stop if any of the 64 characters differ. A match checks the file’s contents. It can’t establish that the app is safe.

We tested build 253 on an Apple silicon Mac running macOS 27.2.1 with an existing MindCraft installation. After allowing this download, we saved a travel handoff, quit and reopened the app without another warning, then read the saved ZIP. We haven’t tested a clean install, a second Mac or the listed minimum of macOS 11.3.

</details>

## Make your first handoff in the app

1. In a blank draft, choose **Explore an example → Travel planning**. Already working on a draft? Use the **Help** menu. The example opens in its own window without needing your files or chat history.
2. Choose **Next: choose what to share**. You’ll see 6 files and 7 records selected. The `private` folder stays unchecked. Choose **Continue to instructions** to read the prepared note.
3. Click **Create handoff ZIP**, then **Preview handoff** to see what the recipient will get. Click **Save ZIP** when you’re ready. The file stays on your Mac until you share it.

To revisit your copy, choose **Open materials → Saved handoffs → View handoff**.

[Releases](https://github.com/JerryCuZ/MindCraft-Mac/releases) · [Free use terms](LICENSE.md) · [Third-party notices](THIRD_PARTY.md)

## Move your own chat

The Claude chat is called *Monthly report exports in CSV and PDF*. The most important part is a message halfway through.

> Skip PDF for now and give me one sentence on CSV only, since Finance needs to edit the numbers.

1. **Find the chat.** Open it in Claude Desktop. In MindCraft, choose **Add a conversation → Claude**. With permission, MindCraft can match the open chat’s title. Search for “Monthly report”, check the result and choose **Add conversation**.
2. **Pick the messages.** Select the original request, Claude’s first reply and the correction. The handoff note can be as short as “Write one acceptance criterion for the monthly report export based on the latest decision. Explain why.” Create and save the ZIP.
3. **Continue in Codex.** Give the ZIP to a new session with access to MindCraft on your Mac. Ask it to verify the ZIP with MindCraft first, then follow the note. In the demo, Codex keeps CSV, defers PDF and explains why Finance needs an editable file.

You can also choose Codex or DeepSeek in **Add a conversation**, or use **Paste text** for an excerpt from another tool. Add any files you need separately.

Check the preview for gaps or excerpts before sharing. Only the messages and files you select travel with your note. Your draft stays on your Mac. The handoff gives the new chat context without syncing your accounts.

![One ZIP with a reading page for people and a guide for AI assistants.](brand/handoff.svg)

**Moving to a chat that can’t open ZIPs?** Choose **Use in a chat AI** in the package preview. Upload the text copy and attach any files it lists separately.

## Someone sent you a handoff?

**In a browser** · If you trust the sender, extract the ZIP and open `READ_ME.html`. Click a filename to see the original. Keep the folder together so the links work.

**In MindCraft** · Choose **Open materials → Choose files or folders**, select the original ZIP, then click **Read, reply or extract**. You can read it without creating a work folder.

**Handing it back?** Attach the updated file. Lead with the result, keep the limits clear and say what still needs a decision. If you write in two languages, read each version on its own. Could the next shift act on it?

<details>
<summary>See an example from a gallery’s Friday shift</summary>

The gallery had seven panels ready for review. Then the next shift sent an update.

> Six panels are ready for internal review, down from seven. We set aside one more A-2. Only the team on duty can review them, Friday at 09:40 in Room S. No publication or installation. Monday storage in Room P was turned down. No need to find another room.

Here’s the updated list.

| Panel | Total | Now set aside | Ready for review |
| --- | ---: | ---: | ---: |
| A-02 | 7 | 2 | 5 |
| A-2 | 3 | 2 | 1 |
| A-08 | 2 | 0 | Out |

**Why six?** Five A-02 panels plus one A-2. The table already accounts for the extra sample.

</details>

## Try a handoff with a local AI agent

- [Gallery reply](https://github.com/JerryCuZ/MindCraft-Mac/raw/refs/heads/main/examples/Gallery-return.zip) — This ZIP alone answers the question below.
- [Previous shift’s handoff](https://github.com/JerryCuZ/MindCraft-Mac/raw/refs/heads/main/examples/Gallery.zip) — Compare it with the reply to see which row changed.
- [Bookmark inventory](https://github.com/JerryCuZ/MindCraft-Mac/raw/refs/heads/main/examples/%E4%B9%A6%E7%AD%BE.zip) — Try a count with a handoff in Chinese.

If your assistant can run local commands on a Mac with MindCraft installed, give it the handoff ZIP and ask a question like this.

> Use MindCraft to verify the ZIP before you read it. In a few lines, tell the Friday team how many panels they can review, how you counted them and what’s still off limits.

After verification, the assistant can follow `FOR_AGENT/HANDOFF.md`. It doesn’t need a plugin or screen access for this. Verification checks the files. It can’t tell you who sent them.

## Need help?

**[Report security or privacy problems privately](https://github.com/JerryCuZ/MindCraft-Mac/security/advisories/new).** If something you left unchecked appears in the ZIP, stop sharing it. [What to include](SECURITY.md)

For help using MindCraft, [open a public issue](https://github.com/JerryCuZ/MindCraft-Mac/issues/new/choose) in English or Chinese. Use a made-up example and leave out real files, conversations and logs.

<details>
<summary>Check the offline examples download</summary>

`MindCraft-examples.zip` · 64,047 bytes

SHA-256 `427bb792b131b4a6ad13be99a7e4a18369caeea4173e82c23559a11a906e8d8c`

</details>
