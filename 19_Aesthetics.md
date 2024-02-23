## Prerequisites
### Install Base Packages
two important apps you need are `gnome tweaks` and `extensions manager`.
```
sudo apt install git gnome-tweaks gnome-shell-extensions gnome-shell-extension-prefs
```

### Extensions
1. after you install the `extensions` app, you can manage them all in it. 
2. to add a new extension you can go to [extensions website](extensions.gnome.org), 
3. find the extension you want and press the `off` button. it will automatically install it to your system. you may need VPN to do this as well.
4. Before adding any extension, install the [User Themes](https://extensions.gnome.org/extension/19/user-themes/) extension first.

### Applying icons/themes/cursors etc
whenever you install a new item, you should 
1. go to `tweaks` app
2. appearance
3. set whichever item you want in the dropdown menu. 
>if you cannot find it, close and open tweaks. if still cannot find them, you have put them in the wrong directory. e.g. you should put your themes in the `~/.themes`, and your icons in the `~/.icons` directory.

## Add Win11 Icons
1. these icons are great
```
git clone https://github.com/yeyushengfan258/Win11-icon-theme.git && \
cd Win11-icon-theme && \
./install.sh && cd ..
```
2. if you want this 

## Add Fluent Theme
```
git clone https://github.com/vinceliuice/Fluent-gtk-theme.git && \
cd Fluent-gtk-theme && ./install.sh && cd ..
```
## Add wallpapers
A good idea is to use `gradients` or `abstract` wallpapers. you can find some good ones [here](https://www.pexels.com/@codioful/) or [here](https://unsplash.com/)

## Add Segoe Font
```
git clone https://github.com/mrbvrz/segoe-ui-linux.git && \
cd segoe-ui-linux && ./install.sh && cd ..
```

### Format Data/Time
MM/dd/yy\nHH : mm aa
```

## Add Desktop Widget
1. install packages
```
sudo add-apt-repository ppa:teejee2008/foss && \
sudo apt update && \
sudo apt-get install -y chrome-gnome-shell conky-all lua5.3 yarn webpack conky-manager2 curl mpd playerctl
```
2. start `conky manager` and enable wichever widget you want (Gotham is a good one), or download a new one. (from [here](gnome-look.org))