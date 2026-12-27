![Wave Studio Lite for Windows and Apple Silicon](assets/wave-studio-lite.png)

# Wave Studio 3.0.1 Lite

Turn interviews, meetings, and podcasts into searchable transcripts with speaker names and timestamps. Jump from a line of text to the original audio, fix a word or a speaker label, then generate a summary. Wave processes your recordings on your computer.

**[Read the illustrated user guide →](GUIDE.md)** · [First recording](GUIDE.md#your-first-recording) · [Fix speaker mix-ups](GUIDE.md#check-who-said-what) · [Handle overlapping voices](GUIDE.md#when-two-people-talk-at-once)

## Download

| Platform | Requirements | Download |
| --- | --- | --- |
| **Windows** | Windows 10 or 11 · x64 · Edge WebView2 | **[Windows installer · 142 MB](https://github.com/syick22/Wave-Studio-Releases/releases/download/v3.0.1/WaveStudio-3.0.1-Lite-Setup.exe)** |
| **Mac Preview** | Apple Silicon M1 or later · macOS 14+ | **[Mac app · 136 MB](https://github.com/syick22/Wave-Studio-Releases/releases/download/v3.0.1/WaveStudio-3.0.1-Lite-AppleSilicon.zip)** |

[Installation guide and checksums](INSTALL.md) · [Release notes](https://github.com/syick22/Wave-Studio-Releases/releases/tag/v3.0.1) · [All releases](https://github.com/syick22/Wave-Studio-Releases/releases)

**Choose one download.** Lite downloads models when you first use a feature and keeps them for future recordings. The sizes above exclude models and optional acceleration libraries.

### Install

- **Windows** — Run the EXE. To update, close Wave and choose your existing installation folder. You can use the CPU or enable CUDA on a compatible NVIDIA GPU. CUDA may download up to 2.22 GB on a new installation.
- **Mac Preview** — Open the ZIP in Finder and drag **Wave Studio.app** to **Applications**. The package passed static checks. Testing on a physical Mac is still pending.

### Try your first recording

> **Choose your output language first.** Transcripts and summaries default to Russian, even when the interface is in English. In **Settings → Export**, set **Transcript** and **Summary** to **Original language** or **English**, then click **Save**.

1. **Add a file.** Open a project and click **Add files**. Choose a short audio or video recording.
2. **Transcribe.** Leave the speech engine on **Automatic** and click **Transcribe**. Wave can use Whisper or GigaAM v3. When speakers have independent audio tracks, Wave can process them separately and align their turns by time.
3. **Review the conversation.** Select a recording in **Queue** and open **Result → Transcript editor**. Play a clip to check a speaker’s name or correct a line. Changes carry over to other projects that use the same recording.
4. **Read the summary.** If you enabled **Options → Conversation summary**, Wave generates summaries after it finishes transcribing the queue. Select the recording and choose **Result → Open summary**.

| Export | Use it to |
| --- | --- |
| **TXT** | Read or edit the transcript |
| **SRT** | Add timed subtitles to a video |
| **JSON** | Reopen the recording’s speaker labels and timestamps in Wave |

> **Private downloads** require a GitHub account with access to this repository. The automatic *Source code* archives contain the release page and documentation. Choose the WaveStudio EXE or ZIP above to install the app.
