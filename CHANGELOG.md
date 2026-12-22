# Atrium OS changelog

## 0.2.6 (Dec 21, 2026): the full Atrium look
- Every Appearance setting is now Atrium's own: Plasma style, window decoration with round 70s buttons, app style, fonts, icons and cursors.
- Fonts: Quicksand for the interface, Comfortaa for window titles, Hack for code.
- One-click updates: click the update icon in the tray, then Update All. No terminal and no password for updates. Installing new apps still asks for your password.
- Fixed: Magic Lamp now drains windows into the panel right after an update, without logging out.
- The new look turns on by itself after the update. If you picked another global theme, Atrium leaves yours alone.
- This update downloads the Papirus icons (the base of the Atrium icons), so it takes longer than usual.
- Credits: icons restyled from Papirus (GPL-3.0), cursors from KDE Breeze (GPL-2.0+), app style based on KvFlat by Tsu Jan (GPL-3.0+).

## 0.2.5 (Dec 21, 2026): water animations
- Windows glide and fade in and out slowly.
- Minimized windows drain into the panel (Magic Lamp).
- Water ripples on the boot splash, the splash after login, and the login screen.
- New animated wallpaper: light caustics shimmer on the floodwater.
- Heads up: in a virtual machine without 3D acceleration, KDE turns off the window animations and the shimmer stays still to save CPU. Turn on 3D acceleration in VirtualBox to see them. On real hardware they're on by default.
- The login screen ripples stop after 2 minutes without input.

## 0.2 beta (Dec 21, 2026): first public release
- Ubuntu 24.04 base with KDE Plasma 5.27, Steam and the Falkon browser.
- Live ISO with an Install Atrium OS button on the panel.
- Flooded-atrium theme: wallpaper, colors, boot menu, boot splash, login screen and launcher icon.
- Wired internet works out of the box.
- Atrium's own pieces now update automatically from this repo.
- English only for now. Manuals and other languages were trimmed so the ISO fits in one download.
