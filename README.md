## dev.eden_emu.eden

Welcome! Before making an issue, please follow these steps:
- Eden is on the latest stable release
- My issue does NOT happen on the official AppImages
- I have not edited Eden's permissions
- My issue isn't in the known issues

If your issue happens on the official AppImages, please make an [issue here](https://github.com/eden-emulator/Issue-Reports/issues). \
If your issue happens only the flatpak build, make an issue in [this repo](https://github.com/flathub/dev.eden_emu.eden/issues). \

## How do I make my Eden app look 'nice'?'
> [!NOTE]
> Editing **kdeglobals** could have unintended consequences that may affect other apps

This is a guide on how to theme Eden outside of KDE. Users on KDE can simply set the Qt widget style as Breeze, and pick whichever theme they want via the plasma settings.
- Set `XDG_CURRENT_DESKTOP=KDE` and `QT_STLYE_OVERRIDE=Breeze` in your environment variables. This can be done with an override or with flatseal.
```sh
flatpak override --env=XDG_CURRENT_DESKTOP=KDE --env=QT_STLYE_OVERRIDE=Breeze dev.eden_emu.eden
```
- Configure your **kdeglobals** file to apply whatever theme you would like. For example, you could symlink /usr/share/color-schemes/BreezeDark.colors into ~/.config/kdeglobals.

## How to build Eden
```sh
git clone https://github.com/flathub/dev.eden_emu.eden.git
flatpak install org.flatpak.Builder
flatpak run org.flatpak.Builder --install build-directory --user --force-clean --install-deps-from=flathub dev.eden_emu.eden.json
```
