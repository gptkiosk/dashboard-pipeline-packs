# Class video format

Videos live in `video/`, never under `course/`. Video id: the lesson id for a lesson video (`01-forces`), the lesson id plus `-concept` for a concept animation.

- `video/style.md`: one look for every picture: palette, line, lighting, recurring figures.
- `video/<id>/storyboard.json`: {id, lesson, kind (`lesson` or `concept`), title, section, objective, shots[{n, still, clip, seconds, narration, shows, motion}]}. `still` and `clip` are slot names; `clip` is null for a held still. `seconds` is 4 to 20.
- `video/<id>/script.md`, `captions.vtt`, `transcript.md`, `final.mp4`, `poster.jpg`, `contact-sheet.jpg`, `assembly.md`.
- `video/index.json`: [{id, lesson, kind, title, section, file, seconds, captions, description, ai_generated: true}].

Slots in `media/slots.json`, at most 50 in all:

- `style-frame`: image, `"batch": "reference"`, the look from style.md in one scene.
- A still per shot, `v01-s1` (concept: `a01-s1`): image, `"batch": "scenes"`, `"refs": ["assets/img/style-frame.jpg"]`, width 1920, height 1080.
- A clip, `v01-c1`: video, `"batch": "scenes"`, the same `refs`, `"from_still": "v01-s1"`, `"loop": false`, `"seconds": [4, 8]`. The prompt describes motion only.

No words, labels or numbers inside a picture or clip; words go in captions. A shot may reuse an earlier still.
