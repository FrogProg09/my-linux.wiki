# Installation

To install this setup I've created a script that will backup your cofings of programs that I use here in
~/.config/hyprland-oldconfigs/*version* directory

Now, there are two ways of installing each of two themes:
- Inatalling from AUR

- Building from source

*I am trying to keep aur packages up to date, but if you want to make sure you're on bleeding edge, you can build 
it from source, in the end, there is literally no difference in these two.* 

**If you want to build from source, make sure to do these steps**

My script works only with files so that is why you have to make sure that everything is installed on your system:

```bash
sudo pacman -Suy
```
```bash
sudo pacman -S hyprland hyprlang hyprpaper hypridle hyprpolkitagent hyprpicker hyprshot xdg-desktop-portal-hyprland xdg-desktop-portal-gtk blueman waybar rofi-wayland otf-font-awesome ttf-jetbrains-mono-nerd kitty nautilus mako starship git
```

```bash
yay -S hyprlock wlogout
```
After it you will have installed all of the dependencies for this setup.

So, there are two themes for now, it is dark and light gruvbox, depending on want you want, choose further installation process.

## Gruvbox Dark

Screenshots:

![image alt](https://github.com/FrogProg09/my-linux/blob/82a8df9a627c601c8f17605d98d9bc224ee22d0d/images/clean.png)

Choose from where you want to get your setup:

- From aur:
```bash
yay -S frogprog-hyprland-dark-git
```

- From source:
```bash
git clone -b gruvbox-dark --single-branch https://github.com/FrogProg09/my-linux.git
cd my-linux
chmod +x install.sh
./install.sh
```

**Optional**

If you want to have the same promt as I do, go to Prompt page

## Gruvbox Light

Screenshots:

![image alt](https://github.com/FrogProg09/my-linux/blob/0125a8255c04a4ab10bfb48d653e15e96e499151/images/clean-right.png)

Choose from where you want to get your setup:

- From aur:
```
yay -S frogprog-hyprland-light-git
```

- From source:
```bash
git clone -b gruvbox-light --single-branch https://github.com/FrogProg09/my-linux.git
cd my-linux
chmod +x install.sh
./install.sh
```

**Optional**

If you want to have the same promt as I do, go to Prompt page

## Prompt

Personally, I use starship as my prompt, here is guide for setting it up.

If you want starship prompt to work, you have to add one of these lines to the end of shell config respectively:

.bashrc
```
eval "$(starship init bash)"
```

.zshrc
```
eval "$(starship init zsh)"
```

and ~/.config/fish/config.fish
```
starship init fish | source
```
And voila! now you have fully installed this setup!
