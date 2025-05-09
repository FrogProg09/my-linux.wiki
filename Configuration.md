# Intro

This is configuration page. On this page will be instructions about how to configure Frogprog Hyprland Dotfiles to your own taste.
You can look through them to understand better what you've installed or to know where to look if something breaks

In addition, here are files that imo worth mentioning, if you did not find what you needed, you can look it already in your ~/.config/program directory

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

### Wallpapers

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

# Waybar

As a bar in my setup I use [Waybar](https://github.com/Alexays/Waybar). The configuration of this bar is located at **~/.config/waybar** directory. To change the appearence of bar,
position of it or edit modules that waybar uses, you should configure this part of setup.

## config.jsonc

In this file you will find the layout of modules and position of it, **in this file there is no module definitions**.

### Include

First of all, we include **modules.jsonc** file. More about it later.

```
// include modules file
"include": [
  "~/.config/waybar/modules.jsonc"
]
```

### Positon

After that we define the positon of the bar.

```
// make the bar as the top layer
"layer": "top",

// make the bar appear on the top
"position": "top",
```

### Modules

And the last thing that we do here is manage the position of the modules.

```
// moduler on the left
  "modules-left": [
    "group/info-stuff", 
    "group/expand", 
    "custom/separator",
    "tray",
  ],

  // modules on the center
  "modules-center": ["hyprland/workspaces"],

  // modules on the right
  "modules-right": ["group/system-stuff"],
```

## modules.jsonc

In this file you will find the decloration and general settings of each module, there are also decloration of groups.  
I don't see a point to explane each and every module, but here is couple of examples.

Module example
```
// network module

"network": {
  "format-wifi": "",
  "format-ethernet":"",
  "format-disconnected": "",
  "tooltip-format-disconnected": "Error",
  "tooltip-format-wifi": "{essid} ({signalStrength}%) ",
  "tooltip-format-ethernet": "{ifname} 🖧 ",
  "on-click": "kitty nmtui"
},
```

Group example
```
// modules left group

"group/info-stuff": {
  "orientation": "horizontal",
  "modules": [
    "custom/launcher",
    "custom/separator",
    "clock",
    "custom/separator",
  ]
},
```

If you want to do something specific, you can go to the awesome [waybar wiki](https://github.com/Alexays/Waybar/wiki).
There are lots of modules that you can choose from.

## style.css

In this file you define appearence stuff, to learn more, you should go to [waybar styling wiki page](https://github.com/Alexays/Waybar/wiki/Styling).

# Rofi 

As an app launcher in my setup I use [rofi](https://github.com/davatorium/rofi), I find most preferable tool because it has nice documentation and support.

For rofi that you see in my setup, I use only 2 files for each theme, it is config.rasi and gruvbox-*theme*-soft.rasi

## config.rasi

This file contains main configuration for rofi, here I tell rofi what width it has to be, rounding etc. 

### configuration

Here i tell rofi what font to use, format etc.

```
configuration {
  display-drun: "";
  drun-display-format: "{icon}{name}";
  font: "JetBrainsMono Nerd Font Medium 12";
  modi: "drun";
  show-icons: false;
} 
```
```
* {
  border: 0;
  border-radius: 8;
  margin: 0;
  padding: 2;
}
```
```
window {
  width: 350px;
}
```
```
listview {
  lines: 8;
}
```

## gruvbox-*theme*-soft.rasi 

This file contains all the colors that rofi uses, basically, I've grabbed them from default themes and tweaked them a bit so it looks cleaner.
If you have a desire to make something else, you can search for information on [rofi wiki](https://github.com/davatorium/rofi/wiki), and rofi manpages.

# Other

## Prompt

For prompt in my terminal I prefer [starship](https://starship.rs/), in my opinion it looks better than 
[powerlevel10k](https://github.com/romkatv/powerlevel10k) or  [ohmyzsh themes](https://github.com/ohmyzsh/ohmyzsh/wiki/Themes).

As for configuration of this file I've used [Pure preset](https://starship.rs/presets/pure-preset).
If you have a desire to make your own configuration, you can look for help on  [Starship configuration page](https://starship.rs/config/).

## Mako

For notification deamon I use [mako](https://github.com/emersion/mako), it is simple and it was easy to configure, mako needs only one file.
After waybar it was easy to tweak for my needs.

## Wlogout 

[Wlogout](https://github.com/ArtsyMacaw/wlogout) is a tool to have gui shutdown, lock, logout etc. buttons. The configuration of it is pretty easy.

## Kitty

For terminal emulator I like to use [kitty](https://github.com/kovidgoyal/kitty) bacause it is fast and can render pictures. 
I use dark and light gruvbox theme for it, and Hack Nerd Font for it.

### Cursor shape

I prefer block shaped cursor, if you want to change it, you have to edit this line in kitty.conf
```
# block / beam / underline
cursor_shape block
```
