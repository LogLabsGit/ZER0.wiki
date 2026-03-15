<html><head></head><body><pre><code>  ██████╗ ███████╗██████╗  ██████╗     ██╗    ██╗██╗██╗  ██╗██╗
  ╚════██╗██╔════╝██╔══██╗██╔═████╗    ██║    ██║██║██║ ██╔╝██║
   █████╔╝█████╗  ██████╔╝██║██╔██║    ██║ █╗ ██║██║█████╔╝ ██║
  ██╔═══╝ ██╔══╝  ██╔══██╗████╔╝██║    ██║███╗██║██║██╔═██╗ ██║
  ███████╗███████╗██║  ██║╚██████╔╝    ╚███╔███╔╝██║██║  ██╗██║
  ╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝      ╚══╝╚══╝ ╚═╝╚═╝  ╚═╝╚═╝
</code></pre>
<p><a href="https://github.com/LogLabsGit/ZER0/wiki">← Back to Home</a></p>
<hr>
<h1>🔧 Installation</h1>
<h2>Requirements</h2>

  | Requirement
-- | --
OS | Arch Linux or Arch-based (Manjaro, EndeavourOS, etc.)
Python | 3.10 or higher
Shell | bash, zsh or fish


<blockquote>
<p>✅ The installer <strong>never</strong> overwrites your existing shortcuts or personal config.</p>
</blockquote>
<hr>
<h2>Verify the installation</h2>
<pre><code class="language-bash">which zero      # → /home/youruser/.local/bin/zero
zero version    # → ZER0 v1.0.3
</code></pre>
<hr>
<p><strong>Next →</strong> <a href="https://github.com/LogLabsGit/ZER0/wiki/Default-Shortcuts">Default Shortcuts</a></p></body></html>```
  ██████╗ ███████╗██████╗  ██████╗     ██╗    ██╗██╗██╗  ██╗██╗
  ╚════██╗██╔════╝██╔══██╗██╔═████╗    ██║    ██║██║██║ ██╔╝██║
   █████╔╝█████╗  ██████╔╝██║██╔██║    ██║ █╗ ██║██║█████╔╝ ██║
  ██╔═══╝ ██╔══╝  ██╔══██╗████╔╝██║    ██║███╗██║██║██╔═██╗ ██║
  ███████╗███████╗██║  ██║╚██████╔╝    ╚███╔███╔╝██║██║  ██╗██║
  ╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝      ╚══╝╚══╝ ╚═╝╚═╝  ╚═╝╚═╝
```

[[← Back to Home](https://github.com/LogLabsGit/ZER0/wiki)](https://github.com/LogLabsGit/ZER0/wiki)

---

# 🔧 Installation

## Requirements

| | Requirement |
|---|---|
| **OS** | Arch Linux or Arch-based (Manjaro, EndeavourOS, etc.) |
| **Python** | 3.10 or higher |
| **Shell** | bash, zsh or fish |

---

## Step 1 — Check Python version

```bash
python3 --version
```

If below 3.10, update it:

```bash
sudo pacman -S python
```

---

## Step 2 — Clone the repository

```bash
git clone https://github.com/LogLabsGit/ZER0.git
cd ZER0
```

---

## Step 3 — Run the installer

```bash
chmod +x install.sh
./install.sh
```

During installation the installer will:

1. Ask you to choose your language with arrow keys `↑ ↓ + Enter`
2. Verify Python 3.10+
3. Write the `zero` executable to `~/.local/bin/`
4. Add `~/.local/bin` to your PATH
5. Set up `-Z` and `$Z` aliases in your shell config

---

## Step 4 — Reload your shell

```bash
source ~/.bashrc   # bash
source ~/.zshrc    # zsh
```

---

## Step 5 — Open ZER0

```bash
zero
```

> On first launch ZER0 will ask for your name and load all default shortcuts automatically.

---

## What the installer modifies

| File | What it adds |
|---|---|
| `~/.local/bin/zero` | The ZER0 executable |
| `~/.bashrc` / `~/.zshrc` | PATH export + `-Z` and `$Z` aliases |
| `~/.config/fish/config.fish` | fish equivalent |
| `~/.config/zer0/config.json` | Created on first launch |

> ✅ The installer **never** overwrites your existing shortcuts or personal config.

---

## Verify the installation

```bash
which zero      # → /home/youruser/.local/bin/zero
zero version    # → ZER0 v1.0.3
```

---

**Next →** [[Default Shortcuts](https://github.com/LogLabsGit/ZER0/wiki/Default-Shortcuts)](https://github.com/LogLabsGit/ZER0/wiki/Default-Shortcuts)