---
name: trello-cli
description: Read and change Trello cards from the terminal with trelloCLI (list boards, lists, cards and labels; add, move, rename, archive, delete; label/unlabel; set due dates; mark complete; append to a description; comment and read comments). Use when the user asks to check, create, move, label, update or comment on a Trello task/card, or to report progress to a Trello board.
---

# trelloCLI

The CLI is a separate tool, [Kos-M/trelloCLI](https://github.com/Kos-M/trelloCLI), cloned to the user's machine; `$TRELLO_CLI` holds the clone's path. Run it from any directory as `node "$TRELLO_CLI/index.js" <command> ...` (or `trelloCLI ...` if it was installed with `npm link`).

**Use the CLI only. Never call the Trello API directly** (no `curl`, `fetch`, ad-hoc scripts or SDKs against `api.trello.com`), not even for reads. If the CLI has no command for what the user wants (for example creating a new label), say so and offer to add that command to the CLI. Do not work around the gap.

## Before you start

Check that the CLI is installed and that the credentials are set (this prints names only, never values):

```bash
test -d "$TRELLO_CLI/node_modules" && echo "CLI installed"
env | grep -i '^trello' | cut -d= -f1
```

If `CLI installed` and all three names (`TRELLO_CLI`, `TRELLO_API_KEY`, `TRELLO_TOKEN`) appear, skip to Commands. Otherwise do only the missing steps of the setup.

### First-time setup

Needs `git` and Node.js 18 or newer.

1. **Clone and install.** Ask the user where to put the clone, then:

   ```bash
   git clone https://github.com/Kos-M/trelloCLI.git "<folder>"
   npm install --prefix "<folder>"
   ```

2. **Get credentials.** The user does this in their browser:
   - API key: at https://trello.com/apps/admin, create a Power-Up if there is none, open it, and choose **Trello Auth** → **Generate a new API Key**.
   - Token: open this URL with the key filled in, and approve. `expiration` can be `1hour`, `1day`, `30days` or `never`.
     `https://trello.com/1/authorize?expiration=30days&scope=read,write&response_type=token&key=<API key>`

3. **Set the variables.** The user adds these lines to their shell profile (`~/.bashrc`, `~/.zshrc`) and restarts the terminal and the agent session. The values are secrets: never ask for them in the chat, and never print them.

   ```bash
   export TRELLO_CLI="<absolute path of the clone>"
   export TRELLO_API_KEY="<API key>"
   export TRELLO_TOKEN="<token>"
   ```

   Do not rely on a `.env` file in the clone: the CLI reads `.env` from the directory it is run from, not from its own folder.

4. **Check it works:** `node "$TRELLO_CLI/index.js" boards` lists the user's open boards.

## Commands

Every name is matched case-insensitively and must be exact otherwise (no partial matches). Always quote each argument.

| Goal | Command |
|---|---|
| List cards (with descriptions) | `get "<board>" "<list>"` |
| List cards with their links | `links "<board>" "<list>"` |
| Create a card | `add "<board>" "<list>" "<card>"` |
| Create a list (right end of the board) | `add-list "<board>" "<list>"` |
| Move a card | `move "<board>" "<from list>" "<card>" "<to list>"` |
| Delete a card | `delete "<board>" "<list>" "<card>"` |
| Append a line to the description | `append "<board>" "<list>" "<card>" "<text>"` |
| Add a comment | `comment "<board>" "<list>" "<card>" "<text>"` |
| Read a card's comments (oldest first) | `comments "<board>" "<list>" "<card>"` |
| List your open boards | `boards` |
| List a board's open lists (in order) | `lists "<board>"` |
| List a board's labels (name + color) | `labels "<board>"` |
| Attach an existing label | `label "<board>" "<list>" "<card>" "<label>"` |
| Remove a label | `unlabel "<board>" "<list>" "<card>" "<label>"` |
| Assign a board member (username, `@` optional) | `assign "<board>" "<list>" "<card>" "<username>"` |
| Rename a card | `rename "<board>" "<list>" "<card>" "<new name>"` |
| Archive a card (reversible) | `archive "<board>" "<list>" "<card>"` |
| Set or clear a due date | `due "<board>" "<list>" "<card>" "<YYYY-MM-DD\|none>"` |
| Mark a card complete (its check mark), or undo it | `complete "<board>" "<list>" "<card>" ["undo"]` |

`append` adds `📝 <text>` as a new paragraph; it never replaces the existing description.

`complete` sets the card's check mark; it needs no due date and does not move the card. Add `"undo"` to clear it.

## How to use it well

1. **Look before you write.** Use `boards` and `lists` to find the exact board and list names, then `get` on the list to confirm the card name. Copy them verbatim from the output.
2. **Duplicates:** if two cards in a list share a name, the CLI acts on the first one. If `get` shows a duplicate, tell the user before running any command that changes a card.
3. **`delete` is permanent** and has no confirmation prompt. Only run it when the user asked for that specific card to be deleted. Prefer `archive` (restorable from Trello's archive) unless the user said delete.
4. **Prefer `comment` for progress notes** (timestamped, attributed). Use `append` only when the user wants the note in the description itself.
5. **`label` only attaches labels that already exist on the board; it never creates one.** Run `labels "<board>"` first and copy the label name exactly. An unnamed label is shown as `(color)` and is matched by its color. Labelling a card that already has the label is a no-op (ℹ️).
6. Write text arguments as one quoted string. Do not put a newline in a shell argument; use separate commands instead.
7. After a write, run `get` again if the user needs confirmation of the new state.

## Reading results

- Success lines start with ✅ / 💬 / 📋 / ℹ️ and the exit code is 0.
- Failure lines start with ❌ and the exit code is 1:
  - `Board/List/Task "X" not found` → wrong name; run `get` (or ask the user for the board name) and retry with the exact name.
  - `Error: invalid key` / `invalid token` / `unauthorized` → credentials are wrong or the token expired. Ask the user to generate a new token (setup step 2) and update `TRELLO_TOKEN`; do not retry.
  - `Label "X" not found` → no such label on the board; run `labels` and use an existing name. Do not create labels.
  - `Invalid due date` → use `YYYY-MM-DD` or `none`.
  - `Invalid arguments` → wrong argument count for the command; check the table above.
