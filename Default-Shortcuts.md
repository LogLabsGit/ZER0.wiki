<html><head></head><body><h1>Default Shortcuts</h1>
<p>ZER0 comes with <strong>80+ built-in shortcuts</strong> loaded automatically on first launch. You can use, edit, or delete any of them.</p>
<blockquote>
<p>To see all your current shortcuts inside ZER0: type <code>list</code></p>
</blockquote>
<hr>
<h2>📦 Package Management (pacman)</h2>

Shortcut | Command
-- | --
upd | sudo pacman -Syu
updf | sudo pacman -Syyu
ins | sudo pacman -S
rem | sudo pacman -Rns
search | pacman -Ss
info | pacman -Si
orphans | sudo pacman -Rns $(pacman -Qdtq)
mirrors | sudo reflector --latest 20 --sort rate --save /etc/pacman.d/mirrorlist
pkgs | pacman -Qq \| wc -l
cache | sudo pacman -Scc
unlock | sudo rm /var/lib/pacman/db.lck


<hr>
<blockquote>
<p><strong>Nota:</strong> Los atajos por defecto solo se cargan una vez, en el primer inicio. Nunca sobreescriben los atajos que hayas agregado tú.</p>
</blockquote></body></html>