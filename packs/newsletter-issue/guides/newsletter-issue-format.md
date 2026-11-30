# Newsletter issue format

One issue is one folder: `issue/issue.md` plus `issue/meta.json` and pictures in `issue/img`.

- meta.json keys: title, subtitle (optional), preview_line, ai_disclosure ("ai_assisted" or "human"), header (file name or null when reusing the newsletter's default banner), pictures (list of file, description, caption).
- Title: under 70 characters, plain, no clickbait. Subtitle: one line under the title.
- Preview line: at most 90 characters. It is what an inbox shows after the subject, so it invites a reader in and never repeats the title.
- Body: Markdown with `##` and `###` headings, horizontal dividers (`---`) between major sections, short paragraphs, plain bulleted or numbered lists, and tables only for status roundups. 500 to 900 words unless the settings say otherwise.
- Header picture: when generating a per-issue header, make it 2:1 landscape and keep the subject in the centre (upubhub cuts it to 2:1 on upload). When reusing the newsletter's default header banner, keep upubhub's default header toggle checked and do not insert the banner again inside the body.
- Image placement: never stack two images back-to-back at the top of an issue. Always place a title and/or opening text between the newsletter header picture and the first inline illustration. Each inline illustration scene should differ from earlier issues.
- Picture descriptions: every picture needs a description for the "Describe the picture" field in upubhub: what it shows, for readers who cannot see it. Screen readers and readers with images off rely on it, and upubhub will not publish the issue without it. 200 characters or fewer, plain words, no "image of", never the file name.
- Captions and AI disclosure: say plainly when art was made with AI and set ai_disclosure to match. In upubhub's editor, save the draft once first so `Format -> Picture` is available. Do not double-label an inline picture with both an `AI illustration` caption and the `"This picture was made with AI"` checkbox (which renders redundantly as `AI illustration · Made with AI`, and image blocks cannot be edited in place without deleting and re-uploading).
- Links are https only. Emails carry upubhub links, so author links belong on the newsletter page, not in the issue.
