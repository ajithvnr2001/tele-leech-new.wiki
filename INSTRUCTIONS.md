<h2><b>🤖 <u>Bot Commands</u> »</b></h2>

<pre>
start - Check if I am Online 📲
tupload - Upload files to telegram from URLs 🏎️
gdupload - Upload files to google drive ☁️
drupload - Upload files from a local directory / folder 📂
ytupload - Upload ytdl link files 🐞
ytdlhard - Download YouTube with hardcoded subtitles 🔥
subex - Extract subtitles from videos and upload 💎
settings - Edit Bot Settings ⚙
setname - Set Custom File Name 📛
zipaswd - Set Password for Archiving 🔐
unzipaswd - Set Password for Extracting Archives 🔓
clearlog - Clear upload log to start fresh 🗑️
help - Get details about how to use Me 🧐
</pre>

 - ⚠️ NOTE: Bot will only work in private chat

---

<h2><b>⚙️ <u>About The Credentials</u> »</b></h2>

- `API_ID` » <i>Your Telegram API ID, Can Be Found [Here.](https://my.telegram.org/auth)</i>
- `API_HASH` » <i>Your Telegram API HASH, Can Also Be Found [Here.](https://my.telegram.org/auth)</i>
- `BOT_TOKEN` » <i>Create a Telegram Bot From [Here](https://t.me/BotFather), Then Paste The Bot Token</i>
- `USER_ID` » <i>Your Own Telegram User ID, Can be Retrieved From [This Bot](https://t.me/username_to_id_bot)</i>
- `DUMP_ID` » <i>Create a Channel / Group, Add Your Bot There, Then [Get The Chat ID](https://t.me/username_to_id_bot) of That Channel. Make Sure The ID Starts with -100</i>

---

<h2><b>📂 <u>Directory Upload (/drupload)</u> »</b></h2>

### Features:
- **Individual File Zipping** - Each file is zipped and uploaded separately
- **1.8GB Split Size** - Large files are split into 1.8GB parts (Telegram limit friendly)
- **Progress Log + Resume** - Crashed? Just restart and it continues from where it left off!
- **Smart Naming** - Format: `foldername.filename.01`, `foldername.filename.02`
- **Folder Header** - Sends folder info before uploading
- **Index at End** - Sends list of all uploaded files when done
- **Disk Space Check** - Warns if <5GB free before starting

### Usage:

1. Send `/drupload` to the bot
2. Send the folder path(s):
   <pre>
   /content/drive/MyDrive/Movies/Season1
   /content/drive/MyDrive/Movies/Season2
   </pre>
3. Select "Compress" to zip files individually

### Multiple Folders:
You can send multiple folder paths (one per line). Each folder will be:
- Fully processed
- Cleaned up
- Then the next folder starts

### Resume After Crash:
If Colab crashes, just:
1. Restart the bot
2. Send the same `/drupload` with same folder path
3. Already-uploaded files will be **automatically skipped**!

The upload log is saved at: `.upload_log.txt` inside each source folder

### To Clear Log:
Send `/clearlog` to start fresh (re-upload everything)

---

<h2><b>💎 <u>Subtitle Extraction (/subex)</u> »</b></h2>

### Features:
- **FFmpeg Powered** - Extracts all internal subtitle tracks
- **Smart Naming** - `filename_sub_eng.srt` (single) or `filename_sub_eng-1.srt` (multiple)
- **Link Support** - Download video, extract subs, upload subs, delete video
- **Directory Support** - Process folders without deleting original files

### Usage:

1. Send `/subex` to the bot
2. Send link(s) or folder path:
   <pre>
   https://filehost.com/movie.mkv
   </pre>
   OR
   <pre>
   /content/drive/MyDrive/Movies
   </pre>
3. Bot extracts and uploads subtitles automatically!

### Naming Convention:
| Scenario | Output |
|----------|--------|
| Single English subtitle | `Movie_sub_eng.srt` |
| Multiple English subtitles | `Movie_sub_eng-1.srt`, `Movie_sub_eng-2.srt` |
| English + Tamil | `Movie_sub_eng.srt`, `Movie_sub_tam.srt` |

---

<h2><b>🔥 <u>YouTube Hardcode Subtitles (/ytdlhard)</u> »</b></h2>

### Features:
- **Max Quality Download** - Downloads best video + audio quality available
- **Hardcoded English Subtitles** - Burns subtitles directly into video
- **Per-Link Choice** - Choose with/without subs for each link individually
- **Auto-Generated Support** - Uses auto-generated subs if no manual subs available
- **Sequential Processing** - Playlists process one video at a time
- **Lossless Quality** - CRF 17 encoding (no visible quality difference)
- **Smart Fallback** - If no English subs found, saves video without subtitles

### Usage:

1. Send `/ytdlhard` to the bot
2. Send YouTube link(s) or playlist:
   <pre>
   https://www.youtube.com/watch?v=xxxxx
   </pre>
   OR multiple links:
   <pre>
   https://www.youtube.com/watch?v=xxxxx
   https://www.youtube.com/watch?v=yyyyy
   </pre>
   OR a playlist:
   <pre>
   https://www.youtube.com/playlist?list=PLxxxxx
   </pre>

### Subtitle Choice Options:

**For Single Link:**
- 🔥 With Subtitles - Hardcode English subs
- 📹 Without Subtitles - Max quality, no subs

**For Multiple Links:**
- 🔥 With Subs / 📹 No Subs - Choose per link
- ✅ All Remaining With Subs - Bulk apply to remaining
- ❌ All Remaining No Subs - Bulk apply to remaining

**For Playlist:**
- Single choice applies to all videos in playlist

### Output:
- **Filename**: Original YouTube video title
- **Format**: `.mkv`
- **Subtitles**: Hardcoded/burned into video (if selected)
- **Quality**: Visually lossless (CRF 17)

### Processing Flow:
| Step | Action |
|------|--------|
| 1 | Download max quality video + audio |
| 2 | Download English subtitles (if selected) |
| 3 | Burn subtitles into video with FFmpeg |
| 4 | Upload as `[Title].mkv` |
| 5 | Cleanup and process next video |

---

<h2><b>🔗 <u>URL Upload (/tupload)</u> »</b></h2>

### Smart Filename Cleaning:
URLs now get **automatically cleaned**:

| Before | After |
|--------|-------|
| `www.1TamilMV.lc - Movie (2024).mkv` | `Movie.2024.mkv` |
| `[TamilRockers] Film Name [720p].mkv` | `Film.Name.720p.mkv` |
| `file%20with%20spaces.mp4` | `file.with.spaces.mp4` |

**Domains, brackets, hashes, and special chars are removed automatically!**

### Usage:

- For Single Link:
    <pre>https://filehost.com/file.mp4</pre>

- For Multiple Links (Bulk):
    <pre>
    https://filehost.com/file1.mp4
    https://filehost.com/file2.mp4
    https://filehost.com/file3.mp4
    </pre>

- With Custom Name (optional):
    <pre>
    https://filehost.com/ugly-name-file.mp4
    [MyCleanName.mp4]
    </pre>

- With Password:
    <pre>
    https://filehost.com/file.mp4
    [CustomName.mp4]
    {ZipPassword}
    (UnzipPassword)
    </pre>

### Priority:
1. If you provide `[filename]` → Your custom name is used
2. If no custom name → Auto-cleaned from URL

---

<h2><b>📱 <u>Download Telegram Files</u> »</b></h2>

- Forward The File In Your Dump Channel / Group
- Copy Link of The Forwarded File
- Use The Copied Link As Download Link

---

<h2><b>🖼️ <u>Set Thumbnail</u> »</b></h2>

- After Starting the Bot, Send an image to it
- It will auto set the Thumbnail for all uploads

---

<h2><b>📦 <u>Multi Part Archive Extract</u> »</b></h2>

- Just Send links of all parts and select Unzip Mode
- Parts will be extracted and merged automatically

---

<h2><b>📊 <u>Summary & Organization</u> »</b></h2>

When processing `/drupload`, the bot provides:

### Folder Header (at start):
<pre>
📂 FOLDER: season_1
━━━━━━━━━━━━━━━
📦 Files: 12
💾 Size: 45.2 GB
📍 Path: /content/drive/...
</pre>

### Summary (at end):
<pre>
📊 SUMMARY
━━━━━━━━━━━━━━━
📁 Folder: season_1
📦 Total Files: 50
✅ Uploaded: 48
⏭️ Skipped: 2
💾 Total Size: 85.3 GB
⏱️ Time: 2h 15m
</pre>

### Index Message (in dump channel):
<pre>
📋 INDEX - season_1
━━━━━━━━━━━━━━━
1. season_1.episode_01.mkv.01
2. season_1.episode_01.mkv.02
...
━━━━━━━━━━━━━━━
✅ Total: 24 parts uploaded
</pre>

---

<h2><b>⚠️ <u>Important Notes</u> »</b></h2>

- **Google Drive files are SAFE** - They are never deleted during /drupload
- **Only Colab temp files are deleted** - BOT_WORK folder is cleaned between folders
- **Split Size** - All files > 1.8GB are automatically split
- **Naming Format** - `foldername.filename.XX` for easy organization
