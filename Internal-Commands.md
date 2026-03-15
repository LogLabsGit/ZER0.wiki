<html><head></head><body><pre><code>  ██████╗ ███████╗██████╗  ██████╗     ██╗    ██╗██╗██╗  ██╗██╗
  ╚════██╗██╔════╝██╔══██╗██╔═████╗    ██║    ██║██║██║ ██╔╝██║
   █████╔╝█████╗  ██████╔╝██║██╔██║    ██║ █╗ ██║██║█████╔╝ ██║
  ██╔═══╝ ██╔══╝  ██╔══██╗████╔╝██║    ██║███╗██║██║██╔═██╗ ██║
  ███████╗███████╗██║  ██║╚██████╔╝    ╚███╔███╔╝██║██║  ██╗██║
  ╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝      ╚══╝╚══╝ ╚═╝╚═╝  ╚═╝╚═╝
</code></pre>
<p><a href="https://github.com/LogLabsGit/ZER0/wiki">← Back to Home</a></p>
<hr>
<h1>💻 Internal Commands</h1>
<p>All commands available <strong>inside</strong> the ZER0 session. No prefix needed — just type them directly.</p>
<hr>
<h2>Full reference</h2>

Command | Aliases | Description
-- | -- | --
list | ls, -l | List all saved shortcuts
add <shortcut> <cmd> | a | Add or update a shortcut
rm <shortcut> | remove, del, delete | Delete a shortcut
<shortcut> [args…] | — | Run a saved shortcut
clear | cls, c | Clear screen and show banner
about | — | Show info about ZER0
lang | — | Change language
help | --help, -h | Show command list
version | -v | Show current version
exit | quit, q, Ctrl+C | Exit ZER0


<hr>
<h2><code>list</code></h2>
<p>Shows all saved shortcuts in alphabetical order with their mapped commands.</p>
<pre><code>[youruser@ZER0 ~]$ list
</code></pre>
<hr>
<h2><code>add</code></h2>
<p>Adds a new shortcut or updates an existing one. No quotes needed.</p>
<pre><code>[youruser@ZER0 ~]$ add upd sudo pacman -Syu
[youruser@ZER0 ~]$ add serve python3 -m http.server 8080
</code></pre>
<hr>
<h2><code>rm</code></h2>
<p>Removes a shortcut permanently from your config.</p>
<pre><code>[youruser@ZER0 ~]$ rm upd
</code></pre>
<hr>
<h2><code>clear</code></h2>
<p>Clears the terminal and reprints the ZER0 banner and branding — like opening fresh.</p>
<pre><code>[youruser@ZER0 ~]$ clear
</code></pre>
<hr>
<h2><code>about</code></h2>
<p>Shows version, author, license, GitHub org and repo link.</p>
<pre><code>[youruser@ZER0 ~]$ about
</code></pre>
<hr>
<h2><code>lang</code></h2>
<p>Opens the interactive arrow key language selector <code>↑ ↓ + Enter</code>.</p>
<pre><code>[youruser@ZER0 ~]$ lang
</code></pre>
<hr>
<h2><code>help</code></h2>
<p>Prints the full command reference in your selected language.</p>
<pre><code>[youruser@ZER0 ~]$ help
</code></pre>
<hr>
<h2><code>version</code></h2>
<p>Prints the current ZER0 version and branding.</p>
<pre><code>[youruser@ZER0 ~]$ version
</code></pre>
<hr>
<h2><code>exit</code></h2>
<p>Exits ZER0 and returns to your normal shell. Also triggered by <code>Ctrl+C</code>.</p>
<pre><code>[youruser@ZER0 ~]$ exit
</code></pre>
<hr>
<p><strong>← Previous:</strong> <a href="https://github.com/LogLabsGit/ZER0/wiki/Add-and-Edit-Shortcuts">Add &amp; Edit Shortcuts</a> &nbsp;·&nbsp; <strong>Next →</strong> <a href="https://github.com/LogLabsGit/ZER0/wiki/Change-Language">Change Language</a></p></body></html>```
  ██████╗ ███████╗██████╗  ██████╗     ██╗    ██╗██╗██╗  ██╗██╗
  ╚════██╗██╔════╝██╔══██╗██╔═████╗    ██║    ██║██║██║ ██╔╝██║
   █████╔╝█████╗  ██████╔╝██║██╔██║    ██║ █╗ ██║██║█████╔╝ ██║
  ██╔═══╝ ██╔══╝  ██╔══██╗████╔╝██║    ██║███╗██║██║██╔═██╗ ██║
  ███████╗███████╗██║  ██║╚██████╔╝    ╚███╔███╔╝██║██║  ██╗██║
  ╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝      ╚══╝╚══╝ ╚═╝╚═╝  ╚═╝╚═╝
```

[[← Back to Home](https://github.com/LogLabsGit/ZER0/wiki)](https://github.com/LogLabsGit/ZER0/wiki)

---

# 💻 Internal Commands

All commands available **inside** the ZER0 session. No prefix needed — just type them directly.

---

## Full reference

| Command | Aliases | Description |
|---|---|---|
| `list` | `ls`, `-l` | List all saved shortcuts |
| `add <shortcut> <cmd>` | `a` | Add or update a shortcut |
| `rm <shortcut>` | `remove`, `del`, `delete` | Delete a shortcut |
| `<shortcut> [args…]` | — | Run a saved shortcut |
| `clear` | `cls`, `c` | Clear screen and show banner |
| `about` | — | Show info about ZER0 |
| `lang` | — | Change language |
| `help` | `--help`, `-h` | Show command list |
| `version` | `-v` | Show current version |
| `exit` | `quit`, `q`, `Ctrl+C` | Exit ZER0 |

---

## `list`

Shows all saved shortcuts in alphabetical order with their mapped commands.

```
[youruser@ZER0 ~]$ list
```

---

## `add`

Adds a new shortcut or updates an existing one. No quotes needed.

```
[youruser@ZER0 ~]$ add upd sudo pacman -Syu
[youruser@ZER0 ~]$ add serve python3 -m http.server 8080
```

---

## `rm`

Removes a shortcut permanently from your config.

```
[youruser@ZER0 ~]$ rm upd
```

---

## `clear`

Clears the terminal and reprints the ZER0 banner and branding — like opening fresh.

```
[youruser@ZER0 ~]$ clear
```

---

## `about`

Shows version, author, license, GitHub org and repo link.

```
[youruser@ZER0 ~]$ about
```

---

## `lang`

Opens the interactive arrow key language selector `↑ ↓ + Enter`.

```
[youruser@ZER0 ~]$ lang
```

---

## `help`

Prints the full command reference in your selected language.

```
[youruser@ZER0 ~]$ help
```

---

## `version`

Prints the current ZER0 version and branding.

```
[youruser@ZER0 ~]$ version
```

---

## `exit`

Exits ZER0 and returns to your normal shell. Also triggered by `Ctrl+C`.

```
[youruser@ZER0 ~]$ exit
```

---

**← Previous:** [[Add & Edit Shortcuts](https://github.com/LogLabsGit/ZER0/wiki/Add-and-Edit-Shortcuts)](https://github.com/LogLabsGit/ZER0/wiki/Add-and-Edit-Shortcuts) &nbsp;·&nbsp; **Next →** [[Change Language](https://github.com/LogLabsGit/ZER0/wiki/Change-Language)](https://github.com/LogLabsGit/ZER0/wiki/Change-Language)