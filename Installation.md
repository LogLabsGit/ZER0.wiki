<html><head></head><body><h1>Installation</h1>
<h2>Requirements</h2>
<ul>
<li><strong>OS:</strong> Arch Linux (or Arch-based: Manjaro, EndeavourOS, etc.)</li>
<li><strong>Python:</strong> 3.10 or higher</li>
<li><strong>Shell:</strong> bash, zsh or fish</li>
</ul>
<hr>
<h2>Check your Python version</h2>
<pre><code class="language-bash">python3 --version
</code></pre>
<p>If it's below 3.10, update it:</p>
<pre><code class="language-bash">sudo pacman -S python
</code></pre>
<hr>
<h2>Install</h2>
<pre><code class="language-bash"># 1. Clone the repository
git clone https://github.com/LogLabsGit/ZER0.git

# 2. Enter the folder
cd ZER0

# 3. Give the installer permission
chmod +x install.sh

# 4. Run the installer
./install.sh
</code></pre>
<p>During installation the installer will:</p>
<ol>
<li>Ask you to choose your language with arrow keys <code>↑↓ + Enter</code></li>
<li>Verify Python 3.10+</li>
<li>Write the <code>zero</code> executable to <code>~/.local/bin/</code></li>
<li>Add <code>~/.local/bin</code> to your PATH</li>
<li>Set up <code>-Z</code> and <code>$Z</code> as aliases in your shell config</li>
</ol>
<hr>
<h2>After installation</h2>
<p>Reload your shell so the changes take effect:</p>
<pre><code class="language-bash">source ~/.bashrc   # bash
source ~/.zshrc    # zsh
</code></pre>
<p>Then open ZER0 with any of:</p>
<pre><code class="language-bash">zero
-Z
$Z
</code></pre>
<p>On first launch, ZER0 will ask for your name and load all default shortcuts automatically.</p>
<hr>
<h2>What the installer modifies</h2>

File | What it adds
-- | --
~/.local/bin/zero | The ZER0 executable
~/.bashrc / ~/.zshrc | PATH export + -Z and $Z aliases
~/.config/fish/config.fish | fish equivalent
~/.config/zer0/config.json | Created on first launch


<blockquote>
<p>El instalador <strong>nunca</strong> sobreescribe tus atajos ni tu configuración existente. Solo agrega un bloque claramente marcado a tus archivos de shell.</p>
</blockquote>
<hr>
<h2>Verificar la instalación</h2>
<pre><code class="language-bash">which zero          # debería mostrar ~/.local/bin/zero
zero --version      # debería imprimir ZER0 v1.0.3
</code></pre></body></html>