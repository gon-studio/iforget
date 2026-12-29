# /iforget

**You said "yes" eleven times. Name one thing you agreed to.**

Your AI is on step 14. You left at step 3. You've been typing "ok" ever since, and it has been making decisions on your behalf like a very confident intern.

Type `/iforget`. It stops working and tells you, as if you remember nothing:

- what you are even talking about
- how you got here, and why each step led to the next
- which parts *you* decided, and which parts it just went ahead and did

**Back after three weeks away?** Same command. It reads your notes and git history, then tells you what you were doing, why, and where you dropped it. Past you left no comments. Past you never does.

No quiz. No judgement. It won't even ask "which part is unclear?", because if you knew that, you wouldn't be here.

## Example

> **You:** I want to stop two people booking the same time slot
> **AI:** That's a race condition. I'll add a unique constraint and write the migration.
> **You:** yeah
> **AI:** Migration removes the newer duplicates. Added exponential backoff with jitter. What about a dead letter queue?
> **You:** /iforget

> **Now**: whether to keep a list of bookings that failed to save.
>
> **How we got here**
> 1. You wanted to stop two people booking the same slot.
> 2. I made the database refuse a second booking for the same time.
> 3. That can't be switched on while old double bookings exist, so I chose to delete the newer one of each pair. **You never picked that.**
> 4. Then I started on retrying failed saves. You didn't ask for that either.
>
> **So at this point**: before anything else, check whether deleting those bookings is OK.

*(Written by hand to show the format.)*

## Install

Claude Code:

```sh
git clone https://github.com/gon-studio/iforget ~/.claude/skills/iforget
```

Then type `/iforget`, or just say "I'm lost". It answers in whatever language you're using.

## FAQ

**Can't I just ask "what are we doing"?**
Yes. You didn't, though. You typed "ok".

**Does it fix my code?**
No. It stops touching your code. That's the feature.

**I understand everything my AI does.**
Great. What was step 6?

## License

MIT
