# Troubleshooting

- [Update problems](#update-problems)
- [Connection and pairing](#connection-and-pairing)
- [While streaming](#while-streaming)
- [Where are the logs?](#where-are-the-logs)
- [Administrator prompt](#administrator-prompt)
- [Smart App Control](#smart-app-control)

## Update problems

When an update fails, your installed version is kept, unless the message says that it is only "probably" not installed.
Click **Try again**, or **Close**.

| Message | What to do |
|---|---|
| The update could not be downloaded. | Check your Internet connection and free disk space. Try again. |
| The update could not be saved. | Free some disk space. Try again. |
| The downloaded update could not be opened. A security program may be blocking it. | Check your antivirus messages, then try again. |
| The downloaded update is damaged or not genuine, so it was deleted. | Try again later. If it happens again, [report it](Home#report-a-problem). |
| The update was cancelled, because administrator rights were not given. | Try again and click **Yes** in the Windows prompt. |
| The installer could not be started. | Restart your PC and try again. |
| The installer stopped right after it was started. | Check the version you have. If it is the old one, restart your PC and try again. |
| Updates can't be installed while streaming. | [Leave the stream](Pairing-and-First-Stream#leave-the-stream) first. |
| Another copy of Moonlight is running, maybe in another user account. | Close it. If other people are signed in on this PC, ask them to sign out. |

**No update button.**

- An automatic check does not show errors. Open **Settings** and click **Check for updates** to see what happens.
- On a network that needs a proxy, the app cannot update.
- A stable version is not offered RC versions ([more](Updating#stable-and-rc-versions)).

**The update button opens a web page.** The app can only update itself when it was installed with the installer. A
portable or copied version cannot. See [Updating](Updating#portable-version).

**Manual way:** download the new installer from the
[Releases page](https://github.com/Adam4125-officiel/moonlight-desktop-lts/releases),
[check it](Install#check-your-download), close the app and run it.

## Connection and pairing

**The gaming PC does not appear.**

- Check that the gaming PC is on, and that Apollo LTS, Apollo or Sunshine is running.
- Check that both PCs are on the same network.
- Click **Add PC manually** and type its IP address.

**The PC shows as offline.** Right-click it. Try **Wake PC** (if the PC is set up for it) or **Test Network**.

**You must pair again after installing this app.** This is normal. It has its own pairings.

**"You cannot pair while a previous session is still running on the host PC."** Quit the running game on the host, or
restart the host. Then pair again.

**You see the apps but cannot start them, or mouse, keyboard or controller do nothing (Apollo).** This device is missing
permissions. See [give permissions](Pairing-and-First-Stream#apollo-and-apollo-lts-give-permissions). The error for a
missing permission says **Permission denied**.

**"No video received from host."** Check the firewall and port forwarding for the ports named in the message.

**The stream stutters.** Lower the **Video bitrate** in **Settings**, or use a faster connection (a network cable is best).
You can also use [Lower bitrate](#lower-bitrate).

### Lower bitrate

This uses less data, at a lower picture quality. It is in **Settings**, below **Video bitrate**.

- **Never** (default): the app always uses your video bitrate.
- **On metered connections**: lower only when Windows marks your connection as metered. The app checks when the stream
  starts, and tells you.
- **Always (slow network)**: lower for every stream.

The lower value is a quarter of your video bitrate, unless you move the second slider. It is never higher than your
video bitrate.

## While streaming

**The mouse is stuck in the window.** Press **Ctrl+Alt+Shift+Z**, or choose **Free the mouse** in the
[menu](Shortcuts#the-menu). Click inside the picture to take the mouse back. In game mouse mode, leaving full screen with
**Ctrl+Alt+Shift+X** frees it too.

Other keys and controller buttons are in [Shortcuts](Shortcuts).

## Where are the logs?

Log files are named `MoonlightLTS-` followed by a number, and end in `.log`. The app keeps the latest ones only.

- **Installer version:** press Windows key + R, type `%TEMP%` and press Enter.
- **Portable version:** look in the app's folder.

Sort by date and take the newest. If you reproduce the problem first, then close the app, the log is easy to find.

Official Moonlight's logs are named `Moonlight-...`. They are not from this app.

**Read [how to remove personal data](Home#remove-personal-data-first) before you share a log.** If the app crashed, you
may also find a `MoonlightLTS-....dmp` file. Do not post it publicly.

## Administrator prompt

Installing and updating need administrator rights, because the app is installed for the whole PC. The prompt says
**Unknown publisher** because the files have no Windows code signing certificate.

If you do not have an administrator password, ask the person who manages the PC, or use the portable version.

## Smart App Control

Smart App Control is a Windows 11 security feature. **It may block the installer**, because the installer is not signed.
It may also block the portable version. Windows has no way to allow a single blocked app.

You find its setting in the **Windows Security** app, under **App & browser control**. Turning it off
lowers the protection of your whole PC, so think carefully first. If you do not want to, use official Moonlight instead.
