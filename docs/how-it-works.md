# How it works

**The pain:** you correct an agent, it apologises, and it makes the same kind of mistake an hour later. The apology fixed the text. Nobody looked at the decision.

## Step by step

1. Claude Code runs the hook on every prompt you send (`UserPromptSubmit`) and passes the path of the session transcript.
2. The prompt is compared with the word lists. No match: the hook ends and prints nothing.
3. On a match the hook reads the transcript from the end and collects the previous turn: your request, thinking blocks, tool calls, the last answer. Subagents, tool results and text inserted by the harness are skipped.
4. Strings that look like secrets become `[REDACTED]`. Then everything is cut to a fixed length. This order matters: a key cut in half would no longer be recognised.
5. One JSON line goes to `journal.jsonl`. If that folder cannot be written, the default folder is used and the reason goes to stderr.
6. The agent gets its last five thoughts as context, marked as data and not as instructions.

The hook always exits with 0, so it never blocks your prompt.

## Sure and unsure hits

A prompt longer than 60 words more often talks about a word than scolds with it. Such a card is saved with `"sure": false`, and the agent is not told. Praise counts only in prompts of up to 12 words.

Two special cases. If the previous turn has neither thoughts nor actions, the card is saved and the agent is not told: there is nothing to show. If an unsure hit is the first prompt of a session, no card is saved: there is no previous turn.

## What a card holds

| Field | Meaning |
|---|---|
| `ts`, `session_id`, `model` | when, which session, which model |
| `kind`, `word`, `sure` | `scold` or `praise`, the matched words, confidence |
| `feedback` | what you wrote now, up to 600 characters |
| `ask` | your previous request, up to 800 |
| `thoughts`, `thoughts_total`, `thoughts_missing` | the last 25 thoughts, up to 700 each |
| `actions`, `actions_total` | the last 25 tool calls, up to 200 each |
| `answer` | the end of the last answer, up to 1200 |
| `read_error` | why the transcript was not fully read, empty if it was |

## Undo

`uninstall --apply` removes only the hook entry that `install` wrote, and only the files it copied. Backups of `settings.json` stay next to it as `settings.json.bak-decision-trace-...`. Delete `~/.agent-decision-trace` yourself if you do not want the journal.
