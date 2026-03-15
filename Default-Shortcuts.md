<html><head></head><body><pre><code>  ██████╗ ███████╗██████╗  ██████╗     ██╗    ██╗██╗██╗  ██╗██╗
  ╚════██╗██╔════╝██╔══██╗██╔═████╗    ██║    ██║██║██║ ██╔╝██║
   █████╔╝█████╗  ██████╔╝██║██╔██║    ██║ █╗ ██║██║█████╔╝ ██║
  ██╔═══╝ ██╔══╝  ██╔══██╗████╔╝██║    ██║███╗██║██║██╔═██╗ ██║
  ███████╗███████╗██║  ██║╚██████╔╝    ╚███╔███╔╝██║██║  ██╗██║
  ╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝      ╚══╝╚══╝ ╚═╝╚═╝  ╚═╝╚═╝
</code></pre>
<p><a href="https://github.com/LogLabsGit/ZER0/wiki">← Back to Home</a></p>
<hr>
<h1>⚡ Default Shortcuts</h1>
<p>ZER0 ships with <strong>80+ built-in shortcuts</strong> loaded automatically on first launch. You can use, edit or delete any of them.</p>
<blockquote>
<p>To see all your current shortcuts inside ZER0, type <code>list</code></p>
</blockquote>
<hr>
<h2>📦 Package Management — pacman</h2>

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
<p>✅ Default shortcuts are only loaded <strong>once</strong>, on first launch. They never overwrite shortcuts you've added manually.</p>
</blockquote>
<hr>
<p><strong>← Previous:</strong> <a href="https://github.com/LogLabsGit/ZER0/wiki/Installation">Installation</a> &nbsp;·&nbsp; <strong>Next →</strong> <a href="https://github.com/LogLabsGit/ZER0/wiki/Add-and-Edit-Shortcuts">Add &amp; Edit Shortcuts</a></p></body></html>```
  ██████╗ ███████╗██████╗  ██████╗     ██╗    ██╗██╗██╗  ██╗██╗
  ╚════██╗██╔════╝██╔══██╗██╔═████╗    ██║    ██║██║██║ ██╔╝██║
   █████╔╝█████╗  ██████╔╝██║██╔██║    ██║ █╗ ██║██║█████╔╝ ██║
  ██╔═══╝ ██╔══╝  ██╔══██╗████╔╝██║    ██║███╗██║██║██╔═██╗ ██║
  ███████╗███████╗██║  ██║╚██████╔╝    ╚███╔███╔╝██║██║  ██╗██║
  ╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝      ╚══╝╚══╝ ╚═╝╚═╝  ╚═╝╚═╝
```

[[← Back to Home](https://github.com/LogLabsGit/ZER0/wiki)](https://github.com/LogLabsGit/ZER0/wiki)

---

# ⚡ Default Shortcuts

ZER0 ships with **80+ built-in shortcuts** loaded automatically on first launch. You can use, edit or delete any of them.

> To see all your current shortcuts inside ZER0, type `list`

---

## 📦 Package Management — pacman

| Shortcut | Command |
|---|---|
| `upd` | `sudo pacman -Syu` |
| `updf` | `sudo pacman -Syyu` |
| `ins` | `sudo pacman -S` |
| `rem` | `sudo pacman -Rns` |
| `search` | `pacman -Ss` |
| `info` | `pacman -Si` |
| `orphans` | `sudo pacman -Rns $(pacman -Qdtq)` |
| `mirrors` | `sudo reflector --latest 20 --sort rate --save /etc/pacman.d/mirrorlist` |
| `pkgs` | `pacman -Qq \| wc -l` |
| `cache` | `sudo pacman -Scc` |
| `unlock` | `sudo rm /var/lib/pacman/db.lck` |

## 🌍 AUR — yay

| Shortcut | Command |
|---|---|
| `yayu` | `yay -Syu` |
| `yays` | `yay -S` |
| `yayr` | `yay -Rns` |

## ⚙️ Systemd

| Shortcut | Command |
|---|---|
| `sstart` | `sudo systemctl start` |
| `sstop` | `sudo systemctl stop` |
| `srestart` | `sudo systemctl restart` |
| `sstatus` | `sudo systemctl status` |
| `senable` | `sudo systemctl enable` |
| `sdisable` | `sudo systemctl disable` |
| `slist` | `systemctl list-units --type=service --state=running` |
| `jlog` | `journalctl -xe` |
| `jboot` | `journalctl -b` |

## 🌐 Network

| Shortcut | Command |
|---|---|
| `myip` | `curl -s ifconfig.me` |
| `localip` | `ip addr show \| grep 'inet ' \| awk '{print $2}'` |
| `ports` | `ss -tulpn` |
| `ping8` | `ping -c 4 8.8.8.8` |
| `netstat` | `ss -tulpn` |
| `wifis` | `nmcli dev wifi list` |
| `wificon` | `nmcli dev wifi connect` |

## 📁 Files & Directories

| Shortcut | Command |
|---|---|
| `ll` | `ls -lah --color=auto` |
| `la` | `ls -A --color=auto` |
| `lt` | `ls -lAht --color=auto` |
| `mkd` | `mkdir -p` |
| `rmf` | `rm -rf` |
| `cpv` | `cp -v` |
| `mvv` | `mv -v` |
| `duh` | `du -sh *` |
| `dfh` | `df -h` |
| `fhere` | `find . -name` |
| `extract` | `tar -xvf` |
| `targz` | `tar -czvf` |
| `zip` | `zip -r` |
| `unzip` | `unzip` |

## ⚡ Processes

| Shortcut | Command |
|---|---|
| `psg` | `ps aux \| grep` |
| `mem` | `free -h` |
| `cpu` | `lscpu` |
| `top` | `htop` |
| `killp` | `kill -9` |
| `killn` | `killall` |

## 🔧 Git

| Shortcut | Command |
|---|---|
| `gs` | `git status` |
| `ga` | `git add .` |
| `gc` | `git commit -m` |
| `gp` | `git push` |
| `gpl` | `git pull` |
| `gco` | `git checkout` |
| `gb` | `git branch` |
| `gba` | `git branch -a` |
| `glog` | `git log --oneline --graph --decorate` |
| `gdiff` | `git diff` |
| `gstash` | `git stash` |
| `gpop` | `git stash pop` |
| `greset` | `git reset --hard HEAD` |
| `gclean` | `git clean -fd` |
| `gclone` | `git clone` |
| `ginit` | `git init` |
| `gtag` | `git tag` |
| `gfetch` | `git fetch` |

## 🐍 Python

| Shortcut | Command |
|---|---|
| `py` | `python3` |
| `pip` | `pip3` |
| `pipi` | `pip3 install` |
| `pipu` | `pip3 install --upgrade` |
| `venv` | `python3 -m venv venv` |
| `activate` | `source venv/bin/activate` |
| `deact` | `deactivate` |
| `pyserv` | `python3 -m http.server 8080` |

## 🟨 Node / npm

| Shortcut | Command |
|---|---|
| `ni` | `npm install` |
| `nr` | `npm run` |
| `nb` | `npm run build` |
| `nd` | `npm run dev` |
| `nst` | `npm start` |
| `ntest` | `npm test` |
| `nci` | `npm ci` |
| `nlg` | `npm list -g --depth=0` |

## 🐳 Docker

| Shortcut | Command |
|---|---|
| `dps` | `docker ps` |
| `dpsa` | `docker ps -a` |
| `di` | `docker images` |
| `drm` | `docker rm` |
| `drmi` | `docker rmi` |
| `dstop` | `docker stop` |
| `dstart` | `docker start` |
| `dlogs` | `docker logs -f` |
| `dexec` | `docker exec -it` |
| `dprune` | `docker system prune -af` |
| `dcu` | `docker-compose up -d` |
| `dcd` | `docker-compose down` |
| `dcr` | `docker-compose restart` |

## 📝 Editors

| Shortcut | Command |
|---|---|
| `v` | `nvim` |
| `vi` | `nvim` |
| `nano` | `nano` |
| `code` | `code .` |

## 🧭 Navigation

| Shortcut | Command |
|---|---|
| `..` | `cd ..` |
| `...` | `cd ../..` |
| `....` | `cd ../../..` |
| `home` | `cd ~` |
| `cfg` | `cd ~/.config` |
| `zcfg` | `cd ~/.config/zer0` |

## 🔀 Misc

| Shortcut | Command |
|---|---|
| `cls` | `clear` |
| `rld` | `source ~/.bashrc` |
| `path` | `echo $PATH \| tr ':' '\n'` |
| `hist` | `history \| tail -30` |
| `now` | `date '+%Y-%m-%d %H:%M:%S'` |
| `week` | `date +%V` |
| `pubkey` | `cat ~/.ssh/id_rsa.pub` |
| `genkey` | `ssh-keygen -t ed25519 -C` |
| `weather` | `curl wttr.in` |
| `cheat` | `curl cheat.sh/` |
| `speedtest` | `curl -s https://raw.githubusercontent.com/sivel/speedtest-cli/master/speedtest.py \| python3 -` |

---

> ✅ Default shortcuts are only loaded **once**, on first launch. They never overwrite shortcuts you've added manually.

---

**← Previous:** [[Installation](https://github.com/LogLabsGit/ZER0/wiki/Installation)](https://github.com/LogLabsGit/ZER0/wiki/Installation) &nbsp;·&nbsp; **Next →** [[Add & Edit Shortcuts](https://github.com/LogLabsGit/ZER0/wiki/Add-and-Edit-Shortcuts)](https://github.com/LogLabsGit/ZER0/wiki/Add-and-Edit-Shortcuts)