# swaytier

A project tier above sway workspaces.

![A sway desktop with the nexora project active](screenshots/desktop.png)

Workspaces are named `project:number[:label]`, for example `nexora:2:code`.
One project is active at a time. The number keys address workspaces inside
it, and the label is only there for reading and searching.

<img src="screenshots/bar.png" width="520" alt="The bar with nexora active">

Here `nexora` is the active project with three workspaces, and `atlas`,
`home` and `website` are waiting. `Mod+2` means `nexora:2:code`; after
switching to `atlas` the same key means `atlas:2:db`.

## Keys

| Key | Action |
|---|---|
| `Mod+1..0` | Workspace 1–10 of the active project |
| `Mod+Shift+1..0` | Move window to that workspace |
| `Mod+b` | Back to the previous workspace of the project |
| `Mod+.` / `Mod+,` | Next / previous workspace of the project |
| `Mod+p` | Switch project (type a new name to create one) |
| `Mod+Tab` | Previous project; home is passed over, so `Mod+m` does not disturb it |
| `Mod+m` | Home project, or back again |
| `Mod+g` | Fuzzy menu of every window and workspace |
| `Mod+i` | Focus the next output (a toggle with two) |
| `Mod+Shift+i` | Move the focused window to the next output |
| `Mod+n` | Label the current workspace (`-` clears it) |
| `Mod+Shift+n` | Rename the active project |
| `Mod+Shift+p` | Send window to another project |
| `Mod+Control+p` | Move the whole workspace to another project |

Bindings live in `sway/swaytier.conf`.

## Examples

Every key runs `swaytier <command>`, so each example works from a terminal
or a script as well.

### Start a project

`Mod+p`, type `nexora`, Enter. You are on `nexora:1`, and the number keys
now open nexora's workspaces. `Mod+n` names the one you are on:

    swaytier project nexora
    swaytier label bench        # nexora:1:bench
    swaytier ws 2               # nexora:2, created on first use
    swaytier label code

A project needs no setup and no cleanup: it exists as long as it has a
workspace.

### Switch between projects

`Mod+p` lists the projects, most recently used first, so Enter goes to the
previous one. Typing filters the list.

<img src="screenshots/projects.png" width="640" alt="The project menu">

`Mod+Tab` does the same without the menu. Coming back to a project puts
you on the workspace you left, and with several outputs each one shows
what it showed then.

### Home

`home` is the project a session starts in, and a good place for mail and
chat. `Mod+m` goes there and `Mod+m` again returns to where you were.

<img src="screenshots/bar-home.png" width="520" alt="The bar with home active">

`Mod+Tab` passes over home, so a look at the chat does not change which
project it takes you to.

### Find a window

`Mod+g` lists every window with its project, workspace, application and
title, then every workspace. Enter on the first line goes to the window
you used last.

<img src="screenshots/menu.png" width="640" alt="The window menu">

Choosing a window in another project switches to that project.

### Move things between projects

    swaytier send atlas         # Mod+Shift+p: this window to atlas
    swaytier assign atlas       # Mod+Control+p: this whole workspace to atlas

The window lands on the workspace atlas was last on. The workspace keeps
its number and label if the number is free there, otherwise it gets the
first free one. Both leave you in the project you are in.

### Two outputs

The active project is the one that has the focus, so each output can show
a different project. With chat on a second screen, the bar on the first
shows where home is:

<img src="screenshots/bar-outputs.png" width="520" alt="The bar with home on another output">

`Mod+i` moves the focus to the other output, and the number keys then act
on home.

### Rename and inspect

    swaytier rename nexora-v2    # Mod+Shift+n: the active project
    swaytier rename atlas maps  # any project
    swaytier status

`status` prints the projects, most recent first, with `*` on the active
one:

    * nexora  ·  1 bench, 2 code, 3 docs
      home  ·  1, 10 comms
      website  ·  1
      atlas  ·  1 api, 2 db

## Behaviour

- Leaving a project records which of its workspaces were on screen and which
  had focus. Coming back restores them.
- A project disappears from the menus once its last workspace is gone.
- Workspaces created outside swaytier (startup, a new output) are renamed
  into the active project.
- The bar shows the active project and its workspaces, then other projects
  dimmed, in alphabetical order so each keeps its place. All of them can be
  clicked.
- Project names may contain letters, digits, `.`, `_` and `-`.

## Install

You need sway, Go 1.22 or later to build, and `wofi` for the menus (or
another dmenu-compatible launcher, see Notes). waybar is optional.

    git clone https://github.com/ulel/swaytier
    cd swaytier
    make install

This builds the binary into `~/.local/bin` and links
`~/.config/sway/swaytier.conf` to `sway/swaytier.conf` in the clone, so keep
the clone around. `PREFIX` and `SWAY_DIR` change the two places.

Add to the sway config, after `$mod` is set:

    include ~/.config/sway/swaytier.conf

Remove your own bindings for the keys in the table above, in particular the
stock `workspace number N` and `move container to workspace number N` lines.
Then reload sway. Workspaces that are already open are renamed into the
`home` project the next time sway starts, or straight away with
`swaytier adopt`.

### Other keys

The keys are ordinary `bindsym` lines that run `swaytier <command>`, and
nothing else knows about them. To change one, edit `sway/swaytier.conf`, or
skip the include and put your own lines in the sway config.

### waybar

`make install` also links `swaytier.json` and `swaytier.css` into
`~/.config/waybar`. In the waybar config, include the modules and put the
group where `sway/workspaces` was:

    "include": ["~/.config/waybar/swaytier.json"],
    "modules-left": ["group/swaytier"],

and at the top of `style.css`:

    @import "swaytier.css";

Then restart waybar.

Click a workspace or a project to go there. Clicking the active project's
name opens the project menu, right-clicking it the window menu.

The bar is one module per workspace and project, because waybar cannot
tell where in a module a click landed. `swaytier bar` writes each one's
line to a small file in `$XDG_RUNTIME_DIR/swaytier`, and every other module
is a `tail` following its file, so nothing is started when you switch and
the whole bar changes at once. There are modules for workspaces 1–10 and
six other projects; up to ten projects work if you add them in
`swaytier.json`. The colours are Catppuccin Mocha; override them in your
own `style.css`.

### Uninstall

Remove the include from sway and the include, group and import from
waybar, then delete
`~/.local/bin/swaytier`, `~/.config/sway/swaytier.conf`,
`~/.config/waybar/swaytier.json` and `~/.config/waybar/swaytier.css`.
Workspaces keep their `project:number` names until they are closed.

## Notes

- State is one small file per sway session in `$XDG_RUNTIME_DIR/swaytier`.
  It is gone after logging out, like the workspaces it describes, so a new
  session starts in `home`.
- Menus use `wofi`. Set `SWAYTIER_MENU` to any dmenu-compatible command to
  replace it; the prompt is passed in `$SWAYTIER_PROMPT`.
- No daemon. Each key press is one short-lived process (about 3 ms) talking
  to the sway socket directly. Only `swaytier bar` stays running, with a
  `tail` per bar module.
- `swaytier help` lists all commands.
