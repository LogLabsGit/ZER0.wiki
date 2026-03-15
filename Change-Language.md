<html><head></head><body><pre><code>  ██████╗ ███████╗██████╗  ██████╗     ██╗    ██╗██╗██╗  ██╗██╗
  ╚════██╗██╔════╝██╔══██╗██╔═████╗    ██║    ██║██║██║ ██╔╝██║
   █████╔╝█████╗  ██████╔╝██║██╔██║    ██║ █╗ ██║██║█████╔╝ ██║
  ██╔═══╝ ██╔══╝  ██╔══██╗████╔╝██║    ██║███╗██║██║██╔═██╗ ██║
  ███████╗███████╗██║  ██║╚██████╔╝    ╚███╔███╔╝██║██║  ██╗██║
  ╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝      ╚══╝╚══╝ ╚═╝╚═╝  ╚═╝╚═╝
</code></pre>
<p><a href="https://github.com/LogLabsGit/ZER0/wiki">← Back to Home</a></p>
<hr>
<h1>🌐 Change Language</h1>
<p>ZER0 supports <strong>Spanish</strong> and <strong>English</strong>. The language affects all messages, prompts, help text and command descriptions inside ZER0.</p>
<blockquote>
<p>Shortcut names (<code>upd</code>, <code>gs</code>, etc.) are the same in both languages.</p>
</blockquote>
<hr>
<h2>During installation</h2>
<p>Before anything else, the installer shows an interactive selector:</p>
<pre><code>  Choose your language:

  ▶ Spanish
    English
</code></pre>
<p>Use <code>↑</code> <code>↓</code> to move between options and <code>Enter</code> to confirm.</p>
<hr>
<h2>After installation — change at any time</h2>
<p>Open ZER0 and type:</p>
<pre><code>[youruser@ZER0 ~]$ lang
</code></pre>
<p>The same arrow key selector appears. Your choice is saved immediately to <code>~/.config/zer0/config.json</code> and takes effect right away — no restart needed.</p>
<hr>
<h2>Edit manually</h2>
<pre><code class="language-bash">nano ~/.config/zer0/config.json
</code></pre>
<p>Change the <code>lang</code> field:</p>
<pre><code class="language-json">{
  "name": "YourName",
  "lang": "en",
  "aliases": { }
}
</code></pre>

Value | Language
-- | --
"es" | Spanish
"en" | English


<hr>
<p><strong>← Previous:</strong> <a href="https://github.com/LogLabsGit/ZER0/wiki/Internal-Commands">Internal Commands</a> &nbsp;·&nbsp; <strong>Next →</strong> <a href="https://github.com/LogLabsGit/ZER0/wiki/Update-and-Uninstall">Update &amp; Uninstall</a></p></body></html>```
  ██████╗ ███████╗██████╗  ██████╗     ██╗    ██╗██╗██╗  ██╗██╗
  ╚════██╗██╔════╝██╔══██╗██╔═████╗    ██║    ██║██║██║ ██╔╝██║
   █████╔╝█████╗  ██████╔╝██║██╔██║    ██║ █╗ ██║██║█████╔╝ ██║
  ██╔═══╝ ██╔══╝  ██╔══██╗████╔╝██║    ██║███╗██║██║██╔═██╗ ██║
  ███████╗███████╗██║  ██║╚██████╔╝    ╚███╔███╔╝██║██║  ██╗██║
  ╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝      ╚══╝╚══╝ ╚═╝╚═╝  ╚═╝╚═╝
```

[[← Back to Home](https://github.com/LogLabsGit/ZER0/wiki)](https://github.com/LogLabsGit/ZER0/wiki)

---

# 🌐 Change Language

ZER0 supports **Spanish** and **English**. The language affects all messages, prompts, help text and command descriptions inside ZER0.

> Shortcut names (`upd`, `gs`, etc.) are the same in both languages.

---

## During installation

Before anything else, the installer shows an interactive selector:

```
  Choose your language:

  ▶ Spanish
    English
```

Use `↑` `↓` to move between options and `Enter` to confirm.

---

## After installation — change at any time

Open ZER0 and type:

```
[youruser@ZER0 ~]$ lang
```

The same arrow key selector appears. Your choice is saved immediately to `~/.config/zer0/config.json` and takes effect right away — no restart needed.

---

## Edit manually

```bash
nano ~/.config/zer0/config.json
```

Change the `lang` field:

```json
{
  "name": "YourName",
  "lang": "en",
  "aliases": { }
}
```

| Value | Language |
|---|---|
| `"es"` | Spanish |
| `"en"` | English |

---

## What changes with the language

| Element | Changes |
|---|---|
| Welcome screen | ✅ |
| First-run prompts | ✅ |
| `help` command descriptions | ✅ |
| Error and success messages | ✅ |
| `about` labels | ✅ |
| Exit message | ✅ |
| Shortcut names | ❌ Always the same |

---

**← Previous:** [[Internal Commands](https://github.com/LogLabsGit/ZER0/wiki/Internal-Commands)](https://github.com/LogLabsGit/ZER0/wiki/Internal-Commands) &nbsp;·&nbsp; **Next →** [[Update & Uninstall](https://github.com/LogLabsGit/ZER0/wiki/Update-and-Uninstall)](https://github.com/LogLabsGit/ZER0/wiki/Update-and-Uninstall)