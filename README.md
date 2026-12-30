# /iforget: a Claude Code skill for when you've lost the thread

![Oil painting of an exhausted developer in a hoodie stamping OK on an endless scroll while a cheerful brass robot hands him more pages](assets/ok.jpg)

*This image was made by AI. I said "ok" without looking.*

**You said "yes" eleven times. Name one thing you agreed to.**

Your AI is on step 14. You left at step 3. You've been typing "ok" ever since, and it has been making decisions on your behalf like a very confident intern.

`/iforget` is an agent skill that recaps your session as if you remember nothing. It stops working and tells you:

- what you are even talking about
- how you got here, and why each step led to the next
- which parts *you* decided, and which parts it just went ahead and did

**Back after three weeks away?** Same command. It reads your notes and git history, then tells you what you were doing, why, and where you left off. Past you left no comments. Past you never does.

## Sounds like you?

- "Wait, what? I just wanted a login page."
- "It works. I don't know why. I'm scared to touch it."
- "I approved that? What was that?"
- "I have no idea what my AI is doing any more."
- "I haven't opened this project in a month. What is this?"

**You might not even have to notice.** When you and the AI start talking past each other, like when your answer doesn't match its question or you're surprised by something you already approved, Claude may offer you a recap. It's told to ask once. It's not your mother.

No quiz. No judgement. It won't even ask "which part is unclear?", because if you knew that, you wouldn't be here.

## Install

```sh
npx skills add gon-studio/iforget
```

Or clone it and copy the skill:

```sh
git clone https://github.com/gon-studio/iforget
mkdir -p ~/.claude/skills && cp -r iforget/skills/iforget ~/.claude/skills/
```

Or as a Claude Code plugin:

```
/plugin marketplace add gon-studio/iforget
/plugin install iforget@iforget
```

Then type `/iforget`, or say "I'm lost" or "where did I leave off?". It answers in whatever language you're using.

It follows the [Agent Skills spec](https://agentskills.io), so other agents that support the spec should be able to read it. It has only been used in Claude Code so far.

## Example

> **You:** I want to stop two people booking the same time slot
> **AI:** That's a race condition. I'll add a unique constraint and write the migration.
> **You:** yeah
> **AI:** Migration removes the newer duplicates. Added exponential backoff with jitter. What about a dead letter queue?
> **You:** /iforget

What comes back:

> **Now**: I asked whether to keep a list of bookings that failed to save. Before that, there is something you should check.
>
> **How we got here**
>
> **1. Two people could book the same slot**
> If Ana and Ben both pressed "Book" for 3:00 at the same moment, both got it. You asked me to stop that. I made the database refuse a second booking for the same time.
>
> **2. I deleted some bookings to make that possible**
> The database won't accept the rule while old double bookings exist. So I wrote a step that keeps the older booking and deletes the newer one. If Ben booked second, Ben's booking is gone. **I chose that. You were never asked.**
>
> **3. Then I wandered off**
> I started on what happens when saving fails: try again, waiting a little longer each time. You didn't ask for this. The "list of failed bookings" question comes from here.
>
> **Waiting for you**: is it OK to delete Ben's booking, or should someone contact him first?

*(Written by hand to show the format.)*

## FAQ

**Can't I just ask "what are we doing"?**
Yes. You didn't, though. You typed "ok".

**Doesn't Claude Code already have `/recap`?**
Yes, and it's good. It gives you one line about what happened. `/iforget` is for when you read that line and still have no idea what's going on.

| | [`/recap`](https://code.claude.com/docs/en/interactive-mode#session-recap) (built in) | `/iforget` |
|---|---|---|
| **Length** | One line, 400 characters at most | As long as it takes to make sense, up to about three minutes of reading |
| **Tells you** | What happened in this session | How you got here, why, and what the AI decided without you |
| **After weeks away** | Covers the current session | Also reads your notes and git history |
| **Best for** | "Remind me" | "Wait, what?" |

**Does it fix my code?**
No. It stops touching your code. That's the feature.

**I understand everything my AI does.**
Great. What was step 6?

## License

MIT
