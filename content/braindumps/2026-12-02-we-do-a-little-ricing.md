+++
title = "We Do A Little Ricing"
date = 2026-12-02
updated = 2026-12-02
path = "2026/12/02/we-do-a-little-ricing"
aliases = ["2026/12/02/we-do-a-little-ricing.html"]
description = "Just a little writeup about my current setup"

[extra]
keywords = ["niri", "hyprland", "bspm", "i3wm", "rofi", "wezterm", "kitty", "simple terminal", "ghostty", "waybar", "emacs", "nvim"]
+++

![Image showing desktop with rofi opened with a blur](/assets/static/imgs/rice/rofi.jxl)

Hallo, Guten Tag!

I have started using Linux back then in 2020, so that time the concept of ricing was still new to me. I was using `Pop!_OS` back in the day.
That's when I met this guy, who eventually became my long time friend. He introduced me to the world of ricing, and I was introduced to the tiling window managers.
I started out with _[i3wm](https://i3wm.org)_ and then switched to _[bspwm](https://github.com/baskerville/bspwm)_. And soon after that, I moved to [Wayland](https://wayland.freedesktop.org/), and there I started off with _[River](https://codeberg.org/river/river)_.
But then, I switched to _[Hyprland](https://github.com/hyprwm/hyprland)_ and then eventually came to _[niri](https://github.com/niri-wm/niri)_ which I use till this day.

I use Arch btw.

## 1. [Waybar](https://github.com/alexays/waybar)

I just like a simple bar, nothing too fancy like [quickshell](https://quickshell.org).

**Left**:

- Workspace numbers
- Active window titles

**Right**:

- Way Inhibitor (Caffeinate)
- Network usage
- Volume
- Date & Time
- Wifi
- Battery and Tray

My waybar is set to autohide when apps are present on screen, so that they can utilise the entire screen real estate. So most of the times I don't even see my bar.

## 2. [Rofi](https://github.com/davatorium/rofi)

This is probably the most constant thing on my system, stayed with me from _i3wm_ days to till now. I primarily uses it as my application launcher and command runner, but my scripts uses rofi too.

I tried [Vicinae](https://www.vicinae.com/), and it was good but the fact that it's plugins are written in js was a turn off for me.

## 3. [Niri](https://github.com/niri-wm/niri)

As I started using niri, I never moved to any other wayland compositor / window manager. It just works for me, and I am enjoying it.

Most of my niri config is tailoured to be used with my keyboard preferences, including keyboard mods like [home row mods](https://precondition.github.io/home-row-mods).

## Misc

## 4. Editor

- [nvim](https://neovim.io/) - I once used it extensively for everything, but now I mostly only use it when I am editing markdown or ssh'd somewhere.

- [emacs](https://www.gnu.org/software/emacs/) - My prefered text editor these days, though I do use it with [evil mode](https://github.com/emacs-evil/evil) for the vim-esque keybindings.

## 5. [Wezterm](https://wezterm.org/index.html)

During my time on linux, I have used a variety of terminal emulators like _[kitty](https://sw.kovidgoyal.net/kitty/), [st](https://st.suckless.org/), [foot](https://codeberg.org/dnkl/foot), [ghostty](https://ghostty.org)_.
But I eventually stopped at wezterm, it's one of the fastest terminals out there, and actually performs better than the big names out there.

It also supports Kitty Graphics Protocol and Sixel Graphics.

## 6. [Zsh](https://github.com/zsh-users/zsh)

My preferred shell of choice, I use it with my custom _.zshrc_.

## 7. [Starship](https://starship.rs/)

My shell prompt of choice, it is really good.

## 8. [Helix Mono](https://helixdb.github.io/helix-mono/)

Earlier I used to use _[Jetbrains Mono](https://www.jetbrains.com/lp/mono/)_, then moved to _[LythMono](https://github.com/why-trv/LythMono)_ for my terminal font.
But now I stopped at HelixMono, it is a fork of Jetbrains Mono with few niceties.

---

That's all I mostly use on my setup to make it personal.
