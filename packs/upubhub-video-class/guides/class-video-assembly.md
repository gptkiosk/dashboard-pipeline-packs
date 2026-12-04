# Assembling a class video

Use `ffmpeg` and `ffprobe` inside the project folder. Published stills are `assets/img/<slot>.jpg`, clips `assets/video/<slot>.mp4` (silent). List every command in `video/<id>/assembly.md`; when `ffmpeg` cannot run in the story, report it, so the teacher can run the list.

- Each shot becomes `shot-<n>.mp4`: 1920x1080, 24 fps, H.264, no audio, exactly its `seconds`. Filter F: `scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,fps=24,format=yuv420p`.
- Held still: `-loop 1 -t <seconds> -i <still> -vf F`.
- Clip: `-i <clip> -vf F,tpad=stop_mode=clone:stop_duration=20 -t <seconds>`; the last frame holds.
- Join: list the shots in `shots.txt`, then `-f concat -safe 0 -i shots.txt -c copy body.mp4`.
- Captions: `-i body.mp4 -i captions.vtt -map 0:v -map 1:0 -c:v copy -c:s mov_text -movflags +faststart final.mp4`.
- Burned-in copy `final-captioned.mp4` only when `ffmpeg -filters` lists `subtitles`; otherwise say so in assembly.md.
- `poster.jpg`: the frame at 1 second. `contact-sheet.jpg`: `-vf fps=1/3,scale=480:-2,tile=4x3 -frames:v 1`.
- Check with `ffprobe`: a 1920x1080 video stream, a caption stream, duration within half a second of the shots' total. Then remove the shot files and `body.mp4`.

Never add words, music or a voice the teacher did not supply.
