# agent-state

A Claude Code mod that shows what Claude is doing, so a glance tells which session needs you: in the iTerm2 tab subtitle,
and in a Sessions pane in the Claude desktop app.

**iTerm2 and the desktop app's Code tab only.** In any other terminal the mod writes nothing and reports nothing.

Requires macOS and Claude Code: 2.1.296 for the iTerm2 tab and 2.1.309 for the desktop app, the versions they were
tested on. The hooks API it uses is early access and may change between releases.

| The tab shows          | Meaning                                                                  |
| ---------------------- | ------------------------------------------------------------------------ |
| ⚙️ working             | Main agent is running                                                    |
| 🔐 permission          | A permission dialog is waiting for you, the main agent's or a subagent's |
| ❓ input               | A question dialog is waiting for you                                     |
| 🙋 needs you           | The turn ended asking you something (desktop app only)                   |
| 💤 idle `Oct 10 12:40` | Nothing is running, since that time                                      |
| 💤 idle `… ⏳1`        | Waiting for you, with a background command still running                 |
| 🧵 background          | Main agent is idle, a subagent or a workflow is running                  |
| 📦 compacting          | The conversation is being compacted                                      |
| (blank)                | The session ended                                                        |

## Set up

### iTerm2

1. Install the mod:

   ```
   /plugin install agent-state --marketplace M-i-k-e-l/agent-state
   ```

2. In iTerm2, open Settings → Profiles → General and set the profile's Subtitle to:

   ```
   \(user.claudeState)
   ```

3. Start a new Claude Code session. The tab shows 💤 idle, and ⚙️ working once you send a prompt.

### The desktop app

1. Install the mod: click + next to the prompt box, then Plugins, Add marketplace with `M-i-k-e-l/agent-state`, then Add
   plugin. Installing it from a terminal, as above, works too.
2. Start a new session. A **Sessions** button shows in the line under the prompt.

## The desktop app

The **Sessions** button counts the app's sessions in each state, what waits on you first, such as
`Sessions · 🔐1 ❓1 🙋1 ⚙️2 ⏳1 💤5`. An idle session with a background command still running counts as ⏳, not 💤, or as 🙋 when its turn ended asking you something.
Clicking it opens or closes the pane, for every session of the app.

The pane lists the sessions under their projects, each with its name, its state and how long it has been in that state.
The session you are in has a tinted background (a `›` before its name in other apps). Clicking a name opens that session. The ↑ and ↓ next to a project move
it up and down, for every session too.

**Time** and **Projects** at the top of the pane pick the view, for every session. **Time**, the default, shows three boxes, each ordered
by your last message, newest first, with each session's project on a line of its own:

- **Recent**: your latest message and the 2 hours before it, plus any session that ran in that time or is not idle.
  An idle session with a background command still running (`⏳N`) counts as at work, so it stays in **Recent** too.
- **Today**: the rest from today.
- **Older**: everything else.

A session with no message on record yet uses its last activity instead.

An idle session in **Recent** with no background command running has **→ Today** at the right of its state line, which moves it to **Today**, for every session's pane.
It goes back to **Recent** once you message it, it runs again or you pin it, and to **Older** after midnight. The Projects view
and the state's color are unchanged.

Each session in **Recent** ends its state line with **Pin**, which keeps it in **Recent**, in its place by time, until you
press **Unpin**, for every session's pane. Each session in **Today** and **Older** has **Pin** too, which brings it up
to **Recent**. A pinned session has no **→ Today**. The Projects view and the state's color are
unchanged, so a pinned idle session older than Recent's 2 hours, with no background command running, draws dim.

**🔊**, at the far right of the **Time** and **Projects** line, turns a sound on or off, for every session; it is off
until you turn it on. Every session then plays it when it turns 🔐 permission, ❓ input or 🙋 needs you. **▼** beside
it opens its menu: **Sound** picks which one, and plays it once; **Current session** says what the session you last
opened in the app does: **Always play**, the default; **Silent while I'm at the Mac**, no sound from it while the Mac
was used in the last minute; or **Always silent**, none from it even when you are away. The app does not say whether
you are still looking at that session, so it counts as current while you are in another app too. **Sound on idle**,
off by default, also plays it when a session finishes its work and stays plain 💤 idle for three seconds, so a pause between two
rounds of work plays nothing; a turn you interrupted plays
nothing, and neither does a run that a session starts itself, such as `claude -p`. Only one of the 🔊
and 📱 menus is open at a time. The sounds are CC0, from [Freesound](https://freesound.org); `hooks/register.tsx` credits each one.

**📱**, before it, sends a push to your phone when a session stops working and waits, for every session; it is off
until you turn it on. The pushes go through [ntfy.sh](https://ntfy.sh), a free public service, to a topic that **▼**
next to it sets, and they are not private. [Push to your phone](docs/phone-push.md) has the phone's steps, what a tap
opens and what to check when no push arrives.

An idle session whose last turn ended asking you something shows 🙋 needs you, the session you are in too, and one
with a background command, a subagent or a workflow still running as well: the question outranks ⏳ and 🧵. It follows the
app's own check of whether a session waits on you: the next-step box asked you a question, or, with no such box, the
app's summary of the turn says it is blocked or needs your input. It stays until you send the session a message. Like
permission and input, it sits in **Recent** and has no **→ Today**. **Dismiss**, in both views (before **Pin** in
Recent), shows it as it was instead, idle or 🧵, for every session's pane. One Dismiss is for one question: it holds
until you send the session a message or its next turn starts.

The state's color means the same in both views: the theme's `error` for permission, input and needs you, its `success`
for working, background, compacting and idle `⏳N`, its `warning` for an idle session that counts as Recent, and dim for any other
idle.

## What it reads

The mod reads Claude Code's `tool_decision` telemetry records to see the moment you approve a permission dialog; no
other event says so. It reads them and changes none, and sends them nowhere. This is why `claude plugin validate`
prints "hooks telemetry for: collector". It works with `DISABLE_TELEMETRY=1` set.

The mod sends nothing anywhere unless **📱** is on or you press **Send test push** in its menu. With it on, each push
goes to ntfy.sh: the state's icon, the
session's name and, for a session with Remote Control, its link, which the mod reads from the app's own record of
the session.

With **Only when I'm away** on in 📱's menu, the mod asks macOS for the time since the last key or pointer move
before each push, and reads nothing else of it.

For 🙋 needs you, the pane reads the desktop app's own record of each idle session, in
`~/Library/Application Support/Claude/claude-code-sessions/`, and changes none.

In the desktop app it also reads the list of sessions through the app's own session tools, and keeps what the sessions
share on your machine: each session's state in `~/.claude/agent-state/`, the pane's order, open or closed choice and last list in
`~/.claude/agent-state.*.json`, and the pane's view in the plugin's own store. Once the app's list no longer has a
session, archived or deleted, the mod deletes its state file once the session's process has ended, or after a week.

## How it works

In iTerm2, the mod writes the state to the tab's terminal as an iTerm2 user variable, `user.claudeState`, which the
Subtitle shows. It starts a short shell process only when the state changes, about two for each prompt you send.

In the desktop app, each session writes its state to a file of its own. Every second, the session on screen redraws its
button and pane from those files; a session nothing shows, in the app or on another device, doesn't redraw until you
switch to it. Every ten seconds, the session on screen fetches the app's list of sessions, which decides what shows and
under what name, and saves it for the others to take when you switch to them.

## Limits

In both:

- A workflow you stop or pause yourself leaves 🧵 until your next message: Claude Code tells a mod nothing reliable of
  it.
- While a workflow runs, a turn you interrupt, or a reload of the mod, shows 💤 until the workflow reports or a later
  turn ends.

In iTerm2:

- After you approve with "always allow", or if the approval record is missing, the tab may stay on 🔐 until the approved
  tool ends.
- An interrupted `/compact` may leave 📦 until the next event (untested).
- If something else changes the tab's variable, the tab stays wrong until the state next changes.
- A `claude -p` or SDK session shows nothing unless `AGENT_STATE_HEADLESS` is set.
- A session moved to the background (`/background`) blanks the tab, and the tab you attach it from stays blank until
  the state next changes.
- A dialog Claude Code opens by itself at the prompt, such as "Teach auto mode about your environment?", leaves the tab
  as it was: no event a mod may read says it is up.
- Claude Code on a Linux machine, reached over SSH from iTerm2, shows nothing (read from the code, not tried).
- Not tried: tmux inside iTerm2, and a permission dialog in auto mode.

In the desktop app:

- The pane opens late on a session you have not visited recently: the app has stopped that session's process, and the
  pane cannot open until it runs again. The pane belongs to each session, so it can't be kept up in the meantime.
- The projects start in Z to A order, and your order is the arrows': the app does not tell a mod the order of its
  sidebar.
- Sessions in a terminal, shown in the app as Remote Control sessions, are not listed or counted.
- The Sessions button is the app's gray chip: the app ignores any color a mod asks for there.
- After the mod reloads, a session's idle time starts over from the reload.
- A session taken out of the archive shows 💤 idle since its last activity, and **Time** orders it by that time, not
  your last message, until you next message it: its state file was deleted when it was archived.
- With 200 or more sessions not archived besides the one you are in, no state file is deleted, and past 200 the oldest
  are not listed or counted: the app's session tools give at most that many.
- A session that crashes keeps its last state until it next starts, as long as the app lists it.
- 🙋 needs you reads the app's internal session records, not an API: an app update can change them, and the state then
  shows 💤 idle instead.
- A turn that ended in an error shows 💤 idle, not as the app's red dot.
- A Claude Code run that a session starts, such as a test that runs `claude -p`, is not listed.
- Not tried: closing the pane with its own close mark, which should close it for every session.

## Development

Load the mod from a checkout by setting `CLAUDE_CODE_PLUGIN_DIRS` to its folder in the `env` block of
`~/.claude/settings.json`. Saving a file reloads the mod in every open session; a session that is working then shows 💤
until its next prompt.

Checks: `claude plugin validate .`, `claude plugin test .`, and `tsc -p .` once Claude Code has loaded the mod and
written `.claude-plugin/types/`.

When checking by hand, stay in manual mode for a whole test: it is the easiest way to get a permission dialog.

Two environment variables, both unset by default:

| Variable               | Effect when set                                                                         |
| ---------------------- | --------------------------------------------------------------------------------------- |
| `AGENT_STATE_LOG`      | Names a file; the mod appends one line to it for each write it attempts, and repeats    |
| `AGENT_STATE_HEADLESS` | Lets a session with no person at the prompt (`claude -p`, the SDK) write to the tab too |

A `claude -p` run stays silent by default because one started from inside another session's tool call would write over
that session's tab.

Design notes, with the signal for each state and the by-hand test table: [docs/design.md](docs/design.md).

## License

MIT
