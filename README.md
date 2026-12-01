![Two folders that stop AI from guessing who you are: brand-context and performance.](.github/banner.png)

# Brand context

An AI brain for a marketing team. It's two folders of plain text files. `brand-context/` tells Claude or ChatGPT who you are, what you sell, who buys it and how you sound. `performance/` tells it what's working in your ads right now. Fill it in once, and every ad, email and post the AI writes for you starts from your facts instead of a guess.

It's for business owners and marketing teams who use AI every week and are tired of explaining the company again in every new chat. You don't need to code. If you can edit a document, you can fill this in.

## What's in the folder

| File | What goes in it |
|---|---|
| [`CONTEXT.md`](brand-context/CONTEXT.md) | Who you are, what you sell, and which file to read for which task. The AI reads this first. |
| [`brand.md`](brand-context/brand.md) | Your positioning, what you stand for, and the words and claims you never use |
| [`voice.md`](brand-context/voice.md) | Your tone, plus one generic line rewritten in your voice |
| [`audience.md`](brand-context/audience.md) | Who buys, who doesn't, and the words they use for their problem |
| [`products.md`](brand-context/products.md) | Your offers, prices, proof and answers to doubts |
| [`market.md`](brand-context/market.md) | Your competitors and where you're different |
| [`goals.md`](brand-context/goals.md) | What marketing has to hit this quarter |
| [`learnings.md`](brand-context/learnings.md) | What worked, what flopped and why, each with a date |
| [`references/`](brand-context/references/) | Your best and worst past work, with a note on why |

## What's in the performance folder

| File | What goes in it |
|---|---|
| [`performance/README.md`](performance/README.md) | How to keep the folder current: a monthly export, filled in with AI |
| [`meta.md`](performance/meta.md) | Facebook and Instagram ads: the numbers of the last 30 days, what worked and what didn't |
| [`google.md`](performance/google.md) | Search, Shopping and YouTube ads, the same way |
| [`tiktok.md`](performance/tiktok.md) | TikTok ads, the same way |

One file per channel you run. Copy a file for a channel that isn't here, and delete the ones you don't use.

Your company may need other files or call them something else. Rename, add or remove files to fit, and keep the table in `CONTEXT.md` in sync so the AI knows what to read for which task.

Every file has short questions to answer and a filled example from Mossgrove, a made-up sock company, so you can see what a good answer looks like. Delete the example once yours is in.

## How to use it

1. **Make your own copy.** Press "Use this template" at the top of this page and create a private copy in your own GitHub account. Without a GitHub account, press Code, then Download ZIP, and unzip it.
2. **Fill in the files.** Start with `CONTEXT.md`, `brand.md`, `voice.md` and `audience.md`. Those four do most of the work. Wherever you don't know the answer, write "unknown".
3. **Give it to your AI.** Pick one of these:
   - **Claude connected to GitHub (what I'd do).** In a Claude project, add your files from GitHub. When GitHub asks which repositories Claude may see, choose "Only select repositories" and pick your copy of this one. Claude can then see this repository and nothing else in your GitHub account. After you change a file, press "Sync now" in the project and Claude works from the new version.
   - **ChatGPT connected to GitHub.** Connect GitHub in ChatGPT's settings and give it access to your copy of this repository only. ChatGPT reads the files from GitHub when it needs them. Where it's available depends on your ChatGPT plan.
   - **Upload the files to a Claude or ChatGPT project.** Create a project and upload the files from the `brand-context` and `performance` folders. It works, but you upload every file again each time it changes.

   Whichever you pick, paste this into the project instructions: "Read CONTEXT.md first. For each task, read only the files its table lists."
4. **Update `performance/` once a month.** Export the last 30 days from each ads manager and let the AI fill in the channel file from it. The steps are in [`performance/README.md`](performance/README.md).
5. **Keep `learnings.md` current.** After every campaign, add what worked, what flopped and why, with the date. This is the file that makes the AI better every month.
6. **Update the rest when things change.** New price, new quarter, new competitor: change the file the same day. Connected through GitHub: change it once and sync. Uploaded to a project: upload the new version too.

## Fill it in an hour

You don't need every file to start. This gets you a version that already beats a blank chat:

- 10 minutes, `CONTEXT.md`: who you are and what you sell. Keep the task table as it is.
- 15 minutes, `brand.md`: your positioning sentence, and the list of words and claims you never use.
- 15 minutes, `voice.md`: one rewrite. Take a line a competitor wrote and rewrite it the way you'd say it.
- 15 minutes, `audience.md`: open your reviews, customer emails or sales call notes and copy ten phrases customers use for their problem, word for word.
- 5 minutes, the rest: write "unknown" in the files you haven't done, and put two pieces of your best work in `references/`.

Do `products.md`, `market.md` and `goals.md` next week. Start `learnings.md` after your next campaign, and fill in `performance/` at the start of next month.

## Let the AI interview you

Not a fan of filling in forms? Paste this into Claude or ChatGPT, then paste one empty file from this folder under it. Do one file per chat.

```
I'm filling in a file about my company for our marketing team. The empty
template is below. Interview me to fill it in.

- Ask me one question at a time, in the order of the template.
- If my answer is vague, ask one follow-up for a specific example or number.
- If I don't know, write "unknown" and move on. Never fill a gap yourself.
- Use my words. Don't polish them into marketing language.
- For voice.md: ask me for a generic line from our industry, then help me
  rewrite it in our voice until I say it sounds like us.
- For audience.md: ask me to paste real customer reviews or emails, and
  copy their phrases word for word.
- When we're done, give me the whole file filled in, without the example
  section, ready to copy.

Here is the template:
```

## What makes it work

- **The rewrite in `voice.md` does more than any list of tone rules.** AI copies an example far better than it follows a rule. If you only have time for one thing, do the rewrite.
- **Write "unknown" when you don't know.** Leave a blank and the AI fills it with a confident guess, and that guess reads just as sure as your real facts.
- **Let a skill pick the files.** Telling the AI which files to read in every chat goes wrong sooner or later. The table in `CONTEXT.md` does it, and for tasks you run often you can build a skill that reads the right files and does the task your way. [Skill builder](https://github.com/Zcv11/skill-builder) writes one with you.
- **Don't give the AI the whole folder every time.** For an ad, brand, voice, audience and products are enough. The table in `CONTEXT.md` says which files go with which task, and the AI does better work when it isn't wading through everything else.
- **Use your customers' words.** Copy them from reviews, emails and calls exactly as they wrote them. They're better copy than anything your team would come up with.
- **Date your learnings.** Update `learnings.md` after every campaign. Without dates, the AI can't tell last week's lesson from one that's three years old.

Free to use and adapt under the [Apache 2.0 licence](LICENSE).

Made by Zeb Visser.
