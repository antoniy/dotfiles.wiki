# Software & Tools

Here is a list of most of the software and tools I use on a day to day basis. There are also specialized items listed or duplicates of stuff I used before I replaced them with other tools but they are still my backups. I've omitted most basic system installation tools for X, networking, video drivers, linux base, etc.

<!-- vim-markdown-toc GFM -->

* [Terminal](#terminal)
* [Text Editor](#text-editor)
* [Shell & Tools](#shell--tools)
* [X and WMs](#x-and-wms)
* [Notification Daemon](#notification-daemon)
* [Browsers](#browsers)
* [File Managers](#file-managers)
* [Images, Audio & Video](#images-audio--video)
* [Presentation](#presentation)
* [PDF Viewer](#pdf-viewer)
* [Fonts](#fonts)
* [Security](#security)
* [Backup & Synchronization](#backup--synchronization)
* [Monitoring](#monitoring)
* [Archivers](#archivers)
* [Social](#social)
* [Download Utilities](#download-utilities)
* [Keyboard](#keyboard)
* [VPN](#vpn)
* [Chat & IM](#chat--im)
* [Misc](#misc)
* [Networking](#networking)
* [System](#system)
* [Virtualization & Conternarization](#virtualization--conternarization)
* [Development](#development)
* [IntelliJ IDEA Plugins](#intellij-idea-plugins)
* [Browser Extensions](#browser-extensions)
* [Ham Radio](#ham-radio)
* [Subtitles](#subtitles)
* [MacOSX Specific Tools](#macosx-specific-tools)

<!-- vim-markdown-toc -->

## Terminal

* [st](https://st.suckless.org/): I use a suckless terminal build with a set of patches suitable for my uses ([dotfiles](https://github.com/antoniy/st))
* [termite](https://github.com/thestinger/termite/): My fallback terminal of choice is termite ([dotfiles](https://github.com/antoniy/dotfiles/blob/master/.config/termite/config))

## Text Editor

* [neovim](https://neovim.io/): drop-in replacement fork of Vim
* [sublime text](https://www.sublimetext.com/): gui text editor - great for editting text, multiple cursors, etc.
* [VSCode](https://code.visualstudio.com/): text editor with many IDE-like features, lots of plugins and cross-platform

## Shell & Tools

* [zsh](http://zsh.sourceforge.net/): powerful shell with lots of features ([dotfiles](https://github.com/antoniy/dotfiles/blob/master/.config/zsh/.zshrc))
* [zplug](https://github.com/zplug/zplug): plugin manager for ZSH
* [tmux](https://github.com/tmux/tmux): tmux is part of my "essential package" and it does not need any introduction ([dotfiles](https://github.com/antoniy/dotfiles/blob/master/.tmux.conf))
* [exa](https://the.exa.website/): modern ls replacement with nice visuals and easy to use features
* [fzf](https://github.com/junegunn/fzf): fuzzy finder written in go: opinioated find alternative - faster, colors, easier features
* [the_silver_searcher](https://github.com/ggreer/the_silver_searcher): code searcher tool. I use it as a dependency of `fzf.vim` Vim plugin.
* [fd](https://github.com/sharkdp/fd): opinioated find alternative - faster, colors, a lot of features (close to find)
* [highlight](http://www.andre-simon.de/doku/highlight/highlight.php): source code to formatted text converted - very useful for highlighting code and config files in the shell
* [bat](https://github.com/sharkdp/bat): `cat` with syntax highlighting and numbers
* [delta](https://github.com/dandavison/delta): more human readable diffs: use that before `diff-so-fancy`
* [diff-so-fancy](https://github.com/so-fancy/diff-so-fancy): more human readable diffs - git configuration in the project readme
* [grc](https://github.com/garabik/grc): generic colorizer - colorize the contents of files or output of other tools
* [fasd](https://github.com/clvv/fasd): productivity tool - quick access to files and directories
* [dmenu](https://tools.suckless.org/dmenu/): general purpose menu tool part of the suckless project
* [j4-dmenu-desktop](https://github.com/enkore/j4-dmenu-desktop): dmenu with the ability to find .desktop files and start applications
* [odt2txt](https://github.com/dstosberg/odt2txt): converter for ODT to text - used for previewing file content
* [pdftotext](https://github.com/jalan/pdftotext): used for previewing PDFs as text
* [mupdf-tools](https://www.mankier.com/1/mutool): used for previewing PDFs as text using `mutool` command
* [jq](https://github.com/stedolan/jq/): command-line JSON processor
* [yq](https://github.com/kislyuk/yq): command-line YAML/XML processor
* [fx](https://github.com/antonmedv/fx): command-line JSON viewer
* [terminal_markdown_viewer](https://github.com/axiros/terminal_markdown_viewer): styled terminal markdown viewer
* [pet](https://github.com/knqyf263/pet): Simple command-line snippet manager, written in Go.
* [up](https://github.com/akavel/up): Ultimate Plumber is a tool for writing Linux pipes with instant live preview
* [buku](https://github.com/jarun/buku): browser independent CLI bookmarks manager
* [thefuck](https://github.com/nvbn/thefuck): Correct you previous command based on lots of rules
* [wttr.in](https://github.com/chubin/wttr.in): Online weather http endpoint that outputs all kinds of weather format for terminal use
* [stow](https://www.gnu.org/software/stow/): symlink manager used in for dotfiles management
* [vidir](https://github.com/trapd00r/vidir): useful script for bulk rename/delete filenames - already incorporated into `.local/bin/vidir`

## X and WMs

* Xorg utilities
  * [xdg-utils](https://www.freedesktop.org/wiki/Software/xdg-utils/): tools to interact with desktop environment:
    * **xdg-desktop-menu** - *Install desktop menu items*
    * **xdg-desktop-icon** - *Install icons on the user's desktop*
    * **xdg-email** - *Compose a new email in the user's preferred email client, potentially with subject and other info filled in*
    * **xdg-icon-resource** - *Install icon resources*
    * **xdg-mime** - *Query and install MIME types and associations*
    * **xdg-open** - *Open a URL in the user's preferred application that handles the respective URL or file type*
    * **xdg-screensaver** - *Enable, disable, or suspend the screensaver*
    * **xdg-settings** - *Get or set the default web browser and URL handlers*
  * [xclip](https://github.com/astrand/xclip): command-line utility to work with X11 server clipboard
  * [xsel](http://www.vergenet.net/~conrad/software/xsel/): command-line interface to X11 clipboard
  * [xdo](https://github.com/baskerville/xdo): small X utility to perform actions on windows
  * [xdotool](https://github.com/jordansissel/xdotool): command-line X11 automation tool
  * [xwininfo](https://linux.die.net/man/1/xwininfo): X window information
  * [xprop](https://linux.die.net/man/1/xprop): X window properties inspector
  * [xautolock](https://linux.die.net/man/1/xautolock): automatic lock/screensaver trigger
  * [xset](https://linux.die.net/man/1/xset): preference utility for X
  * [xev](https://linux.die.net/man/1/xev): print contents of X events. example: `xev -event keyboard`
  * [xsetroot](https://linux.die.net/man/1/xsetroot): X root window parameter set utility - used for setting mouse pointer style.
  * [i3lock](https://i3wm.org/i3lock/): simple and lightweight screen locker
  * [picom](https://github.com/yshui/picom): compositor for WM

* Window Manager
  * [xmonad](http://xmonad.org/): feature rich and awesome window manager ([dotfiles](https://github.com/antoniy/dotfiles/blob/master/xmonad/.xmonad/xmonad.hs))
  * [xmobar](https://xmobar.org/): nice customizable companion panel for xmonad ([dotfiles](https://github.com/antoniy/dotfiles/blob/master/xmobar/.config/xmobar/))

* Old configs
  * [i3-gaps](https://github.com/Airblader/i3): a clone of [i3](https://i3wm.org/) WM with more features ... and gaps ([dotfiles](https://github.com/antoniy/dotfiles/blob/master/.config/i3/config))
  * [i3status](https://i3wm.org/i3status/): generate status bar for i3blocks, dzen2, xmobar and others
  * [polybar](https://polybar.github.io/): build nice status bars ([dotfiles](https://github.com/antoniy/dotfiles/blob/master/.config/polybar/config))

## Notification Daemon

* [dunst](https://dunst-project.org/): lightweight, customizable notification daemon ([dotfiles](https://github.com/antoniy/dotfiles/blob/master/.config/dunst/dunstrc))

## Browsers

* [firefox](https://www.mozilla.org/en-US/firefox/): my main browser
* [Opera](https://www.opera.com/): fallback browser build on chromium
* [Chromium](https://www.chromium.org/Home): fallback browser
* [qutebrowser](http://www.qutebrowser.org/): lightweight browser with support of vim bindings
* [lynx](https://lynx.browser.org/): text-based browser
* [surf](https://surf.suckless.org/): lightweight and fast browser, part of suckless utilities, useful to use in combination with command-line tools to open stuff in a lightweight browser
* [w3m](http://w3m.sourceforge.net/): minimal browser and pager - used for files preview
* [elinks](http://elinks.or.cz/): feature rich text mode browser

## File Managers

* [nnn](https://github.com/jarun/nnn): super fast and small file manager with bulk rename support + many other features
* [lf](https://github.com/gokcehan/lf): ranger-like file manager written in go an works way faster than ranger. Use it as my main terminal file manager. ([dotfiles](https://github.com/antoniy/dotfiles/blob/master/.config/lf/lfrc))
* [ranger](https://github.com/ranger/ranger): terminal file manager written in python with lots of features. It's my backup file manager.
* [pcmanfm](https://wiki.lxde.org/en/PCManFM): LXDE file manager for GUI work

## Images, Audio & Video

* [sxiv](https://github.com/muennich/sxiv): Simple X Image Viewer - lightweight and fully functional image viewer.
* [feh](https://github.com/derf/feh): Fast and lightweight image viewer - I use it to set my wallpaper.
* [gimp](https://www.gimp.org/) - for various image manipulations
* [audacity](https://www.audacityteam.org/): audio editting software
* [ffmpeg](https://ffmpeg.org/): no comment - anyone need that even if he doesn't know it
* [mpv](https://mpv.io/): my preferred video player
* [vlc](https://www.videolan.org/vlc/): my fallback video player
* mediainfo: information about video and audio files
* [handbrake](https://handbrake.fr/): GUI tool for converting video from/to any format
* [pulseaudio](https://www.freedesktop.org/wiki/Software/PulseAudio/): sound system I use
* [pulsemixer](https://github.com/GeorgeFilipkin/pulsemixer): pulse audio CLI mixer
* [pavucontrol](https://freedesktop.org/software/pulseaudio/pavucontrol/): control mixer for PulseAudio
* [shotcut](https://shotcut.org/): open source video editor
* [openshot](https://www.openshot.org/): another open source video editor
* [unflac](https://github.com/ftrvxmtrx/unflac): split flac files
* [Peek](https://github.com/phw/peek): simple screen recorder that allows making gif screencasts in seconds
* [screenkey](https://gitlab.com/wavexx/screenkey): screencast tool to display keys pressed
* [kdenlive](https://kdenlive.org/): open-source non-linear video editor
* [asciinema](https://asciinema.org/): record and share terminal sessions in a text-based form - no video involved
* [beets](https://github.com/beetbox/beets/): awesome music library manager and tagger

## Presentation

* [sent](https://tools.suckless.org/sent/): very simple and efficient tool for creating and rendering a presentation out of plain text files - part of the suckless tools

## PDF Viewer

* [zathura](https://github.com/pwmt/zathura): document viewer - very lightweight, vim bindings
  - [zathura-pdf-mupdf](https://github.com/pwmt/zathura-pdf-mupdf): PDF support
  - [zathura-djvu](https://github.com/pwmt/zathura-djvu): DjVU support
  - [zathura-ps](https://github.com/pwmt/zathura-ps): PostScript support

## Fonts

* [Nerd Fonts](https://www.nerdfonts.com/): patched fonts with lots of glyphs and icons
  - [InconsolataLGC Nerd Font Mono](https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts/InconsolataLGC): Inconsolata nerd font with Cyrillic support
* [Source Code Pro](https://adobe-fonts.github.io/source-code-pro/): nice font for code editors and IDEs

## Security

* [gnupg](https://gnupg.org/): open-source OpenPGP implementation
* [VeraCrypt](https://www.veracrypt.fr/): disk encryption tool - create encrypted volumes in files or encrypt the actual partition itself
* [cryptomator](https://cryptomator.org/): open source tool for client-side encryption of cloud files
* [bitwarden](https://bitwarden.com/): bitwarden password manger desktop app
* [keybase](https://keybase.io/): secure communication, communites, files, git, etc. app
* [pass](https://www.passwordstore.org/): password manager for the terminal

## Backup & Synchronization

* [rsync](https://rsync.samba.org/): incremental file transfer and sync
* [rClone](https://rclone.org/): rsync for the Cloud - synchronizes with many, many different cloud storage providers
* [syncthing](https://syncthing.net/): personal file sync between devices and self-hosted servers
* [duplicity](http://duplicity.nongnu.org/): encrypted backup utility for local, remote and cloud using rsync algorithm
* [filezilla](https://filezilla-project.org/): FTP, SFTP, FTPS utility to work with remote FTP servers
* [timeshift](https://github.com/teejee2008/timeshift/): linux system backup/restore/snapshots tool

## Monitoring

* [htop](https://hisham.hm/htop/): much better and colorful alternative to `top` for process viewer ([dotfiles](https://github.com/antoniy/dotfiles/blob/master/.config/htop/htoprc))
* [glances](https://nicolargo.github.io/glances/): system monitoring similar to `htop` but showing more information
* [nmon](http://nmon.sourceforge.net/pmwiki.php): network monitoring CLI tool
* [gotop](https://github.com/cjbassi/gotop): another brother of `htop` with CLI
* [powertop](https://01.org/powertop/): CLI tool for monitoring power consumption

## Archivers

* bzip2, gzip, p7zip, zip, unzip, unrar, xz, tar, unace
* [atool](http://www.nongnu.org/atool/): Script for managing various file archives - used for preview
* [xarchiver](https://sourceforge.net/projects/xarchiver/): frontend for multiple archive tools - 7z, zip, rar, tar, bzip2, gzip, etc.

## Social

* [youtube-viewer](https://github.com/trizen/youtube-viewer): lightweight CLI app for searching and streaming youtube videos from command line
* [rtv](https://github.com/michael-lazar/rtv): command-line Reddit browser

## Download Utilities

* [wget](https://www.gnu.org/software/wget/): download utility
* [curl](https://curl.haxx.se/): command-line tool to transfer data to/from endpoints - HTTP, FTP, IMAP, LDAP, POP3, and many more
* [httpie](https://httpie.org/): command-line HTTP client with nice interface, colors and lots of features
* [youtube-dl](http://ytdl-org.github.io/youtube-dl/): command-line tool for downloading audio and video streams from hundreds of different sources (not just YouTube)
* [qbittorrent](https://www.qbittorrent.org/): robust and fast torrent client with GUI
* [rtorrent](https://github.com/rakshasa/rtorrent): command-line fast torrent client with lots of features
* [transmission](https://github.com/transmission/transmission): used only `transmission-show` utility for previewing `.torrent` files
 
## Keyboard

* [xcape](https://github.com/alols/xcape): allows to set additional behavior to a modifier key when pressed and release on its own. I use it to remap **Caps Lock** key to **Escape** when pressed alone (not in a combination with another key).
* [xorg-setxkbmap](https://linux.die.net/man/1/setxkbmap): utility that comes with Xorg which allow us to set keyboard layouts and modifier keys behavior. I also use it to map **Caps Lock** key to act as **Ctrl** key when pressed in combination with another key.
* [sxhkd](https://github.com/baskerville/sxhkd): Simple X hotkey daemon
* [sbxkb](https://www.freebsdsoftware.org/x11/sbxkb.html): keyboard layout indicator and switcher for status bars
* [xkb-switch](https://github.com/ierton/xkb-switch): switch X keyboard layouts from command line (dependency of vim-xkbswitch)

## VPN

* [wireguard](https://www.wireguard.com/): fast, modern, lightweight, stealthy VPN tool

## Chat & IM

* [weechat](https://weechat.org/): CLI extensible chat client with multiple protocol support
* [hexchat](https://hexchat.github.io/): GUI IRC client based on XChat
* [telegram](https://telegram.org/): no comment
* [viber](https://www.viber.com/): even less comment
* [skype](https://www.skype.com/): why is that even here?
* [slack](https://slack.com/): team-based chat
* [discord](https://discordapp.com/): team-based chat platform - mostly for gaming and communities

## Misc

* [maim](https://github.com/naelstrof/maim): command line screenshot utility
* [imagemagick](https://imagemagick.org/): command line image processing tools
* [xbanish](https://github.com/jcs/xbanish): simple tool to hide mouse cursor when typing
* [protonmail-bridge](https://protonmail.com/bridge/): exposes IMAP/SMTP endpoints to be able to use other mail clients for ProtonMail
* [redshift](https://github.com/jonls/redshift): small tool which changes color temperature of the screen based on sunrise/sunset and geolocation information
* [calibre](https://calibre-ebook.com/): ebook management software

## Networking

* [net-tools](http://net-tools.sourceforge.net/): networking tools - arp, ifconfig, netstat, route, etc.
* [bind-tools](https://www.isc.org/dns-tools/): DNS tools package with lots of utilities - dig, nslookup, etc
* [network-manager](https://gitlab.freedesktop.org/NetworkManager/NetworkManager): network manager daemon
  * **network-manager-applet**: network manager status bar applet
  * **network-manager-editor**: network manager GUI connection editor 
  * **network-manager-vpnc**: VPN plugin for VPNC
  * **network-manager-openvpn**: VPN plugin for OpenVPN
  * **network-manager-pptp**: VPN plugin for PPTP
  * **network-manager-openconnect**: VPN plugin for OpenConnect
* [ethercap](https://www.ettercap-project.org/): suite for MITM attacks - traffic sniffer
  * **ettercap-gtk**: GTK GUI for ettercap
* [nmap](https://nmap.org/): host, network, port, security scanner
* [inetutils](https://www.gnu.org/software/inetutils/manual/inetutils.html): a collection of common network utils
* [iputils:](http://www.skbuff.net/iputils/) network monitoring tools - including ping
* [iproute2](https://git.kernel.org/pub/scm/network/iproute2/iproute2.git): IP routing utilities
* [openssh](https://www.openssh.com/): SSH client and server
* [mosh](https://github.com/mobile-shell/mosh/): UDP based alternative to SSH with roaming support (use SSH authentication) and does not requre root access to run
* [socat](http://www.dest-unreach.org/socat/): multipurpose relay tool
* [wireshark](https://www.wireshark.org/): GUI-based network protocol analyzer and traffic sniffer
* [speedtest-cli](https://github.com/sivel/speedtest-cli): CLI interface for speedtest.net

## System

* [yay](https://github.com/Jguer/yay): AUR helper written in Go
* [cronie](https://github.com/cronie-crond/cronie): cron daemon
* [findutils](https://www.gnu.org/software/findutils/) - common find tools - find, locate, xargs, updatedb
* [gawk](https://www.gnu.org/software/gawk/): additional text processor to awk
* [lsof](https://people.freebsd.org/~abe/): files, sockets, processes information tool
* [gparted](https://gparted.org/): partition manager
* [ncdu](https://dev.yorhel.nl/ncdu): disk usage analyzer for the terminal with ncurses interface
* [ntfs-3g](https://www.tuxera.com/community/open-source-ntfs-3g/): open source ntfs driver

## Virtualization & Conternarization

* [docker](https://www.docker.com/): container management for Linux
  * **docker-compose**
* [VirtualBox](https://www.virtualbox.org/): virtualization software

## Development

* [git](https://git-scm.com/): distributed VCS
* [hub](https://github.com/github/hub): command-line wrapper for git to work with GitHub
* [gradle](https://gradle.org/): java build and dependency management tool
* [maven](https://maven.apache.org/): java build and dependency management tool
* [sbt](https://github.com/sbt/sbt): scala build tool
* [OpenJDK](http://openjdk.java.net/): Java development kit
* [scala](https://www.scala-lang.org/): Scala language and runtime
* [cloc](https://github.com/AlDanial/cloc): count lines of code, comments, physical lines, etc.
* [jetbrains-toolbox](https://www.jetbrains.com/toolbox-app/): JetBrains app installer and launcher
    * [IntelliJ IDEA](https://www.jetbrains.com/idea/): best Java IDE
* [VisualVM](https://visualvm.github.io/): jvm monitoring GUI tool

## IntelliJ IDEA Plugins

* [.ignore](https://github.com/JetBrains/idea-gitignore): support for various VCS ignore files
* [AceJump](https://github.com/acejump/AceJump): jump to any symbol in the editor with a keybinding
* [BashSupport](https://github.com/BashSupport/BashSupport): bash and shell script language support
* [CheckStyle-IDEA](https://github.com/jshiell/checkstyle-idea): CheckStyle inspection plugin
* [CSV Plugin](https://github.com/SeeSharpSoft/intellij-csv-validator): CSV highlighting, validation and formatter
* [Grep Console](https://github.com/krasa/GrepConsole): grep functionality for the console tab
* [HOCON](https://github.com/AVSystem/intellij-hocon): HOCON format highlighting, validation, formatter, breadcrumbs, etc.
* [Key Promoter X](https://github.com/halirutan/IntelliJ-Key-Promoter-X): train yourself to use the IDE keybindings more efficiently
* [IdeaVim](https://github.com/JetBrains/ideavim): Vim emulation for IntelliJ
* [IdeaVim-EasyMotion](https://github.com/AlexPl292/IdeaVim-EasyMotion): enables the easymotion ideavim plugin
* [Lombok](https://github.com/mplushnikov/lombok-intellij-plugin): Project Lombok plugin for IntelliJ
* [Scala](https://github.com/JetBrains/intellij-scala): Scala language support
* [Statistic](https://plugins.jetbrains.com/plugin/4509-statistic): shows project statistics
## Browser Extensions

* [Bitwarden](https://addons.mozilla.org/en-US/firefox/addon/bitwarden-password-manager/): bitwarden password manager plugin
* [uBlock Origin](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/): very customizable blocker plugin with lots of features
* [Decentraleyes](https://addons.mozilla.org/en-US/firefox/addon/decentraleyes/): prevents tracking by CDNs by caching locally
* [HTTPS Everywhere](https://addons.mozilla.org/en-US/firefox/addon/https-everywhere/): tries to open every site over HTTPS and if not possible prompts the user if he wants the non-secure version
* [Vimium-FF](https://addons.mozilla.org/en-US/firefox/addon/vimium-ff/): vim key bindings for the browser
* [Cookie Autodelete](https://addons.mozilla.org/en-US/firefox/addon/cookie-autodelete/): automatically delete cookies from all websites (there are also whitelist for sites to ignore)

## Ham Radio

* **rtl-sdr**: RTL SDR driver
* [chirp](https://chirp.danplanet.com/projects/chirp/wiki/Home): open source software for programming amateur radio
* [gqrx](http://gqrx.dk/): open source software-defined radio - SDR
* [gnuradio](https://www.gnuradio.org/): open source software for signal processing and implement software radios
* [fldigi](http://www.w1hkj.com/): software for digital work, remote controlling radio from a PC, etc
* [klog](https://www.klog.xyz/): HAM radio logger
* [kochmorse](https://github.com/hmatuschek/kochmorse): Morse code tutor based on Koch method

## Subtitles

* [subdl](https://pypi.org/project/subdl/): subtitle downloader for movies and tv series
* [subdownloader](https://www.subdownloader.net/): GUI based subtitle downloader
* [SubtitleEditor](https://sourceforge.net/projects/subtitleeditor/): Subtitle editor
* [SubtitleEdit](https://www.nikse.dk/SubtitleEdit/): Subtitle editor

## MacOSX Specific Tools

* [iterm2](https://iterm2.com/): terminal emulator with dropdown support
* [karabiner](https://pqrs.org/osx/karabiner/): keyboard remap tool for MacOSX ([dotfiles](https://github.com/antoniy/dotfiles/blob/master/.config/karabiner/karabiner.json))
* [f.lux](https://justgetflux.com/): screen color temperature auto adjustment tool
* [Clocker](https://github.com/n0shake/Clocker): show multiple timezone clocks in the status bar
* [Scroll Reverser](https://pilotmoon.com/scrollreverser/): configure the scroll direction for mouse and trackpad to make it sane again

