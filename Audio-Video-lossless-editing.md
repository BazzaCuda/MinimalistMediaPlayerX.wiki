Version 2 of **Minimalist Media Player** provides timeline editing features, along with media file stream-selection.

As with any audio or video editor, segments of the media file can be defined and either included or excluded from the output file.

And because it's "lossless", no re-encoding takes place. So it's quick. Very quick! Just a few seconds, regardless of how many segments you chop up your media file into, or how many streams you include from your original media file.

![editing1](https://github.com/BazzaCuda/MinimalistMediaPlayerX/assets/22550919/3aafce8a-7f42-4220-9cdc-901207a73596)

Video files, especially movies, often contain multiple streams with all the soundtracks in various languages, and numerous subtitle tracks, also in various languages. **Minimalist Media Player** lets you very quickly and easily select which streams will be included in the output file. Generally speaking, you will probabaly want to only include the video stream, the audio stream in your native language and the subtitles in your native language - you might also wish to remove a director's commentary track, along with all the foreign language subtitles. This is very easy. It simply requires you to click on a stream to include or exclude it.

![streams3](https://github.com/BazzaCuda/MinimalistMediaPlayerX/assets/22550919/5b034edd-a91a-4b74-adf9-7151655c65d4)

If fact, if all you want to do is remove particular streams from your file, you can open the timeline editing window (Ctrl-E), deselect the streams you don't want, and click "Export". An exact copy of your media file will be created, minus the streams you deselected. Your original media file is always left intact.

As some segments can be too small for their full details to be displayed on the timeline, the side panel duplicates the segment information.

Clicking timecode display will switch it between displaying just seconds (to correspond to the start and end diplays on each segment) to displaying the seconds as HH:MM:SS

Every change you make to the timeline is immediately saved to disk in a .mmp file named after the media file. If you switch to another media file and then return to a previous one, your most recent editing timeline will be loaded from the .mmp file. In switching to a new media file, however, you will wipe the list of changes for the Undo/Redo operations.

**Keyboard and Mouse Controls**
All the keyboard controls of the main media display are available to control the media file as usual except for those keys used to control the timeline which override their corresponding usual key function.

The vertical cursor shows the current position within the media file. This can be grabbed with the mouse and moved to reposition the audo/video file. Alternatively, the usual tabbing functions and playback functions can be used to set the position of the media file.

**C**: **C**ut the segment under the vertical cursor into two segments.
**Ctrl-C**: **C**ut the segment under the vertical cursor into two segments and automatically mark the lefthand segment as deleted. This is very useful for finding the section of the segment you want to include and discarding everything that preceeds it.





