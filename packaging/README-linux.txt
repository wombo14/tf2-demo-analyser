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
