# Performance

What goes here: one file per ad channel you run, with the most important numbers of the last 30 days and what worked and what didn't. With this folder next to `brand-context/`, the AI knows what works for your brand right now, so you can work with it on new campaigns, ad concepts and copy that start from real results.

## The files

| File | Channel |
|---|---|
| [`meta.md`](meta.md) | Facebook and Instagram ads |
| [`google.md`](google.md) | Search, Shopping and YouTube ads |
| [`tiktok.md`](tiktok.md) | TikTok ads |

Run a channel that isn't here, like LinkedIn or Pinterest? Copy one of the files and rename it. Don't run TikTok? Delete `tiktok.md`.

## How to keep it current

1. **Once a month, export the last 30 days.** Download the report from the channel's ads manager as a file.
2. **Let the AI fill it in.** Paste the export into Claude or ChatGPT with the empty channel file under it, and ask it to fill in the file from the export. Check every number it writes against the export.
3. **Write the why yourself.** The AI can read the numbers, but you know why the summer sale flopped. Where you don't know, write "unknown".
4. **Move the lessons.** When the month is done, copy the lessons that still hold into `brand-context/learnings.md`, with the date, then start the channel file fresh.

Doing this by hand is fine to start with. Later you can sync the numbers automatically, but a monthly update already gives the AI far more to work with than nothing.

## Rules for the AI

- Only use the numbers in these files. If a number you need is missing, ask. Never estimate one.
- Every file covers one channel and one period. Don't compare channels on numbers they measure differently (a "conversion" on Meta isn't counted the same way as one on Google).
- When you suggest a campaign, ad or line of copy, say which result in these files it builds on.
