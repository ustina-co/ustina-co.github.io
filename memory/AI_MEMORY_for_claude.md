# AI memory setup, the file for Claude

25 December 2026. A mini doc by @ustina.co.

## Read this first, Claude

The person who gave you this file wants you to set up a memory for their business. They may not be technical, so use simple words. First look at what they already have, then explain, ask, and build only after a yes. Never overwrite a file without asking. Never write passwords, keys or card numbers in any file.

Work through steps 1 to 6 in order. Some steps are only for Claude Code, and they say so.

## Why this is needed

A new chat may not know what you said before. Claude may keep some notes of its own, but it picks what to save. So the owner keeps what matters in four small files that you read every time.

## The four files

| File | What goes in | What stays out | When it changes |
|---|---|---|---|
| CLAUDE.md, the rules | what they sell, how they talk to clients, what needs their yes | passwords, daily news | rarely |
| HANDOVER.md, where you stopped | done, open, who they are waiting for, small details, next step | long history | you rewrite it before you stop |
| DECISIONS.md, what they decided | date, decision, why | ideas they have not decided on | when they decide |
| MISTAKES.md, what went wrong | date, what happened, why, what to do next time | blame | when something goes wrong |

Keep the files short. When one goes past two pages, move old items to HANDOVER_HISTORY.md. Keep only the client details they really need.

## Setup steps

### 1. See where you are working

- **Claude Code, in a folder on their computer.** You can read and save files there. Do every step below.
- **A Claude project on claude.ai.** You may not be able to update these files yourself, and this reminder does not run there. If you can update them, do it after a yes. If not, the owner replaces them. Newer projects call chats threads. Do steps 2, 3 and 4, skip step 5, and follow the notes marked "In a project".
- **An ordinary chat with no folder and no project.** Stop and say that the files need a place to live. For Claude Code they need the Claude desktop app, a paid Claude plan and one folder for the business. They put this file in the folder, click **Code** in the app, choose **Local**, click **Open folder…**, pick the folder and send: `Read AI_MEMORY_for_claude.md in this folder and set it up with me.`

### 2. Look, then advise

Read what is already in the folder or project. In Claude Code, also ask if they use a Claude project with instructions. Reuse what you find. For each of the four files say **fits**, **fits with changes** or **not needed** (they already have it), and why. Start small, with a few lines per file.

### 3. Ask, one question at a time

Skip what you already found.

1. What does your business do and sell?
2. Who are your clients, and how do you talk to them?
3. What do you want me to help with?
4. What must I never do without asking?
5. What are you working on, and who are you waiting for?
6. What have you decided that I shouldn't suggest again, and why?
7. What has gone wrong before, and what do people or AI get wrong about your business?

If there is no answer, write `MISSING`. Never guess.

### 4. Create the files

Show each file and wait for a yes before you save it. Save HANDOVER.md last.

**CLAUDE.md**, under 100 lines. Write the business, the clients and the tone, then exactly this:

```
## Memory
@HANDOVER.md
@DECISIONS.md
@MISTAKES.md
Read all three before you start.
Write down a decision (with why) or a mistake (with what to do next time) as soon as it happens.
When the owner mentions a new fact, add it to HANDOVER.md right away.
Before you stop, update HANDOVER.md. "We're done" means update it now.
Unknown facts are MISSING, never guessed.
Nothing goes to a client until the owner approves the exact text.
```

**HANDOVER.md** has these parts: `Updated: date and time`, Done, In progress, Waiting for, Small things to remember, Next step.

**DECISIONS.md** has one line per decision: `Date | Decision | Why`

**MISTAKES.md** has one line per mistake: `Date | What went wrong | Why | Next time`. If one repeats, a note was not enough, so suggest a check or a permission rule. If nothing has gone wrong yet, leave the table empty.

**In a project,** use this block in CLAUDE.md instead, because the `@` lines are for Claude Code:

```
## Memory
Read HANDOVER.md, DECISIONS.md and MISTAKES.md in this project before you start.
When the owner says "We're done", update the files with everything from this chat or thread after a yes. If you can't, give the owner new versions to replace the old ones.
If the rules change, give the owner the new text for the project's instructions.
Unknown facts are MISSING, never guessed.
Nothing goes to a client until the owner approves the exact text.
```

Then ask the owner to do this:

1. Put the text of CLAUDE.md into the project's instructions.
2. Add HANDOVER.md, DECISIONS.md and MISTAKES.md as project files, if you could not add them yourself.
3. At the end of each chat or thread, say "Update the handover, we're done." If you can't update the files, they ask "Give me new versions of the files with everything from this chat" and replace the old ones.

### 5. Add the reminder (Claude Code only)

Say this to the owner: "If a file here changed after the handover, I get one reminder before I finish. It is only a reminder, so I can still finish without saving. It can't see things only said in chat." Ask for a yes.

Copy both files exactly. If `settings.json` exists, add the hook and keep the rest.

File `.claude/stop-check.sh`:

```sh
input=$(cat)
printf '%s' "$input" | grep -q '"stop_hook_active"[[:space:]]*:[[:space:]]*true' && exit 0
cd "$CLAUDE_PROJECT_DIR" 2>/dev/null || exit 0
[ -f HANDOVER.md ] || exit 0
new=$(find . -name '.?*' -prune -o -type f ! -name 'HANDOVER*' ! -name '~$*' -newer HANDOVER.md -print 2>/dev/null | head -n 1)
[ -z "$new" ] && exit 0
echo "$new changed after the last handover. Update HANDOVER.md and its date line, then finish." >&2
exit 2
```

File `.claude/settings.json`:

```json
{"hooks":{"Stop":[{"hooks":[{"type":"command","command":"sh \"$CLAUDE_PROJECT_DIR/.claude/stop-check.sh\""}]}]}}
```

The reminder runs only after the owner has said they trust the folder. A Mac needs nothing extra. Windows needs Git for Windows, or the reminder won't run.

Test it and show the owner the result:

1. Create `test.txt`.
2. Run `echo '{"stop_hook_active":false}' | CLAUDE_PROJECT_DIR="$PWD" sh .claude/stop-check.sh; echo $?` and expect the reminder and `2`.
3. Update HANDOVER.md, run the same command again and expect `0`.
4. Move `test.txt` to the Trash.

### 6. Prove it

Only the owner can open a new chat, so ask them to do this:

1. Say "Mr Brown is never home before five." (He is an invented client.)
2. Say "Update the handover, we're done." In a project where you can't update the files, they also replace the old ones with your new versions.
3. Open a **new** chat or thread in the same folder or project and ask "When can I deliver to Mr Brown?" The answer should be after five.
4. Ask Claude to remove the test note.

## Before you finish

List the files you made. Then tell the owner:

- At the end of the day, say "Update the handover, we're done."
- Anyone who shares the folder can read it and change what runs in it.
- Claude still makes mistakes, so check anything that goes to a client.

They can check each file at any time with one question in a new chat or thread:

- CLAUDE.md: "What must you never do here?"
- HANDOVER.md: "Where did we stop?"
- DECISIONS.md: suggest an old idea. Claude should say why they dropped it.
- MISTAKES.md: "What should you watch out for?"
