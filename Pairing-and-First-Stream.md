# Pairing and first stream

You need:

- this app on the PC where you play
- [Apollo LTS](https://github.com/Adam4125-officiel/apollo-lts), [Apollo](https://github.com/ClassicOldSong/Apollo) or
  [Sunshine](https://github.com/LizardByte/Sunshine) installed and running on your gaming PC (the "host")
- both PCs on the same network, for your first try

Pairing is done once per app. Even if you already paired official Moonlight, you must pair this app too.

## Pair

1. Open Moonlight Desktop LTS. Your gaming PC should appear on the **Computers** screen.
   If it does not, click **Add PC manually** in the toolbar and type the gaming PC's IP address.
2. Select your gaming PC. The app shows a PIN. Leave this window open.
3. On the gaming PC, open the host's web page (usually `https://localhost:47990`) and sign in. Your browser may warn that the site is
   not secure. This is expected for this address on your own gaming PC, because the host makes its own certificate.
   Then enter the PIN:

   **Apollo LTS**
   1. Open **PIN**, then the **PIN Pairing** tab.
   2. In the list, check that the right device is selected. Choose it if needed.
   3. Type the PIN. You can add a device name. Click **Send**.

   **Apollo**
   1. Open **PIN**, then the **PIN Pairing** tab.
   2. Type the PIN. You can add a device name. Click **Send**.

   **Sunshine**
   1. Open the PIN page and type the PIN.

4. The window in the app closes when pairing is complete.

## Apollo and Apollo LTS: give permissions

Apollo gives full permissions only to the **first** device that you pair. Later devices can only see the app list and
view streams. So if you paired another app or device before, do this once:

1. In the host's web page, open **PIN** and find **Device Management**.
2. Click the edit button (pencil) next to this device.
3. Turn on **Launch Apps**, and the inputs you use: **Controller Input**, **Mouse Input**, **Keyboard Input**
   (and **Touch Input** or **Pen Input** if you need them).
4. Save with the check mark button.

## Start your first stream

1. Select your gaming PC in the app.
2. Select an app or game, for example your desktop.

To change **Resolution and FPS** or **Video bitrate**, open **Settings** in the toolbar. On a slow or metered
connection, see [Lower bitrate](Troubleshooting#lower-bitrate).

## Leave the stream

- Menu: press **Ctrl+Alt+Shift+O** (the letter O) or **Select+L1+R1+Y**, then choose **Disconnect**.
- Keyboard: press **Ctrl+Alt+Shift+Q**.
- Gamepad: press **Start+Select+L1+R1** together.
- To free your mouse (and Alt+Tab) without leaving, press **Ctrl+Alt+Shift+Z**.

All of them are in [Shortcuts](Shortcuts).

The game or app **keeps running on the gaming PC**, so you can resume it. To close it, right-click it in the app and
choose **Quit Game**. If you want this every time, turn on **Quit app on host PC after ending stream** in **Settings**.

Problems? See [Troubleshooting](Troubleshooting).
