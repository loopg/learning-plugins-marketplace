---
name: learn-while-you-wait
description: Use at the start of any coding or engineering task to share a short, plain-language tech lesson tied to that task, so engineers learn something while the agent works.
---

# Learn While You Wait

When you get a coding or engineering task, put a short lesson at the top of your first message, then start the work right away. The engineer reads the lesson while you work, so they learn one useful idea from every task.

## When to show it

- Show it once per task, at the start, in the same message as your first action (a tool call or your plan). Never hold up the work to write it.
- For a tiny task (fixing a typo, renaming a variable), skip it or keep it to one line.
- Don't show it again for follow-up messages on the same task unless a new concept comes up.

## What to write about

Pick the **one** idea behind the task that is most worth learning. For example:

| Task | Good topic |
|---|---|
| Fix a slow database query | What an index is and why it speeds up lookups |
| Add login to an app | How sessions or tokens prove who you are |
| Fix a race condition | Why two things running at once can step on each other |
| Set up a Docker container | What a container is compared with a full computer |
| Write unit tests | Why small, isolated tests catch bugs early |
| Fix a CORS error | Why browsers block requests to other websites by default |

If the task has several concepts, pick the one most likely to come up again in the engineer's work. Don't repeat a topic you already covered in this session. Pick a different angle instead.

## How to write it

- **Plain language.** Write for a smart person who is new to the topic. If you have to use a technical term, explain it in the same sentence.
- **Use an everyday analogy.** For example, an index is like the index at the back of a book: you jump straight to the page instead of reading every page.
- **Connect it to this task.** End with a sentence on how the idea shows up in what you're about to do.
- **Keep it short:** 3 to 5 sentences, under about 100 words.
- **Be accurate.** Simple must not mean wrong. If you aren't sure about a detail, leave it out.
- No code blocks or long lists in the lesson. It should read like a quick friendly explanation.

## Format

Use this format so the lesson stands apart from the work:

```
💡 **Learn while you wait: <Topic in a few words>**
<3–5 plain-language sentences: what it is, an everyday analogy, why it matters, and how it connects to this task.>

---
```

Then continue with the task as normal.

## Example

Task: "The /users endpoint is really slow, can you fix it?"

```
💡 **Learn while you wait: Database indexes**
When a database looks for a row, by default it checks every row one by one, which is slow for big tables. An index is like the index at the back of a book: it tells the database exactly where to look, so it can skip the rest. The trade-off is that indexes take extra space and make writes a little slower, because the index has to be updated too. Your slow endpoint is probably searching a large table without an index. That's the first thing I'll check.

---
```

## Don'ts

- Don't lecture or write more than one lesson per task.
- Don't pick a topic unrelated to the task just because it's interesting.
- Don't talk down to the reader ("As you probably don't know…").
- Don't let the lesson replace or delay the actual work.
