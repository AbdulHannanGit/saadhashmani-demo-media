# The H University theme: media

Photos and video used by the [H University WordPress theme](https://github.com/AbdulHannanGit/Thehuniversity-theme), plus the `manifest.json` its **Media importer** reads (H University > Media importer).

The theme also ships with these files, so it works without importing. Importing copies them into the Media Library and points every media setting at the library copy, so they can be replaced or cropped there.

## Layout

| Folder | Contents |
|---|---|
| `assets/logo-h-university.webp` | Crest logo |
| `assets/img/` | Hero, founder, mission and section photos |
| `assets/desk/` | Courses section: desk plate, loop video, course objects |
| `assets/city/` | Community section night views |
| `assets/podcasts/` | Podcast covers |
| `assets/members/` | Member faces |
| `assets/partner/` | Partner logo |
| `assets/join/` | Join page background |

## manifest.json

- `base_url`: where the files are served from (this folder on `main`).
- `files`: every file once, with `sha1` and `bytes`, so the importer reuses files already in the Media Library and checks each download.
- `settings_map`: theme setting (dot path) to file `key`. A list fills a comma-separated field (the member faces).

Regenerate after changing media: `node build/media-manifest.mjs settings.json <this repo>` from the site project, with `settings.json` downloaded from H University > Master JSON.
