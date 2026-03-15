<html><head></head><body><pre><code>  ██████╗ ███████╗██████╗  ██████╗     ██╗    ██╗██╗██╗  ██╗██╗
  ╚════██╗██╔════╝██╔══██╗██╔═████╗    ██║    ██║██║██║ ██╔╝██║
   █████╔╝█████╗  ██████╔╝██║██╔██║    ██║ █╗ ██║██║█████╔╝ ██║
  ██╔═══╝ ██╔══╝  ██╔══██╗████╔╝██║    ██║███╗██║██║██╔═██╗ ██║
  ███████╗███████╗██║  ██║╚██████╔╝    ╚███╔███╔╝██║██║  ██╗██║
  ╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝      ╚══╝╚══╝ ╚═╝╚═╝  ╚═╝╚═╝
</code></pre>
<p><a href="https://github.com/LogLabsGit/ZER0/wiki">← Back to Home</a></p>
<hr>
<h1>🤝 Contributing</h1>
<p>Thanks for your interest in contributing to ZER0! Every contribution is welcome.</p>
<hr>
<h2>Ways to contribute</h2>

  | What
-- | --
🐛 | Report a bug
💡 | Suggest a feature or shortcut
🔧 | Submit a Pull Request with code improvements
📝 | Improve the Wiki or README
🌐 | Improve translations


<p><strong>Examples:</strong></p>
<pre><code>feat: add kubectl shortcuts to defaults
fix: arrow selector not clearing correctly on zsh
docs: add fish shell FAQ entry
refactor: simplify pick_lang function
</code></pre>
<hr>
<h2>Contact</h2>
<p><a href="https://github.com/LogLabsGit"><img src="https://img.shields.io/badge/GitHub-LogLabsGit-181717?style=flat-square&amp;logo=github" alt="GitHub"></a>
<a href="https://github.com/LogLabsGit/ZER0"><img src="https://img.shields.io/badge/Repo-ZER0-red?style=flat-square&amp;logo=github" alt="Repo"></a>
<a href="https://github.com/LogLabsGit/ZER0/issues"><img src="https://img.shields.io/badge/Issues-Open-orange?style=flat-square&amp;logo=github" alt="Issues"></a></p>
<hr>
<p><strong>← Previous:</strong> <a href="https://github.com/LogLabsGit/ZER0/wiki/FAQ">FAQ</a> &nbsp;·&nbsp; <a href="https://github.com/LogLabsGit/ZER0/wiki">↑ Back to Home</a></p></body></html>```
  ██████╗ ███████╗██████╗  ██████╗     ██╗    ██╗██╗██╗  ██╗██╗
  ╚════██╗██╔════╝██╔══██╗██╔═████╗    ██║    ██║██║██║ ██╔╝██║
   █████╔╝█████╗  ██████╔╝██║██╔██║    ██║ █╗ ██║██║█████╔╝ ██║
  ██╔═══╝ ██╔══╝  ██╔══██╗████╔╝██║    ██║███╗██║██║██╔═██╗ ██║
  ███████╗███████╗██║  ██║╚██████╔╝    ╚███╔███╔╝██║██║  ██╗██║
  ╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝      ╚══╝╚══╝ ╚═╝╚═╝  ╚═╝╚═╝
```

[[← Back to Home](https://github.com/LogLabsGit/ZER0/wiki)](https://github.com/LogLabsGit/ZER0/wiki)

---

# 🤝 Contributing

Thanks for your interest in contributing to ZER0! Every contribution is welcome.

---

## Ways to contribute

| | What |
|---|---|
| 🐛 | [[Report a bug](https://github.com/LogLabsGit/ZER0/issues/new)](https://github.com/LogLabsGit/ZER0/issues/new) |
| 💡 | [[Suggest a feature or shortcut](https://github.com/LogLabsGit/ZER0/issues/new)](https://github.com/LogLabsGit/ZER0/issues/new) |
| 🔧 | Submit a Pull Request with code improvements |
| 📝 | Improve the Wiki or README |
| 🌐 | Improve translations |

---

## Report a bug

1. Go to [[Issues](https://github.com/LogLabsGit/ZER0/issues)](https://github.com/LogLabsGit/ZER0/issues)
2. Click **New issue**
3. Include:
   - What you did
   - What you expected to happen
   - What actually happened
   - Output of `uname -a` and `python3 --version`

---

## Suggest a feature or default shortcut

Open a [[New Issue](https://github.com/LogLabsGit/ZER0/issues/new)](https://github.com/LogLabsGit/ZER0/issues/new) with:

- **Title:** `[Feature] Your idea here`
- For shortcuts: shortcut name, full command and category

---

## Submit a Pull Request

```bash
# 1. Fork the repo on GitHub, then clone your fork
git clone https://github.com/YOUR_USERNAME/ZER0.git
cd ZER0

# 2. Create a branch
git checkout -b feature/your-feature-name

# 3. Make your changes in install.sh
#    (Python code is embedded inside the heredoc)

# 4. Test everything
bash -n install.sh                          # bash syntax check
bash install.sh                             # run installer
python3 -m py_compile ~/.local/bin/zero    # python syntax check

# 5. Commit
git commit -m "feat: describe your change"

# 6. Push and open a Pull Request against main
git push origin feature/your-feature-name
```

---

## Code style

- All Python code lives **inside** `install.sh` as a heredoc — edit it there directly
- All user-facing strings go in the `STRINGS` dict — keep both `"es"` and `"en"` entries in sync
- New REPL commands must be added to `help_cmds` in **both** languages
- Follow existing indentation and naming conventions

---

## Commit message format

```
<type>: short description
```

| Type | When to use |
|---|---|
| `feat` | New feature or shortcut |
| `fix` | Bug fix |
| `docs` | Wiki, README or comment changes |
| `refactor` | Code restructure without behavior change |
| `chore` | Maintenance, version bump, etc. |

**Examples:**

```
feat: add kubectl shortcuts to defaults
fix: arrow selector not clearing correctly on zsh
docs: add fish shell [FAQ](https://github.com/LogLabsGit/ZER0/wiki/FAQ) entry
refactor: simplify pick_lang function
```

---

## Contact

[![GitHub](https://img.shields.io/badge/GitHub-LogLabsGit-181717?style=flat-square&logo=github)](https://github.com/LogLabsGit)
[![Repo](https://img.shields.io/badge/Repo-ZER0-red?style=flat-square&logo=github)](https://github.com/LogLabsGit/ZER0)
[![Issues](https://img.shields.io/badge/Issues-Open-orange?style=flat-square&logo=github)](https://github.com/LogLabsGit/ZER0/issues)

---

**← Previous:** [FAQ](https://github.com/LogLabsGit/ZER0/wiki/FAQ) &nbsp;·&nbsp; [[↑ Back to Home](https://github.com/LogLabsGit/ZER0/wiki)](https://github.com/LogLabsGit/ZER0/wiki)