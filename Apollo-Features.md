# Apollo features

> New in `1.0.0-rc.2`, a test version. Server commands have not been tried by hand yet.

These features work with an **Apollo** or **Apollo LTS** host only. With Sunshine, the app behaves like Moonlight.

## Permissions

On the host's web page, open **PIN > Device Management**, edit this device, turn on what you need and save.
The first device paired with a host has full permissions. Later devices can only view streams and list apps.

| Feature | Permission needed |
|---|---|
| Virtual display and scale factor | **Launch Apps** |
| Server commands | **Server Command** |
| Send your clipboard to the host | **Clipboard Set**, and **View Streams** or **Launch Apps** |
| Get the host's clipboard | **Clipboard Read**, and **View Streams** or **Launch Apps** |
| One-time PIN pairing | none (the device is not paired yet) |

## Virtual display and scale factor

The host creates a display that matches your stream's resolution and frame rate.

1. Open **Settings** and find **Apollo Host Settings**.
2. Turn on **Use a virtual display**.
3. Optional: choose **Host resolution scale factor** (50% to 200%, default 100%). The host's resolution is the stream
   resolution times this value. The stream resolution does not change. It works best with a virtual display.
4. If an app is already running, quit it first. These settings apply only when an app is **started**, not resumed.

These settings are the same for all your Apollo hosts. The host must run Apollo on Windows.

**If something is missing:** without **Launch Apps** you cannot start apps (**Permission denied**). If the host cannot do
virtual displays or its driver is not ready, you get a warning and the settings are ignored.

## Server commands

Run commands that were set up on the host, from inside a stream.

1. On the host's web page, set up **Server Commands** in the configuration.
2. In a stream, open the [menu](Shortcuts#the-menu) and choose **Server commands...**. On a keyboard,
   **Ctrl+Alt+Shift+R** opens that page directly.
3. Choose a command: press its number, or select it and press **Enter** (**A** on a controller). Long lists have more
   pages: use **Left** and **Right**. **Esc** (**B**) goes back or closes.

The app says **Command sent**. The host does not say whether the command worked. **Ctrl+Alt+Shift+R** works only when
the app knows the host is Apollo; otherwise the keys go to the host.

**If the permission is missing:** the app says **This device may not run server commands on the PC**.

## One-time PIN pairing

Pair without typing a PIN on the host's page while the app waits.

1. On the host's web page, open **PIN > OTP Pairing**.
2. Enter a **One Time Passphrase** of letters and numbers (at least 4; use a long, random one) and click
   **Generate PIN**.
3. In the app, right-click the unpaired PC and choose **Pair with one-time PIN (Apollo)**. With a gamepad, **X** opens this menu.
4. Enter the PIN and the same passphrase within **3 minutes**, then click **Pair**. Typing needs a keyboard.

The host page says this is only for the latest Artemis clients. This app supports it too.

Selecting the PC still starts normal pairing. After pairing, check the device's permissions.

**If the menu item is missing:** the PC is offline, already paired, not Apollo, or its Apollo is too old to recognize
(before 2024-09-24). Use normal pairing.

## Clipboard sync

Copy text on one PC and paste it on the other. It is **off** by default.

1. Open **Settings > Apollo Host Settings** and turn on **Sync clipboard text with the host**.
2. Start a stream. When you switch **to** the stream window, your copied text goes to the host. When you switch
   **away**, text copied on the host comes back.

- Text only, up to 1 MiB. Longer text is skipped.
- **Text you copied, including passwords, is sent to the host.** The app skips text that password managers mark as private,
  but not every password manager does that.
- If the host's clipboard holds an image, a file or very long text when the stream starts, text you copied before the stream is
  not sent. Copy it again.
- Text from the host does not go into the Windows clipboard history or cloud clipboard.
- Text copied on the host just before you quit the stream is not fetched.

**If a permission is missing:** nothing happens in that direction. There is no message on screen.
