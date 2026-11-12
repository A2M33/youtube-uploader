# YouTube Uploader

```
> .venv\Scripts\python -m app check emu-war.mp4 --title "THE ARMY THAT LOST TO BIRDS!!!" --description-file desc.txt --tags "history,animation"
{
  "ok": false,
  "error": "Checks found errors.",
  "name": "emu-war.mp4",
  "checks": [
    {
      "level": "error",
      "field": "description",
      "msg": "Looks like a pasted keyword list (8 short lines in a row). YouTube's spam policy bans keyword stuffing in descriptions."
    },
    {
      "level": "warn",
      "field": "title",
      "msg": "Title is mostly CAPS. Reads as clickbait."
    },
    {
      "level": "warn",
      "field": "title",
      "msg": "Repeated !!! or ??? in the title reads as clickbait."
    },
    {
      "level": "warn",
      "field": "file",
      "msg": "Video is not vertical or square, so it will not appear as a Short."
    }
  ]
}
```

*A real run on a 10-second 1920x1080 test video whose description has `#shorts` and a keyword list at the end. The command exits with code 1, so `upload` would refuse this video.*

Upload and schedule YouTube videos from a local web app or from the command line. Each CLI command prints one JSON document and exits with a code that says what happened, so an AI agent like Claude Code or Codex, or a plain script, can upload a video with one command. Before each upload the app checks the metadata against YouTube's API limits and spam rules.

## Setup

1. Create a Google Cloud OAuth client of type **Desktop**, with the YouTube Data API v3 and YouTube Analytics API enabled. Save it as `credentials/client_secret.json`.
2. Run `Install.bat` (or `python -m venv .venv` and `.venv\Scripts\pip install -r requirements.txt`).
3. Sign in once: `.venv\Scripts\python -m app connect`, or press **Connect YouTube** in the web app. You pick the channel in the browser.

## Command line

```
.venv\Scripts\python -m app status
.venv\Scripts\python -m app upload D:\renders\clip.mp4 --title "The Army That Lost to Birds" ^
    --description-file desc.txt --tags "history,animation" --publish-at auto
```

`upload` copies the file into the videos folder, saves the metadata, runs the checks, uploads, and prints the video id and URLs. It won't upload the same video twice.

| Command | What it does |
|---|---|
| `status` | Sign-in state, channel, quota left today, videos folder |
| `connect` | Google sign-in in the browser |
| `list [--all]` | Videos not uploaded yet, with check results |
| `meta <video> [flags]` | Show or set metadata without uploading |
| `check <video> [flags]` | Run the checks with the given flags, without saving them; exit 1 on errors |
| `upload <video> [flags] [--dry-run]` | Check and upload, wait for the result |
| `schedule <video>...` | Give videos the next free publish slots |
| `slots [--count N]` | List free publish slots |
| `uploads [--limit N]` | Latest videos on the channel |

Metadata flags: `--title`, `--description`, `--description-file`, `--tags`, `--category`, `--kids/--no-kids`, `--ai-content/--no-ai-content`, `--notify/--no-notify`, `--privacy public|unlisted|private`, `--publish-at <ISO time with zone>|auto`, `--thumbnail`, `--meta-json`. `check` takes all of them except `--publish-at`.

Exit codes: `0` ok, `1` failed or blocked by checks, `2` setup or sign-in needed, `3` YouTube quota used up.

[AGENTS.md](AGENTS.md) has the instructions for AI agents.

## Web app

Double-click `Start.bat`. The web app has a content table you can drag videos onto, a details dialog laid out like YouTube Studio, a two-week schedule calendar, an insights page (views by weekday, top countries, first-week views by publish hour) and settings.

## Videos and metadata

Videos live in `videos/` by default. To use another folder, set `videos_dir` in `data/settings.json` or the `YT_UPLOADER_VIDEOS` environment variable.

Each video `<name>.mp4` can have a `<name>.json` next to it with `title`, `description`, `tags`, `category_id`, `made_for_kids`, `synthetic_media`, `privacy`, `publish_at` and `notify_subscribers`, plus an optional `<name>.thumb.jpg`. The app also reads the older `.txt` format (`TITLE:` / `TAGS:` / `PUBLISH_AT:` / `DESCRIPTION:`) and drops the keyword list at the end of those files.

## Checks

These errors block the upload: an empty title or one over 100 characters, a description over 5000 characters, `<` or `>` in either, tags over 500 characters, more than 60 hashtags, a pasted keyword list, a schedule time in the past.

Warnings cover too many tags or hashtags, repeated keywords, all-caps or `!!!` titles, and Shorts that run over 3 minutes or aren't vertical.

## Limits to know

- YouTube gives you 10,000 quota units a day. An upload now counts 1 unit, and Google caps uploads at 100 a day per Cloud project ("Video Uploads per day" in Cloud Console). The count resets at midnight Pacific.
- Google locks videos from a Cloud project that hasn't passed the API audit to Private. The app warns you when that happens. You can apply at https://support.google.com/youtube/contact/yt_api_form.
- While the OAuth app is in Testing mode, the sign-in expires after 7 days.
- Custom thumbnails need a phone-verified channel.

## Development

```
.venv\Scripts\python -m pytest -q tests
```

## License

MIT, see [LICENSE](LICENSE).
