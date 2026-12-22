# Agent rulebook

Most of my coworkers are AI agents, including the one that helped me write this. They are fast, polite and very good at making a mess.

These are the ten rules I give them. Where something of mine broke, you'll find the story under **What broke**. The other rules have **What it stops**, which is the failure the rule is there for.

If you only want the rules, take [RULES.md](RULES.md) and paste it into the file your agent reads at the start of a session.

## 1. Every rule gets a date

When you add a rule, write the date and the reason next to it.

**What it stops:** A rules file that only grows. "Never run 14 type checks at once" sounds paranoid six months later, and nobody dares to delete it.

**Why it works:** With the reason beside it, I can tell whether a rule still matters. When the cause is gone, the rule goes too. My own copy has the dates. This public one leaves them out.

## 2. Use the smallest model that can do the job

The small model searches and summarises. The mid-size model writes code and tests. The big one plans the work and does the final review.

**What broke:** My token bill. Most of it was the big model doing a small model's job.

**Why it works:** Finding every place a function is used takes patience more than brilliance. Planning is where a wrong call gets expensive, because everything after it inherits the mistake. I name the model each time I hand out work, so it is always a choice.

## 3. Write in parallel, check one at a time

Several agents can write code at once. Only one runs the heavy checks: the full type check, the full test suite, the build.

**What broke:** I gave seven agents a job each and went to lunch. Each of them started two full type checks. That made 14 at the same time and 22 GB of swap. Two hours later, nothing had finished.

**Why it works:** While an agent writes, the hard work happens on someone else's servers. A type check happens on your laptop, and your laptop has a fixed amount of memory. So each agent runs only the small tests for the piece it changed, and the full run happens once, at the end, with nothing competing for memory. Each agent also gets its own copy of the repo and its own files to change, so they don't overwrite each other.

## 4. Clean up what you made

Once the work has landed, the task that did it deletes everything it created: the folder, the branch, the test database, the dev server.

**What broke:** I left my agents to clean up after themselves. They didn't. One morning I found about 60 leftover work folders taking 50 GB, and about 150 test databases nobody used. Most of that work had been merged weeks earlier.

**Why it works:** The task that made a thing knows what it made and when it's safe to delete. A week later, nobody does. A small script also sweeps up before each new session, in case something slipped through. Most days it finds nothing.

## 5. One yes covers one action

Before an agent touches a server, shared data or anything else people depend on, it names the one thing it wants to do, then stops. My yes covers that one thing. The next one needs its own.

**What it stops:** Permission that stretches. You approve a restart, and the agent reads it as approval for the config edit that comes after.

**Why it works:** Small questions get real answers. I can judge "can I restart this one service?" in five seconds. "Can I sort out the server?" is a blank cheque.

## 6. No AI credit lines in commits

Commits carry my name, with no "written with" line at the bottom.

**What it stops:** Any doubt about who answers for the code.

**Why it works:** I'm open about using agents. It's the first line of this page. But when something breaks, someone has to own it, and a tool can't. If my name is on the commit, it's my problem.

## 7. Done means the checks passed

An agent saying "done" doesn't count, and neither does me saying it. Work is done when the full local run passes with the latest main merged in. If it fails, it goes back to the agent with the original brief.

**What it stops:** The confident "all done" about something that was never run.

**Why it works:** I stopped reading diffs a while ago, so the checks carry the weight: types, tests, lint, a security scan. My attention goes into the plan before any code exists, and into making those checks hard to fool. An agent can merge its own pull request once everything is green. Anything that touches production still needs a yes from me, as in rule 5.

## 8. One file holds all the open work

Anything unfinished goes in one shared file, with the next step written for someone who never saw the chat.

**What broke:** I once had 50 sessions open and couldn't tell which one knew what about which bug.

**Why it works:** Chats get long, then they get lost. A line in a file stays where you put it. A new agent can read that line and start. My test for a good next step: could a stranger do it without asking me anything?

## 9. Never invent who decided something

If a document says "the team agreed", a person must have said so. If nobody has decided, the agent writes "not decided yet".

**What it stops:** Decisions nobody made. AI is great at writing like someone who was in the meeting, and in a tidy document a made-up decision looks just like a real one.

**Why it works:** People act on what's written down. An open question gets answered. A fake answer gets built on.

## 10. Keep messages to busy people short

The ask goes in the first line. No greeting, no recap, no "Hope you're well".

**What it stops:** The five-paragraph message with the question at the bottom.

**Why it works:** Everyone reads the first line. Some people read the second.

## Using these

Start with the two or three that match something that has already gone wrong for you. Put your own date and reason on each one. Delete any that stop earning their place.

Copy whatever you like. No credit needed.

What rule would you add? I'm [@wandering_kabir](https://x.com/wandering_kabir) on X.
