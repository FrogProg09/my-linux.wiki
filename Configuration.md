# Intro

This is configuration page. On this page will be instructions about how to configure Frogprog Hyprland Dotfiles to your own taste.
You can look through them to understand better what you've installed or to know where to look if something breaks

The idea of this project is to keep everything simple. That is why there are only a few files in each directory, it gives a base to go more complicated.

In addition, there are files that imo worth mentioning, if you did not find what you needed, you can look it already in your ~/.config/program directory

# Hyprland

As a WM in my setup I use [Hyprland](https://github.com/hyprwm/Hyprland). Main hyprland configuration is located at **~/.config/hypr** directory. To change something in keybindings or window management, you should configure this part of setup.

## hypland.conf 

In each theme, hyprland.conf file is about 300 lines, which is pretty small if we take out all of the comments.
This file follows regular Hyprland configuration, here I am not gonna talk about every item, if you are looking for something specific,
go to an awesome [wiki](https://wiki.hyprland.org/) of Hyprland.

### From **monitors** till **environment variables** 
there is all as you would expect, just change my programs and autostart sections to your needs.

now it looks like this:

My programs:
```
# Set programs that you use
$terminal = kitty
$fileManager = nautilus
$menu = rofi -show drun
$bluetooth = blueman-manager
$browser = firefox
```
Autostart:
```
# Autostart necessary processes (like notifications daemons, status bars, etc.)

exec-once = waybar &
exec-once = hyprpaper &
exec-once = hypridle 
exec-once = systemctl --user start hyprpolkitagent
```

### Look and Feel
In this section I've changed a file quite a bit, first, lets look at the gaps:
```
gaps_in = 2
gaps_out = 2
```
I like it nice and tight, but if you prefer more free space, you can change in to something like 5

I use **master** layout of windows, if you prefer dwindle more, you can set it too:
```
# I prefer this one, you can change it to dwindle
layout = master
```

In **decoration** I decide how my windows will look, here are sections that are enabled:

window shape and opacity
```
# Change transparency of focused and unfocused windows
active_opacity = 1.0 # means no opacity
inactive_opacity = 0.92
rounding = 8
``` 
blur
```
blur {
  enabled = true
  size = 3
  passes = 1
  vibrancy = 0.1696
}
```

**Animations**

I don't use them as they are too distracting for me, but they are enabled in my repo by default:
```
animations {
  enabled = yes, please :)

  # Default animations, see https://wiki.hyprland.org/Configuring/Animations/ for more

  bezier = myBezier, 0.05, 0.9, 0.1, 1.05

  animation = windows, 1, 7, myBezier
  animation = windowsOut, 1, 7, default, popin 80%
  animation = border, 1, 10, default
  animation = fade, 1, 7, default
  animation = workspaces, 1, 6, default
}
``` 

### Input

I have different keyboard layouts in my config, if you don't need them, just disable it to don't get in some trouble when you type in foreign laguage, however if you do speak more than one language, adapt it to your needs.

```
input {
  kb_layout = us,ru
  kb_variant =
  kb_model =
  kb_options = grp:alt_shift_toggle
  kb_rules =
}
``` 

### Keybindings

I have talked about my keybindings in README.md

## hyprlock.conf

I have a pretty basic configuration of hyprlock, if you have a desire to change it, here are some details about it.

**Wallpapers**

I declare wallpapers the simplest way you could think about, so if you need to change them, you will have to do it manually:
```
background {
  monitor =
  path = $HOME/.config/wallpapers/astronaut-gruvbox.jpg # changes depending on theme you installed  
  blur_passes = 2
  contrast = 0.8916
  brightness = 0.8172
  vibrancy = 0.1696
  vibrancy_darkness = 0.0
}
```