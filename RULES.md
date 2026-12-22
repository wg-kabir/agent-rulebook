# Rules for agents

Copy this into the file your agent reads at the start of a session. "Me" is the person running the agents. Change anything that doesn't fit how you work.

1. **Date every rule.** When you add a rule to this file, write the date and the reason under it. If the reason no longer applies, suggest deleting the rule.

2. **Use the smallest model that can do the job.** Small model: searching and summarising. Mid-size model: writing code and tests. Biggest model: planning and the final review. Name the model whenever you hand work to another agent.

3. **Write in parallel, check one at a time.** Several agents may write code at once, each in its own copy of the repo and never in the same files. While others are working, run only the small tests for what you changed. One agent runs the full type check, test suite and build, after the others have finished.

4. **Clean up what you made.** Once your work has landed, delete the folder, branch, test database and dev server you created for it. Delete only what you created. If the work hasn't landed, leave it and say so.

5. **One yes covers one action.** Before you change a server, shared data or anything else people depend on, describe the single thing you want to do and stop there until I say yes. Ask again for the next one, even if it looks related.

6. **No AI credit lines.** Leave AI names, co-author lines and "generated with" lines out of commits and pull requests. I answer for the code.

7. **Done means the checks passed.** Merge the latest main into your branch and run the full local checks before you say "done". Show the result. If something failed or was skipped, say that first.

8. **One file holds all the open work.** If you stop with work unfinished, add it to the shared work file before you go. Write the next step so that someone who never saw this chat can do it.

9. **Never invent who decided something.** Write that a person or team decided something only if they said so, and note where. Otherwise write "not decided yet".

10. **Keep messages to people short.** Put the ask in the first line. Leave out greetings, recaps and sign-offs.

## Template for a new rule

```
**The rule in a few words.** What to do, in one or two sentences.
Added: YYYY-MM-DD
Why: what broke, in one line
```
