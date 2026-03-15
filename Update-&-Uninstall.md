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

# 🔄 Update & Uninstall

## Update ZER0

When a new version is released, run these 3 commands:

```bash
cd ~/ZER0
git pull
./install.sh
```

The installer overwrites the `zero` binary with the new version. Your shortcuts, name and language are **never touched** — they live in `~/.config/zer0/config.json`.

---

### If you get a merge conflict

```bash
cd ~/ZER0
git checkout -- install.sh
git pull
./install.sh
```

---

### If you deleted the ZER0 folder

```bash
git clone https://github.com/LogLabsGit/ZER0.git
cd ZER0
chmod +x install.sh
./install.sh
```

---

### After updating — reload your shell

```bash
source ~/.bashrc   # bash
source ~/.zshrc    # zsh
```

Then verify:

```bash
zero version
```

---

## Full reset (reinstall from scratch)

> ⚠️ This deletes **all your saved shortcuts**. Back up `~/.config/zer0/config.json` first if needed.

```bash
rm -rf ~/ZER0 && \
rm -f ~/.local/bin/zero && \
rm -rf ~/.config/zer0 && \
sed -i '/─── ZER0/,/─────────────────────────────────────────────────────────/d' ~/.bashrc && \
source ~/.bashrc && \
git clone https://github.com/LogLabsGit/ZER0.git && \
cd ZER0 && \
chmod +x install.sh && \
./install.sh && \
source ~/.bashrc
```

---

## Uninstall

```bash
# 1. Remove the executable
rm -f ~/.local/bin/zero

# 2. Remove config and shortcuts
rm -rf ~/.config/zer0

# 3. Remove the repo folder
rm -rf ~/ZER0
```

Then open your shell config and remove the ZER0 block:

```bash
nano ~/.bashrc
```

Delete these lines:

```
# ─── ZER0 ────────────────────────────────────────────────
export PATH="$HOME/.local/bin:$PATH"
alias -- -Z="zero"
export Z="zero"
# ─────────────────────────────────────────────────────────
```

Save `Ctrl+O`, exit `Ctrl+X`, then:

```bash
source ~/.bashrc
```

---

**← Previous:** [[Change Language](https://github.com/LogLabsGit/ZER0/wiki/Change-Language)](https://github.com/LogLabsGit/ZER0/wiki/Change-Language) &nbsp;·&nbsp; **Next →** [[FAQ](https://github.com/LogLabsGit/ZER0/wiki/FAQ)](https://github.com/LogLabsGit/ZER0/wiki/FAQ)