# NexaView for iPad

The NexaView iPad app sends **the iPad's own readings** to NexaView on your PC, so you can watch the iPad
on the PC's dashboard. Only want to watch your PC *from* the iPad? You don't need this app: open the
dashboard in Safari: on the PC open NexaView, Settings → Connection → **Show QR code**, and scan it with the iPad's Camera.

No Mac and no paid Apple account needed. You install the .ipa from a computer (Windows, Mac or Linux) with
iloader and a free Apple account (iPadOS 17 or newer; it runs on an iPhone too). Reinstall every 7 days.

## The full dashboard on the iPad

The .ipa on the release page (built on Linux) is the **whole NexaView dashboard**, reading the iPad itself:
no PC needed, like the Android app. Settings → Connection → Data source shows **This iPad**; pick
**PC agent** there to watch your PC instead. **Send to a PC** (Settings → Connection) opens the pairing
screen, to also show the iPad on the PC's dashboard.

## What it shows, and its limits

* Battery, memory, storage, network (Wi-Fi or cellular, speed), CPU use, heat level, Low Power Mode,
  iPadOS version, model and uptime.
* **Only while NexaView is open on the screen.** iPadOS pauses apps in the background and when the screen
  locks. The dashboard then says "Data is late" until you open NexaView again.
* So while you watch: Settings → Display & Brightness → **Auto-Lock → Never**. Keep **Low Power Mode off**:
  it forces Auto-Lock to 30 seconds.
* Heat: iPadOS only tells apps a **heat level** (Normal, Warm, Very hot, Critical), never degrees.
* Values Apple hides from apps (temperatures in degrees, GPU use, CPU speed, battery health) show **Unavailable**.
  NexaView never makes up a number.
* The readings go only to your own PC, never to the internet.

## Copy the pairing link from the PC

1. On the PC, open NexaView: Settings → Connection → **Show QR code**.
2. Point the iPad's Camera at the QR code, touch and hold the yellow link that appears, tap **Copy Link**.
   (No "Copy Link"? Open it in Safari, tap the address bar and copy the address.)

The link looks like `http://192.168.x.x:8765/?token=...`. The iPad must be on the same home Wi-Fi as
the PC (or both on Tailscale).

## Install the .ipa from a computer with iloader

[iloader](https://iloader.app) runs on Windows, macOS and Linux. Use **version 2.3.6 or newer**, and download it
only from [iloader.app](https://iloader.app) or [github.com/nab138/iloader](https://github.com/nab138/iloader/releases).

**First, once on your computer:**

* **Windows 10 or 11:** install **iTunes** from Apple ([apple.co/ms](https://apple.co/ms)); iloader uses its
  iPad driver. Then download the iloader Windows installer and run it. If Windows shows "Windows protected your
  PC", click **More info → Run anyway**.
* **Mac:** nothing extra to install. Download the iloader `.dmg`, open it and drag iloader into **Applications**.
  The first time, macOS may say it can't check the app: System Settings → Privacy & Security → **Open Anyway**.
  (With Homebrew you can also run `brew install --cask iloader`.)
* **Linux:** install the iPad USB helper `usbmuxd` with your package manager
  (Arch / CachyOS `sudo pacman -S usbmuxd`, Ubuntu / Debian `sudo apt install usbmuxd`,
  Fedora `sudo dnf install usbmuxd`), then download iloader for Linux (AppImage, `.deb` or `.rpm`).
  On Arch / CachyOS there is also the `iloader-bin` package in the AUR.

**Then, on any of the three:**

1. Download [NexaView-iPad.ipa](https://github.com/justauser-boop/NexaView-releases/releases/latest/download/NexaView-iPad.ipa)
   on the computer.
2. Plug the iPad into the computer with a USB cable, unlock it and tap **Trust**.
   (iloader doesn't see the iPad? Unplug it and plug it in again.)
3. Open iloader and sign in with your Apple Account (a free one works).
4. In iloader, choose to install an .ipa file and pick **NexaView-iPad.ipa**.
5. On the iPad: Settings → Privacy & Security → **Developer Mode** → on (it shows up after step 4).
   Tap **Restart**; after the restart tap **Enable** and enter your passcode.
6. On the iPad: Settings → General → **VPN & Device Management** → your Apple Account → **Trust**.
7. Open NexaView, tap **Paste**, then **Connect**. Tap **Allow** when it asks about your local network.

Free Apple account limits:

* The app stops opening after **7 days**. Reinstall it with the same file (steps 2 to 4).
* At most **3 apps** installed this way at a time.
* Keep reinstalling the same NexaView app, don't install other copies of it.

Sign-in fails? Update iloader first: Apple changed its sign-in servers in September 2026 and older
versions can't sign in any more.

## Watch the iPad on the PC

On the PC's dashboard: Settings → Connection → **Readings from** → your iPad. Pick **This PC** to go back.

## Something wrong?

* "Can't reach the PC": the PC is on, NexaView runs on it, and the iPad is on the same Wi-Fi (or Tailscale).
* "Pairing code is wrong": copy the link again (it changes if a new pairing code was made on the PC).
* "Local Network access denied": Settings → Privacy & Security → Local Network → turn on NexaView.
