# Install Wave Studio 3.0.1 Lite

[Choose a download](README.md) · [Release files](https://github.com/syick22/Wave-Studio-Releases/releases/tag/v3.0.1) · [Verify your download](#verify-your-download) · [Illustrated user guide](GUIDE.md)

## Windows 10 or 11 · x64

1. Download **WaveStudio-3.0.1-Lite-Setup.exe**. The interface requires Microsoft Edge WebView2 Runtime. The installer recommends keeping 16 GB of disk space free.
2. For a new installation, choose an empty local folder. To update, close Wave and select the existing installation folder. An in-place update keeps your models, library, and speaker profiles.
3. Choose CPU processing or enable CUDA for a compatible NVIDIA GPU. On a new system, CUDA may download up to 2.22 GB of libraries. You can complete a CPU-only installation offline.
4. Finish the installation and open Wave Studio. Connect to the internet for the first run so Wave can download any missing models.

The Windows installer has no Authenticode signature. Lite downloads the components it needs, so you can skip the separate **Wave-ASR.zip** and **Wave-NVIDIA.zip** archives.

## Mac Preview · Apple Silicon

This preview targets Macs with an M1 or later chip running macOS 14 Sonoma or later. Intel Macs are unsupported.

1. Download **WaveStudio-3.0.1-Lite-AppleSilicon.zip**. If you transfer it from Windows, copy the ZIP to the Mac before extracting it.
2. Double-click the ZIP in Finder and drag **Wave Studio.app** to **Applications**. Keep the entire app bundle intact.
3. Open Wave Studio. Press **Command + comma** to open Settings. The app includes its own runtime, so you can skip installing Python and Homebrew.

The Mac build passed static package checks. Testing on physical Apple hardware is still pending. The app has an ad hoc signature and lacks an Apple Developer ID signature and notarization. If macOS reports damage or malware, stop and verify the original ZIP before proceeding.

If Wave fails to open, press **Shift + Command + G** in Finder, enter `~/Library/Logs/Wave Studio/`, and look for `startup.log`.

## Choose your languages

Click the gear icon to open **Settings**. The interface, transcript, and summary have separate language choices.

| To change | Go to | Choose |
| --- | --- | --- |
| Menus and buttons | **General → Interface language** | **English** or **Russian** |
| Transcript | **Export → Transcript** | **Original language** to keep the speaker’s language, or a specific language such as **English** |
| Summary | **Export → Summary** | **Original language** or your preferred language |

**Transcript** and **Summary** both default to Russian. Click **Save** after changing them. Keep **JSON** enabled to reopen the recording in Wave, review speaker names, and update summaries.

## Try a short recording

Open a project and click **Add files**. Select one or two minutes of audio or video. Under **Options**, check **Speaker count** and turn on **Conversation summary** if you want a summary. Click **Transcribe**.

- **Automatic engine selection.** Start with **Automatic** if you are unsure of the language. On a fresh system, Whisper Turbo may need about 1.62 GB. Russian speech may require another 225 MB for GigaAM v3. Other features can download additional models.
- **Smallest test for Russian speech.** Choose GigaAM v3, one speaker, and **Original language** for the transcript. Disable word and voice review, speaker names, video analysis, the dictionary, multilingual input, speech coherence checks, and summaries. If the first pass succeeds, only GigaAM is needed.
- **Full review.** Try a two-speaker recording with automatic engine selection and summaries enabled. Confirm the names, edit one line in **Result → Transcript editor**, save, and reopen the project. Once the queue is transcribed, check **Result → Open summary**.

If a model download stops, reconnect and retry the task. Wave stores downloaded models locally for later use.

## Verify your download

Run the command for your platform in the folder containing the downloaded file. Compare the SHA-256 value with the table or the matching `.sha256` file on the release page. If the values differ, discard the download and get a fresh copy from the [official release](https://github.com/syick22/Wave-Studio-Releases/releases/tag/v3.0.1).

**Windows · PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\WaveStudio-3.0.1-Lite-Setup.exe
```

**Mac · Terminal**

```sh
shasum -a 256 WaveStudio-3.0.1-Lite-AppleSilicon.zip
```

| File | SHA-256 |
| --- | --- |
| Windows EXE | `462d8065328b1de4cd952b63c443e419a79c9a22cc80d23c4f64cb1859844be0` |
| Mac ZIP | `ba7b65e421c21e7bf376e4e4d24f6e7dd9cfdb8d8c81436ace35d7d734e440ab` |

## Reporting an issue

Include the Wave version, computer model, operating system version, and the last action before the issue. Remove personal names, recording titles, and file paths from any log excerpts you share.
