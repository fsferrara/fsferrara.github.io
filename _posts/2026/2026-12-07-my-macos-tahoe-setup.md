---
title: "My macOS Tahoe Setup"
date: 2026-12-07
tags:
  - productivity
  - tools
  - writing
categories:
  - productivity
canonical_url: https://fsferrara.github.io/productivity/2026/12/07/my-macos-tahoe-setup/
syndicate:
  devto: false
  medium: false
  linkedin: false
---

I think you are supposing I am a macOS fan... but I am not! Linux is my favourite OS, so why do I spend time customizing macOS? I am also a software developer and, like many others, I have been asked to use macOS.

The experience was very frustrating at the beginning and I suspect the main issue was the entire Mission Control system. Typical questions: "Where is the window I opened a moment ago?", "Why does the order of the spaces keep changing?", "Do I really need those fancy animations?".

<!-- truncate -->

Then I spent a couple of days in macOS customization and I'd like to thank the other blogger who shared their configs. The result is a Windows/Linux-like desktop setup, that tries to leverage default macOS behaviour as much as possible. In the specific, I mean a setup that is fast, keyboard-centric and without distractions.

![My Desktop](/assets/img/posts/2026/my-macos-tahoe-setup/my-desktop.png)

Now, let's describe the setup in detail following a recipe-style format so I (and you) can re-execute the same recipe if I'll need it.

## 1. Spaces

### 1.1 Create 9 spaces.

Spaces in macOS are what other OSs call virtual desktops or just desktops. I use a fixed number of spaces (9), avoiding creating/destroying them.
Personally, I use spaces more than full-screen apps. This setup works with full-screen apps too, though.

### 1.2 The space order should not change

The nice Mission Control thinks it knows which is the optimal space order for us. And keeps changing the order as you switch apps. Probably this is good for the average user... but we're power users, right? To disable this:

```text
- Open System Settings > Desktop & Dock
  - Scroll down to the Mission Control section
  - Uncheck "Automatically rearrange Spaces based on most recent use"
```

### 1.3 Use a shortcut to change space

Shortcuts are convenient to use with a fixed spaces number/order. To enable them:

- Open System Settings > Keyboard > Keyboard Shortcuts > Mission Control
  - Select ^1 to ^9 to switch to the related desktop (note: `^` is the CTRL key)

BTW this is the reason I suggest creating 9 spaces. You can't assign a shortcut to a space if it doesn't exist. At this point, you may delete and re-create the spaces and macOS will remember the shortcut.

### 1.4 Make it clear which is the current space

I find it useful to have a space indicator. [WhichSpace](https://github.com/gechr/whichspace) (`brew install --cask whichspace`) shows the currently active space in the menu bar. You can assign a number, a colour, a symbol, or an emoji to each space, and you can also switch space with a click. And yes, it works with a multimonitor setup as well.

## 2. Disable desktop feature

### 2.1 Use a plain desktop background

Pretty pictures are nice. Using them as a desktop background is distracting and keeps you more time at your desk.
macOS provides by default single-colour desktop pictures. In the system settings, go to:

```text
- System Settings > Wallpaper
  - select a single colour as desktop wallpaper (you can even use the "+" button to pick a custom colour)
```

Use them to stay focused when you work.
An option would be to pick a different colour for each space. This may help you give meaning to the spaces.

## 3. Window manager

### 3.1 Install an additional window manager

macOS already has a built-in window manager that helps organise several windows in a space. Since macOS 15, Apple also added native window tiling: you can drag a window to the edge of the screen to tile it, or use the green button in the top-left corner of each window for layout options.

But personally, I picked a lighter option which is [Rectangle](https://rectangleapp.com/) (`brew install --cask rectangle`). It just works and doesn't conflict with the existing macOS window manager.

### 3.2 Reduce motion and transparency

The fancy animations are cool, I know. But they are slow and distracting.
We can live without them. In system settings, go to:

```text
- System Settings > Accessibility > Display
  - Check "Reduce transparency": it also looks better with a single-colour wallpaper
```

And for motion:

```text
- System Settings > Accessibility > Motion
  - Check "Reduce motion": the space switch animation is now quicker
```

### 3.3 Switch between windows

That is what I really dislike about macOS, at least until Monterey. When an application creates more than one window, it is not direct to select a specific window using the keyboard.
I mean, you can do it... but it sucks. In detail, first, you have to select the app with the `Command + tab`, then press `arrow down`, and then select the app window. If you already have that app focus, you may use `Command + `, but I still don't like it!

**The problem is the `Command + tab` switcher is an application switcher, not a window switcher!**

I suggest using [DockDoor](https://dockdoor.net/) (`brew install --cask dockdoor`), which brings window previews to the macOS Dock, the way Windows and Linux have had them for years. Hover an app in the Dock to see all of its open windows as live thumbnails, then click one to switch to it. Nothing revolutionary, really!

![Windows Switcher](/assets/img/posts/2026/my-macos-tahoe-setup/windows-switcher.png)

I did a little step further and configured DockDoor to be triggered with `Command + tab` instead of `Option + tab`, so that I completely replace the built-in application switcher with a window switcher.

## 4. Dock

### 4.1 Mimic other OSes window minimization

Usually, in Linux/Windows the windows are minimized in the original app icon that is visible in the main bar. The dock can behave in a similar way, just go to the system settings and select:

```text
- System Settings > Desktop & Dock
  - Check "Minimize windows into application icon".
```

DockDoor enhances the dock by adding thumbnails for each open window of an application and by adding an active app indicator below the dock icons.

![Dock Thumbnails](/assets/img/posts/2026/my-macos-tahoe-setup/dock-thumbnails.png)

Very Redmond style!

### 4.2 Assign apps to spaces

macOS allows the assignment of an app to a specific space. This is a valuable feature if you usually open a set of apps at a start-up (I think everyone does it) and want them to be opened in the space you want. To select a space for an app:

```text
- Open the app in the space you use for it
  - right click on the app dock icon
    - select: option > assign to "this Desktop".
```

I don't think other desktop environments have this feature. It is extremely useful, though.

## 5. Other utilities

### 5.1 Clipboard history

[Maccy](https://maccy.app/) (`brew install --cask maccy`) is a lightweight clipboard manager for macOS. It keeps the clipboard history in plain text, and it is open source. The default shortcut to open the history is `⇧ + ⌘ + C`.

### 5.2 Keep the menubar tidy

In this post, I tried to keep out whatever is related to the look and feel because everyone has different tastes. But macOS menubar often has lots of tray icons on the right and, at least for some apps, several menu items on the left. Those two sets may meet in the mid-ish and some icons may be impacted.
[Ice](https://github.com/jordanbaird/Ice) (`brew install --cask jordanbaird-ice`) doesn't solve this issue but reduces it by hiding the menubar icons that are not always necessary. In my specific setup, I configuredonly `whichspace` icons to be always visible.

![WhichSpace and Ice](/assets/img/posts/2026/my-macos-tahoe-setup/whichspace_ice.png)

## 6. The terminal is your friend

Whenever possible, I prefer using terminal-based apps as opposed to GUI apps. I am not covering here the several apps, but for sure you need a great terminal emulator to do that. MacOS default terminal app isn't that bad at all. But I added [Ghostty](https://ghostty.org/) (`brew install --cask ghostty`), which is a fast, feature-rich, and cross-platform terminal emulator that uses platform-native UI and GPU acceleration. As per its documentation, it "brings the terminal into the modern age with features you never knew you always wanted" and I agree.

### 6.1 Ghostty for coding agents

Ghostty has great compatibility with coding agents, and I use it as my default terminal for that purpose. I will cover the several changes I made to Ghostty for coding agents in a separate article.

## Conclusion

Anyway, this post only scratches the surface of what you can customise in macOS. I believe the best setup is the one that helps you stay focused, and I tend to prefer tools that "just work" without getting in the way.

For now, my setup is: 9 spaces, a plain desktop, Rectangle for window management, DockDoor for window switching, Maccy for clipboard history, Ice for the menubar, and Ghostty for the terminal. It works for me, but I am always open to trying new tools.

Thank you!