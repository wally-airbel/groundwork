# Groundwork

A starting setup for using Claude Code to run a small business.

This is scaffolding, not software. Nothing here does anything on its own. It is a set
of files that give Claude the context it needs to be useful about *your* business
rather than businesses in general.

## Why bother

Claude with no context is annoying to use. You explain your business, then ask your
question, then get a generic answer anyway. Every session, from scratch.

Claude that already knows what you sell, who your suppliers are, how you price, and
what you decided last month gives better answers to everything. That difference is the
whole point, and it is what these files are for.

## What you need first

- **Claude Code installed.** One command in a terminal:
  - Mac: `curl -fsSL https://claude.ai/install.sh | bash`
  - Windows (PowerShell): `irm https://claude.ai/install.ps1 | iex`
- **A Claude subscription.** Pro at USD $20/month is the right starting point.
- **Git.** Mac has it. On Windows, install Git for Windows.

You do not need to know how to code.

## Getting started

1. **Take a copy of this.** Use the green "Use this template" button on GitHub, or
   download it as a zip. Do not fork it, you want your own clean copy.
2. **Rename the folder** to something that means something to you. Your business name
   is fine.
3. **Open a terminal in that folder** and run `claude`.
4. **Say this:**

   > Read README.md and CLAUDE.md, then help me fill in CLAUDE.md for my business.
   > Ask me questions rather than guessing.

That is it. Answer its questions and you have the most valuable part of the setup done
in about twenty minutes.

## What is in here

| File or folder | What it does |
|---|---|
| `CLAUDE.md` | What your business is. Claude reads this every session. **Start here.** |
| `knowledge/` | Everything worth remembering. Procedures, decisions, research, session notes. |
| `knowledge/reference/writing-style.md` | Stops Claude writing like a robot. Half done already. |
| `.claude/commands/startup.md` | Run `/startup` at the beginning of a session. |
| `.claude/commands/wrapup.md` | Run `/wrapup` at the end. This is the one that matters. |
| `.claude/reports/_registry.md` | A running log of what you have actually done. |
| `tasks/lessons.md` | Rules you have taught it, so it stops making the same mistake. |

## The three habits

The files are the easy part. These are what make it work.

**1. Run `/wrapup` at the end of every session.** It writes down what happened. Skip it
and the next session starts from nothing, which is the situation you were trying to get
out of.

**2. When Claude gets something wrong, say "add that to lessons".** Not later, right
then. That file is where the mistakes stop repeating.

**3. Write things in `knowledge/` as you go.** Link between notes with double square
brackets like `[[this]]`. Claude will do most of this for you if you ask.

## What to expect

**Week one** feels like admin. You are filling in context and getting little back. That
is normal and it is the part most people quit during.

**Week two or three** is when it turns. Try asking:

> What do you already know about my business that I haven't told you in this
> conversation?

The answer to that gets better every month, and you did not have to do anything except
the wrapup habit.

## A few rules worth keeping

- **Leave permissions on the default setting** for the first week or two. It will ask
  before doing things. That is a feature while you are learning what it does.
- **Never paste a password, API key or token into a chat.** If something needs one,
  there is a proper place for it. Ask Claude where.
- **Commit your changes.** `git` is how you undo things. Ask Claude to do it for you if
  you are not sure how.
- **Do not connect anything to your accounting or your store in the first week.** Get
  the context right first. Connections are worth much more once Claude knows what it is
  looking at.

## When you outgrow this

Nothing here is clever. It is the smallest version that works. Once you are using it
daily you will find your own reasons to add more, and those reasons will be better than
any guess made in advance.

The one thing worth knowing exists: if you ever add a second project, or a second
person, the `knowledge/` folder can be split into its own repository and shared between
them. Not worth doing before you need it.
