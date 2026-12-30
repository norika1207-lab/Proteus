<p align="center"><img src="docs/img/icon.png" width="112" alt="Proteus app icon"></p>
<h1 align="center">Proteus: use an old iMac as a monitor for your other computers</h1>
<p align="center">A wireless screen for your Mac mini, MacBook or Ubuntu computer. No adapter, no cable, no taking the iMac apart.</p>
<p align="center"><a href="https://argonixy.com/proteus/">Website</a> | <a href="#will-it-work-with-my-computers">Compatibility</a> | <a href="#questions">Questions</a></p>
<p align="center">English | <a href="README.zh-TW.md">繁體中文</a> | <a href="README.ja.md">日本語</a></p>

<p align="center"><img src="docs/img/cover.png" alt="An old iMac used as a monitor, showing a Mac mini with a bar to switch between computers"></p>

Your old iMac may be too slow for daily work, but its screen is still good. Proteus is a Mac app that turns that iMac into a screen for the other computers in your home. It works on iMacs stuck on macOS High Sierra or Mojave, and it works with Apple silicon Macs, which Apple’s own Target Display Mode does not.

## What you can do with it

- Use an old Intel iMac as a wireless display for an Apple silicon Mac
- Run a headless Mac mini or Ubuntu box without buying a monitor
- Switch between several computers from a bar at the top of the screen, like a KVM switch without the hardware
- Control each computer with the iMac’s own keyboard and mouse
- Keep everything on your home network, encrypted, with no account

| Switch to any computer from the bar | Thumbnails show the last picture you saw from each one |
| --- | --- |
| <img src="docs/img/switch.png" alt="Switching the iMac to a MacBook"> | <img src="docs/img/photos.png" alt="Switching the iMac to another computer in the studio"> |

These are real screenshots of version 0.1. The desktops shown inside are samples.

## A Target Display Mode alternative

Many people find out that Target Display Mode is no longer an option when they buy a new Mac. Here is where each approach works.

|  | Target Display Mode | AirPlay to Mac | Proteus |
| --- | --- | --- | --- |
| iMac you can use as the screen | Most 2009 to mid 2014 models | iMac Pro, or 2018 and later | Any Intel iMac on macOS 10.9 or later |
| macOS on that iMac | 10.13.6 or earlier | 12 or later | 10.9 or later |
| Works with Apple silicon Macs | No | Yes | Yes, macOS 13 or later |
| Works with Ubuntu | No | No | Yes |
| Connection | Thunderbolt or Mini DisplayPort cable | AirPlay | Your home network, Wi-Fi or Ethernet |

Apple’s requirements are from its support pages on [Target Display Mode](https://support.apple.com/en-us/105126) and [Continuity](https://support.apple.com/en-us/108046), read on December 26, 2026.

## Set up in three steps

1. Open Proteus on the old iMac. The first time, type the email you paid with and the last 6 characters of your license key.
2. The iMac shows a web address. Open it in a browser on the other computer and follow the steps there.
3. The other computer appears on the iMac.

The download comes with a full guide, “Start here”, with pictures and fixes for common problems.

On a Mac, macOS asks you to allow Screen Recording and Local Network. To control that Mac from the iMac, also turn on Accessibility for Proteus Sender.

## Will it work with my computers?

| Use | Works with | Good to know |
| --- | --- | --- |
| As the screen | Intel Mac, macOS 10.9 or later. Apple silicon Mac, macOS 11 or later | iMacs and MacBooks both work |
| Mac to show | Apple silicon, macOS 13 or later. Intel Mac, macOS 10.9 or later | On macOS 12 and earlier you get the picture without sound, and Mirror only |
| Ubuntu to show | Ubuntu Desktop with GNOME on Wayland | Installed with one line |
| Ubuntu without a monitor | Ubuntu Server 24.04. The installer asks first, then adds a desktop | Tested in an ARM virtual machine only |
| Network | Same home network | Wired is best. On Wi-Fi, use 5 GHz |

Our own test iMac is a 27-inch Late 2013 on macOS 10.14.2. It works there as the screen, and it can also send its picture. The app is built to run on 10.9 through 10.13 too, but we have not tried it on a Mac with those versions. If yours has one, please tell us how it goes.

## Mirror or extend

Move the pointer to the top center of the screen to open the bar. Under each Mac there are two buttons.

- **Mirror** shows what the Mac shows.
- **Extend** turns the screen into extra space for that Mac. Push the pointer off the left edge to reach the Mac, then drag a window back.

The Mac’s own display may flicker for a few seconds the first time.

Not sure your iMac will work? [Check it for free](https://argonixy.com/imac-as-monitor-checker/). Still choosing? [Compare Proteus with Luna Display, Duet Display and AirPlay](https://argonixy.com/luna-display-alternative/).

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| control + option + command + 1 to 9 | Go straight to that computer |
| control + option + command + left or right | Previous or next computer |
| control + option + command + M | Sound on or off |

## What it does not do yet

- Only a Mac can extend its desktop onto the screen. An Ubuntu computer shows its own screen.
- We have tested the extended desktop on macOS 26.4 and 26.5. We have not tested it with another monitor plugged into the Mac.
- If the screen you extend onto is a Retina display, such as a MacBook or a 5K iMac, extending has not been tested on every macOS version. If it cannot start, the screen shows the same picture as the Mac instead.
- Windows computers are not supported yet. That version is in testing.
- It runs over a network, so there is a small delay. It is not made for action games.

## Questions

### Can I use my old iMac as a monitor for an M1, M2, M3 or M4 Mac?

Yes. Proteus works with Apple silicon Macs on macOS 13 or later. Target Display Mode only accepts Macs introduced in 2019 or earlier.

### Does it work on an iMac with macOS Mojave or Catalina?

Yes. Proteus supports Intel iMacs on 10.9 Mavericks and later. We test on 10.14.2 Mojave.

### Can a 5K iMac be the screen?

It meets the requirements if it runs macOS 10.9 or later. We have not tested a 5K model ourselves.

### Can I use an iMac as a monitor for Linux?

Yes, for Ubuntu Desktop with GNOME on Wayland.

### Can I use a Mac mini without a monitor?

Yes, after a first setup. The first time, macOS asks for permissions on the Mac mini itself, so you need to see its desktop once, for example on a borrowed monitor or TV. After that you see and control it from the iMac.

Proteus runs once the Mac mini is logged in. It does not show the login screen after a restart.

### Do I need an internet connection?

Once, to check your license key the first time you open Proteus. After that it works offline. When there is internet, it asks Polar once a day whether the key is still valid. It sends the key, never your screen. If you activate with your email and 6 characters, those go to our own server to find your key. We do not log your email.

### Does my screen go through your servers?

No. The two computers talk to each other directly on your network, and the connection is encrypted.

## Get Proteus

US$30, paid once. [Buy Proteus](https://buy.polar.sh/polar_cl_VJozyE7l7hm0fcfLUvgvNQWI6plvkNxBtObYP0syP16), or read more at [argonixy.com/proteus](https://argonixy.com/proteus/). Proteus is commercial software, so its source code is not published. The app speaks English and Traditional Chinese.

<sub>Proteus is independent software, not affiliated with Apple or Canonical. iMac, MacBook, Mac mini, macOS and AirPlay are trademarks of Apple Inc. Ubuntu is a trademark of Canonical Ltd.</sub>
