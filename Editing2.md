[Wiki Page: Video Editing](https://minimalistmediaplayer.com/video/editing)<br />
[Wiki Page: Video Editing Example](https://minimalistmediaplayer.com/video/editingexample)<br />
[Wiki Page: 4-Key Edits](https://minimalistmediaplayer.com/video/fourkeyedits)<br />
[Help Page: Main Editing Topic](Editing)<br />
[Help Page: Keyframes](Keyframes)<br />
<br />
[Config Dialog: Keyframes<br />
<br />

**Chapters**

When exporting your edited audio or video file from the **Audio & Video Timeline Editor** you can turn your audio/video segments into chapters
- when playing a media file with chapters you can skip backwards and forwards between chapters with **[F8]** and **[F9]**
- chapters can be given titles which will be displayed in the [Notification Area](Notification_Area) when you jump to them
- not all media container formats support chapters, so **MMP** will always create an MKV file
- if your audio file contains cover art, this will be extracted to a "cover.jpg" file at the start of the export
- it will then be re-attached at the end of the export when the chapter metadata is added to your edited file
- this is necessary to prevent FFmpeg from turning your cover art into a video stream when concatenating your segments
- the filename, "cover.jpg", is mandatory to ensure that it becomes the audio file's cover art
- the Ctrl-Shift-[**C**]leanup process will not delete any "cover.jpg" files in the current folder
- as this is the standard filename for audio cover art, it cannot assume that every "cover.jpg" file it finds was created by **MMP**

**TroubleShooting**

FFmpeg is a very robust application and is able to process practically any media file
- **MMP** takes advantage of this robustness by using FFmpeg in a manner which is more than likely to be successful for a majority of audio and video files
- nevertheless, occasionally, problems do arise
- if an Export of a segment fails, you can click "Rerun" to view the FFmpeg error messages
- many problems that FFmpeg encounters are caused by the media file being created in a non-standard way by some third party software
- quite often, this type of problem can be resolved by simply having FFmpeg create its own copy of the media file
- the **Audio & Video Timeline Editor** in **MMP** provides you with a way to do this with one click of a button...

**Copying the Source File**

Letting FFmpeg make its own copy of a media file
- hold down a **[Ctrl]** key and hover your mouse over the Export button
- the Export button will change to **Copy**
- when you click the **Copy** button, a window will open so you can watch FFmpeg make a copy of the file
- if the copy is successful, the Editor will switch to editing the copy
- any existing .mmp file and .key file will also be copied so your edits will be automatically applied to the copy
- the Editor will reposition the cursor at the exact point you were at when you clicked **Copy**
- if the media file was playing, the copy will continue at the exact same point
- if you had the media file muted while you were editing, the copy will be muted too
- quite often with this category of FFmpeg problem, you can immediately click the Export button and your export will succeed

**Joining Existing .Segnn. Files**

Occasionally, simply copying the source file does not resolve the problem and you will need to investigate why an individual segment didn't export or why FFmpeg wasn't able to Join/Concatenate the segments despite successfully exporting them
- if any stage of the export process fails, you can click **Rerun** to view the **FFmpeg** error messages
- a Windows Console will open so you can watch FFmpeg try to export the segment
- the progress dialog will wait until you close the console window before proceeding to the next segment
- if the problem is with an individual segment, you may be able to correct the problem and re-export a segment yourself
- the .log file can be very handy for seeing the **FFmpeg** command that **MMP** ran to export each segment
- if you are able to correct the .segnn. file for a segment you can instruct **MMP** to only perform the final **Join** stage
- in this case you can hold a **[Ctrl]** while hovering your mouse over the Export button
- the Export button will change to **Join**


                                           revisit Editing - join, copy, flac, .m4v, MKV chapters, cover art


| Control | Action |
| ------- | ------ |
| &nbsp; ||
| **[F5]** | save a screenshot of the current frame or the currently displayed image. |

