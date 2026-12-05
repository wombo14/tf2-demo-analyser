DEMO ANALYSIS (LINUX) - with built-in 3D demo player
====================================================

Finds suspicious players in Team Fortress 2 demos (.dem files) and lets you
watch any moment in 3D, without opening TF2.


WHAT YOU NEED
-------------
- 64-bit Linux with glibc 2.35 or newer (Ubuntu 22.04, Debian 12, Fedora 36,
  Arch, SteamOS 3 and newer all work), on X11 or Wayland
- Team Fortress 2 installed through Steam (native, Flatpak or Snap Steam all
  work). The 3D player reads the maps, models and animations straight from
  your TF2 folder. TF2 does not need to be running.
- OpenGL 3.3 graphics drivers (any PC that runs TF2 is fine)
- ALSA for sound in the 3D player (libasound2 / alsa-lib; installed on almost
  every desktop, PipeWire and PulseAudio provide it)
- A file dialog: the desktop portal (xdg-desktop-portal, included with
  GNOME, KDE and most desktops) or zenity. Without either, Open... can't
  show one; drag demos onto the window instead.
- Optional: ffmpeg, to save clips from the 3D player
- Optional: wl-copy (wl-clipboard) on Wayland, or xclip / xsel on X11, to
  copy a demo file to the clipboard


HOW TO START
------------
1. Extract this folder anywhere:  tar -xzf Demo-Analysis-linux-x86_64.tar.gz
2. Run "./demo-analysis" from the "Demo Analysis" folder (or double-click it
   in your file manager).
3. Click Open..., pick a demo (TF2 keeps them in
   ~/.local/share/Steam/steamapps/common/Team Fortress 2/tf/demos), then
   Analyse.

If the TF2 folder isn't found automatically, set it in the settings or start
the program with the TF2_DIR environment variable pointing at it.

The command line version is "./demo-analysis-cli"; run it with --help.

GUIDE.md is the full user guide. Settings, clips and the update are kept next
to the program, so keep the folder somewhere you can write to.


WINDOWS SUBSYSTEM FOR LINUX (WSL)
---------------------------------
It also runs in WSL 2 on Windows 11. The window uses X11 there, because
WSLg's Wayland compositor crashes on it. A fresh Ubuntu needs:
  sudo apt install libasound2t64 libasound2-plugins libxkbcommon-x11-0 zenity
(libasound2 instead of libasound2t64 on Ubuntu 22.04). For sound, create
~/.asoundrc with these two lines:
  pcm.!default pulse
  ctl.!default pulse
Point TF2_DIR at the TF2 folder on the Windows drive, for example:
  TF2_DIR="/mnt/c/Program Files (x86)/Steam/steamapps/common/Team Fortress 2" ./demo-analysis
If WSL can't use the graphics card, drawing falls back to the CPU and the
3D player is slow.
