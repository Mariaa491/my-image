# my-image

Each branch is named after an app version (for example `1.4.0`) and holds two
indexes:

- `sources.json` — the current images, in order;
- `profile.json` — the profile image.

```json
{"format": "image-sources", "appVersion": "1.4.0",
 "images": ["https://raw.githubusercontent.com/Mariaa491/my-image/refs/heads/1.4.0/image-<hash>.png"]}
```

Images are PNG files in the same branch. A new image is a new file
and a new index; the branch name never changes.
