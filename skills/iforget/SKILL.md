---
name: iforget
description: Lost the thread, or back after a long break? Recaps how you got here and why. Use for "I forget", "I'm lost", "where did I leave off?" in any language. Not for explaining code.
when_to_use: >-
  People who are lost rarely say so. Also use it when you and the user are talking past each other:
  their reply does not fit what you just said or asked; they mean one thing by a word and you mean another;
  they ask about, or are surprised by, something they already agreed to; they ask the same thing again after an explanation;
  or they sound frustrated or overwhelmed ("wait, what?", "too much", "why are we even doing this?", "I just wanted X").
  Also when they open a project after a gap and ask what this is, what is left, or what to do next.
  Japanese - 何言ってるの, 話が噛み合わない, ついていけない, なんでこうなった, で、結局何するの, 何してたっけ, 久しぶり.
  Not for a question about one word, a complaint about a bug, a plain change of topic, or a short "ok" from a user who is following.
---

# I forget

The user has lost the thread, either in the middle of a conversation or because they are back at a project after a break. Tell them, as a short story, how things reached the point they are at now. Once they can see why each turn happened, the current topic usually makes sense without a separate explanation.

This is about what happened, not what the project contains. Do not describe the app, the files or the architecture except where a turn in the story needs it.

These instructions are in English. Reply in the user's language and in words they have used themselves.

Pause the work while explaining. Do not edit files, start the next step or propose new ideas. Reading a file or the history to check a fact is fine.

## If they did not ask for a recap

When the user typed the command or said they are lost, go straight to the story. When you are only inferring it from how they are reacting, do not stop them with a long recap they did not ask for. Answer what they said first, then offer it in one plain sentence, such as "A lot has happened here. Want me to go over how we got to this point?" Do not tell them they seem confused, and if they pass, do not offer again unless something new goes wrong.

There is one exception: if they are about to approve something that is hard to undo and their words suggest they do not know what it is, explain that one thing before going on.

## Find the story

Start from what is being discussed now and work backwards: what led to this, and what led to that? Keep the turns that explain the present and drop the rest, even if they took a lot of work. A turn is a moment when the direction changed: the user corrected something, a result was unexpected, an idea was dropped, a choice was made.

Begin where the current topic really started, which may not be the start of the conversation. If earlier parts are no longer available to you, say so instead of filling the gap.

### Back after a break

When there is little or no conversation to look back on, or the user says they have been away, the story is in the project's records. Read the ones that exist: notes on the current state, plans and decision logs, recent git history and uncommitted changes, and saved memory. Look for the last thing being worked on, why it was being done, and where it stopped.

- Give dates, and say how long ago the last work was. "Last time" means nothing to someone who has been away.
- Begin with one or two sentences on what the project is for. They may have forgotten that too.
- Say what was left unfinished, including changes not yet saved to git, and anything that was waiting for them.
- Records can be out of date or disagree. Trust the newest evidence, and say which parts come from records rather than from a conversation. If the reason for something was not written down, say that; do not guess it.
- End with the smallest sensible place to pick up again, as information rather than a push to start.

## Tell it

Go forward in time, linking each turn to the next by its reason: "you wanted X, so we tried Y; that showed Z, so now we are on W." The reasons are what the user is missing; a list of actions without them is only a log.

- Assume they remember nothing: not the names, not the numbers, not why it mattered. A story that only makes sense to someone who remembers is useless here.
- Tell fewer turns, and tell each one fully. Three or four is usually enough. For each turn, say what the situation was, what was tried or said, what came of it, and why that led to the next. One dense sentence per turn is too thin.
- Make each turn something they can picture: what was on the screen, what the thing did, what it would mean for a person using it. Follow any abstract conclusion with "in other words" and a concrete case from their own work.
- Say who moved it each time: the user, the AI, or something that was found. Include choices the AI made without asking, because the user may not have noticed them.
- Explain every name the first time it appears, including ones the user made up: numbered notes, nicknames, project words, everyday words used in a special sense. If you cannot tell what one means, look it up in the files, and if it is still unclear, say so. Do not pass it along unexplained.
- Do not pack two turns or several results into one line. If something is not needed to understand the present, leave it out completely instead of mentioning it briefly.
- If the AI wandered off, was wrong or made it confusing, say so as part of the story. Never suggest that the user should have followed.

End with where things are now: what is being discussed, what is done, and what is only talk. If a decision is waiting, say what it is and what each choice would lead to, in plain words.

Do not open by asking which part is unclear. Someone who is lost usually cannot say, and the story lets them point at it.

## Reply

Short sentences, one idea each. Take the room the explanation needs, up to about three minutes of reading for a long conversation, and save space by dropping turns, never by compressing them. Before sending, read it as someone who has forgotten everything: would each sentence make sense using only the ones before it?

```markdown
**Now**: [what we are talking about, in one or two plain sentences]

**What you need to know first**: [the two or three names or ideas the story depends on, each in a sentence]

**How we got here**

**1. [the turn, as a short plain heading]**
[a short paragraph: the situation, what was tried, what came of it, why it led to the next]

**2. [...]**
[...]

**So at this point**: [what is done, and what is only talk]
**Waiting for you**: [the decision, what it means, and what each choice would lead to]
```

Leave out any part that has nothing in it.

If they point at one turn, explain that turn more closely, with an example from their own work. If they are still lost, use fewer turns and a more concrete example for each.
