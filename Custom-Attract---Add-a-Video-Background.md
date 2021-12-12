### 1. Using a duplicated BasicGame as starter project
---

- Open project with Godot
- Find the `Attract.tscn` in the addons `res://addons/Modes/attract`, right click and duplicate and give it a name, `CustomAttract.tscn`
- Drag the `CustomAttract.tscn` to the modes folder in the game project (or move in file computer system)
- Open `MainScene.tscn` in text editor and update the attract scene to `res://modes/CustomAttract.tscn`. Click Godot to `Reload` the scene.

### 2. Editing the `CustomAttract` scene
---

- Delete the `Background` in the scene. This will remove the grey background behind the PUSH START text.
- Select the top node, `Attract` then right click > add child Node. Search for `VideoPlayerPinball` and add one. * If this node isn't in the search then the addons aren't enabled.
- Push the `Layout` button whilst selected on the `VideoPlayer` and anchor it to be `Full Rect` to fill the screen
- Add your video file to the players Stream dropdown and use the options in the inspector.
- Check `Play When Visible` and `Loop` and run the game / scene


### 3. Video formats
---

.Webm is buggy windows? and have had better results with `.ogv`.

### Converting video examples
---

Using `FFMPEG` when converting from mp4 *this file will be twice the size of the mp4 (6)*

`ffmpeg -i input.mp4 -c:v libtheora -qscale:v 6 -c:a libvorbis -qscale:a 6 outputname.ogv`

---

Take 10 seconds of video starting at 12 seconds * This lower quality (3) will produce about the same size as the mp4*

`ffmpeg -ss 12 -t 10 -i input.mp4 -c:v libtheora -qscale:v 3 -c:a libvorbis -qscale:a 3 outputname.ogv`

---

- Join with other audio

`ffmpeg -i "video.avi" -i "audio.ogg" -map 0:v -map 1:a -c:v copy -codec:v libtheora -qscale:v 6 -codec:a libvorbis -qscale:a 6 output.ogv`

---

- Reverse

`ffmpeg -i inputvideo.ogv -vf reverse outputvideo_reversed.ogv`

---

- Join

`ffmpeg -i "concat:in.ogv|in2.ogv" -codec copy output.ogv`
