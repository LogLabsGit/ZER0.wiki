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

# ❓ FAQ

---

### Does ZER0 work on distros other than Arch Linux?

It may work on Arch-based distros like Manjaro or EndeavourOS. It is **not tested** on Debian, Ubuntu or Fedora — shortcuts like `upd` use `pacman` and won't work there.

---

### Does ZER0 replace my normal terminal?

No. ZER0 is a session you enter and exit. When you type `exit` or press `Ctrl+C` you're back to your regular shell exactly as you left it.

---

### Will ZER0 overwrite my existing aliases?

Never. Default shortcuts are only loaded once, on first launch. If a shortcut with the same name already exists, it is kept and skipped.

---

### Is my data sent anywhere?

No. ZER0 is **100% local**. All data lives in `~/.config/zer0/config.json` on your machine. No telemetry, no network calls, no accounts required.

---

### Why does `-Z` or `$Z` not work after installing?

You need to reload your shell first:

```bash
source ~/.bashrc   # bash
source ~/.zshrc    # zsh
```

Or just open a new terminal window.

---

### Can I use ZER0 with fish shell?

Yes. The installer detects and configures `~/.config/fish/config.fish` automatically.

---

### What does `$Z` actually do?

The installer exports `Z=zero` to your environment. When you type `$Z` in bash or zsh, the shell expands it to `zero` and runs it. It's standard shell variable expansion — not a ZER0 feature.

---

### Can I bake arguments into a shortcut?

Yes:

```
[youruser@ZER0 ~]$ add myserver python3 -m http.server 8080
[youruser@ZER0 ~]$ myserver         # → python3 -m http.server 8080
[youruser@ZER0 ~]$ myserver 9000    # → python3 -m http.server 8080 9000
```

Extra arguments are always appended at the end.

---

### I broke my config file. How do I reset it?

```bash
rm ~/.config/zer0/config.json
zero
```

ZER0 will start fresh and ask for your name again on next launch.

---

### How do I back up my shortcuts?

```bash
cp ~/.config/zer0/config.json ~/zer0-backup.json
```

---

### Can I edit the config file while ZER0 is open?

Yes. Changes are read from disk every time you run a command, so edits take effect without restarting.

---

**← Previous:** [[Update & Uninstall](https://github.com/LogLabsGit/ZER0/wiki/Update-and-Uninstall)](https://github.com/LogLabsGit/ZER0/wiki/Update-and-Uninstall) &nbsp;·&nbsp; **Next →** [[Contributing](https://github.com/LogLabsGit/ZER0/wiki/Contributing)](https://github.com/LogLabsGit/ZER0/wiki/Contributing)