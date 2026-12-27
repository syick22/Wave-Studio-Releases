# Using Wave Studio

[Download](README.md#download) · [Install](INSTALL.md) · [First recording](#your-first-recording) · [Review](#check-who-said-what) · [Overlapping voices](#when-two-people-talk-at-once) · [Exports](#save-and-use-the-result) · [Troubleshooting](#troubleshooting)

Start with a short interview. By the end of this guide, you’ll have a transcript you can check against the recording, a subtitle file, and a summary you can update after correcting a name.

This guide uses the English controls in **Wave Studio 3.0.1 Lite**. The screenshots and example come from Windows. **Mac Preview** targets Apple silicon and still needs testing on a physical Mac.

## Your first recording

> [!IMPORTANT]
> **Choose the output language before you start.** The transcript and summary both default to Russian, even when the interface is in English.

1. Open **Settings** using the gear icon. On Mac you can also press <kbd>⌘</kbd> + <kbd>,</kbd>.
2. Under **Export**, set **Transcript** to **Original language**. This keeps the spoken words aligned with their timestamps for editing. Choose **Summary → English** if you want English notes.
3. Leave **TXT**, **SRT**, and **JSON** checked. Wave uses JSON for the editor, speaker names, library, and summaries. Click **Save**.

<img src="assets/export-settings.png" alt="Wave Export settings with the original spoken language, an English summary and all three file formats selected" width="500">

*Optional. In Custom summary instructions, try “List decisions, open questions, and next steps. Only name an owner or a deadline if someone mentioned it in the recording.”*

4. In **Studio**, click **Add files** and choose a short recording. Keep the original audio or video available for playback.
5. Open **Options**. Set **Speaker count** to **2** for a two-person interview, or **Auto** if you’re unsure. Turn on **Speaker names** and **Conversation summary** for this walkthrough.
6. Click **Transcribe**. Lite downloads missing models on first use and reuses them later. If you’re choosing a speech engine, start with **Settings → Speech → Speech recognition → Automatic**.
7. If Wave asks for names, play a few voice samples for each speaker. Enter the names you recognize and choose **Apply names**. Leave an uncertain name blank to keep a numbered label.

**What to expect.** Wave finishes transcribing the queue before it starts automatic summaries. A finished transcript can already be available while its summary is waiting.

## Check who said what

Select the completed recording in **Queue**, then open **Result**. Choose **Flagged lines** for a shorter review or **Transcript editor** to see the entire conversation.

In the editor, select **All** and search for a word or a line number such as `#7`. Play **Full line** for context or **Clip** for a short passage. On Windows, hold <kbd>Ctrl</kbd> and click a word to hear it.

| What you hear | What to do |
| --- | --- |
| The words and speaker are right | Click **Approve** to move on. |
| A word sounds right but is spelled wrong | Edit **Transcript**, then click **Apply**. |
| The entire line belongs to someone else | Choose the correct **Speaker** and click **Apply**. |
| The first word of the next speaker’s reply ended up on this line | Listen to both lines. Select the misplaced words, right-click, choose **Move to** with the correct name, and check the preview. |
| You need another listen | Choose **Defer** and return to **Later**. |

**Click Save before closing the editor.** For word-level actions, select the original timed words before rewriting the line. If you’re working on a translation, those word boundaries may be unavailable.

## When two people talk at once

In a test conversation, one speaker discussed ticket prices while the other quietly said “uh-huh.” The transcript from the mixed audio looked perfectly readable. It missed the reply.

![Two audio tracks from 00:44 to 00:52. Speaker 2 continues speaking while Speaker 1 replies from 00:47.46 to 00:47.82.](assets/overlapping-voices.png)

*Eight seconds of synthetic Russian speech. The English labels describe the audio. The highlighted 0.36 seconds are Wave’s estimated boundaries for the reply.*

With the same mix plus two synchronized, isolated tracks, Wave found both voices. It spelled the Russian acknowledgment **Уго** instead of **Угу**. Searching for `#7` brought up the exact line to fix.

![Windows transcript editor with line 7 selected and the short reply ready to correct](assets/transcript-editor.png)

**If you can hear both speakers**, keep the main sentence intact. Select the timed words around the interruption, right-click, and choose **Review overlap…**. Listen to **Mix** and, when available, **Track**. Check the first speaker’s text, choose the second speaker, and enter their reply. Set **From** and **To** in seconds from the start of the selection. Click **Apply**, confirm the preview, and **Save**.

**If you only need to flag the audio**, select the affected words and choose **Overlap**. This marks the interval for exclusion from training samples. It keeps the transcript and does not create a second line. Other tools need to honor the mark when selecting samples.

> [!TIP]
> If you record interviews, keep the full mix and the synchronized track for each microphone together. Wave checks whether the tracks contain distinct voices before using them separately. You can still transcribe a single mixed recording.

## Save and use the result

Select the recording again and open **Result**. The format buttons open files Wave has already written.

| File | Best for | What happened to line 7 |
| --- | --- | --- |
| **TXT** | Reading, quoting, or drafting an article | The short reply reads together with the same speaker’s next sentence. |
| **SRT** | Importing captions into a video editor | The reply has its own cue from `00:00:47,460` to `00:00:47,820`. |
| **JSON** | Reopening the transcript in Wave or using timestamps in another project | The two speakers’ intervals overlap. Both lines retain their own start and end times. |

In this example, saving one correction updated all three files. All 17 lines kept their speaker labels and timestamps. For a quote, listen to the question as well as the answer. A brief acknowledgment can easily be mistaken for a statement by the guest.

### Keep the summary current

- **Open summary** reads the existing notes.
- **Create summary** generates notes for a finished transcript.
- **Update summary** regenerates notes after an edit. If Wave marks the previous copy as outdated, check names and save your edits first.

### Switch projects without losing your place

Finish the active job, save your edits, and close the editor. Open **Projects**, enter a name, and click **Create** for a fresh queue. Return to the earlier project when you’re ready to continue.

Projects remember their queues and settings. **Edits are shared when two projects point to the same result.** Keep a separate backup if you need an independent version. Removing a queue entry leaves the files in place. **Delete with files** can permanently remove the listed results.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| **Result** is empty | Select a completed recording in **Queue**. If you kept its Wave JSON, use **Open JSON** to reopen it. |
| A transcript exists but the summary is missing | Check whether the rest of the queue is still running. Once it finishes, select the recording and look for **Create summary**. |
| You stopped a batch and want to finish it | Choose **Resume** for pending work. **Restart…** offers to run the entire queue again. |
| Playback asks for the source | Use **Source…** to locate the original recording. The JSON stores references and text, so keep the media too. |
| A model download stopped | Reconnect and retry the task. See the [installation guide](INSTALL.md) for first-run downloads and platform requirements. |

Before sharing a result, check it for names, private speech, and local file paths. For a bug report, include the app version, platform, and steps to reproduce it. A short synthetic example is ideal.

[Back to downloads](README.md#download)
