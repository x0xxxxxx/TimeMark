# TimeMark

**[Try it online](https://x0xxxxxx.github.io/TimeMark/) · [Get the standalone HTML file](https://github.com/x0xxxxxx/TimeMark/releases/download/v0.2.0/TimeMark.html) · [中文](README.md) · [Report an issue](https://github.com/x0xxxxxx/TimeMark/issues)**

“Add a little wing noise as the birds fly past.” Which birds? Press **M** while watching a cut and TimeMark puts the exact playback time next to your note. When you finish, send a small review file to the editor. They can jump to each note and check it off.

![Video review with three markers on the timeline and three timestamped notes](review.jpg)

## Who is it for?

| If you’re… | Use TimeMark to… |
| --- | --- |
| A client reviewing a rough cut | Point out the exact shot with the old packaging or a misspelled product name. |
| An editor checking an export | Log a flash frame, a rough transition or a line of dialogue buried under music. |
| A producer watching an interview | Mark a quote for a short clip and record why it matters. |
| A teacher or subtitle reviewer | Flag a missing step in a screen recording or a term that needs correcting. |

## Try a review

The interface is in Simplified Chinese. You can write notes in any language.

1. **Open a video.** Drop a local file onto the page or click **选择视频**. Click **试用示例** for a 20-second animated demo.
2. **Make a note.** Press **M** or click **标记**. Playback pauses and the note field opens at the current timestamp. Press **Enter** to save. If playback was running, it resumes.
3. **Hand off the review.** Click **导出意见文件** and send the downloaded <code>.timemark.json</code> file to the editor. It contains timestamps, comments, completion flags, video metadata and a digest of small samples. It contains no footage.
4. **Review the changes.** Open the same cut, choose **导入意见**, select the file, then click **确认导入**. Click any timestamp to jump back. Check off edits and click **只看待办** to see only open items.

![Check the cut and preview how many notes will be added](import.jpg)

Existing notes stay in place. Identical timestamps and text are merged. Changed wording creates a separate entry. To send progress back, export again. When importing, the recipient can opt into updating the completion flags of matching notes. Local flags are kept by default.

The app compares file size, duration and a digest of samples from the start, middle and end. Check the timeline yourself if a warning appears. A timestamp past the end cancels the entire import. The import limit is 16 MB and the list limit is 5,000 notes.

**复制全部** copies all notes and **导出 TXT** downloads plain text. Earlier TimeMark TXT exports can also be imported after checking the cut.

Here’s an example of what the editor receives, translated into English.

```text
Dusk Valley · Review notes

[00:00:02.400] [Done] Hold the opening shot for another half second.
[00:00:07.800] Add a little wing noise as the birds fly past.
[00:00:16.200] Start the fade here. Keep the ambient sound under the end card.
```

Review the same cut as your editor. Timestamps measure elapsed time from the start of the file in hours, minutes, seconds and milliseconds. The exported text is plain text. Only the markers inside TimeMark are clickable.

## Keyboard controls

| Key | Action |
| --- | --- |
| Space | Play or pause |
| M | Pause and mark this moment |
| Enter | Save and restore the previous playback state |
| Shift + Enter | Insert a line break |
| Esc | Cancel editing |
| Left / Right | Seek backward or forward five seconds |

## Offline use and privacy

Download [TimeMark.html](https://github.com/x0xxxxxx/TimeMark/releases/download/v0.2.0/TimeMark.html) and open it in your browser. The app and the demo fit in a single file. No account, dependencies or build step are required.

Video stays on your device. TimeMark keeps notes in local browser storage, keyed by filename, file size and modification time. Reopen the same video on the same page in the same browser to restore notes. Private browsing, clearing site data or moving the offline page may prevent recovery. Demo notes are temporary.

Export important notes before leaving. The export includes the filename. Sharing a page link alone shares neither the video nor the notes.

## Playback

For a review copy, try **MP4 with H.264 video and AAC audio**. Playback depends on your browser, operating system and codecs. TimeMark does not transcode media.

In our v0.1.0 Windows tests with 18 four-second clips, both Chrome 158 and Edge 159 played H.264/AAC in MP4, M4V, MOV and MKV, AV1/AAC in MP4 and VP8 or VP9 with Opus in WebM. HEVC playback and AC-3 audio varied by browser. Neither played our ProRes 422 MOV, AVI, WMV, MPEG-TS or FLV samples. These checks covered motion, audio signal, saving a note and seeking back. We also spot-checked v0.2.0 on both browsers with a 4K60 clip and synthetic two-hour 1080p and 4K files (H.264/AAC). Marking, seeking, export and reload passed at the beginning, middle and end. Continuous two-hour playback was not tested.

## Contributing

Open [index.html](index.html) to work on the app. Check the demo and a local clip after changes, including marking, seeking, copying, exporting and restoring saved notes. Pull requests and [bug reports](https://github.com/x0xxxxxx/TimeMark/issues/new) are welcome. Please include the operating system, browser version, codecs and steps to reproduce. Keep private client details and unreleased footage out of public issues.

[MIT License](LICENSE) · v0.2.0 preview
