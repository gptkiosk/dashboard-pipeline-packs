# Where issue art comes from

Pick one source per issue from the settings.

- Header setting: if `header_picture` is `new 2:1 header`, plan one 2:1 header plus the requested inline pictures. If `header_picture` is `reuse default banner`, skip generating a header and plan only the requested inline pictures.
- fal.ai in Media studio: the agent writes `media/slots.json` (placement, alt text, size, prompt, estimate). A person approves the shown spend and runs Generate in the project Media tab, then picks and publishes the candidates. Agents never hold the fal key.
- Codex images: the agent writes `media/prompts.md`, one numbered prompt per picture with its file name and size. A person makes each image in Codex, saves it into `media/incoming` under the file name given, and approves it.
- Existing images only: a person places files in `media/incoming`; the agent checks size, alt text and fit with the style kit.

Either way the agent then copies approved files into `issue/img` and references them from the issue (never stacking an inline picture directly under the header without a heading or opening text between them, and keeping each inline scene distinct from earlier issues). A drawn placeholder is never evidence that final art shipped.

Descriptions: write one per picture from the approved image, after the art step, and keep it in meta.json. The slot or prompt carries only a draft.
