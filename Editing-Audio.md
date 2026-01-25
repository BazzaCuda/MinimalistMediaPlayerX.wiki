[Wiki Page: Video Editing](https://minimalistmediaplayer.com/video/editing)<br />
[Wiki Page: Video Editing Example](https://minimalistmediaplayer.com/video/editingexample)<br />
[Wiki Page: 4-Key Edits](https://minimalistmediaplayer.com/video/fourkeyedits)<br />
[Help Page: Main Editing Topic](Editing)<br />
[Help Page: Keyframes](Keyframes)<br />
[Help Page: Editing Chapters](Editing_Chapters)<br />
[Help Page: Editing Troubleshooting](Editing_Troubeshooting)<br />
<br />
[Config Dialog: Keyframes](ConfigDialog:Keyframes)<br />
<br />

**Editing Audio**







**.flac Lossless Audio Files**

You can certainly edit and export excerpts of .flac audio files but you will likely find that the _reported_ duration of every exported segment and the final exported file is the same as the duration of the original file, even though the _actual_ duration isn't
- this is because FFmpeg will only rewrite the .flac header if you re-encode the audio stream
- **MMP** deliberately doesn't support re-encoding of audio and video files
- this is what makes editing and exporting of editing files so quick; it is basically a copy/paste operation
- the option to re-encode files might be considered if there is enough demand for it
<br />
<br />
