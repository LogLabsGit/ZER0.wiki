```
  ██████╗ ███████╗██████╗  ██████╗     ██╗    ██╗██╗██╗  ██╗██╗
  ╚════██╗██╔════╝██╔══██╗██╔═████╗    ██║    ██║██║██║ ██╔╝██║
   █████╔╝█████╗  ██████╔╝██║██╔██║    ██║ █╗ ██║██║█████╔╝ ██║
  ██╔═══╝ ██╔══╝  ██╔══██╗████╔╝██║    ██║███╗██║██║██╔═██╗ ██║
  ███████╗███████╗██║  ██║╚██████╔╝    ╚███╔███╔╝██║██║  ██╗██║
  ╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝      ╚══╝╚══╝ ╚═╝╚═╝  ╚═╝╚═╝
```

[[← Back to Home](https://github.com/LogLabsGit/ZER0/wiki)](https://github.com/LogLabsGit/ZER0/wiki)

---

# ➕ Add & Edit Shortcuts

## Add a shortcut

Inside ZER0, use the `add` command:

```
[youruser@ZER0 ~]$ add <shortcut> <full command>
```

**Examples:**

```
[youruser@ZER0 ~]$ add upd sudo pacman -Syu
[youruser@ZER0 ~]$ add gs git status
[youruser@ZER0 ~]$ add serve python3 -m http.server 8080
[youruser@ZER0 ~]$ add gp git push origin main
```

> If the shortcut already exists it will be **updated** automatically.

---

## Run a shortcut

Just type the shortcut name. Extra arguments are appended to the end of the stored command:

```
[youruser@ZER0 ~]$ upd
[youruser@ZER0 ~]$ gs
[youruser@ZER0 ~]$ py script.py --verbose
```

---

## List all shortcuts

```
[youruser@ZER0 ~]$ list
```

Output:

```
  Saved shortcuts:

  ga       →  git add .
  gc       →  git commit -m
  gp       →  git push origin main
  gs       →  git status
  upd      →  sudo pacman -Syu
```

---

## Delete a shortcut

```
[youruser@ZER0 ~]$ rm <shortcut>
```

Example:

```
[youruser@ZER0 ~]$ rm cls
```

---

## Edit a shortcut

Use `add` with the same name — it overwrites automatically:

```
[youruser@ZER0 ~]$ add upd yay -Syu
```

---

## Edit the config file manually

```bash
nano ~/.config/zer0/config.json
```

```json
{
  "name": "YourName",
  "lang": "en",
  "aliases": {
    "upd": "sudo pacman -Syu",
    "gs": "git status",
    "gp": "git push origin main"
  }
}
```

> Changes take effect the next time you open ZER0.

---

**← Previous:** [[Default Shortcuts](https://github.com/LogLabsGit/ZER0/wiki/Default-Shortcuts)](https://github.com/LogLabsGit/ZER0/wiki/Default-Shortcuts) &nbsp;·&nbsp; **Next →** [[Internal Commands](https://github.com/LogLabsGit/ZER0/wiki/Internal-Commands)](https://github.com/LogLabsGit/ZER0/wiki/Internal-Commands)