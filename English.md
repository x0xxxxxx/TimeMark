# TimeMark

**[Try it online](https://x0xxxxxx.github.io/TimeMark/) · [Get the standalone HTML file](https://github.com/x0xxxxxx/TimeMark/releases/download/v0.1.0/TimeMark.html) · [中文](README.md) · [Report an issue](https://github.com/x0xxxxxx/TimeMark/issues)**

“Add a little wing noise as the birds fly past.” Which birds? Press **M** while watching a cut and TimeMark puts the exact playback time next to your note. When you finish, copy the list into a message or send the editor a text file.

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
3. **Check and share.** Click a timestamp or a gold marker to revisit a shot. Use the pencil to edit a note. Click **复制全部** to copy every note in time order or **导出 TXT** to download the list.

![Adding a sound design note at 7.8 seconds](mark.jpg)

Here’s an example of what the editor receives, translated into English.

```text
Dusk Valley · Review notes

[00:00:02.400] Hold the opening shot for another half second.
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

Download [TimeMark.html](https://github.com/x0xxxxxx/TimeMark/releases/download/v0.1.0/TimeMark.html) and open it in your browser. The app and the demo fit in a single file. No account, dependencies or build step are required.

Video stays on your device. TimeMark keeps notes in local browser storage, keyed by filename, file size and modification time. Reopen the same video on the same page in the same browser to restore notes. Private browsing, clearing site data or moving the offline page may prevent recovery. Demo notes are temporary.

Export important notes before leaving. The export includes the filename. Sharing a page link alone shares neither the video nor the notes.

## Playback

For a review copy, try **MP4 with H.264 video and AAC audio**. Playback depends on your browser, operating system and codecs. TimeMark does not transcode media.

In our Windows tests with 18 four-second clips, both Chrome 158 and Edge 159 played H.264/AAC in MP4, M4V, MOV and MKV, AV1/AAC in MP4 and VP8 or VP9 with Opus in WebM. HEVC playback and AC-3 audio varied by browser. Neither played our ProRes 422 MOV, AVI, WMV, MPEG-TS or FLV samples. These checks covered motion, audio signal, saving a note and seeking back. Long recordings and 4K footage remain untested.

## Contributing

Open [index.html](index.html) to work on the app. Check the demo and a local clip after changes, including marking, seeking, copying, exporting and restoring saved notes. Pull requests and [bug reports](https://github.com/x0xxxxxx/TimeMark/issues/new) are welcome. Please include the operating system, browser version, codecs and steps to reproduce. Keep private client details and unreleased footage out of public issues.

[MIT License](LICENSE) · v0.1.0 preview
