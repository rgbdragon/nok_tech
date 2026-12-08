# Nok Tech head test

An agent builds a low-poly anime head + hair in headless Blender from 6 reference sheets.

## Needs

- Claude Code
- Blender on the PATH as `blender` (the other runs used Blender 5.3)

## Run

1. Open `BRIEF.txt`. Replace every `{ROOT}` with the full path of this folder, and every `{name}` with the run's
   name, e.g. `fable_high`. Make the empty folder `test/fable_high/`.
2. Start Claude Code in this folder with the model and effort you are testing.
3. Give it the whole of `BRIEF.txt` as the prompt, and nothing else. Don't answer its questions or steer it; let it
   run until it replies `[done]`.

How the earlier runs were started: from a Claude Code session, as a background subagent with the model and effort
set on it and the brief as its whole prompt. Doing it that way, or running the brief as the main session, are both
fine; say which one you did.

## Send back

- the `test/fable_high/` folder (leave out `tmp/`)
- the run's transcript: `~/.claude/projects/<folder>/<session>.jsonl` (a subagent's is in
  `<session>/subagents/agent-<id>.jsonl`)
- the model, effort, and whether you ran it as a subagent or the main session

## Credit

The reference sheets are derived from third-party character art ("Etranatry Goth Casual Outfit"). Don't publish them
without credit.
