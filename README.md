# Mehara v2 | مِهارة — نسخة المجتمع

A separate copy of the Mehara capstone site with one new feature: **a community per learning track**.
The original site (https://mahara-gyu1.onrender.com) and its repo are untouched.

## What the community adds
- A new page `community.html`, linked in the main nav (المجتمع / Community).
- Six communities, one per track: Programming, English, Marketing, Data, Business, Mechatronics.
- Signed-in members post a question, reply in the thread, and like posts. Reading is open; posting needs an account.
- Each account has a home community (its `track`); "انضم للمجتمع" joins another one.
- Authors can delete their own posts; admins can delete any.

## Run
Needs Node.js 22.13+ only. No `npm install`.

1. `cp .env.example .env`
2. Fill `.env`: one AI key (`GROQ_API_KEY` for Groq, free) and `ADMIN_EMAIL` + `ADMIN_PASSWORD`.
3. `node server.js`, then open http://localhost:3000

First start seeds the demo catalog and one welcome post in each community.

## Data
SQLite file `mehara.db` (override with `DB_FILE`). On Render's free tier the disk is not persistent:
the file is recreated (with the demo catalog and welcome posts) whenever the service restarts.
Set `GITHUB_TOKEN` + `BACKUP_REPO` to use the snapshot backup in `backup.js`, or mount a disk.

## New API routes
- `GET /api/community?t=<track>&p=<post id>` — communities, feed, single thread
- `POST /api/community/post` `{track,title,body}`
- `POST /api/community/reply` `{pid,body}`
- `POST /api/community/like` `{pid}`
- `POST /api/community/join` `{track}`
- `POST /api/community/delete` `{id}`

## Notes
- Demo data: the internships, companies and courses are demo content, same as the original.
- Voice (mic + speech) needs HTTPS or localhost.
